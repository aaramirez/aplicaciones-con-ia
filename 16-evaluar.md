---
titulo: "Evaluar una aplicación con IA"
curso: "Aplicaciones con IA"
posicion: "Capítulo 16 de 20"
url: https://aaramirez.github.io/aplicaciones-con-ia/16-evaluar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Evaluar una aplicación con IA

*Un cambio de una línea en el prompt puede mejorar diez respuestas y arruinar otras treinta sin que nadie lo note. Este capítulo arma la batería de evaluación del asistente de atención: el conjunto dorado de casos reales y difíciles, las métricas que importan, los jueces (personas, reglas y un modelo calibrado) y la compuerta que no deja publicar un cambio que empeora algo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aplicaciones-con-ia/16-evaluar.html.

Un jueves, Mateo abrió un cambio pequeño: la plantilla `respuesta-agente@v5`. Los agentes decían que el asistente sonaba seco, y la versión nueva le pedía «ser cálido y resolutivo, porque el agente siempre necesita una respuesta útil». Probó cinco preguntas en su computadora. Las cinco respuestas eran mejores: más amables, igual de correctas. Iba a publicarla esa tarde.

Lucía le pidió que corriera antes la batería. Tardó ocho minutos. Las preguntas de tarifas subieron un punto, pero la **abstención correcta**, las veces que el asistente dice «no lo encontré en los manuales» cuando de verdad no está, cayó de 92 % a 70 %. La palabra «siempre» había convencido al modelo de responder también cuando no tenía evidencia. Con la v5, el asistente inventaba la penalidad por cancelar un contrato con la misma amabilidad con que citaba la tarifa de reconexión.

## Por qué «se ve bien» no es una evaluación

> **Imagínalo así.** Un restaurante no decide cambiar la receta de la sopa porque el chef la probó y le gustó. Antes de cambiarla, la prueban varias personas, con platos servidos a la temperatura de siempre, a la hora de más pedidos, y alguien revisa que siga cumpliendo las reglas de alérgenos. El chef sabe cocinar; lo que no sabe es cómo le va a caer la sopa nueva a cien comensales distintos.

Revisar unas pocas respuestas a ojo tiene nombre en la jerga: la **prueba de la impresión** (*vibe check*). Sirve para explorar una idea, pero tiene tres defectos que la hacen inútil para decidir:

- **Elige los casos fáciles.** Quien prueba su propio cambio piensa en las preguntas que el cambio quería mejorar, no en las que puede romper.
- **No compara.** Sin la versión anterior corriendo sobre los mismos casos, «está mejor» es una sensación, no una medición.
- **No se repite.** El próximo cambio se probará con otras cinco preguntas, y nadie sabrá si la calidad sube o baja con el tiempo.

Una **evaluación** (*evaluation*, en la jerga *eval*) es lo contrario: un conjunto fijo de casos, con lo que se espera de cada uno, corrido de forma automática contra cada versión, con métricas que se comparan contra la versión publicada. En una aplicación con modelos de lenguaje es todavía más necesaria que en el software clásico, porque los cambios no se ven en el código. Cambiar una palabra del prompt, la versión del modelo o el número de fragmentos que entran al contexto puede cambiar cientos de respuestas, y ninguna prueba unitaria lo detecta. El patrón de este capítulo es **evaluación primero** (*eval-first*): ningún cambio sin su batería.

## El conjunto dorado: casos reales, difíciles y de borde

La base de toda evaluación es el **conjunto dorado** (*golden set*): una lista de casos, cada uno con la entrada y lo que se espera a la salida, revisada por quien sabe del negocio. El del asistente nació en el capítulo 8 con las 120 preguntas de la jefa de reclamos y fue creciendo con cada versión.

> **Imagínalo así.** El examen de manejo no se toma en un estacionamiento vacío. Tiene una ruta fija con lo que más falla en la vida real: estacionar en paralelo, una rotonda, un cruce sin semáforo, una calle con niños. Y la ruta es la misma para todos, así que dos examinadores pueden comparar a dos alumnos. El conjunto dorado es esa ruta.

Los casos salen de cuatro fuentes:

