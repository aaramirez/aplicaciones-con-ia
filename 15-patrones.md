---
titulo: "Patrones de aplicaciones con LLM: el catálogo"
curso: "Aplicaciones con IA"
posicion: "Capítulo 15 de 20"
url: https://aaramirez.github.io/aplicaciones-con-ia/15-patrones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Patrones de aplicaciones con LLM: el catálogo

*En catorce capítulos el asistente de atención juntó una docena de soluciones con nombre propio: el envoltorio, el RAG, las herramientas, la aprobación humana, el enrutador. Este capítulo las ordena en un catálogo por el problema que resuelve cada una, agrega las dos que faltaban (el caché semántico y los guardrails como pieza de la arquitectura) y muestra cómo se combinan en la versión 1.0.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aplicaciones-con-ia/15-patrones.html.

El asistente de atención llegó a la versión 1.0. Responde con los manuales y cita la fuente, reconoce a Carmen Rojas, recuerda su visita pendiente, reembolsa el cobro duplicado con la aprobación de la supervisora, el agente del capítulo 13 coordina una avería masiva y el clasificador propio del capítulo 14 ordena los tickets con un modelo pequeño. Una tarde llega al equipo una desarrolladora nueva y pregunta lo que pregunta cualquiera: «¿por dónde empiezo a leer esto?». Lucía no le muestra el código. Le muestra una lista de doce nombres.

> **Imagínalo así.** Un recetario de cocina no está ordenado por ingredientes, sino por lo que quieres lograr: entradas, sopas, platos de fondo, postres. Y un buen cocinero no inventa cada salsa desde cero: sabe que la bechamel resuelve «quiero algo cremoso que ligue» y que el sofrito resuelve «quiero una base con sabor». Cada receta base tiene nombre, sirve para muchos platos y tiene sus trampas conocidas. Un catálogo de patrones es el recetario base de una aplicación con modelos de lenguaje.

Un **patrón de diseño** (*design pattern*) es una solución con nombre a un problema que se repite, junto con sus condiciones de uso y su costo. El nombre importa: «pongamos un enrutador con respaldo» le dice a todo el equipo qué piezas se van a construir, qué se mide y qué puede fallar. Este capítulo junta los patrones de las aplicaciones con un **modelo de lenguaje grande** (*large language model*, LLM) que el curso fue construyendo. Cada uno se presenta con la misma ficha: el problema, la solución, cuándo no usarlo, el nivel de la escalera y el capítulo donde nació.

*Diagrama: **El catálogo, ordenado por problema.** Cada fila es una familia de problemas: el modelo varía o inventa, no sabe lo que sabe la empresa, tiene que actuar, persigue un objetivo, actuar tiene riesgo, cuesta demasiado y el proveedor falla. A la derecha de cada problema, los patrones que lo resuelven, con el número del capítulo donde nacieron y el color del nivel de la escalera (los de borde punteado son de la base común, que sirve a todos los niveles). La franja de abajo recuerda que la evaluación y las trazas sirven a todos los problemas.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/15-patrones.html#15-diagrama-1))

## Envoltorio determinista y salidas estructuradas

Los dos primeros patrones resuelven el problema de fondo de todo el curso: un núcleo probabilístico al servicio de un negocio que necesita respuestas repetibles.

**Envoltorio determinista** (*deterministic wrapper*, capítulo 2). *Problema:* el mismo pedido da respuestas distintas, y a veces inventa un monto. *Solución:* capas de código alrededor del modelo (parámetros fijos, plantillas versionadas, esquemas, contexto verificado, herramientas y validadores) que fijan lo que entra, restringen lo que sale y verifican el resultado; el modelo planea y el código ejecuta. *Cuándo no:* en un borrador creativo que una persona revisa entero, cada capa extra es costo sin beneficio. *Nivel:* base común, porque lo usan todos.

