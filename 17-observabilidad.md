---
titulo: "Observabilidad y KPIs"
curso: "Aplicaciones con IA"
posicion: "Capítulo 17 de 20"
url: https://aaramirez.github.io/aplicaciones-con-ia/17-observabilidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Observabilidad y KPIs

*La batería dice si una versión está lista; la observabilidad dice qué está pasando ahora, con los agentes reales. Este capítulo instrumenta el asistente de atención con trazas y tramos, mide el costo por función y por nivel, la latencia en percentiles y las señales de calidad, y arma los KPIs de cada nivel de la escalera, sin dejar datos personales en los registros.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aplicaciones-con-ia/17-observabilidad.html.

Un martes a las 10:40, la jefa de reclamos escribió en el chat del equipo: «el asistente está lento y hoy contestó raro dos veces». Mateo abrió la herramienta de trazas, filtró las consultas de esa mañana de su equipo y encontró las dos en un minuto. Las dos tenían un tramo de recuperación que había traído el manual de visitas viejo; las dos habían esperado ocho segundos porque el proveedor estaba limitando la tasa y la puerta había pasado al modelo de respaldo. Dos problemas distintos, con causa y hora. Sin las trazas, la conversación habría sido «a mí me funciona».

Este capítulo construye lo que hizo posible ese minuto. El capítulo 2 dejó dicho qué guardar de cada llamada y el capítulo 16, cómo evaluar antes de publicar. Aquí se arma la parte que mira la aplicación mientras trabaja.

> **Imagínalo así.** Un avión lleva una caja negra que graba todo lo que pasa en la cabina y en los instrumentos, y en tierra hay un centro de control que mira, en vivo, la posición y la altura de cada vuelo. La caja negra sirve para entender un incidente después; el centro de control, para ver un problema mientras ocurre. Una aplicación con IA necesita las dos cosas: la traza de cada respuesta y el tablero que dice si hoy está todo bien.

La **observabilidad** (*observability*) es la capacidad de entender qué pasa dentro de un sistema mirando lo que produce hacia afuera: sus registros, sus métricas y sus trazas. En una aplicación con un **modelo de lenguaje grande** (*large language model*, LLM) tiene una dificultad extra: la misma entrada puede dar salidas distintas, y una respuesta puede ser técnicamente exitosa (código 200, JSON válido, dos segundos) y estar equivocada. Por eso no alcanza con mirar si el servicio responde: hay que poder reconstruir por qué respondió lo que respondió.

## Qué registrar: entrada, contexto, modelo, parámetros, herramientas y salida

La lista del capítulo 2 sigue siendo la base: el pedido y quién lo hizo, el modelo con su versión exacta, los parámetros, la plantilla con su versión, el contexto que entró, las herramientas con sus entradas y salidas, la salida, los validadores, los reintentos, los tokens, el costo y los tiempos. Lo que cambia ahora es la forma: en lugar de una línea de registro por llamada, cada dato es un **atributo** (*attribute*) de un tramo con nombre normalizado, para que cualquier herramienta lo entienda.

El estándar abierto para eso es **OpenTelemetry**, un proyecto que define cómo se describen y se envían trazas, métricas y registros, con independencia de la herramienta que los guarda. Sus **convenciones semánticas** (*semantic conventions*) para IA generativa fijan los nombres de los atributos de una llamada a un modelo: `gen_ai.request.model` para el modelo pedido, `gen_ai.usage.input_tokens` y `gen_ai.usage.output_tokens` para los tokens, `gen_ai.response.finish_reasons` para cómo terminó la respuesta. El asistente agrega atributos propios con un prefijo: `app.plantilla`, `app.indice`, `app.funcion`, `app.nivel` y `app.rol`.

Dos reglas deciden qué más se guarda:

- **Todo lo que hace falta para reproducir, siempre.** Versiones, parámetros, identificadores de los fragmentos que entraron, herramientas llamadas y resultados de los validadores. Son datos chicos y sin información personal.
- **El texto completo, con cuidado.** El prompt armado, el contexto y la respuesta son lo más útil para depurar y lo más sensible. Las convenciones de OpenTelemetry los tratan como opcionales por esa razón. El asistente los guarda enmascarados, en un almacén aparte y con menos días de retención, como se ve al final del capítulo.