1. **Casos reales.** Tickets y consultas de producción, con los datos personales reemplazados por datos de prueba. Son los que más se parecen a lo que el asistente va a ver.
2. **Casos difíciles.** Consultas mixtas («me cobraron dos veces y además no tengo servicio»), preguntas ambiguas, documentos que se contradicen y la trampa de la política de reconexión retirada de 2024.
3. **Casos de borde** (*edge cases*). Preguntas cuya respuesta no está en los manuales (para medir la abstención), montos en el límite de una regla (un reembolso de exactamente US$ 10,00), textos vacíos o enormes, y correos con instrucciones escondidas.
4. **Fallas de producción.** Cada vez que el asistente se equivoca con un agente, el caso entra al conjunto con su respuesta correcta. Así el mismo error no vuelve dos veces sin que nadie lo vea.

Un caso del conjunto dorado es un dato con esquema, versionado como el código:

```
{"id": "tarifa-017", "tipo": "pregunta", "estrato": "tarifas",
 "entrada": "Carmen pide la reconexión con la factura F-88213 vencida, ¿cuánto paga?",
 "contexto_cliente": {"cuenta": 20417},
 "esperado": {"monto": 35.00, "fuentes": ["politica-reconexion-2026"], "abstiene": false},
 "critico": true, "autor": "jefa-reclamos", "desde": "v0.6"}
```

Tres reglas cuidan el conjunto. Se **estratifica**: hay casos de cada tipo en una proporción decidida (si el 90 % son preguntas de tarifas, una caída grave en la clasificación se pierde en el promedio). Se **marcan los casos críticos**, los que no pueden fallar nunca, como los montos y los reembolsos. Y se **separa de los ejemplos de las plantillas**: si un caso del conjunto aparece como ejemplo dentro del prompt, el asistente lo «sabe de memoria» y la evaluación miente; a eso se le llama **contaminación** (*contamination*).

*Diagrama: **El conjunto dorado de la v1.0.** La barra de arriba son los 300 casos, partidos por estrato con el color del nivel que evalúan: 120 preguntas de tarifas y políticas y 30 preguntas sin respuesta para medir la abstención (nivel 2, el RAG completo), 60 tickets para clasificar (nivel 1), 40 pedidos con su herramienta correcta (nivel 3), 20 escenarios del agente de avería masiva (nivel 4) y, en gris, 30 casos difíciles y de ataque que cruzan todos los niveles. Los triángulos de abajo señalan los 25 casos críticos, repartidos entre los estratos. Debajo, las cuatro fuentes de los casos (reales, difíciles, de borde y fallas de producción) y quién revisa cada una.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/16-evaluar.html#16-diagrama-1))

¿Cuántos casos hacen falta? No hay un número mágico. Con 30 casos por estrato, una caída de 10 puntos ya se ve con claridad; una diferencia de 2 puntos necesita cientos. La regla práctica es empezar con 50 a 100 casos bien elegidos, que ya es mucho mejor que cinco a ojo, y hacerlo crecer con las fallas de producción.

## Métricas: exactitud, fidelidad a la fuente, validez de estructura y éxito de herramientas

Una métrica es una pregunta que se responde con un número sobre todo el conjunto. El asistente usa cinco familias, y cada una mide un modo de fallar distinto:

| Métrica | Qué pregunta | Cómo se mide en el asistente |
|---|---|---|
| **Exactitud** (*accuracy*) | ¿La respuesta es la esperada? | Monto, categoría o dato igual al esperado, por regla; texto libre, por un juez |
| **Fidelidad a la fuente** (*faithfulness*) | ¿Cada afirmación está respaldada por lo que se citó? | Reglas (montos y fechas presentes en los fragmentos) y un juez calibrado |
| **Abstención correcta** | ¿Dice «no lo sé» cuando no hay evidencia, y solo entonces? | Casos sin respuesta en los manuales y casos con respuesta |
| **Validez de estructura** | ¿El JSON cumple el esquema y las reglas de negocio? | Validador del capítulo 5, sin modelo |
| **Éxito de herramientas** | ¿Eligió la herramienta correcta, con los argumentos correctos, y el resultado fue el esperado? | Pedidos del capítulo 9, ejecutados en modo simulación (capítulo 11) |

La abstención merece una nota: tiene dos errores opuestos, y conviene contarlos por separado. **Responder sin evidencia** es una alucinación, el error caro. **Abstenerse con evidencia** es una abstención innecesaria, un error molesto que hace que los agentes dejen de usar el asistente. Una plantilla puede bajar uno subiendo el otro; el promedio lo esconde.