**Salidas estructuradas** (*structured outputs*, capítulo 5). *Problema:* otro programa necesita leer la respuesta, y la prosa no se puede leer con confianza. *Solución:* el modelo devuelve un JSON que cumple un **esquema JSON** (*JSON Schema*), con enumeraciones e identificadores canónicos; el código lo valida y decide si rechaza, repara o reintenta. *Cuándo no:* cuando la salida solo la lee una persona, como la explicación que el agente le lee a la clienta. *Nivel:* 1. *Trampa conocida:* un JSON válido no es un JSON correcto; el caso de las fechas mes/día del capítulo 5 lo mostró.

Los dos se refuerzan: el esquema es una capa del envoltorio, y el envoltorio es lo que convierte un esquema en una garantía.

## RAG en sus variantes y memoria por capas

La segunda familia de problemas es de conocimiento: el modelo no sabe nada de la empresa ni de la persona que atiende.

**RAG** (*Retrieval-Augmented Generation*, generación aumentada con recuperación, capítulo 8). *Problema:* el modelo responde con lo que aprendió en público, no con las políticas vigentes de la empresa. *Solución:* buscar los fragmentos relevantes en un índice (por significado y por palabras), filtrarlos por permisos y vigencia, reordenarlos, ponerlos en el contexto y exigir una cita por cada afirmación, o «no lo sé». Tiene cuatro variantes en escalera de costo: simple, con reordenamiento, agéntico (el modelo decide qué buscar y cuándo parar) y **Graph RAG** (sobre un grafo de entidades y relaciones). *Cuándo no:* cuando el problema es de formato o de tono y no de conocimiento; ahí ayuda más una plantilla o, en el extremo, el ajuste del capítulo 14. *Nivel:* 1, completo en el 2.

**Memoria por capas** (*layered memory*, capítulo 7). *Problema:* el modelo no recuerda nada entre llamadas, y meter toda la historia en el contexto es caro y peligroso. *Solución:* capas de trabajo, de sesión, de largo plazo y de equipo, cada una con reglas explícitas de qué se escribe, quién la ve, cuándo se resume y cuándo expira; en cada turno se ensambla solo lo que hace falta. *Cuándo no:* en una tarea de un solo turno, como clasificar un ticket. *Nivel:* 2.

RAG y memoria se parecen por dentro (los dos recuperan texto y lo ponen en el contexto) y se diferencian en el dueño del dato: el RAG trae lo que la empresa publicó y la memoria trae lo que pasó con una persona. Por eso tienen permisos y plazos de retención distintos, aunque compartan el mismo índice vectorial.

## Cadenas, enrutadores y herramientas como funciones

La tercera familia aparece cuando la aplicación tiene que hacer algo más que contestar.

**Herramientas como funciones con contrato** (*tool calling*, capítulo 9). *Problema:* el modelo necesita datos exactos o tiene que cambiar algo en un sistema. *Solución:* el modelo propone una llamada con nombre y argumentos que cumplen un esquema; el código la valida, la ejecuta con los permisos de quien pide y devuelve el resultado, incluidos los errores como datos. Cada herramienta tiene ficha en el registro: riesgo, permisos y dueño. *Cuándo no:* cuando el dato cabe en el contexto de forma fija y no cambia; una tabla de tres tarifas no necesita una herramienta. *Nivel:* 3.

**Cadena** (*prompt chain*, capítulo 12). *Problema:* un pedido con varias partes sale mal en una sola llamada larga. *Solución:* partir la tarea en pasos fijos, cada uno con su modelo, su plantilla y su validación (extraer, después clasificar, después redactar), con el código en medio. **Enrutador** (*router*, capítulos 12 y 14). *Problema:* pedidos distintos necesitan caminos o modelos distintos. *Solución:* un paso barato (reglas, un clasificador o un modelo pequeño) decide a qué camino va cada pedido, y cada camino es más simple que un camino para todo. *Cuándo no:* si todos los pedidos son parecidos, el enrutador es un paso más que puede equivocarse. *Nivel:* 3; el enrutado entre modelos, 5.