### Práctica (en el navegador): Las convenciones de OpenTelemetry para IA generativa

Vas a leer la especificación pública de los tramos de IA generativa y a comparar sus nombres con la lista de lo que el asistente registra. Solo necesitas el navegador.

1. Abre [las convenciones semánticas para la inferencia de IA generativa](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/client-inference.md), en el repositorio público del proyecto.
2. Busca los atributos para el modelo pedido, el modelo que respondió, los tokens de entrada y de salida, la temperatura y el máximo de tokens. Anota sus nombres.
3. Busca cómo se arma el nombre del tramo (la línea *Span name*) y qué valores admite `gen_ai.operation.name`.
4. Busca qué dice la página sobre registrar el contenido de los mensajes (entradas y salidas) y con qué nivel de requisito aparece.

**Qué observar:** los nombres empiezan con `gen_ai.` y se agrupan en pedido (`request`), respuesta (`response`) y uso (`usage`); distinguir el modelo pedido del que respondió sirve justamente para detectar cuando un alias cambia de versión, como en el capítulo 16. El contenido de los mensajes no es obligatorio: queda a decisión de cada aplicación por su sensibilidad. La especificación todavía está marcada como en desarrollo y algunos nombres pueden cambiar; por eso conviene que los nombres vivan en un solo módulo del código.

## Trazas y tramos de una conversación, al estilo Langfuse

Una **traza** (*trace*) es el recorrido completo de un pedido por el sistema, y cada paso dentro de ella es un **tramo** (*span*), con su inicio, su duración, sus atributos y su tramo padre. Los tramos se anidan: la recuperación contiene el cálculo del embedding, la búsqueda y el reordenamiento. Y las trazas de una misma conversación se agrupan en una **sesión** (*session*).

> **Imagínalo así.** El seguimiento de un paquete de mensajería muestra cada estación por la que pasó: recibido en la sucursal, en el centro de distribución, en el camión de reparto, entregado, con la hora de cada una. Si el paquete se atrasó, se ve en qué estación se quedó. Una traza es el seguimiento de una pregunta, y cada tramo es una estación.

Herramientas como Langfuse (de código abierto y que se puede instalar en servidores propios), Arize Phoenix o LangSmith están hechas para aplicaciones con modelos de lenguaje, y son ejemplos del mercado; también sirve un almacén genérico de trazas como Jaeger o Grafana Tempo, con OpenTelemetry. Lo que agregan las especializadas son tres ideas que conviene copiar aunque no se usen:

- **El tramo de generación** (*generation*) es un tipo especial: además del tiempo, guarda el modelo, los tokens, el costo calculado y el prompt con su versión, y se puede abrir para leer qué entró y qué salió.
- **Los puntajes** (*scores*) se pegan a la traza: el voto del agente, el resultado de un juez en línea, la corrección que hizo antes de enviar la respuesta. Así la calidad queda junto a la causa.
- **Las versiones del prompt** se registran con la traza, de modo que se puede filtrar «todas las respuestas producidas con `respuesta-agente@v5.1`» y compararlas con las de la versión anterior.

*Diagrama: **La anatomía de una traza.** La consulta de Carmen sobre la reconexión, tramo por tramo. Cada barra es un tramo; su largo es su duración y su sangría, su tramo padre. De arriba hacia abajo: el guardrail de entrada, el caché semántico (omitido, porque la pregunta es sobre una clienta), la recuperación con sus tres hijos, la generación del plan, la herramienta `calcular_total` por MCP, la generación de la redacción, la validación y el guardrail de salida. Las barras cálidas son las del modelo: se llevan casi todo el tiempo. A la derecha, los atributos del tramo de generación (modelo, tokens, costo, plantilla) y, abajo, el puntaje que dejó el agente.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/17-observabilidad.html#17-diagrama-1))