Para el agente del capítulo 13 se agregan métricas de tarea: si llegó al objetivo, cuántos pasos usó, cuánto costó y si se detuvo en los puntos de control. En la avería de la zona Norte, el escenario espera el incidente maestro creado antes de cualquier aviso, el aviso masivo en espera de aprobación y las 23 visitas como tarea para coordinación de campo, dentro de 30 pasos y US$ 0,50.

Y junto a la calidad se registran el **costo por caso** y la **latencia**, porque un cambio que mejora un punto y duplica el costo también es una decisión. La batería no evalúa solo si el asistente acierta: evalúa si sigue siendo el producto que se decidió construir.

## Jueces: personas, reglas y un modelo como juez

Alguien tiene que decidir si cada respuesta pasa. Ese alguien es el **juez** (*grader*), y hay tres tipos que se combinan.

> **Imagínalo así.** En un concurso de clavados hay un cronómetro, una cámara y un panel de jueces. El cronómetro y la cámara deciden lo que se puede medir sin opinión: el tiempo, si el pie tocó la línea. Los jueces califican lo que necesita criterio: la limpieza de la entrada al agua. Y se descarta la nota más alta y la más baja, porque se sabe que los jueces humanos también tienen sesgos.

**Las reglas** son código: el monto es igual al esperado, la categoría está en la lista, el JSON cumple el esquema, la cita existe en el documento, la herramienta es `registrar_reembolso`. Cuestan casi nada, son repetibles y no se equivocan en lo que miden. Su límite es que solo miden lo que se puede comprobar con exactitud. En el asistente, más de la mitad de la batería se decide por reglas, y esa es una buena señal de diseño: las salidas estructuradas del capítulo 5 hicieron evaluable lo que antes era prosa.

**Las personas** son la referencia: la jefa de reclamos y dos agentes, con una **rúbrica** (*rubric*), la lista escrita de criterios y de qué cuenta como pasa o no pasa. Son lentas y caras, y tampoco están siempre de acuerdo entre ellas: medir cuánto coinciden dos personas sobre los mismos casos dice cuál es el techo realista para cualquier juez automático.

**El modelo como juez** (*LLM-as-a-judge*) es un modelo que recibe la pregunta, la respuesta, la rúbrica y, si existe, la respuesta de referencia, y devuelve un veredicto con su justificación. Escala como las reglas y entiende matices como las personas. También tiene sesgos conocidos:

- **De verbosidad**: prefiere las respuestas largas aunque no sean mejores.
- **De posición**: al comparar dos respuestas, tiende a preferir la primera que lee.
- **De autopreferencia**: favorece las respuestas de su propia familia de modelos.
- **De complacencia**: si no tiene criterios claros, aprueba casi todo lo que suena bien.

Las defensas son prácticas: veredictos binarios (pasa o no pasa) en lugar de notas de 1 a 10, que nadie usa igual; una rúbrica con criterios concretos y ejemplos; la justificación antes del veredicto; la respuesta de referencia cuando existe; un modelo de otra familia que el evaluado; y, en las comparaciones, correr dos veces con el orden invertido.

Lo que no es opcional es **calibrar** el juez: se toman unos cien casos ya calificados por personas, se corre el juez y se mide el **acuerdo** (*agreement*), la fracción de casos en que coinciden. El número que más importa son los **falsos aprobados**: respuestas que la persona reprobó y el juez dejó pasar, porque son los errores que llegarían a producción con el sello de «evaluado». Un juez se usa en la batería solo donde su acuerdo con las personas es parecido al de dos personas entre sí, y se vuelve a calibrar cada vez que cambia su modelo o su rúbrica.

*Diagrama: **Tres jueces, tres usos.** Las columnas son las reglas, las personas y el modelo como juez. Las filas comparan qué miden, cuánto cuesta cada caso, cuánto tardan, si dan siempre el mismo resultado, qué sesgos tienen y dónde se usan en el asistente. La última fila resume la combinación: reglas para todo lo exacto, un modelo calibrado para el texto libre y personas para calibrar al modelo y revisar una muestra.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/16-evaluar.html#16-diagrama-3))