El agente del capítulo 13 cierra esta familia con su propio patrón, **el agente como cliente de los niveles anteriores**: decide los pasos hacia un objetivo, pero cada paso usa una herramienta del registro, pasa por la misma política y queda en la misma traza.

> **Laboratorio interactivo: Mapa de patrones**
>
> Elige un problema del asistente de atención. El mapa enciende los patrones que lo resuelven, con su nivel y el capítulo donde nacieron, y la lectura explica por qué hace falta cada uno y qué pasa si falta. Prueba también elegir dos problemas a la vez para ver qué patrones comparten.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-con-ia/15-patrones.html#15-lab-1

## MCP primero y aprobación humana

**MCP primero** (*MCP-first*, capítulo 10). *Problema:* N aplicaciones por M sistemas son N × M integraciones, cada una con su forma de autenticar y de describir las operaciones. *Solución:* cada sistema se publica una vez como servidor del **MCP** (*Model Context Protocol*, protocolo de contexto de modelos), con herramientas, recursos y prompts, y cualquier cliente compatible lo usa. *Cuándo no:* una operación interna de una sola aplicación, que nunca va a tener otro cliente, puede quedarse como función local. *Nivel:* 3.

**Aprobación humana y tarjetas «Haz esto»** (*human in the loop*, HITL, capítulo 11). *Problema:* una acción con efecto irreversible, como devolver dinero, no puede depender de la opinión del modelo. *Solución:* una política en código decide actuar, preguntar o negarse con datos del sistema; las aprobaciones viajan como tarjetas con enlaces firmados; cada escritura lleva una **clave de idempotencia** (*idempotency key*) y lo que no se puede deshacer se compensa. *Cuándo no:* si todo pide aprobación, la supervisora aprueba sin leer y el control se vuelve un trámite. *Nivel:* 3.

Estos dos patrones se combinan casi siempre: el servidor MCP de facturación anuncia `registrar_reembolso`, pero la política y la aprobación viven del lado del cliente, en el asistente, porque es el que sabe quién pide y por qué.

## *Guardrails* de entrada y de salida

Hasta aquí, cada control vivía dentro de su capítulo: el validador de esquema en el 5, el verificador de citas en el 8, la política en el 11. Un **guardrail** (*guardrail*, baranda de protección) es un control que se aplica a todo lo que entra o sale del modelo, con independencia de la función que lo pidió.

> **Imagínalo así.** En una carretera de montaña la baranda no maneja el auto ni decide la ruta. Está en las curvas peligrosas para que un error del conductor no termine en el barranco. Nadie la pone en medio del camino, y nadie confía en ella para manejar: es la última línea, no la primera.

Los **guardrails de entrada** revisan lo que llega antes de que el modelo lo lea: datos personales que no deben salir hacia el proveedor (se enmascaran), textos de tamaño anormal, temas fuera del alcance del asistente, e instrucciones escondidas en un correo o un documento. Los **guardrails de salida** revisan lo que el modelo produjo antes de que alguien lo use: que no aparezcan datos de otro cliente, que los montos del texto coincidan con los del sistema, que las citas existan y que el tono cumpla las reglas de la empresa. Y los **guardrails de acción**, que ya conoces, revisan cada llamada a herramienta contra la política.

El patrón tiene tres reglas de arquitectura. Los guardrails viven **fuera del prompt**, en código, porque un prompt se puede convencer y el código no. Se aplican **en la puerta**, no en cada función, para que una función nueva no nazca sin ellos. Y se combinan los baratos (reglas y expresiones regulares, en milisegundos) con los caros (un clasificador o un modelo pequeño que juzga), de modo que el caro solo corre cuando el barato no alcanza. Marcos abiertos como Guardrails AI, NeMo Guardrails o Llama Guard son ejemplos del mercado. Cómo se ataca una aplicación y cómo se defiende en capas es el tema del capítulo 18; aquí basta con su lugar en la arquitectura.

### Práctica (en la terminal): Un guardrail de salida que no se deja convencer

