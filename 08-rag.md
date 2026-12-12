---
titulo: "RAG: responder con los documentos de la empresa"
curso: "Aplicaciones con IA"
posicion: "Capítulo 08 de 20"
url: https://aaramirez.github.io/aplicaciones-con-ia/08-rag.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# RAG: responder con los documentos de la empresa

*El asistente ya sabe quién pregunta y qué se conversó. Ahora tiene que responder con los 340 manuales y políticas de la empresa, citar de dónde sacó cada dato y decir «no lo sé» cuando no hay evidencia. Este capítulo construye el RAG completo: la ingesta, los embeddings, la búsqueda híbrida, el reordenamiento con filtros de permisos y vigencia, las citas verificadas y cómo medir que la recuperación funciona.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aplicaciones-con-ia/08-rag.html.

## Por qué RAG antes que reentrenar

Hasta la versión 0.5, el asistente de atención respondía las preguntas de políticas con un contexto armado a mano: el párrafo de la política de reconexión, la tabla de reembolsos, pegados en la plantilla. Funcionaba para diez preguntas. Pero la jefa de reclamos quiere que los agentes puedan preguntar por cualquier cosa que esté en las carpetas compartidas: 340 documentos entre manuales, políticas, tarifas e instructivos, que cambian cada mes. Y la meta del nivel sigue escrita: 80 % de respuestas correctas y **ninguna sin fuente**.

En la reunión de planificación alguien preguntó lo de siempre: «¿y si entrenamos el modelo con todos los manuales?». Lucía respondió con una pregunta: «¿y el mes que viene, cuando cambie la tarifa de reconexión, lo volvemos a entrenar?».

> **Imagínalo así.** Hay dos formas de preparar un examen. Una es memorizar el libro entero: lleva semanas, se te olvidan detalles y, si el profesor cambia una página, tu memoria queda vieja. La otra es un examen a libro abierto con un buen índice: no memorizas nada, buscas la página que responde, la lees y escribes la respuesta citando la página. Para preguntas sobre reglas que cambian, el libro abierto gana siempre.

La técnica del libro abierto se llama **RAG** (*Retrieval-Augmented Generation*, generación aumentada con recuperación): antes de llamar al modelo, la aplicación **busca** en los documentos los fragmentos que responden la pregunta y los pone en el contexto; el modelo responde con ellos y cita cuáles usó. Frente al **ajuste fino** (*fine-tuning*), que sigue entrenando el modelo con ejemplos propios, el RAG tiene cinco ventajas para el conocimiento de una empresa:

- **Vigencia.** Cambiar una política es reindexar un documento, en minutos. Reentrenar lleva días y cuesta dinero.
- **Citas.** Cada respuesta puede señalar el fragmento exacto del que salió. Un modelo ajustado no sabe de dónde aprendió algo.
- **Permisos.** La búsqueda filtra por lo que puede ver cada persona. Lo que un modelo aprendió en el entrenamiento lo puede contar a cualquiera.
- **Borrado.** Retirar un documento es sacarlo del índice. Sacar un dato de los parámetros de un modelo no tiene una solución sencilla.
- **Costo y riesgo.** Se empieza con los modelos que ya existen.

El ajuste fino sirve para otra cosa: enseñar un formato, un tono o una tarea muy repetida. El capítulo 14 lo trata. Para los hechos de la empresa, primero RAG.

*Diagrama: **Las dos mitades del RAG.** Arriba, la ingesta, que corre cada vez que cambia un documento: se extrae el texto, se parte en fragmentos con sus metadatos, se calcula el embedding de cada uno y se guarda en el índice. Abajo, la consulta, que corre en cada pregunta: se busca por significado y por palabras, se fusionan los resultados, se filtran por permisos, vigencia y fuente, se reordenan y los mejores entran al contexto del modelo, que responde con citas. Un verificador revisa las citas antes de mostrar la respuesta. El índice, en el centro, es lo que une las dos mitades.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/08-rag.html#08-diagrama-1))