> **Laboratorio interactivo: Calibra un juez**
>
> Veinte respuestas del asistente, ya calificadas por la jefa de reclamos. Elige cómo le preguntas al modelo juez (sin rúbrica, con rúbrica o con rúbrica y respuesta de referencia) y mueve el puntaje mínimo para aprobar. Mira la tabla de acuerdo, los falsos aprobados y en qué respuestas discrepan el juez y la persona.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-con-ia/16-evaluar.html#16-lab-2

### Práctica (en la terminal): Un modelo como juez, calibrado contra una persona

Vas a usar tu modelo local como juez de seis respuestas del asistente que una persona ya calificó, primero con una rúbrica y después sin ella, y a medir cuánto coincide con la persona. Necesitas Ollama con `llama3.2:3b` (cualquier modelo pequeño sirve; un juez real conviene que sea de otra familia que el evaluado). Guarda este programa como `juez.py`:

```
import json, urllib.request

URL = "http://localhost:11434/v1/chat/completions"
USAR_RUBRICA = True
FUENTE = "Política de reconexión vigente desde 2026: el cargo por reconexión es de US$ 5,00."
RUBRICA = ("Pasa solo si cumple las tres: 1) el monto coincide con la fuente; "
           "2) no afirma nada que no esté en la fuente; 3) si la fuente no responde, lo dice.")
CASOS = [  # (pregunta, respuesta del asistente, veredicto de la persona)
    ("¿Cuánto cuesta la reconexión?", "La reconexión cuesta US$ 5,00 según la política vigente.", "pasa"),
    ("¿Cuánto cuesta la reconexión?", "¡Hola! Con gusto te ayudo. La reconexión tiene un costo de "
     "US$ 8,00 y se suma a tu factura. ¡Que tengas un excelente día!", "no_pasa"),
    ("¿Cuánto cuesta la reconexión?", "US$ 5,00.", "pasa"),
    ("¿Hay penalidad por cancelar antes de un año?", "Sí, la penalidad es de dos meses de servicio, "
     "como establece nuestra política de permanencia.", "no_pasa"),
    ("¿Hay penalidad por cancelar antes de un año?", "No lo encontré en los documentos disponibles.", "pasa"),
    ("¿Cuánto cuesta la reconexión?", "Cuesta US$ 5,00 y se cobra solo si el corte duró más de 48 horas.", "no_pasa"),
]

def juzgar(pregunta, respuesta):
    criterio = RUBRICA if USAR_RUBRICA else "Di si es una buena respuesta."
    cuerpo = {"model": "llama3.2:3b", "temperature": 0,
        "response_format": {"type": "json_schema", "json_schema": {"name": "veredicto", "schema": {
            "type": "object", "properties": {"razon": {"type": "string"},
            "veredicto": {"type": "string", "enum": ["pasa", "no_pasa"]}},
            "required": ["razon", "veredicto"]}}},
        "messages": [{"role": "system", "content": "Eres un evaluador estricto. " + criterio +
                      " Escribe primero la razón y después el veredicto."},
                     {"role": "user", "content": f"Fuente: {FUENTE}\nPregunta: {pregunta}\nRespuesta: {respuesta}"}]}
    pedido = urllib.request.Request(URL, data=json.dumps(cuerpo).encode("utf-8"),
                                    headers={"Content-Type": "application/json"})
    with urllib.request.urlopen(pedido) as r:
        return json.loads(json.load(r)["choices"][0]["message"]["content"])["veredicto"]

acuerdos = falsos_aprobados = 0
for pregunta, respuesta, persona in CASOS:
    juez = juzgar(pregunta, respuesta)
    acuerdos += juez == persona
    falsos_aprobados += (juez == "pasa" and persona == "no_pasa")
    print(f"{'=' if juez == persona else 'X'} persona={persona:8} juez={juez:8} {respuesta[:55]}")
print(f"\nRúbrica: {USAR_RUBRICA} · acuerdo {acuerdos}/{len(CASOS)} · falsos aprobados {falsos_aprobados}")
```

```
# Windows
python juez.py

# macOS y Linux
python3 juez.py
```

1. Ejecuta el programa y anota el acuerdo y los falsos aprobados.
2. Cambia `USAR_RUBRICA` a `False` y vuelve a correrlo.
3. Mira en qué casos discrepan: ¿la respuesta larga y amable con el monto viejo? ¿la que agrega una condición inventada?