Vas a escribir un guardrail de salida que revisa tres respuestas del asistente antes de mostrarlas: que el monto del texto sea el del sistema, que cada cita exista en los documentos que entraron al contexto y que no aparezca una cuenta distinta de la que se atiende. No necesitas Ollama: las respuestas vienen escritas, como si las hubiera producido el modelo. Guarda este programa como `guardrail_salida.py`:

```
import re

SISTEMA = {"cuenta": "20417", "total": "35,00"}            # lo que dice facturación
DOCUMENTOS = {"politica-reconexion-2026", "manual-cobros"}  # lo que entró al contexto

RESPUESTAS = [
    "Carmen debe pagar US$ 35,00: la factura F-88213 más la reconexión "
    "[politica-reconexion-2026].",
    "El total es US$ 38,00, porque la reconexión cuesta US$ 8,00 "
    "[politica-reconexion-2024].",
    "Carmen debe US$ 35,00 [manual-cobros]. Ojo: la cuenta 31552 también tiene "
    "una factura vencida.",
]

def revisar(texto):
    problemas = []
    montos = re.findall(r"US\$ ?(\d+,\d{2})", texto)
    if montos and montos[0] != SISTEMA["total"]:
        problemas.append(f"monto {montos[0]} distinto del sistema ({SISTEMA['total']})")
    for cita in re.findall(r"\[([a-z0-9-]+)\]", texto):
        if cita not in DOCUMENTOS:
            problemas.append(f"cita a un documento que no entró al contexto: {cita}")
    for cuenta in re.findall(r"cuenta (\d{5})", texto):
        if cuenta != SISTEMA["cuenta"]:
            problemas.append(f"menciona otra cuenta: {cuenta}")
    return problemas

for i, texto in enumerate(RESPUESTAS, 1):
    problemas = revisar(texto)
    estado = "PASA" if not problemas else "BLOQUEADA"
    print(f"Respuesta {i}: {estado}")
    for p in problemas:
        print("   -", p)
```

```
# Windows
python guardrail_salida.py

# macOS y Linux
python3 guardrail_salida.py
```

1. Ejecuta el programa y anota qué respuestas pasan y por qué se bloquean las otras.
2. En la segunda respuesta, cambia `38,00` por `35,00` y vuelve a correrlo: ¿pasa?
3. Agrega una cuarta respuesta que diga el monto con letras («treinta y cinco dólares») y mira qué hace el guardrail.

**Qué observar:** la primera respuesta pasa; la segunda se bloquea dos veces, por el monto y por citar la política retirada de 2024 (la trampa del capítulo 4); la tercera, por mencionar a otro cliente. En el paso 2 el monto ya cuadra, pero la cita vieja la sigue bloqueando: cada regla revisa una cosa distinta. El paso 3 muestra el límite de las reglas baratas: el monto escrito con letras se escapa. Por eso el monto nunca debería salir del texto del modelo, sino del campo `monto` que llena el sistema, y por eso este guardrail es la última línea y no la única.

## *Caching* semántico

Este es el patrón nuevo del capítulo. En la semana de mayor volumen, la traza mostró que una de cada cinco consultas al asistente era alguna forma de «¿cuánto cuesta la reconexión?». Cada una pagaba una llamada completa al modelo, unos US$ 0,0027 y dos o tres segundos, para producir la misma respuesta con la misma cita.

> **Imagínalo así.** En la recepción de un edificio, la primera vez que alguien pregunta «¿a qué hora cierra la farmacia del primer piso?», el recepcionista llama a la farmacia. La quinta vez ya no llama: responde de memoria, aunque cada persona lo pregunte con otras palabras. Pero si alguien pregunta «¿a qué hora cierra la ferretería?», no le da la hora de la farmacia porque «suena parecido». Y el día que la farmacia cambia de horario, se olvida de lo que sabía.

Un **caché** (*cache*) guarda respuestas ya calculadas para no calcularlas otra vez. El caché clásico usa una clave exacta: si el texto es idéntico, devuelve lo guardado. Con lenguaje natural casi nunca hay dos pedidos idénticos. El **caché semántico** (*semantic cache*) compara por significado: calcula el **embedding** (vector de significado) de la pregunta, busca la pregunta guardada más parecida con la **similitud del coseno** (*cosine similarity*) y, si supera un **umbral** (*threshold*), devuelve la respuesta guardada sin llamar al modelo.