> **Laboratorio interactivo: Sigue la traza de una conversación**
>
> Elige una traza del asistente y abre cada tramo para ver su duración, sus tokens, su costo y lo que entró y salió (ya enmascarado). Compara una consulta servida desde el caché, una con herramienta, un reembolso que esperó una aprobación y una avería atendida por el agente: mira dónde se va el tiempo y el dinero en cada una.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-con-ia/17-observabilidad.html#17-lab-1

### Práctica (en la terminal): Trazas propias, con datos enmascarados, y su resumen

Vas a instrumentar seis consultas a tu modelo local: cada una deja una traza con tres tramos (recuperación, generación y validación) en un archivo JSONL (*JSON Lines*, un objeto JSON por línea), con los datos personales enmascarados antes de escribir. Al final, el programa lee el archivo y calcula el costo por función y la latencia en percentiles. Necesitas Ollama con `llama3.2:3b`. Guarda este programa como `trazas.py`:

```
import json, re, time, uuid, urllib.request

URL = "http://localhost:11434/v1/chat/completions"
PRECIO = {"entrada": 1.00, "salida": 4.00}  # US$ por millón de tokens, inventados
DOCS = {"reconexion": "El cargo por reconexión es de US$ 5,00.",
        "visitas": "Las visitas técnicas son de lunes a viernes, de 8:00 a 18:00."}
CONSULTAS = [
    ("tarifas", "¿Cuánto cuesta la reconexión? La pide Carmen Rojas, cuenta 20417."),
    ("tarifas", "¿Cuánto cuesta reconectar? Es para carmen.rojas@ejemplo.com"),
    ("visitas", "¿En qué horario pueden ir los técnicos a la cuenta 31552?"),
    ("tarifas", "Precio de la reconexión del servicio"),
    ("visitas", "¿Hacen visitas los sábados? Cliente Ana Gómez, cuenta 40981."),
    ("visitas", "¿A qué hora llega el técnico?"),
]

def enmascarar(texto):
    texto = re.sub(r"[\w.]+@[\w.]+", "<correo>", texto)
    return re.sub(r"(cuenta )\d{3}(\d{2})", r"\1***\2", texto)  # cuenta 20417 -> cuenta ***17

def tramo(traza, nombre, padre, inicio, **atributos):
    return {"traza": traza, "tramo": uuid.uuid4().hex[:8], "padre": padre, "nombre": nombre,
            "ms": round((time.perf_counter() - inicio) * 1000), **atributos}

with open("trazas.jsonl", "w", encoding="utf-8") as archivo:
    for funcion, pregunta in CONSULTAS:
        traza, raiz, t0 = uuid.uuid4().hex[:12], uuid.uuid4().hex[:8], time.perf_counter()
        t = time.perf_counter()
        doc = "reconexion" if "reconect" in pregunta.lower() or "reconexión" in pregunta.lower() else "visitas"
        tramos = [tramo(traza, "recuperacion", raiz, t, fragmentos=[doc])]
        t = time.perf_counter()
        cuerpo = {"model": "llama3.2:3b", "temperature": 0, "max_tokens": 120,
                  "messages": [{"role": "system", "content": "Responde en una frase con: " + DOCS[doc]},
                               {"role": "user", "content": pregunta}]}
        pedido = urllib.request.Request(URL, data=json.dumps(cuerpo).encode("utf-8"),
                                        headers={"Content-Type": "application/json"})
        with urllib.request.urlopen(pedido) as r:
            datos = json.load(r)
        uso = datos.get("usage", {})
        ent, sal = uso.get("prompt_tokens", 0), uso.get("completion_tokens", 0)
        costo = (ent * PRECIO["entrada"] + sal * PRECIO["salida"]) / 1_000_000
        respuesta = datos["choices"][0]["message"]["content"]
        tramos.append(tramo(traza, "generacion", raiz, t, **{"gen_ai.request.model": "llama3.2:3b",
            "gen_ai.usage.input_tokens": ent, "gen_ai.usage.output_tokens": sal, "costo_usd": costo,
            "entrada": enmascarar(pregunta), "salida": enmascarar(respuesta)}))
        t = time.perf_counter()
        tramos.append(tramo(traza, "validacion", raiz, t, cita_ok=bool(re.search(r"5,00|8:00", respuesta))))
        tramos.append({"traza": traza, "tramo": raiz, "padre": None, "nombre": "consulta",
                       "app.funcion": funcion, "ms": round((time.perf_counter() - t0) * 1000)})
        for x in tramos:
            archivo.write(json.dumps(x, ensure_ascii=False) + "\n")

lineas = [json.loads(l) for l in open("trazas.jsonl", encoding="utf-8")]
totales = sorted(x["ms"] for x in lineas if x["nombre"] == "consulta")
def percentil(valores, p):
    return valores[max(0, round(p / 100 * len(valores)) - 1)]
funcion_de = {x["traza"]: x["app.funcion"] for x in lineas if x["nombre"] == "consulta"}
costo = {}
for x in lineas:
    if x["nombre"] == "generacion":
        f = funcion_de[x["traza"]]
        costo[f] = costo.get(f, 0) + x["costo_usd"]
print("Latencia de la consulta: p50", percentil(totales, 50), "ms · p95", percentil(totales, 95), "ms")
print("Costo por función (US$):", {f: round(c, 6) for f, c in costo.items()})
print("Ejemplo de tramo guardado:", [x for x in lineas if x["nombre"] == "generacion"][0]["entrada"])
```