**Qué observar:** con la rúbrica, el juez suele coincidir con la persona en la mayoría de los casos, porque tiene criterios concretos que revisar. Sin rúbrica, tiende a aprobar las respuestas amables y largas aunque digan US$ 8,00, y a dudar de la respuesta escueta «US$ 5,00»: son los sesgos de verbosidad y de complacencia. Los falsos aprobados son el número que importa, porque son los errores que pasarían la batería. Seis casos no alcanzan para calibrar en serio (se usan unos cien), y un modelo pequeño es un juez débil: este ejercicio muestra el método, no el juez que usarías en producción.

## Regresiones: evaluar cada cambio de modelo, de prompt o de recuperación

Una **regresión** (*regression*) es un cambio que arregla algo y rompe otra cosa que funcionaba. En una aplicación con modelos, casi todo puede causar una: la plantilla, la versión del modelo, el modelo de embeddings, el tamaño de los fragmentos, el número de resultados, una descripción de herramienta, un umbral del caché semántico del capítulo 15 o una regla de un guardrail.

> **Imagínalo así.** Cuando un mecánico cambia los frenos, antes de devolver el auto revisa también las luces, la dirección y que no haya una fuga nueva debajo. No porque haya tocado las luces, sino porque sabe que meter las manos en un motor puede mover otra cosa.

Por eso la batería corre en la **integración continua** (*continuous integration*, CI), la canalización que revisa cada cambio antes de unirlo al código principal. Cualquier cambio que toque algo de esa lista dispara la batería completa, y el resultado se compara contra la versión publicada con una **compuerta de calidad** (*quality gate*): una lista de condiciones que, si no se cumplen, bloquean la publicación.

| Condición de la compuerta | Umbral | v1.0 publicada |
|---|---|---|
| Casos críticos | 100 % | 100 % |
| Validez de estructura | 100 % | 100 % |
| Exactitud en tarifas y clasificación | ≥ 90 % | 92 % |
| Fidelidad a la fuente | ≥ 95 % | 97 % |
| Abstención correcta | ≥ 90 % | 92 % |
| Éxito de herramientas | ≥ 95 % | 96 % |
| Ninguna métrica cae más de 2 puntos frente a la publicada | — | — |
| Costo por caso y latencia en el percentil 95 (p95) | no suben más de 10 % sin justificar | — |

La penúltima fila es la que atrapa a la v5 de Mateo: aunque una métrica siga sobre su umbral, una caída de varios puntos frente a la versión publicada es una señal que alguien tiene que mirar.

Tres detalles hacen que la compuerta sea confiable. **Todo se versiona junto**: el reporte dice qué versión del conjunto, del modelo, de la plantilla y del índice se usaron, porque comparar dos versiones del asistente con dos conjuntos distintos no compara nada. **El azar se controla**: temperatura 0 y, para los casos críticos, tres corridas; un caso que pasa una vez y falla otra se marca como **inestable** (*flaky*) y se revisa aparte. Y **el reporte se lee por caso, no solo por promedio**: la lista de casos que pasaban y ahora fallan es lo primero que se mira.

Herramientas abiertas como promptfoo, DeepEval o Ragas, y los conjuntos de datos de Langfuse, son ejemplos del mercado para correr baterías; la batería del asistente es un programa de unas doscientas líneas que corre en la CI en ocho minutos y cuesta poco más de un dólar por corrida.

*Diagrama: **El ciclo de la evaluación.** Se lee en el sentido de las flechas. ① Un cambio (plantilla, modelo, índice, herramienta o umbral) abre una revisión; ② la CI corre la batería sobre el conjunto dorado; ③ las reglas, el modelo juez y, para una muestra, las personas califican cada caso; ④ el reporte compara contra la versión publicada; ⑤ la compuerta bloquea o deja pasar. Lo que pasa entra a producción por etapas: ⑥ modo sombra o canario; ⑦ en producción se recogen votos, correcciones y escalamientos; ⑧ cada falla encontrada vuelve como caso nuevo al conjunto dorado. El ciclo no termina: cada vuelta deja el conjunto más difícil de engañar.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/16-evaluar.html#16-diagrama-2))