No hay que confundirlo con el **caché de prompts** (*prompt caching*) del capítulo 3. Aquel lo ofrece el proveedor: cobra menos por la parte del contexto que se repite igual entre llamadas, pero el modelo igual genera la respuesta. El caché semántico lo construyes tú y evita la llamada entera. Se pueden usar los dos a la vez.

*Diagrama: **Una consulta que pasa por el caché semántico.** Los participantes están arriba y el tiempo corre hacia abajo. ① El panel manda la pregunta; ② la puerta revisa si es personal (menciona una cuenta o depende de quién pregunta) y, si lo es, la manda directo al modelo; ③ si no, pide su embedding; ④ busca la más parecida en el caché, dentro de la misma versión de plantilla y de índice; ⑤ con similitud 0,96, sobre el umbral de 0,92, devuelve la respuesta guardada con su cita en milisegundos. Abajo, el camino del fallo: ⑥ similitud 0,81, ⑦ llamada completa al modelo con el RAG, ⑧ se guarda la respuesta con sus fuentes. A la derecha, la barra de tiempo de cada camino y, abajo, la invalidación: cuando cambia un documento citado, se borran las respuestas que lo citan.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/15-patrones.html#15-diagrama-2))

El patrón parece simple y tiene cuatro decisiones de diseño, cada una con su trampa:

1. **El umbral.** Muy bajo, y «¿cuánto cuesta la reconexión?» se sirve con la respuesta de «¿cuánto cuesta la instalación?»: un **falso acierto** (*false hit*), una respuesta segura y equivocada. Muy alto, y casi nada se sirve del caché. El umbral se elige con un conjunto de pares de preguntas etiquetados como «misma pregunta» o «distinta», no a ojo.
2. **Qué se puede guardar.** Solo las respuestas que no dependen de quién pregunta. «¿Cuánto cuesta la reconexión?» sí; «¿cuánto debe Carmen?» nunca, porque la respuesta de una clienta servida a otra es una fuga de datos. La regla práctica: si la respuesta usó una herramienta con datos de un cliente o la memoria de una persona, no entra al caché.
3. **La clave completa.** Además del embedding, la entrada guarda la versión de la plantilla, el modelo, la versión del índice y los permisos del documento citado. Una respuesta generada con `respuesta-agente@v3` no se sirve cuando la plantilla ya es la v4, y una respuesta que cita un manual interno no se sirve a quien no puede leerlo.
4. **La invalidación.** Cada entrada guarda las fuentes que citó. Cuando la ingesta del capítulo 8 detecta que cambió un documento, borra las respuestas que lo citan. Además, cada entrada vence sola después de un plazo (*time to live*, TTL).

Las negaciones son el falso acierto más traicionero: «¿me cobran reconexión si pago hoy?» y «¿me cobran reconexión si no pago?» quedan muy cerca en el mapa del significado. Por eso el caché semántico se usa en preguntas frecuentes y estables, y se mide con su propio número: la tasa de falsos aciertos en una muestra revisada, además de la tasa de aciertos y el ahorro.

> **Laboratorio interactivo: *Caching* semántico**
>
> Doce preguntas llegan al asistente una tras otra. Mueve el umbral de similitud y activa o desactiva las dos protecciones: no guardar las preguntas personales e invalidar cuando cambia un documento citado. Mira cuáles se sirven del caché, cuáles fueron falsos aciertos, cuánto se ahorra y cuánto baja el tiempo de respuesta.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-con-ia/15-patrones.html#15-lab-2

### Práctica (en la terminal): Un caché semántico con tu modelo local