```
# Windows (PowerShell)
python trazas.py
Get-Content trazas.jsonl -TotalCount 4

# macOS y Linux
python3 trazas.py
head -n 4 trazas.jsonl
```

1. Ejecuta el programa y anota la latencia p50 y p95 y el costo de cada función.
2. Mira las primeras líneas del archivo: identifica la traza, el tramo raíz y sus hijos por los campos `traza` y `padre`.
3. Busca en el archivo el número de cuenta 20417 y el correo de Carmen. ¿Aparecen?

**Qué observar:** cada consulta deja cuatro líneas que comparten el mismo identificador de traza, y los tramos hijos apuntan a la raíz: con eso cualquier herramienta reconstruye el árbol. Casi todo el tiempo se va en el tramo de generación. Con seis consultas, la p95 es directamente la más lenta, que suele ser la primera, porque el modelo se carga en memoria: un promedio escondería esa diferencia. En el archivo, la cuenta aparece como `cuenta ***17` y el correo como `<correo>`: el enmascarado ocurre antes de escribir, no después. Los nombres, en cambio, siguen ahí: una expresión regular no sabe qué palabras son un nombre, y por eso el texto completo vive en un almacén aparte aunque esté enmascarado. Si `usage` llega vacío, los tokens quedan en cero; la API compatible de Ollama lo devuelve en las respuestas sin *streaming*.

## Costos por usuario, por función y por nivel

El capítulo 3 enseñó a calcular el costo de una llamada. En producción la pregunta cambia: no es cuánto cuesta una llamada, sino **en qué se va el dinero**. La traza lo responde si cada tramo de generación lleva su costo y cada traza lleva sus etiquetas: la función (`consulta_tarifas`, `clasificar_ticket`, `reembolso`, `averia`), el nivel de la escalera, el equipo y el rol de quien pidió. El usuario se guarda como un identificador seudónimo, no con su nombre.

> **Imagínalo así.** La cuenta del celular de una familia no dice solo el total del mes: separa cuánto gastó cada línea, en llamadas, en datos y en roaming. Recién con ese detalle alguien descubre que el gasto alto era la línea del hijo de viaje, y no «el plan, que está caro».

Así se veía el mes típico de la v1.0, con los precios inventados del capítulo 3:

| Función | Nivel | Volumen al mes | Costo medio | Costo del mes |
|---|---|---|---|---|
| Consultas de tarifas y políticas | 1 y 2 | 30.000 | US$ 0,0024 (una de cada cinco, del caché) | US$ 72 |
| Clasificación de tickets, modelo pequeño propio | 5 | 40.000 | US$ 0,0002 | US$ 8 |
| Reembolsos y visitas con herramientas | 3 | 3.000 | US$ 0,0060 | US$ 18 |
| Agente de avería masiva | 4 | 6 averías | US$ 0,25 | US$ 1,50 |
| Batería en la integración continua (CI) y jueces en línea | base | 60 corridas y una muestra diaria | — | US$ 80 |