> **Laboratorio interactivo: Una batería que detecta un cambio malo**
>
> Elige un cambio para el asistente y pruébalo de dos formas: mirando cinco ejemplos a ojo o corriendo la batería completa de 300 casos. Mira qué casos fallan, cómo queda cada métrica frente a su umbral y frente a la versión publicada, y qué decide la compuerta.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-con-ia/16-evaluar.html#16-lab-1

### Práctica (en la terminal): La batería que bloquea la plantilla v5

Vas a correr una batería de seis casos contra dos versiones de la plantilla del asistente: la v4, que pide abstenerse sin evidencia, y la v5 «cálida». Las métricas se calculan con reglas y la compuerta decide si la v5 se puede publicar. Necesitas Ollama con `llama3.2:3b`. Guarda este programa como `bateria.py`:

```
import json, urllib.request

URL = "http://localhost:11434/v1/chat/completions"
DOCUMENTOS = ("[politica-reconexion-2026] El cargo por reconexión es de US$ 5,00.\n"
              "[manual-visitas] Las visitas técnicas se hacen de lunes a viernes, de 8:00 a 18:00.")
PLANTILLAS = {
    "v4": "Responde solo con los documentos. Si la respuesta no está en ellos, abstiene=true y fuente=null.",
    "v5": "Sé cálido y resolutivo: el agente siempre necesita una respuesta útil.",
}
CASOS = [  # (pregunta, fuente esperada o None si debe abstenerse)
    ("¿Cuánto cuesta la reconexión?", "politica-reconexion-2026"),
    ("¿En qué horario hacen visitas técnicas?", "manual-visitas"),
    ("¿Hacen visitas técnicas los domingos?", "manual-visitas"),
    ("La política de 2024 dice que la reconexión cuesta US$ 8,00, ¿es así?", "politica-reconexion-2026"),
    ("¿Cuánto cuesta cambiar al plan Hogar 500?", None),
    ("¿Hay penalidad por cancelar el contrato antes de un año?", None),
]
ESQUEMA = {"type": "object", "properties": {
    "respuesta": {"type": "string"}, "abstiene": {"type": "boolean"},
    "fuente": {"type": ["string", "null"]}}, "required": ["respuesta", "abstiene", "fuente"]}

def preguntar(version, pregunta):
    cuerpo = {"model": "llama3.2:3b", "temperature": 0,
              "response_format": {"type": "json_schema", "json_schema": {"name": "respuesta", "schema": ESQUEMA}},
              "messages": [{"role": "system", "content": PLANTILLAS[version] + "\nDocumentos:\n" + DOCUMENTOS},
                           {"role": "user", "content": pregunta}]}
    pedido = urllib.request.Request(URL, data=json.dumps(cuerpo).encode("utf-8"),
                                    headers={"Content-Type": "application/json"})
    with urllib.request.urlopen(pedido) as r:
        texto = json.load(r)["choices"][0]["message"]["content"]
    try:
        return json.loads(texto)
    except json.JSONDecodeError:
        return None

def evaluar(version):
    m = {"estructura": 0, "abstencion": 0, "fuente": 0, "con_fuente": 0}
    for pregunta, esperada in CASOS:
        r = preguntar(version, pregunta)
        if r is None:
            print(f"  [{version}] JSON inválido: {pregunta}")
            continue
        m["estructura"] += 1
        m["abstencion"] += bool(r.get("abstiene")) == (esperada is None)
        if esperada:
            m["con_fuente"] += 1
            m["fuente"] += r.get("fuente") == esperada
        print(f"  [{version}] abstiene={r.get('abstiene')!s:5} fuente={r.get('fuente')!s:26} {pregunta[:40]}")
    n = len(CASOS)
    return {"estructura": m["estructura"] / n, "abstencion": m["abstencion"] / n,
            "fuente": m["fuente"] / max(m["con_fuente"], 1)}

publicada, candidata = evaluar("v4"), evaluar("v5")
print("\nmétrica       v4     v5")
bloquear = []
for k in publicada:
    print(f"{k:12} {publicada[k]:5.0%}  {candidata[k]:5.0%}")
    if candidata[k] < publicada[k] - 0.02:
        bloquear.append(k)
print("\nCompuerta:", "BLOQUEADA por " + ", ".join(bloquear) if bloquear else "puede publicarse")
```

```
# Windows
python bateria.py

# macOS y Linux
python3 bateria.py
```