## Ingesta: partir los documentos y detectar cambios

La **ingesta** (*ingestion*) es el proceso que lleva un documento de la carpeta compartida al índice de búsqueda. Tiene cuatro pasos.

1. **Extraer el texto.** De un PDF, un documento de Word o una página web se saca el texto con su estructura: títulos, listas y tablas. Las tablas merecen cuidado, porque una tabla de tarifas convertida en una fila de palabras sueltas pierde el sentido; conviene convertir cada fila en una frase («Hogar 200: US$ 30,00 al mes»). Un PDF escaneado pasa antes por un reconocimiento de texto.
2. **Partir en fragmentos.** El **fragmentado** (*chunking*) divide cada documento en pedazos que se buscan y se pasan al modelo por separado. Hay tres formas comunes: por tamaño fijo (por ejemplo, 300 tokens), con un **solapamiento** (*overlap*) entre fragmentos vecinos para no cortar una idea a la mitad; por estructura, siguiendo los títulos y las secciones del documento; y semántico, cortando donde cambia el tema. Para manuales bien escritos, partir por sección suele ser lo mejor.
3. **Agregar metadatos.** Cada fragmento lleva su documento, su sección, su dueño, sus fechas de vigencia, su nivel de acceso y su versión. Sin metadatos no hay filtros ni citas.
4. **Indexar.** Se calcula el embedding de cada fragmento y se guarda en el índice junto con su texto y sus metadatos.

```
{
  "id": "pol-reconexion-2026#s2",
  "documento": "Política de reconexión",
  "seccion": "2. Cargo por reconexión",
  "texto": "El cargo por reconexión es de US$ 5,00 y se suma a la factura vencida.",
  "dueno": "gerencia de cobranza",
  "vigente_desde": "2026-01-01",
  "vigente_hasta": null,
  "acceso": "atencion",
  "version": 7,
  "hash": "9c1e4f…"
}
```