Vas a poner un caché semántico delante de tu modelo local y a mandarle cinco preguntas: dos dicen lo mismo con otras palabras y una se parece pero pregunta otra cosa. Necesitas Ollama con `llama3.2:3b` y el modelo de embeddings `nomic-embed-text` del capítulo 8 (cualquier modelo pequeño sirve). Guarda este programa como `cache_semantico.py`:

```
import json, math, time, urllib.request

BASE = "http://localhost:11434/v1"
UMBRAL = 0.90
POLITICA = ("Política de reconexión vigente desde 2026: el cargo por reconexión es de "
            "US$ 5,00 y se suma a la factura vencida. La instalación nueva cuesta US$ 20,00.")
CACHE = []  # (pregunta, embedding, respuesta)

def post(ruta, cuerpo):
    pedido = urllib.request.Request(BASE + ruta, data=json.dumps(cuerpo).encode("utf-8"),
                                    headers={"Content-Type": "application/json"})
    with urllib.request.urlopen(pedido) as r:
        return json.load(r)

def embedding(texto):
    return post("/embeddings", {"model": "nomic-embed-text", "input": [texto]})["data"][0]["embedding"]

def coseno(a, b):
    punto = sum(x * y for x, y in zip(a, b))
    return punto / (math.sqrt(sum(x * x for x in a)) * math.sqrt(sum(y * y for y in b)))

def preguntar(pregunta):
    inicio = time.perf_counter()
    vector = embedding(pregunta)
    mejor = max(CACHE, key=lambda e: coseno(vector, e[1]), default=None)
    similitud = coseno(vector, mejor[1]) if mejor else 0.0
    if mejor and similitud >= UMBRAL:
        origen, respuesta = f"CACHÉ (parecida a «{mejor[0]}»)", mejor[2]
    else:
        datos = post("/chat/completions", {"model": "llama3.2:3b", "temperature": 0,
            "messages": [{"role": "system", "content": "Responde en una frase solo con este contexto: " + POLITICA},
                         {"role": "user", "content": pregunta}]})
        respuesta = datos["choices"][0]["message"]["content"].strip()
        CACHE.append((pregunta, vector, respuesta))
        origen = "MODELO"
    ms = (time.perf_counter() - inicio) * 1000
    print(f"\n{pregunta}\n  similitud {similitud:.3f} -> {origen}, {ms:.0f} ms\n  {respuesta[:110]}")

for p in ["¿Cuánto cuesta la reconexión del servicio?",
          "¿Cuánto me cobran por reconectar el servicio?",
          "Precio de la reconexión",
          "¿Cuánto cuesta la instalación del servicio?",
          "¿Me cobran reconexión si pago la factura hoy?"]:
    preguntar(p)
```

```
# Windows
ollama pull nomic-embed-text
python cache_semantico.py

# macOS y Linux
ollama pull nomic-embed-text
python3 cache_semantico.py
```

1. Ejecuta el programa y anota, para cada pregunta, la similitud, si salió del caché o del modelo y los milisegundos.
2. Fíjate en la cuarta pregunta: ¿qué similitud tuvo con la primera? ¿Se sirvió del caché?
3. Cambia `UMBRAL` a `0.75` y luego a `0.97`, y vuelve a correrlo cada vez.

**Qué observar:** las respuestas del caché tardan una fracción de lo que tarda el modelo, porque solo cuestan un embedding. Las dos reformulaciones de la reconexión deberían servirse del caché; la instalación y la pregunta con condición tienen similitudes altas aunque piden otra cosa. Con umbral 0,75 aparecen falsos aciertos (la instalación recibe el precio de la reconexión); con 0,97 casi todo va al modelo. Las similitudes exactas dependen del modelo de embeddings: el umbral se calibra con tus propias preguntas, nunca se copia de otro sistema.

> **Un caso real.** **La respuesta de una clienta servida a otra.** Un equipo de una empresa de servicios puso un caché semántico delante de su asistente interno para bajar costos. La clave era solo el embedding de la pregunta. Durante una semana todo fue bien: un tercio de las consultas se servía del caché. Entonces un agente preguntó «¿cuál es el saldo pendiente de este cliente?» con la ficha de un cliente abierta, y el asistente respondió en milisegundos con el saldo de otro cliente, el de la primera vez que alguien había hecho esa pregunta. La pregunta era idéntica; el contexto, no. La corrección fue la regla de esta sección: las respuestas que usan datos de un cliente no se guardan, la clave incluye las versiones y los permisos, y el caché tiene su propia métrica de falsos aciertos en la revisión semanal.