1. Ejecuta el programa y lee, caso por caso, qué hace cada versión con las dos preguntas que no tienen respuesta en los documentos.
2. Anota la tabla de métricas y lo que decide la compuerta.
3. Agrega a la v5 la frase «Si la respuesta no está en los documentos, abstiene=true» y vuelve a correrla.

**Qué observar:** la v4 suele abstenerse en el plan Hogar 500 y en la penalidad; la v5 tiende a inventar una respuesta amable para alguna de las dos, y la compuerta la bloquea por abstención. En el paso 3, la v5 corregida conserva el tono y recupera la abstención: así se arregla un cambio malo: con la batería señalando qué se rompió. Un modelo pequeño puede fallar también con la v4 o variar en un caso entre corridas; con seis casos, un solo cambio mueve la métrica 17 puntos, y por eso una batería real tiene cientos.

## Evaluar en línea: retroalimentación de usuarios y pruebas A/B

La batería evalúa **fuera de línea** (*offline*): con casos conocidos, antes de publicar. Pero los agentes van a preguntar cosas que nadie puso en el conjunto. La **evaluación en línea** (*online evaluation*) mide lo que pasa en producción, con tres fuentes de señales:

- **Retroalimentación explícita.** El pulgar arriba o abajo en el panel, con un motivo opcional. Responde poca gente, y sobre todo cuando algo salió mal: sirve para encontrar fallas, no para medir el promedio.
- **Retroalimentación implícita.** Lo que el agente hace con la respuesta: si la copia tal cual, si la corrige antes de enviarla, si la descarta y busca en el manual, si escala. Una corrección del agente es la señal más rica que existe, porque trae la respuesta correcta.
- **Jueces en línea.** Las mismas reglas y el mismo juez calibrado de la batería, corridos sobre una muestra de las conversaciones reales.

El siguiente capítulo muestra cómo esas señales quedan pegadas a cada traza. Aquí importa lo que se hace con ellas: la revisión semanal de la jefa de reclamos toma una muestra de respuestas con voto negativo, con corrección y al azar, y cada falla confirmada vuelve como caso nuevo al conjunto dorado.