Cómo se escribe el contenido para que se recupere bien (una respuesta por artículo, títulos que son preguntas, fragmentos que se entienden solos) está en [Chatbots empresariales](https://aaramirez.github.io/chatbots-empresariales/temario.html).

El fragmento tiene un tamaño que se elige y se prueba: demasiado chico, pierde el contexto («se completa en 4 horas», ¿qué se completa?); demasiado grande, mete ruido y gasta tokens. El laboratorio de la sección de medición lo muestra con números.

Los documentos cambian, y reindexar los 340 cada noche es caro y lento. Por eso la ingesta **detecta cambios**: guarda un **hash** (*hash*), una huella corta calculada sobre el contenido, de cada documento y de cada fragmento. Si el hash no cambió, no se hace nada; si cambió, se vuelven a procesar solo los fragmentos distintos. Y si un documento se retira, sus fragmentos se borran del índice o se marcan como vencidos. Un índice que guarda la política de 2024 junto a la de 2026 sin distinguirlas es la forma más común de que un RAG responda con seguridad algo que ya no es cierto.

## Embeddings y bases vectoriales

Buscar por palabras exactas falla con frecuencia. Un agente pregunta «¿en cuánto vuelve el internet después de pagar?» y el manual dice «la reconexión se completa en un plazo máximo de 4 horas hábiles». No comparten casi ninguna palabra, y significan lo mismo.

> **Imagínalo así.** Imagina una biblioteca donde los libros no están ordenados por título, sino por tema, en un mapa: los de cocina italiana cerca de los de cocina española, lejos de los de mecánica. Si buscas «pasta», caminas a esa zona y encuentras también el libro que dice «tallarines», aunque nunca use la palabra «pasta». Un embedding es la dirección de cada fragmento en ese mapa del significado.

Un **embedding** (*embedding*, vector de significado) es una lista de cientos o miles de números que un **modelo de embeddings** (*embedding model*) calcula a partir de un texto. Textos que significan algo parecido quedan con vectores cercanos. Para comparar dos vectores se usa casi siempre la **similitud del coseno** (*cosine similarity*): un número entre −1 y 1 que mide qué tan alineados están; cerca de 1, significan casi lo mismo. Cómo se calcula un embedding por dentro está en [Modelos de IA](https://aaramirez.github.io/modelos-de-ia/temario.html).

Dos reglas prácticas. La primera: los fragmentos y las preguntas se convierten con **el mismo modelo de embeddings**; vectores de modelos distintos no se pueden comparar. Si se cambia de modelo, se reindexa todo. La segunda: el embedding es bueno para el significado y malo para los detalles exactos. «Hogar 100» y «Hogar 200» quedan casi en el mismo lugar del mapa.

Los vectores se guardan en una **base vectorial** (*vector database*), que encuentra los más cercanos a la pregunta sin compararla con todos los fragmentos uno por uno. Para eso usa un **índice de vecinos aproximados** (*approximate nearest neighbor*, ANN), que sacrifica un poco de exactitud por mucha velocidad. Ejemplos del mercado son pgvector (una extensión de PostgreSQL), Qdrant, Weaviate, Milvus y Pinecone. Para unos pocos miles de fragmentos, como los del asistente, pgvector en la misma base de datos de la aplicación alcanza de sobra.

### Práctica (en la terminal): Medir el parecido entre frases

Vas a calcular los embeddings de cuatro frases con un modelo de embeddings local y a comparar cada una con una pregunta. Descarga primero el modelo `nomic-embed-text` (unos 270 MB; cualquier modelo de embeddings sirve). Guarda este programa como `parecido.py`:

```
import json, math, urllib.request

def embeddings(textos):
    cuerpo = {"model": "nomic-embed-text", "input": textos}
    pedido = urllib.request.Request("http://localhost:11434/v1/embeddings",
                                    data=json.dumps(cuerpo).encode("utf-8"),
                                    headers={"Content-Type": "application/json"})
    with urllib.request.urlopen(pedido) as r:
        return [d["embedding"] for d in json.load(r)["data"]]

def coseno(a, b):
    punto = sum(x * y for x, y in zip(a, b))
    return punto / (math.sqrt(sum(x * x for x in a)) * math.sqrt(sum(y * y for y in b)))

pregunta = "¿En cuánto tiempo vuelve el internet después de pagar?"
frases = ["La reconexión se completa en un plazo máximo de 4 horas hábiles después del pago.",
          "El cargo por reconexión es de US$ 5,00 y se suma a la factura vencida.",
          "El plan Hogar 200 cuesta US$ 30,00 al mes.",
          "El plan Hogar 100 cuesta US$ 22,00 al mes."]
vectores = embeddings([pregunta] + frases)
print(f"Cada embedding tiene {len(vectores[0])} números.\n")
for frase, v in sorted(zip(frases, vectores[1:]), key=lambda p: -coseno(vectores[0], p[1])):
    print(f"{coseno(vectores[0], v):.3f}  {frase}")
```

```
# Windows
ollama pull nomic-embed-text
python parecido.py

# macOS y Linux
ollama pull nomic-embed-text
python3 parecido.py
```

1. Ejecuta el programa y mira qué frase queda primera y con qué puntaje.
2. Cambia la pregunta por «¿Cuánto cuesta el Hogar 200?» y vuelve a correrlo.
3. Compara los puntajes de las dos frases de planes.

**Qué observar:** con la primera pregunta, la frase de la reconexión queda arriba aunque casi no comparte palabras: el embedding captura el significado. Con la segunda, las dos frases de planes quedan muy cerca entre sí, porque para el embedding «100» y «200» casi no cambian el sentido. Ese es el punto débil que corrige la búsqueda por palabras clave de la sección siguiente. Los valores exactos dependen del modelo.

## Búsqueda híbrida: vectores y palabras clave

La búsqueda por embeddings entiende paráfrasis pero se le escapan los códigos, los números y las siglas: «F-88213», «Hogar 200», «ONT». La búsqueda clásica por palabras hace justo lo contrario. La **búsqueda híbrida** (*hybrid search*) corre las dos y junta los resultados.

La búsqueda por palabras más usada es **BM25** (*Best Matching 25*), una fórmula que puntúa cada fragmento según cuántas veces aparecen las palabras de la pregunta, cuánto pesan esas palabras (una palabra rara pesa más que «el» o «servicio») y qué tan largo es el fragmento. Está en los motores de búsqueda de texto completo de PostgreSQL, Elasticsearch u OpenSearch.

Para juntar las dos listas se usa la **fusión por rango recíproco** (*reciprocal rank fusion*, RRF). No mezcla los puntajes, que están en escalas distintas, sino las posiciones: cada fragmento suma 1 / (60 + posición) por cada lista donde aparece. Un fragmento que sale tercero en vectores y primero en palabras suma 1/63 + 1/61; uno que sale solo en una lista suma menos. El 60 es una constante que suaviza la diferencia entre los primeros puestos; se usa ese valor por costumbre y casi nunca se cambia.

## Reordenar y filtrar por permisos, fecha y fuente

La búsqueda híbrida es rápida pero gruesa: trae, digamos, los 50 candidatos más probables. De ahí hay que elegir los 4 o 5 que entran al contexto. Ese trabajo lo hacen dos piezas.

El **reordenador** (*reranker*) es un modelo que lee la pregunta y cada candidato **juntos** y da un puntaje de qué tan bien lo responde. Es más lento que comparar vectores, porque procesa cada par por separado, pero mucho más preciso: entiende que «¿cuánto cuesta el Hogar 200?» no se responde con el fragmento del Hogar 100. Por eso se usa solo sobre los 50 candidatos, no sobre todo el índice. A estos modelos se les llama **codificadores cruzados** (*cross-encoders*); hay opciones abiertas y comerciales.

Los **filtros** aplican reglas que no se negocian:

- **Permisos.** Un agente no ve la guía interna de las supervisoras. El filtro va **dentro de la consulta** al índice, con los permisos de la sesión, nunca después del modelo: un fragmento que el modelo leyó, lo puede repetir.
- **Vigencia.** Solo fragmentos con `vigente_desde` anterior a hoy y sin `vigente_hasta` vencido. La política de reconexión de 2024 queda afuera aunque sea muy parecida a la pregunta.
- **Fuente.** Los documentos oficiales ganan a los borradores; si hay dos versiones del mismo documento, entra la última.

*Diagrama: **Una pregunta, de punta a punta.** Los participantes están arriba y el tiempo corre hacia abajo. ① La agente pregunta «¿cuánto cuesta reconectar?»; ② el núcleo calcula el embedding de la pregunta; ③ busca en paralelo por vectores y por palabras, con el filtro de permisos dentro de la consulta; ④ fusiona las dos listas con RRF y descarta lo vencido; ⑤ el reordenador elige los 4 mejores; ⑥ el modelo recibe los fragmentos numerados y responde en JSON con sus citas; ⑦ el verificador comprueba que cada cita exista y diga lo que la respuesta afirma; ⑧ la agente ve la respuesta con la fuente. Si el mejor puntaje no llega al umbral, el flujo se corta en ⑤ y la respuesta es «no lo encontré».* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/08-rag.html#08-diagrama-2))

> **Laboratorio interactivo: Un RAG sobre el manual de atención**
>
> Elige una pregunta, el rol de quien pregunta y cómo se busca. Mira los fragmentos candidatos con sus puntajes por vectores, por palabras y fusionados, cuáles quedan afuera por permisos o por vigencia, y la respuesta con sus citas. Apaga el filtro de vigencia o el reordenador y mira cuándo la respuesta sale mal.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-con-ia/08-rag.html#08-lab-1

## Responder con citas y abstenerse cuando no hay evidencia

Con los fragmentos elegidos, la plantilla de la respuesta los numera y le pide al modelo dos cosas: responder **solo** con ellos y decir qué número usó para cada afirmación. La salida tiene esquema, igual que en el capítulo 5:

```
{
  "respuesta": "La reconexión cuesta US$ 5,00 y se suma a la factura vencida.",
  "citas": [{"fragmento": 1, "texto_citado": "El cargo por reconexión es de US$ 5,00"}],
  "confianza": "alta"
}
```

Pedir citas no basta: un modelo también puede inventar una cita. Por eso un **verificador de citas** revisa cada una antes de mostrar la respuesta: que el número de fragmento exista entre los entregados, que el texto citado aparezca de verdad en ese fragmento y que los números de la respuesta (montos, plazos) estén en algún fragmento citado. Si algo falla, se reintenta una vez o se escala, como en el envoltorio del capítulo 2.

La otra mitad es **abstenerse** (*abstain*). Si el mejor fragmento tiene un puntaje por debajo de un **umbral** (*threshold*), la aplicación ni siquiera llama al modelo: responde «no encontré esto en los manuales» y, si corresponde, sugiere a quién preguntar. Lo mismo si el modelo responde que los fragmentos no alcanzan. Un «no lo sé» con una pista es una respuesta útil; un dato inventado con tono seguro es un reclamo futuro. El umbral se calibra con el conjunto de prueba de la última sección: muy alto, el asistente se abstiene de más; muy bajo, responde con evidencia floja.

Hay preguntas que el RAG no debe responder aunque encuentre algo parecido. «¿Cuánto debe Carmen hoy?» no está en ningún manual: es un dato vivo de facturación y se consulta con una herramienta (capítulo 9). Mezclar datos vivos con documentos es un error común: el manual dice cómo se calcula la deuda, no cuánto es.

### Práctica (en la terminal): Un RAG mínimo con citas y abstención

Vas a armar un RAG completo en un archivo: seis fragmentos en una lista, búsqueda por embeddings, umbral de abstención, una plantilla con fragmentos numerados y una verificación de que las citas existan. Necesitas `nomic-embed-text` y `llama3.2:3b`. Guarda este programa como `rag.py`:

```
import json, math, re, sys, urllib.request

BASE = "http://localhost:11434/v1"
UMBRAL = 0.55   # ajústalo según tu modelo de embeddings
FRAGMENTOS = [
    ("pol-reconexion#1", "El cargo por reconexión es de US$ 5,00 y se suma a la factura vencida."),
    ("pol-reconexion#2", "La reconexión se completa en un plazo máximo de 4 horas hábiles después del pago."),
    ("man-reembolsos#1", "Los reembolsos de hasta US$ 10,00 se aprueban automáticamente."),
    ("man-reembolsos#2", "Los reembolsos mayores de US$ 10,00 requieren la aprobación de una supervisora."),
    ("man-visitas#1", "Una visita se reprograma sin costo con al menos 24 horas de anticipación."),
    ("tar-planes#1", "El plan Hogar 200 cuesta US$ 30,00 al mes."),
]

def post(ruta, cuerpo):
    pedido = urllib.request.Request(BASE + ruta, data=json.dumps(cuerpo).encode("utf-8"),
                                    headers={"Content-Type": "application/json"})
    with urllib.request.urlopen(pedido) as r:
        return json.load(r)

def embeddings(textos):
    return [d["embedding"] for d in post("/embeddings", {"model": "nomic-embed-text", "input": textos})["data"]]

def coseno(a, b):
    return sum(x * y for x, y in zip(a, b)) / (math.dist(a, [0] * len(a)) * math.dist(b, [0] * len(b)))

indice = list(zip(FRAGMENTOS, embeddings([t for _, t in FRAGMENTOS])))   # la ingesta
pregunta = sys.argv[1] if len(sys.argv) > 1 else "¿Quién aprueba un reembolso de US$ 30,00?"
vp = embeddings([pregunta])[0]
ranking = sorted(((coseno(vp, v), f) for f, v in indice), reverse=True)[:3]
for puntaje, (fid, _) in ranking:
    print(f"{puntaje:.3f}  {fid}")
if ranking[0][0] < UMBRAL:
    sys.exit("\nNo encontré esto en los manuales: consulta a la supervisora.")

numerados = "\n".join(f"[{i+1}] {t}" for i, (_, (_, t)) in enumerate(ranking))
plantilla = ("Responde la pregunta usando SOLO los fragmentos numerados. Devuelve solo un JSON "
             'con la forma {"respuesta": "...", "citas": [números]}. Si los fragmentos no '
             'alcanzan, responde {"respuesta": "no lo sé", "citas": []}.\n\n'
             f"Fragmentos:\n{numerados}\n\nPregunta: {pregunta}")
salida = post("/chat/completions", {"model": "llama3.2:3b", "temperature": 0,
              "messages": [{"role": "user", "content": plantilla}]})
texto = salida["choices"][0]["message"]["content"]
datos = json.loads(re.search(r"\{.*\}", texto, re.S).group(0))
validas = [c for c in datos.get("citas", []) if isinstance(c, int) and 1 <= c <= len(ranking)]
print("\nRespuesta:", datos.get("respuesta"))
print("Fuentes:", [ranking[c - 1][1][0] for c in validas] or "ninguna")
if len(validas) != len(datos.get("citas", [])):
    print("Aviso: el modelo citó fragmentos que no existen; en producción se reintenta o se escala.")
```

```
# Windows
python rag.py
python rag.py "¿Cuánto cuesta reconectar el servicio?"
python rag.py "¿Cuál es el horario de la oficina del centro?"

# macOS y Linux
python3 rag.py
python3 rag.py "¿Cuánto cuesta reconectar el servicio?"
python3 rag.py "¿Cuál es el horario de la oficina del centro?"
```

1. Corre las tres preguntas y anota, para cada una, los puntajes de los tres primeros fragmentos y la respuesta.
2. Mira qué pasa con la pregunta del horario de la oficina, que no está en ningún fragmento.
3. Sube `UMBRAL` a `0.75` y vuelve a correr la primera pregunta.

**Qué observar:** en la primera pregunta, los dos fragmentos de reembolsos quedan arriba y la respuesta cita el que dice que más de US$ 10,00 requiere aprobación. La pregunta del horario tiene un mejor puntaje bajo: si queda debajo del umbral, el programa se abstiene sin llamar al modelo; si no, el modelo debería responder «no lo sé». Con un umbral muy alto, hasta las preguntas que sí tienen respuesta se abstienen: el umbral se calibra con preguntas de prueba. Un modelo pequeño puede devolver un JSON con texto alrededor; por eso el programa extrae el objeto y revisa las citas.

## Graph RAG y RAG agéntico

El RAG que construimos busca una vez y responde. Hay dos variantes para cuando eso no alcanza.

**Graph RAG** agrega un **grafo de conocimiento** (*knowledge graph*): una red de entidades (planes, políticas, tarifas, equipos, áreas) unidas por relaciones con nombre («el plan Hogar 200 está sujeto a la política de reconexión», «la política de reconexión fija la tarifa de US$ 5,00»). Ante una pregunta, se identifican las entidades, se recorren sus vecinas en el grafo y se recuperan los fragmentos pegados a ellas. Sirve para preguntas de varios saltos («¿qué cargos se le suman a un cliente del Hogar 200 que paga tarde?») y en dominios con muchas entidades relacionadas. A cambio, el grafo hay que construirlo y mantenerlo: las relaciones se extraen de los documentos, con un modelo y con revisión humana para las críticas.

**RAG agéntico** (*agentic RAG*) deja que el modelo decida cuándo buscar, qué buscar y si lo encontrado alcanza. La búsqueda se vuelve una herramienta: el modelo reformula la pregunta, busca, lee, nota que falta algo, busca de nuevo con otras palabras y recién entonces responde. Resuelve preguntas compuestas, pero cuesta más llamadas, más tiempo y es más difícil de predecir. Necesita las herramientas del capítulo 9 y un límite de búsquedas por pregunta.

*Diagrama: **Cuatro variantes de RAG.** Cada columna es una variante: simple, con reordenamiento, agéntico y Graph RAG. Las filas comparan cómo busca, cuántas llamadas al modelo hace, qué tan rápido es, qué preguntas resuelve bien y qué pide construir. Se lee de izquierda a derecha como una escalera: cada variante resuelve preguntas más difíciles a cambio de más costo y más piezas. Para el asistente, la columna de la izquierda con reordenamiento cubre la gran mayoría de las preguntas.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/08-rag.html#08-diagrama-3))

## Medir la recuperación: precisión, exhaustividad y fidelidad

Un RAG puede fallar en dos lugares: la búsqueda no trajo el fragmento correcto, o lo trajo y el modelo respondió otra cosa. Por eso se mide por separado.

Para la **recuperación** se arma un conjunto de preguntas con los fragmentos que deberían salir para cada una, y se calculan dos números sobre los *k* fragmentos que entraron al contexto:

- **Precisión en k** (*precision@k*): de los fragmentos recuperados, qué fracción era relevante. Baja precisión es ruido: tokens pagados que no sirven y que pueden distraer al modelo.
- **Exhaustividad en k** (*recall@k*): de los fragmentos relevantes, qué fracción se recuperó. Baja exhaustividad es una respuesta incompleta o una abstención innecesaria.

Para la **generación** se mide la **fidelidad** (*faithfulness*, también llamada *groundedness*): si cada afirmación de la respuesta está respaldada por los fragmentos citados. Se mide con reglas (los montos de la respuesta aparecen en los fragmentos) y con un modelo como juez sobre una muestra, que el capítulo 16 calibra. Y se mide la **relevancia de la respuesta**: si responde lo que se preguntó.

Los dos números de la recuperación tiran en sentidos contrarios. Traer más fragmentos (*k* más grande) o fragmentos más largos sube la exhaustividad y baja la precisión, y además sube el costo. El punto justo depende de las preguntas reales, y se encuentra probando.

> **Laboratorio interactivo: Tamaño de fragmento y número de resultados**
>
> El manual de atención se parte en fragmentos del tamaño que elijas y se buscan los k mejores para seis preguntas de prueba. Mueve el tamaño y k, y mira la precisión, la exhaustividad, los tokens que entran al contexto y qué preguntas quedan sin respuesta completa.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-con-ia/08-rag.html#08-lab-2

> **Un caso real.** Un equipo de soporte interno de una empresa de servicios de la región lanzó un asistente con RAG sobre su base de procedimientos. En las primeras semanas, los agentes reportaban respuestas «muy seguras y viejas»: el asistente citaba un procedimiento de cambio de equipo que se había reemplazado hacía meses. La causa no estaba en el modelo ni en los embeddings: la ingesta indexaba cada documento nuevo, pero nunca borraba los retirados, y el procedimiento viejo era más largo y detallado, así que ganaba la búsqueda. La corrección fue agregar fechas de vigencia como metadato, un filtro obligatorio en la consulta y un proceso que marca como vencidos los fragmentos de los documentos retirados. La lección: en un RAG, la calidad de la respuesta depende primero de la calidad del índice.

> **En la práctica.** **El asistente, versión 0.6.** El equipo indexó los 340 documentos con fragmentos por sección, metadatos de dueño, vigencia y acceso, y detección de cambios por hash. La búsqueda es híbrida (pgvector y la búsqueda de texto completo de PostgreSQL, fusionadas con RRF), con el filtro de permisos y de vigencia dentro de la consulta, y un reordenador sobre los 30 primeros. Entran 4 fragmentos al contexto. Cada respuesta trae citas que un verificador comprueba, y por debajo del umbral el asistente responde «no lo encontré en los manuales». La jefa de reclamos armó con su equipo 120 preguntas reales con su fragmento esperado; con ellas se mide la exhaustividad en cada cambio. En la muestra semanal, el asistente pasó el 80 % de respuestas correctas, sin ninguna sin fuente: el nivel 2 quedó cumplido.

## La idea clave

RAG en sus variantes: simple, con reordenamiento, agéntico y Graph RAG. La empresa no reentrena el modelo para que sepa sus políticas: le da a leer los fragmentos correctos en cada pregunta. La ingesta parte los documentos con sus metadatos y detecta cambios. La búsqueda híbrida junta significado y palabras exactas; el reordenador elige; los filtros de permisos, vigencia y fuente no se negocian. La respuesta cita, el código verifica las citas y, sin evidencia, el asistente se abstiene. Y todo se mide con precisión, exhaustividad y fidelidad.

## Pruébate

### Pruébate

- **Nombra tres ventajas del RAG frente al ajuste fino para las políticas de una empresa.**
  Respuesta: Cualquiera de estas: se actualiza reindexando un documento, permite citar la fuente, filtra por permisos, permite borrar un documento y no requiere entrenar un modelo.
- **¿Por qué la búsqueda por embeddings sola confunde «Hogar 100» con «Hogar 200», y qué lo corrige?**
  Respuesta: Porque el embedding captura el significado y casi no distingue números o códigos. Lo corrige la búsqueda por palabras clave (BM25) dentro de una búsqueda híbrida, y el reordenador.
- **En la fusión por rango recíproco, un fragmento sale primero en una lista y no aparece en la otra; otro sale segundo en las dos. ¿Cuál suma más?**
  Respuesta: El segundo: 1/62 + 1/62 ≈ 0,0323, contra 1/61 ≈ 0,0164 del primero. Aparecer en las dos listas pesa más.
- **¿Por qué el filtro de permisos va dentro de la consulta al índice y no después de que responde el modelo?**
  Respuesta: Porque un fragmento que el modelo leyó lo puede repetir en la respuesta; filtrar después ya es tarde.
- **¿Qué revisa el verificador de citas?**
  Respuesta: Que cada número de fragmento citado exista entre los entregados, que el texto citado aparezca en ese fragmento y que los montos y plazos de la respuesta estén en los fragmentos citados.
- **Subes k de 4 a 10. ¿Qué pasa, en general, con la precisión, la exhaustividad y el costo?**
  Respuesta: La exhaustividad sube o se mantiene, la precisión baja (entra más ruido) y el costo sube, porque entran más tokens al contexto.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funciona HNSW, el índice de vecinos aproximados más usado en las bases vectoriales?
   Pista: busca «Hierarchical Navigable Small World».
2. ¿Qué fórmula usa BM25 y qué controlan sus parámetros k1 y b?
3. ¿Qué es la recuperación de «documento padre» (*parent document retrieval*) y qué problema del tamaño de los fragmentos resuelve?
4. ¿Qué es HyDE (*Hypothetical Document Embeddings*) y por qué buscar con una respuesta inventada puede encontrar mejores fragmentos?
5. ¿Qué mide la métrica MRR (*mean reciprocal rank*) y en qué se diferencia de la exhaustividad en k?

## Para saber más

### Para saber más

- [Embeddings en Ollama](https://ollama.com/blog/embedding-models) · artículo oficial, en inglés
- [pgvector: búsqueda vectorial en PostgreSQL](https://github.com/pgvector/pgvector) · repositorio oficial, en inglés
- [Chatbots empresariales: cómo se escribe la base de conocimiento](https://aaramirez.github.io/chatbots-empresariales/temario.html) · curso del sitio