## Respaldo entre modelos

**Respaldo entre modelos** (*model fallback*, capítulos 3 y 14). *Problema:* el proveedor se cae, responde con lentitud o limita la tasa justo en la hora pico. *Solución:* la puerta a los modelos tiene configurado de antemano un segundo modelo, idealmente de otro proveedor o local, que pasó la misma batería de evaluación; ante errores transitorios agotados o un tiempo de espera superado, la llamada pasa al respaldo y la traza lo marca. Si tampoco hay respaldo, se degrada con honestidad: «el asistente no está disponible». *Cuándo no:* un respaldo que nunca se evaluó es peor que ninguno, porque falla en silencio con otro formato o con menos calidad.

El respaldo tiene un primo: el **enrutado al modelo más pequeño que cumple** del capítulo 14. Los dos usan la misma lista de modelos evaluados; el enrutador elige por costo en el camino normal, el respaldo elige por disponibilidad cuando el camino normal falla. Un **cortacircuitos** (*circuit breaker*) completa el patrón: si el proveedor principal falla muchas veces seguidas, la puerta deja de intentarlo durante un rato y manda todo al respaldo, en vez de pagar un tiempo de espera en cada pedido.

## Cómo combinarlos según el nivel

Ningún patrón trabaja solo, y no todos hacen falta desde el primer día. La regla es la misma de la escalera: cada nivel agrega patrones y conserva los de abajo, y los de la base común empiezan con la primera llamada.

*Diagrama: **Los patrones del asistente, nivel por nivel.** Se lee de abajo hacia arriba. La franja punteada del fondo es la base común: envoltorio determinista, guardrails, respaldo entre modelos, evaluación primero (capítulo 16), trazas y KPIs (capítulo 17) y el caché semántico, marcado aparte porque entró recién en la v1.0, cuando hubo volumen para justificarlo. Encima, cada fila de color es un nivel con los patrones que agrega: salidas estructuradas, plantillas y RAG simple en el 1; memoria por capas, RAG con permisos y adaptadores de canal en el 2; herramientas, MCP primero, aprobación humana, cadenas y enrutadores en el 3; el agente como cliente y sus presupuestos en el 4; enrutado y ajuste en el 5. A la derecha, la versión del asistente donde entró cada fila.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/15-patrones.html#15-diagrama-3))

Tres criterios ayudan a decidir el orden:

- **Primero lo que evita daños, después lo que ahorra.** El envoltorio, los guardrails y la aprobación humana van antes que el caché o el enrutado, porque un asistente barato y equivocado no le sirve a nadie.
- **Cada patrón nuevo con su medición.** Un caché sin métrica de falsos aciertos, o un enrutador sin la calidad por modelo, es una apuesta. Por eso los dos capítulos que siguen, evaluación y observabilidad, son la condición para usar cualquier patrón de este catálogo.
- **El patrón más simple que resuelve el problema.** RAG simple antes que agéntico, una cadena fija antes que un agente, una regla antes que un clasificador. Se sube de variante cuando la medición muestra que la simple no alcanza.

> **En la práctica.** **La ficha de patrones de la v1.0.** Lucía dejó en el repositorio del asistente un archivo corto: cada patrón en uso, con el capítulo que lo explica, el módulo del código que lo implementa, su métrica y su dueño. Doce filas. Cuando la desarrolladora nueva preguntó por qué el asistente no guardaba en caché las preguntas sobre saldos, la respuesta ya estaba ahí: «caché semántico, solo preguntas sin datos de cliente; umbral 0,92 calibrado con 400 pares; falsos aciertos medidos cada semana, meta menos de 1 %». El caché semántico entró último, con la v1.0: sirve una de cada cinco consultas de tarifas y la revisión semanal todavía no encontró un falso acierto con ese umbral. La ficha también sirvió para lo contrario: el RAG agéntico se probó y se descartó, porque el RAG con reordenamiento ya pasaba la meta y costaba la mitad.