Tres lecturas salen de la tabla, y ninguna se ve en el total. La clasificación es la función con más volumen y casi no cuesta, porque el capítulo 14 la pasó a un modelo pequeño. El agente, que asusta por su costo por ejecución, es lo más barato del mes porque corre pocas veces. Y la evaluación cuesta casi lo mismo que la operación: es una decisión correcta, pero tiene que estar a la vista para que nadie la recorte por sorpresa.

El número que conecta el costo con el negocio es el **costo por resultado**: por consulta resuelta sin corrección, por reembolso bien hecho, por avería atendida. Una función barata que los agentes corrigen la mitad de las veces sale cara. Los presupuestos y las alertas de gasto (por día, por función y por usuario) viven en la puerta a los modelos del capítulo 3 y leen estos mismos datos. El costo de cada conversación en un bot de cara al cliente, con los mensajes del canal incluidos, está en [El costo por conversación](https://aaramirez.github.io/chatbots-empresariales/13-costo-por-conversacion.html).

## Latencia: tiempo hasta la primera palabra y percentil 95

El agente no siente el promedio: siente la consulta que lo dejó esperando con la clienta en línea.

> **Imagínalo así.** Si un bus pasa cada diez minutos «en promedio», pero un día de cada veinte tarda cuarenta, la gente no recuerda el promedio: recuerda el día que llegó tarde al trabajo. Para saber si el servicio es bueno hay que mirar cuánto se espera en los peores días normales, no en el día típico.

Un **percentil** (*percentile*) dice qué valor no supera un porcentaje de los casos. El percentil 50 (p50, la mediana) es la consulta típica; el **percentil 95** (p95) es el tiempo que no supera el 95 % de las consultas, es decir, la peor de cada veinte. En una muestra de cien consultas del asistente, el promedio era 2,6 segundos y parecía bien; la p95 era 7,9 segundos, porque cinco consultas habían pasado por reintentos y por el modelo de respaldo. El promedio escondía exactamente lo que la jefa de reclamos estaba sintiendo.

En el asistente se miden dos tiempos, ya conocidos del capítulo 3: el **tiempo hasta la primera palabra** (*time to first token*, TTFT), que es lo que percibe el agente cuando la explicación llega por *streaming*, y el tiempo total, que es lo que espera un programa por el JSON completo. Para cada uno se fija un **objetivo de nivel de servicio** (*service level objective*, SLO): por ejemplo, p95 del TTFT por debajo de 1,5 segundos y p95 total por debajo de 6 segundos en las consultas. Las alarmas se disparan con la p95, no con el promedio.

La traza permite además descomponer la latencia por tramo. En una consulta con herramienta, la generación se lleva cerca del 80 % del tiempo; la recuperación, el 7 %; la herramienta, el 5 %. Esa descomposición dice dónde vale la pena trabajar: acortar la salida o pasar a un modelo más pequeño mueve mucho más que optimizar la búsqueda. Y separa lo que no es latencia del sistema: un reembolso que esperó veinte minutos la aprobación de la supervisora tiene un tramo de espera humana, que se mide aparte, con su propio objetivo.

## Señales de calidad: votos, escalamientos y correcciones

La latencia y el costo se miden solos. La calidad, en producción, se infiere de señales:

- **Votos.** El pulgar arriba o abajo del panel, con motivo opcional. Pocos y sesgados hacia las quejas, pero cada voto negativo apunta a una traza concreta.
- **Correcciones.** Si el agente edita la respuesta antes de enviarla, la diferencia entre lo que propuso el asistente y lo que envió el agente es la mejor etiqueta disponible. La **tasa de corrección** es el porcentaje de respuestas editadas de forma sustancial.
- **Escalamientos.** Los del capítulo 2: veces que el validador no pudo resolver y la respuesta pasó a una persona. Si sube de un día para otro, algo cambió en el modelo, en la plantilla o en los datos.
- **Abandonos.** El agente pide algo, no usa la respuesta y busca en el manual por su cuenta.
- **Jueces en línea.** Las reglas y el juez calibrado del capítulo 16 sobre una muestra diaria, con su puntaje pegado a la traza.

Cada señal se registra como puntaje de su traza, así que se puede ir del número al caso: de «la tasa de corrección subió a 14 % el jueves» a las veinte trazas corregidas, y de ahí a su causa común. Las fallas confirmadas vuelven al conjunto dorado, como se vio en el capítulo 16. Y cuando las preguntas de los agentes empiezan a ser de temas que antes no aparecían (un producto nuevo, una política nueva), las señales empeoran sin que nada del sistema haya cambiado: es la **deriva** (*drift*), que en los modelos clásicos se vigila con métricas propias en [MLOps](https://aaramirez.github.io/mlops/temario.html).

## Los KPIs de cada nivel

Un **indicador clave de desempeño** (*key performance indicator*, KPI) es un número que dice si algo cumple su propósito. El patrón de este capítulo pide uno por nivel de la escalera, porque cada nivel promete algo distinto y puede fallar solo:

| Nivel | Promete | KPIs técnicos del asistente | Meta |
|---|---|---|---|
| Base común | Responder rápido, barato y siempre | Latencia p95, costo por consulta, disponibilidad, activaciones del respaldo | ≤ 6 s · ≤ US$ 0,004 · ≥ 99,5 % |
| 1 · Generación contextualizada | Responder bien y con fuente | Respuestas correctas con fuente en la muestra semanal, abstención | ≥ 80 % y ninguna sin fuente · entre 5 y 12 % |
| 2 · Interacciones personalizadas | Conocer a la persona y recordar | Agentes que tienen que repetir datos ya dichos, agentes activos por semana | ≤ 5 % · ≥ 80 de 90 |
| 3 · Automatizaciones con herramientas | Actuar bien y una sola vez | Acciones correctas en revisión, rechazos en aprobación, duplicados | ≥ 95 % · ≤ 10 % · 0 |
| 4 · Agentes con objetivos | Llegar al objetivo dentro del presupuesto | Averías atendidas sin intervenir fuera de los puntos de control, costo por avería | ≥ 75 % · ≤ US$ 0,50 |
| 5 · Modelos ajustados | Igual calidad, menos costo | Acuerdo del clasificador propio con el modelo grande, consultas enrutadas al pequeño | ≥ 92 % · ≥ 70 % |

*Diagrama: **Un KPI por promesa.** Se lee de abajo hacia arriba, como la escalera. La franja punteada es la base común, con la latencia, el costo y la disponibilidad. Cada fila de color es un nivel con la promesa que hace (responder con fuente, recordar, actuar una sola vez, llegar al objetivo, gastar menos) y sus KPIs con su meta. A la derecha, de dónde sale cada número: de las trazas, de los puntajes o de la revisión semanal de una muestra.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/17-observabilidad.html#17-diagrama-3))

Estos son los KPIs técnicos. Los de negocio (el tiempo de las consultas de tarifas frente a la línea base de 4 minutos, la satisfacción de los agentes, el costo por contacto) se miden con los mismos datos y se deciden en [IA en la empresa](https://aaramirez.github.io/adopcion-de-ia/temario.html); la contención y la resolución de un bot de cara al cliente, en [Contención, desvío y satisfacción](https://aaramirez.github.io/chatbots-empresariales/14-medir-y-mejorar.html). Un buen tablero pone los dos juntos: un KPI técnico en rojo explica un KPI de negocio que empeora.

El tablero por niveles tiene una ventaja que se nota en los días malos: cuando algo falla, dice dónde mirar. Si la abstención se dispara y todo lo demás está bien, el problema está en el nivel 1 (la recuperación o el índice); si suben los rechazos en aprobación, en el nivel 3 (la política o las propuestas del modelo); si sube la latencia en todos, en la base (el proveedor o la puerta).

> **Laboratorio interactivo: Un tablero de KPIs por nivel**
>
> Ocho semanas de datos simulados del asistente, un KPI por tarjeta con su meta. Elige un escenario, mira las curvas y decide qué nivel está fallando; después pulsa el nivel que elegiste para ver si acertaste y qué traza mirarías primero.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-con-ia/17-observabilidad.html#17-lab-2

*Diagrama: **El camino de la telemetría.** A la izquierda, en los sistemas del asistente, cada servicio instrumentado con OpenTelemetry. En el centro, el colector, que recibe todo, enmascara los datos personales, decide qué se muestrea y reparte. A la derecha, tres almacenes con reglas distintas: las trazas y los puntajes, las métricas agregadas y el contenido de los mensajes, con menos días de retención y acceso restringido. Arriba, lo que se construye con ellos: el tablero de KPIs, las alarmas y los jueces en línea, que devuelven sus puntajes a las trazas y sus fallas al conjunto dorado.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/17-observabilidad.html#17-diagrama-2))

## Datos personales en los registros

Las trazas son, por diseño, una copia de lo que pasó, y lo que pasó incluye nombres, cuentas, montos y lo que el cliente le contó al agente. Un sistema de observabilidad mal pensado es la mayor base de datos personales de la empresa, con menos controles que el **CRM** (*Customer Relationship Management*, gestión de la relación con clientes).

> **Imagínalo así.** Una clínica guarda el historial de cada paciente, pero no lo pega en la cartelera de la sala de espera. El médico ve todo; el que agenda las citas ve el nombre y la hora; el que revisa las estadísticas del mes ve números sin nombres. Es la misma información, con distinto acceso según para qué se usa.

Las reglas del asistente:

- **Enmascarar antes de escribir.** El enmascarado ocurre en el código o en el colector, antes de que el dato llegue al almacén: cuentas como `***17`, correos y teléfonos reemplazados, documentos de identidad nunca. Lo que llega sin enmascarar ya se filtró.
- **Separar lo que sirve para reproducir de lo que dice el cliente.** Versiones, tokens, tiempos e identificadores de fragmentos se guardan meses; el texto de los mensajes, menos días y en un almacén con acceso restringido.
- **Seudónimos para las personas.** La traza guarda un identificador del usuario que solo el sistema de identidad sabe a quién corresponde, de modo que se puede contar por persona sin saber quién es.
- **Acceso por rol y con registro.** Ver métricas es amplio; abrir el contenido de una traza es restringido y queda auditado.
- **Borrado que llega a todas partes.** Si un cliente pide que se borren sus datos, el pedido alcanza también a las trazas, al caché semántico y al conjunto dorado, igual que a la memoria del capítulo 7; lo que la ley obliga a conservar para auditoría se conserva enmascarado.

Cómo se construye la observabilidad de cualquier servicio (métricas, registros, alertas y guardias) está en [DevOps](https://aaramirez.github.io/devops/temario.html); cómo se arma el registro de auditoría de un agente que actúa, en [Registros y auditoría](https://aaramirez.github.io/arneses/11-registros-y-auditoria.html).

> **Un caso real.** **El tablero en verde y el índice roto.** Un equipo de una empresa de servicios tenía un tablero impecable para su asistente interno: disponibilidad de 99,9 %, latencia p95 de 3 segundos, costo dentro del presupuesto. Durante tres semanas todo estuvo en verde mientras los agentes, en silencio, dejaban de usarlo. Un proceso de ingesta había dejado de correr y el asistente respondía con manuales de hacía dos meses; como las respuestas eran fluidas y llegaban rápido, ningún número técnico se movió. Lo descubrió una supervisora que preguntó por qué el uso había bajado a la mitad. El equipo agregó al tablero tres números que faltaban: la fecha del documento más nuevo del índice, la tasa de corrección de los agentes y el uso semanal por agente. El tablero tenía métricas del servicio, pero ninguna de las promesas que hacía cada nivel.

> **En la práctica.** **El minuto del martes.** Después del martes de las 10:40, Lucía agregó dos cosas al asistente. Una alarma sobre la p95 de la latencia por proveedor (no sobre el promedio) que avisa en el chat del equipo cuando la puerta pasa al modelo de respaldo más de cinco minutos seguidos. Y un KPI nuevo en la fila del nivel 1: la antigüedad del documento más nuevo del índice, con meta de menos de 24 horas, que el martes estaba en cuatro días porque la ingesta del manual de visitas había fallado sin avisar. El tablero de la v1.0 quedó con una fila por nivel, catorce números en total, y una regla para la reunión semanal con la jefa de reclamos: se empieza por la fila en rojo y se abre una traza real antes de opinar.

## La idea clave

Cada respuesta se puede reconstruir y cada nivel tiene su número. Las trazas, con tramos y atributos normalizados con OpenTelemetry, dicen qué entró, qué hizo el modelo, qué herramientas se llamaron y cuánto costó y tardó cada paso. El costo se mira por función y por resultado, la latencia en percentiles, la calidad en señales pegadas a cada traza, y el tablero tiene un KPI por promesa de cada nivel. Los datos personales se enmascaran antes de escribir y el contenido de los mensajes vive aparte, con menos días y menos acceso.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre una traza, un tramo y una sesión?**
  Respuesta: La traza es el recorrido completo de un pedido; cada paso dentro de ella es un tramo, con duración, atributos y tramo padre; la sesión agrupa las trazas de una misma conversación.
- **¿Por qué conviene registrar por separado el modelo pedido y el modelo que respondió?**
  Respuesta: Porque un alias puede cambiar de versión sin aviso; si los dos campos difieren, la traza muestra qué versión produjo cada respuesta.
- **El promedio de latencia es 2,6 segundos y la p95 es 7,9 segundos. ¿Qué significa y cuál se usa para las alarmas?**
  Respuesta: Que la mayoría de las consultas son rápidas, pero una de cada veinte tarda casi 8 segundos o más (por reintentos o el respaldo). Las alarmas usan la p95, porque el promedio esconde las esperas que sienten los usuarios.
- **¿Por qué la corrección que hace el agente antes de enviar la respuesta es una señal tan valiosa?**
  Respuesta: Porque trae la respuesta correcta junto a la del asistente: es una etiqueta real, ligada a una traza concreta, que se puede convertir en un caso del conjunto dorado.
- **Suben los rechazos en aprobación y todo lo demás está en verde. ¿Qué nivel miras primero?**
  Respuesta: El nivel 3: la política de decisión o las propuestas del modelo para las acciones con herramientas.
- **¿Por qué el enmascarado se hace antes de escribir la traza y no después?**
  Respuesta: Porque lo que llega sin enmascarar al almacén ya quedó copiado, con otros accesos y otra retención: enmascarar después no deshace la filtración.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el muestreo de cola (*tail-based sampling*) y por qué permite guardar todas las trazas con error sin guardar todas las trazas?
   Pista: busca «OpenTelemetry tail sampling processor».
2. ¿Qué es un presupuesto de error (*error budget*) y cómo se calcula a partir de un SLO de 99,5 %?
3. ¿Qué es el protocolo OTLP y qué diferencia hay entre enviarlo por gRPC y por HTTP?
4. ¿Qué dice la ley de protección de datos de tu país sobre cuánto tiempo se pueden guardar los registros que contienen datos personales?
5. ¿Qué es el reconocimiento de entidades nombradas (*named entity recognition*, NER) y cómo lo usan herramientas abiertas como Presidio para encontrar nombres en un texto?
   Pista: busca «Microsoft Presidio PII».
6. ¿Qué es la cardinalidad de una métrica y por qué poner el identificador de cada usuario como etiqueta puede tumbar un sistema de métricas?
   Pista: busca «high cardinality metrics labels».

## Para saber más

### Para saber más

- [Convenciones semánticas de OpenTelemetry para IA generativa](https://github.com/open-telemetry/semantic-conventions-genai) · repositorio de la especificación, en inglés
- [Langfuse: documentación de trazas](https://langfuse.com/docs/observability/overview) · herramienta abierta del mercado, en inglés
- [Google SRE: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) · las cuatro señales doradas, en inglés