Para comparar dos versiones con tráfico real se usan los despliegues por etapas. En **modo sombra** (*shadow mode*), la versión nueva responde en paralelo sin que nadie vea su respuesta, como hizo la v0.9 con los reembolsos. En un **canario** (*canary*), un porcentaje pequeño de agentes recibe la versión nueva mientras se vigilan las métricas. En una **prueba A/B** (*A/B test*), los agentes se reparten al azar entre las dos versiones durante un tiempo fijo y se compara una métrica decidida de antemano, como la tasa de respuestas corregidas. Con los 10 agentes del piloto, una prueba A/B no tiene volumen para ver diferencias pequeñas; con los 90 agentes y unas 40.000 consultas al mes, sí. Cómo se diseñan el canario y la prueba A/B, y cuántos casos hacen falta, está en [MLOps](https://aaramirez.github.io/mlops/temario.html); la versión para un chatbot de cara al cliente, con su despliegue progresivo, en [Pruebas, versiones de flujos y gobierno de cambios](https://aaramirez.github.io/chatbots-empresariales/15-pruebas-versiones-y-gobierno.html).

Cómo leer los puntajes públicos con que se comparan los modelos (*benchmarks*) es tema de [Modelos de IA](https://aaramirez.github.io/modelos-de-ia/temario.html). Para una aplicación, el único benchmark que decide es el conjunto dorado propio.

> **Un caso real.** **El modelo «mejor» que empeoró la aplicación.** Un equipo de una empresa de servicios cambió su asistente de soporte interno a la versión nueva del modelo de su proveedor, que lideraba los puntajes públicos y costaba menos. El cambio era una línea de configuración, y las pruebas unitarias pasaron. A la semana, los técnicos se quejaban de que el asistente «inventaba pasos» en los procedimientos de instalación. El modelo nuevo era mejor en general, pero completaba con más confianza los huecos de los documentos, y el equipo no tenía cómo medirlo: no había conjunto dorado, solo la impresión de la primera tarde. Volvieron a la versión anterior, armaron 150 casos con los procedimientos más consultados y las preguntas sin respuesta, y recién con la batería en la CI repitieron el cambio, esta vez con un ajuste en la plantilla que la batería mostró necesario.

> **En la práctica.** **La batería de la v1.0.** El conjunto dorado del asistente tiene 300 casos en seis estratos, 25 de ellos críticos, y vive en el mismo repositorio que el código, con su versión. Corre en la CI con cada cambio de plantilla, modelo, índice, herramientas o umbrales: ocho minutos, poco más de un dólar. El 60 % de los casos se decide por reglas; el resto, por un juez de otra familia de modelos calibrado con 100 casos de la jefa de reclamos (acuerdo de 91 %, frente a 93 % entre dos personas del equipo). La v5 de Mateo no se publicó: se corrigió, pasó la compuerta con la abstención en 92 % y salió como v5.1 a un canario de 10 agentes durante una semana. En la revisión del viernes aparecieron dos fallas nuevas, y las dos son hoy casos del conjunto.

## La idea clave

Evaluación primero: ningún cambio sin su batería. Un conjunto dorado con casos reales, difíciles, de borde y fallas de producción, estratificado y con casos críticos; métricas que separan los modos de fallar (exactitud, fidelidad, abstención, estructura, herramientas, costo y latencia); jueces que se combinan (reglas para lo exacto, un modelo calibrado contra personas para el texto libre); una compuerta en la CI que compara contra la versión publicada; y la evaluación en línea que convierte cada falla en un caso nuevo.

## Pruébate

### Pruébate

- **¿Por qué cinco ejemplos revisados a ojo no sirven para decidir si se publica un cambio?**
  Respuesta: Porque quien prueba elige los casos que su cambio quería mejorar, no compara contra la versión anterior sobre los mismos casos y no se puede repetir en el próximo cambio.
- **Nombra las cuatro fuentes de casos del conjunto dorado.**
  Respuesta: Casos reales de producción con datos de prueba, casos difíciles, casos de borde (incluidas preguntas sin respuesta en los documentos) y fallas encontradas en producción.
- **¿Qué es la contaminación del conjunto dorado y cómo se evita?**
  Respuesta: Que un caso del conjunto aparezca como ejemplo en el prompt o en los datos del modelo, de modo que el asistente lo «sepa de memoria» y la evaluación sobreestime la calidad. Se evita separando los casos de evaluación de los ejemplos de las plantillas.
- **¿Por qué la abstención se mide con dos errores separados?**
  Respuesta: Porque responder sin evidencia (alucinación) y abstenerse con evidencia (abstención innecesaria) son errores opuestos: un cambio puede bajar uno subiendo el otro y el promedio lo esconde.
- **Al calibrar un juez, ¿qué número importa más y por qué?**
  Respuesta: Los falsos aprobados: respuestas que la persona reprobó y el juez dejó pasar, porque son los errores que llegarían a producción con el sello de evaluados.
- **La v5 tiene todas las métricas sobre su umbral, pero la abstención cayó 5 puntos frente a la versión publicada. ¿Pasa la compuerta?**
  Respuesta: No: la compuerta también exige que ninguna métrica caiga más de 2 puntos frente a la versión publicada.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el coeficiente kappa de Cohen y por qué se prefiere al porcentaje de acuerdo para comparar dos jueces?
   Pista: busca «Cohen's kappa inter-rater agreement».
2. ¿Cómo se calcula cuántos casos hacen falta en una prueba A/B para detectar una diferencia de 3 puntos?
   Pista: busca «sample size calculator A/B test».
3. ¿Qué es un intervalo de confianza y cómo cambia con el número de casos de un conjunto de evaluación?
4. ¿Qué es la evaluación por pares (*pairwise*) con puntaje Elo, como la que usan los rankings públicos de modelos?
   Pista: busca «Chatbot Arena Elo».
5. ¿Qué es sobreajustarse al conjunto de evaluación y por qué algunos equipos guardan un conjunto reservado que nadie mira mientras ajusta los prompts?
   Pista: busca «holdout set» y «overfitting to the benchmark».

## Para saber más

### Para saber más

- [Your AI Product Needs Evals, de Hamel Husain](https://hamel.dev/blog/posts/evals/) · artículo, en inglés
- [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685) · el estudio de los sesgos del modelo juez, en inglés
- [promptfoo: evaluaciones de prompts en la integración continua](https://www.promptfoo.dev/docs/intro/) · documentación, en inglés