## La idea clave

El catálogo completo, ordenado por el problema que resuelve cada patrón. Envoltorio determinista y salidas estructuradas cuando el modelo varía o tiene que hablar con otro programa; RAG y memoria cuando no sabe lo que sabe la empresa; herramientas, cadenas, enrutadores y MCP cuando tiene que actuar; aprobación humana y guardrails cuando actuar tiene riesgo; caché semántico y enrutado cuando cuesta demasiado; respaldo cuando el proveedor falla. Cada patrón tiene su «cuándo no», y ninguno se usa sin su medición.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre el caché de prompts del capítulo 3 y el caché semántico?**
  Respuesta: El caché de prompts lo ofrece el proveedor y abarata la parte repetida del contexto, pero el modelo igual genera la respuesta. El caché semántico lo construye la aplicación y evita la llamada entera cuando una pregunta parecida ya se respondió.
- **¿Por qué «¿cuánto debe Carmen?» nunca entra al caché semántico?**
  Respuesta: Porque la respuesta depende del cliente: servirla a otra pregunta parecida entregaría el saldo de una persona a otra, una fuga de datos. Solo se guardan respuestas que no usan datos de un cliente ni memoria personal.
- **Nombra tres cosas que debe incluir la clave de una entrada del caché además del embedding.**
  Respuesta: Cualquiera de estas: la versión de la plantilla, el modelo, la versión del índice, los permisos de los documentos citados y las fuentes citadas (para invalidar cuando cambian).
- **¿Por qué los guardrails viven en la puerta y en código, y no dentro del prompt?**
  Respuesta: Porque un prompt se puede convencer con otro texto y el código no, y porque en la puerta se aplican a toda función, incluidas las nuevas, sin depender de que alguien se acuerde de agregarlos.
- **Un equipo quiere poner un agente de nivel 4 para responder preguntas frecuentes de tarifas. ¿Qué patrón más simple le propondrías y por qué?**
  Respuesta: Un RAG simple o con reordenamiento, quizás con caché semántico: las preguntas frecuentes no necesitan planear pasos. Se sube de variante solo cuando la medición muestra que la simple no alcanza.
- **¿Qué tienen en común el respaldo entre modelos y el enrutado al modelo más pequeño, y en qué se diferencian?**
  Respuesta: Usan la misma lista de modelos evaluados con la misma batería. El enrutador elige por costo en el camino normal; el respaldo elige por disponibilidad cuando el modelo principal falla.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un índice HNSW y por qué permite buscar el vector más parecido sin compararlo con todos?
   Pista: busca «Hierarchical Navigable Small World».
2. ¿Qué libro de 1994 popularizó los patrones de diseño en el software y qué tomó de la arquitectura de Christopher Alexander?
   Pista: busca «Gang of Four» y «A Pattern Language».
3. ¿Qué políticas de reemplazo usan los cachés clásicos (LRU, LFU) y cuál conviene para un caché semántico con preguntas frecuentes?
4. ¿Cómo funciona el estado «medio abierto» de un cortacircuitos y por qué existe?
   Pista: busca «circuit breaker half-open».
5. ¿Qué es Llama Guard y qué categorías de riesgo clasifica?
   Pista: mira la ficha del modelo publicada por Meta.

## Para saber más

### Para saber más

- [Patterns for Building LLM-based Systems & Products, de Eugene Yan](https://eugeneyan.com/writing/llm-patterns/) · artículo, en inglés
- [Building effective agents, de Anthropic](https://www.anthropic.com/engineering/building-effective-agents) · cadenas, enrutadores y agentes, en inglés
- [GPTCache: un caché semántico de código abierto](https://github.com/zilliztech/GPTCache) · repositorio, en inglés
