---
titulo: "Memoria de los asistentes"
curso: "Aplicaciones con IA"
posicion: "Capítulo 07 de 20"
url: https://aaramirez.github.io/aplicaciones-con-ia/07-memoria.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Memoria de los asistentes

*Un modelo de lenguaje olvida todo entre una llamada y la siguiente. Lo que el asistente «recuerda» lo guarda y lo elige la aplicación, turno a turno. Este capítulo construye la memoria por capas: qué se guarda en cada una, quién la puede ver, cómo se resume, se olvida y vence, y cómo se arma el contexto de cada turno sin pasarse del presupuesto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aplicaciones-con-ia/07-memoria.html.

## El modelo no recuerda: la memoria la pone la aplicación

Con la versión 0.4, el asistente de atención llegó a cuatro canales. Dos semanas después, la jefa de reclamos le llevó a Lucía una lista de quejas de sus agentes. «Cada mañana le tengo que volver a explicar que estoy en el equipo de reclamos y que solo veo cobros.» «Ayer le conté todo el caso de Carmen Rojas y hoy me pregunta de nuevo qué pasó.» Y la más rara: un técnico le dijo por voz que la clienta de la orden 4471 prefería las tardes, y al otro día el asistente propuso una visita a las nueve de la mañana.

Mateo sabía la causa antes de terminar de leer: el asistente no tenía memoria. Nunca la había tenido. Lo que parecía memoria dentro de una conversación era otra cosa.

> **Imagínalo así.** El médico de guardia que te atiende a las tres de la mañana nunca te había visto. Igual sabe que eres alérgico a la penicilina y que te operaron el año pasado, porque antes de entrar leyó tu historia clínica. No te recuerda: lee lo que otros escribieron. Y si la historia clínica está desordenada, o tiene veinte páginas sobre un resfriado de hace diez años, el médico pierde tiempo o se le escapa lo importante.

La API de un modelo de lenguaje es **sin estado** (*stateless*): cada llamada empieza de cero. El modelo no guarda nada de una llamada a la siguiente. Cuando una conversación de chat parece recordar lo dicho tres mensajes atrás, es porque la aplicación **vuelve a enviar** todos los mensajes anteriores en cada llamada, dentro de la lista `messages`. El modelo los lee otra vez, como el médico lee la historia.

Eso tiene tres consecuencias de diseño:

- **La memoria es un problema de la aplicación**, con su base de datos, sus permisos y sus reglas de borrado. No es una función del modelo que se activa.
- **Todo lo que se recuerda cuesta tokens** en cada llamada, porque se vuelve a enviar. Una conversación larga se encarece y se hace lenta turno a turno, hasta chocar con la **ventana de contexto** (*context window*), el máximo de tokens que el modelo puede leer de una vez.
- **Recordar es elegir.** No cabe todo, y tampoco conviene: un dato viejo o irrelevante en el contexto confunde al modelo tanto como uno que falta. Cada turno, la aplicación decide qué entra.

### Práctica (en la terminal): El modelo no recuerda

Vas a hacer dos llamadas seguidas al modelo: primero le das un dato y después se lo preguntas. Una vez sin reenviar la historia y otra reenviándola. Guarda este programa como `sin_memoria.py`:

```
import json, urllib.request

URL = "http://localhost:11434/v1/chat/completions"

def llamar(mensajes):
    cuerpo = {"model": "llama3.2:3b", "temperature": 0, "messages": mensajes}
    pedido = urllib.request.Request(URL, data=json.dumps(cuerpo).encode("utf-8"),
                                    headers={"Content-Type": "application/json"})
    with urllib.request.urlopen(pedido) as r:
        return json.load(r)["choices"][0]["message"]["content"].strip()

dato = {"role": "user", "content": "Atiendo a Carmen Rojas, cuenta 20417. "
        "Prefiere que la visiten en la tarde."}
pregunta = {"role": "user", "content": "¿Qué cuenta atiendo y qué horario prefiere la clienta?"}

print("Turno 1:", llamar([dato]))
print("\nSin historia:", llamar([pregunta]))

historia = [dato, {"role": "assistant", "content": llamar([dato])}, pregunta]
print("\nCon historia:", llamar(historia))
tokens = sum(len(m["content"].split()) for m in historia)
print(f"\nPalabras reenviadas en la segunda llamada: {tokens}")
```

```
# Windows
python sin_memoria.py

# macOS y Linux
python3 sin_memoria.py
```

1. Ejecuta el programa y compara la respuesta «sin historia» con la respuesta «con historia».
2. Agrega a `historia` diez mensajes de relleno antes de la pregunta (por ejemplo, copias del dato) y vuelve a correrlo.
3. Mira cómo crece el número de palabras reenviadas.

**Qué observar:** sin historia, el modelo no sabe nada de Carmen: o lo admite, o inventa una cuenta. Con historia responde bien, pero solo porque el programa le reenvió el dato. Cada mensaje que agregas viaja otra vez en cada llamada: eso es lo que cuesta la «memoria» de un chat y lo que obliga a elegir qué entra. Cualquier modelo pequeño sirve.

## Las capas: de trabajo, de sesión, de largo plazo y de equipo

No todo lo que conviene recordar dura lo mismo ni lo puede ver cualquiera. La forma ordenada de manejarlo es la **memoria por capas** (*layered memory*): cuatro almacenes con reglas distintas.

> **Imagínalo así.** Un buen mecánico trabaja con cuatro memorias. Lo que tiene sobre el banco ahora mismo (las piezas del motor que está armando). La orden de trabajo del auto, que dura hasta que el cliente lo retira. La ficha del cliente, que dice que siempre pide repuestos originales y que su auto tuvo un problema eléctrico hace dos años. Y el pizarrón del taller, donde todos anotan los trucos para cada modelo de auto. Nadie guardaría la ficha del cliente en el banco, ni pegaría en el pizarrón algo que solo le importa a un cliente.

1. **Memoria de trabajo** (*working memory*): lo que entra al contexto de este turno. Los últimos mensajes, los resultados de las herramientas que se acaban de llamar, los fragmentos de documentos recuperados. Vive en la memoria del proceso y desaparece cuando el turno termina.
2. **Memoria de sesión** (*session memory*): lo que importa de esta conversación. Un resumen que se actualiza, las entidades mencionadas (la cuenta 20417, el ticket T-55190), los pendientes y las decisiones. Dura lo que dura la sesión del capítulo 6, o unas horas más para poder retomarla desde otro canal.
3. **Memoria de largo plazo** (*long-term memory*): lo que importa de una persona más allá de una conversación. Preferencias («responde corto», «trabajo solo cobros»), hechos estables y **episodios** (*episodes*): momentos clave con fecha, como «el 18 de noviembre se aprobó un reembolso de US$ 30,00 a la cuenta 20417». Dura meses, con reglas de retención y consentimiento.
4. **Memoria de equipo** (*team memory*): lo que sabe el grupo. Notas compartidas de un caso, acuerdos del equipo de reclamos, respuestas que funcionaron. Tiene dueño, fecha y permisos por rol.

Dos aclaraciones evitan confusiones. La memoria no es la **fuente de verdad** (*source of truth*) de los datos del negocio: el saldo, el plan y el correo de Carmen viven en facturación y en el CRM, y se consultan cada vez. La memoria guarda lo que no está en ningún sistema: preferencias, contexto de trabajo, lo que se conversó. Y los manuales y las políticas tampoco son memoria: son conocimiento de la empresa, y el capítulo 8 los recupera con RAG.

| Capa | Qué guarda | Dónde vive (ejemplos del mercado) | Cuánto dura | Quién la ve |
|---|---|---|---|---|
| De trabajo | Últimos turnos, resultados de herramientas, fragmentos | Memoria del proceso | Un turno | Solo esa llamada |
| De sesión | Resumen, entidades, pendientes, decisiones | Redis o Valkey | Horas | La persona y su sesión |
| De largo plazo | Preferencias, hechos, episodios | PostgreSQL con pgvector, o una base vectorial | Meses, con vencimiento | La persona y quien ella autorice |
| De equipo | Notas de casos, acuerdos, respuestas que funcionaron | Base relacional con permisos por fila | Mientras esté vigente | El equipo, según su rol |

*Diagrama: **Las cuatro capas de memoria.** Se lee de arriba hacia abajo, de lo que dura menos a lo que dura más. Cada fila es una capa, con lo que guarda, dónde vive, cuánto dura y quién la ve. La flecha de la izquierda muestra cómo un dato pasa a una capa más duradera cuando se vuelve importante (un pendiente de la sesión que se vuelve un episodio) y la de la derecha, cómo lo relevante y permitido vuelve al contexto de cada turno. Abajo, fuera de la memoria, los sistemas de la empresa y los manuales: se consultan, no se recuerdan.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/07-memoria.html#07-diagrama-1))

## Tareas y pendientes como contexto personal

Para un agente de reclamos, lo más útil que el asistente puede recordar no es una preferencia de tono: son sus **pendientes**. Los tickets que vencen hoy, la respuesta que facturación prometió para el mediodía, el llamado a Carmen que quedó para la tarde.

Esas tareas viven en varios sistemas: los tickets en la mesa de ayuda, las órdenes en el sistema de órdenes de trabajo, los recordatorios en el CRM. El asistente no las copia: las lee y las lleva a un **modelo canónico de tarea** (*canonical task model*), una forma común para todas, con la referencia al sistema de origen.

```
{
  "id": "tarea-3381",
  "origen": {"sistema": "tickets", "ref": "T-55190"},
  "titulo": "Confirmar reembolso de cobro duplicado a Carmen Rojas",
  "dueno": "u-agente-07",
  "asignada_por": "u-supervisora-02",
  "vence": "2026-11-24T18:00:00Z",
  "estado": "esperando_aprobacion",
  "objetivo": "cerrar reclamos de cobros en menos de 48 h"
}
```

Con eso, el saludo de la mañana pasa a ser «Tienes tres tickets que vencen hoy; el T-55190 espera la aprobación del reembolso desde ayer a las 16:00». Cada tarea lleva su **procedencia** (*provenance*): quién la creó o la asignó y desde qué sistema. El asistente no inventa pendientes, y cuando propone uno nuevo («llamar a Carmen el jueves»), lo crea en el sistema de origen con la confirmación de la persona.

## Operaciones de memoria: escribir, resumir, olvidar y expirar

La memoria no se llena sola. Hay cuatro operaciones, y cada una tiene su regla.

**Escribir.** Después de cada turno, la aplicación le pide al modelo, con una salida estructurada, los **recuerdos candidatos** (*memory candidates*): «la agente prefiere respuestas cortas», «Carmen pidió visitas en la tarde». El modelo propone; el código decide. Una política revisa cada candidato: ¿es estable o es del momento?, ¿es un dato sensible que no se guarda (salud, religión, una tarjeta)?, ¿es una inferencia sobre la persona («parece enojada») en lugar de algo que dijo? Solo pasan los que cumplen.

**Resumir.** La historia completa de una sesión larga no cabe en el contexto. Cada cierto número de turnos, el modelo condensa los mensajes viejos en un **resumen** (*summary*) y los originales salen del contexto, aunque quedan en el registro. A esto se le llama a veces **compactar** (*compaction*). El resumen conserva las decisiones, los números y los pendientes, y se escribe con su propia plantilla versionada, porque un resumen mal hecho borra justo lo que importaba.

**Olvidar.** Una persona puede pedir que se borre algo, y la política puede exigirlo. Olvidar de verdad incluye las copias derivadas: el recuerdo, su **embedding** (*embedding*, el vector de números que permite buscarlo por significado) y cualquier resumen que lo mencione.

**Expirar.** Cada recuerdo tiene un **tiempo de vida** (*time to live*, TTL). Los de sesión vencen en horas; una preferencia, en meses si no se vuelve a confirmar. Lo que nadie usa en mucho tiempo se va.

Para elegir qué recordar cuando hay demasiado, se usa un **puntaje de relevancia** (*salience score*) que combina tres señales: qué tan reciente es, cuántas veces apareció y qué tan importante es según su tipo. Un compromiso con un cliente pesa más que una preferencia de formato.

*Diagrama: **La vida de un recuerdo.** Se lee de izquierda a derecha. ① Un turno de conversación termina; ② el modelo propone recuerdos candidatos con esquema; ③ la política de memoria los filtra: los sensibles, los efímeros y las inferencias se descartan; ④ los que pasan se escriben con su procedencia, su capa y su vencimiento; ⑤ con el tiempo, se resumen y se compactan; ⑥ al final, expiran o se olvidan a pedido, con todas sus copias. El color separa lo que hace el modelo (propone y resume) de lo que hace el código (filtra, escribe, borra).* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/07-memoria.html#07-diagrama-3))

## Permisos: qué puede ver cada actor

La memoria tiene más de un autor. La propia persona escribe sus preferencias; la supervisora asigna tareas; el sistema de tickets agrega episodios; otro asistente puede dejar una nota. Y tiene más de un lector. Por eso cada recuerdo lleva **procedencia** y **visibilidad**, y el acceso se decide con el RBAC del capítulo 6 y, cuando hace falta más detalle, con **control de acceso basado en atributos** (*Attribute-Based Access Control*, ABAC): reglas que miran atributos del recuerdo y de quien lo pide, como el equipo, la cuenta o la sensibilidad.

Un ejemplo con el caso de Carmen:

- La nota «segunda vez que llama por el mismo cobro; atender con prioridad» es memoria de equipo: la ven los agentes de reclamos y la supervisora.
- La preferencia «visitas en la tarde» es un hecho sobre la clienta: la ven quienes atienden su cuenta, incluido el técnico de la orden 4471.
- La preferencia «responde corto» de la agente 07 es suya: nadie más la ve.

La regla técnica que importa es una sola: **lo que una persona no puede ver no entra al contexto**. El filtro de permisos se aplica al leer la memoria, antes de armar el pedido al modelo. Si un recuerdo prohibido entra al contexto, no hay instrucción que garantice que el modelo no lo repita: el modelo no es una frontera de seguridad. La seguridad completa está en el capítulo 18.

## Ensamblar el contexto en cada turno

Con las capas y los permisos listos, cada turno arma un contexto distinto. El **ensamblado del contexto** (*context assembly*) sigue siempre el mismo orden:

1. Identificar a la persona, su rol y la sesión (capítulo 6).
2. Cargar la memoria de trabajo: los últimos turnos completos.
3. Cargar el resumen de la sesión y sus entidades.
4. Buscar en la memoria de largo plazo los recuerdos relevantes para este mensaje, por significado y por fecha, filtrados por permisos.
5. Traer las tareas pendientes de la persona.
6. Traer los fragmentos de documentos (capítulo 8) y los datos vivos de los sistemas.
7. Repartir el presupuesto de tokens y ordenar las piezas según la plantilla.

El **presupuesto de contexto** (*context budget*) es una tabla que dice cuántos tokens puede ocupar cada pieza. El del asistente, para un modelo pequeño con contexto de 8.000 tokens, quedó así: instrucciones 800, perfil y preferencias 200, resumen de sesión 400, recuerdos de largo plazo 600, tareas 300, documentos 3.000, últimos turnos 2.000 y una reserva de 700 para la respuesta. Si una pieza no cabe, se recorta según su regla: de los turnos se quitan los más viejos (ya están en el resumen), de los recuerdos los de menor puntaje, y de los documentos los de menor relevancia. Nunca se recortan las instrucciones ni la pregunta.

*Diagrama: **El ensamblado de un turno.** Los participantes están arriba y el tiempo corre hacia abajo. ① La agente pregunta «¿cómo va lo de Carmen?»; ② el núcleo lee la sesión y su resumen; ③ busca en la memoria de largo plazo con el filtro de permisos; ④ trae las tareas pendientes; ⑤ reparte el presupuesto y arma el contexto; ⑥ llama al modelo; ⑦ el modelo responde y propone recuerdos candidatos; ⑧ la política filtra y escribe. A la derecha, el presupuesto que ocupó cada pieza.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/07-memoria.html#07-diagrama-2))

> **Laboratorio interactivo: Las capas de memoria en una conversación**
>
> Avanza la conversación entre la agente y el asistente, turno a turno. En cada turno mira qué guarda cada capa, qué entra al contexto y qué queda afuera. Achica el presupuesto de contexto y mira qué se recorta primero y qué pregunta deja de responderse bien.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-con-ia/07-memoria.html#07-lab-1

### Práctica (en la terminal): Ventana, resumen y hechos

Vas a construir una memoria mínima de dos capas: una ventana con los últimos turnos y un resumen que el modelo actualiza cuando la ventana se llena, más una lista de hechos que el código guarda. En cada turno el programa imprime el contexto que arma. Guarda este programa como `memoria.py`:

```
import json, urllib.request

URL = "http://localhost:11434/v1/chat/completions"
VENTANA = 4          # turnos completos que se mandan tal cual

def llamar(mensajes):
    cuerpo = {"model": "llama3.2:3b", "temperature": 0, "messages": mensajes}
    pedido = urllib.request.Request(URL, data=json.dumps(cuerpo).encode("utf-8"),
                                    headers={"Content-Type": "application/json"})
    with urllib.request.urlopen(pedido) as r:
        return json.load(r)["choices"][0]["message"]["content"].strip()

resumen = ""
hechos = {"agente": "equipo de reclamos", "cuenta en pantalla": "20417"}
turnos = []
guion = ["Atiendo a Carmen Rojas por el ticket T-55190.",
         "Facturación confirmó el doble cobro de US$ 30,00.",
         "La clienta prefiere que la llamen en la tarde.",
         "El reembolso necesita aprobación de la supervisora.",
         "Ya lo mandé a aprobar a las 16:00.",
         "Resume el caso en dos frases y dime qué falta."]

for texto in guion:
    turnos.append({"role": "user", "content": texto})
    limite = VENTANA * 2 + 1   # pares completos más el mensaje nuevo
    if len(turnos) > limite:
        viejos, turnos = turnos[:-limite], turnos[-limite:]
        resumen = llamar([{"role": "user", "content":
            "Actualiza este resumen con los mensajes nuevos. Conserva números, "
            f"decisiones y pendientes. Máximo 60 palabras.\nResumen: {resumen}\n"
            f"Mensajes: {json.dumps(viejos, ensure_ascii=False)}"}])
    sistema = ("Eres el asistente interno de atención. Responde en una o dos frases.\n"
               f"Hechos: {json.dumps(hechos, ensure_ascii=False)}\n"
               f"Resumen de la sesión: {resumen or '(vacío)'}")
    contexto = [{"role": "system", "content": sistema}] + turnos
    respuesta = llamar(contexto)
    turnos.append({"role": "assistant", "content": respuesta})
    print(f"\n> {texto}\n< {respuesta}")
    print(f"  [contexto: {len(contexto)} mensajes, resumen de {len(resumen.split())} palabras]")
```

```
# Windows
python memoria.py

# macOS y Linux
python3 memoria.py
```

1. Ejecuta el programa y mira cuándo aparece el resumen y cuántos mensajes viajan en cada turno.
2. Lee la última respuesta: ¿menciona el monto, la preferencia de horario y la aprobación pendiente?
3. Cambia `VENTANA = 1` y vuelve a correrlo. Compara la última respuesta.

**Qué observar:** el número de mensajes del contexto deja de crecer cuando entra el resumen: la memoria tiene un tope. Con una ventana grande, la última respuesta tiene todo. Con `VENTANA = 1`, todo depende del resumen, y si el modelo pequeño omitió un dato al resumir (el horario de la tarde, por ejemplo), ese dato se perdió para siempre en esa sesión. Por eso los hechos importantes conviene guardarlos aparte, como hace el diccionario `hechos`, y el resumen se evalúa como cualquier otra salida.

## Conflictos: el dato viejo frente al nuevo

Tarde o temprano, la memoria se contradice. El lunes la agente 07 dijo «mándame los avisos por correo»; el jueves, por voz, dijo «avísame por el chat interno». El técnico anotó que Carmen prefiere las tardes; una semana después, Carmen escribió que esta vez necesita la mañana. Si el asistente guarda las dos cosas sin una regla, cada turno elegirá al azar según cuál recuperó primero.

> **Imagínalo así.** En una familia, la nevera tiene una nota que dice «hay que comprar leche» y otra, de otra letra, que dice «ya compré leche». Para saber cuál vale miras la fecha, quién la escribió y, si dudas, abres la nevera. Lo que no haces es tirar una moneda.

Las reglas de resolución, de la más fuerte a la más débil:

1. **El sistema de registro gana siempre.** Si el dato existe en un sistema del negocio (el correo de Carmen en el CRM, la franja de la orden 4471), se consulta ahí y la memoria no compite. Un recuerdo que contradice al sistema se marca como viejo.
2. **Lo dicho gana a lo inferido.** «Avísame por el chat» dicho por la persona vale más que «parece que prefiere el chat» deducido por el modelo.
3. **La fuente con más autoridad gana, según el tipo de dato.** Para las preferencias de una persona, la propia persona; para las reglas de un equipo, la supervisora.
4. **Lo más reciente gana, si lo anterior no era permanente.** «Esta vez en la mañana» cambia la próxima visita, pero no la preferencia general.
5. **Si no se puede decidir, se pregunta.** «La última vez pediste avisos por correo y el jueves dijiste chat interno: ¿cuál uso?».

Técnicamente, nada se sobrescribe: cada recuerdo tiene **vigencia** (*validity*), con fecha desde y hasta, y una referencia al recuerdo que lo reemplazó. Así se puede auditar qué sabía el asistente en cada momento, y deshacer una corrección equivocada.

> **Laboratorio interactivo: Un conflicto de memoria**
>
> Hay dos recuerdos que se contradicen sobre la misma persona. Cambia quién los dijo, cuándo, si fue dicho o inferido y si el dato existe en un sistema. Elige la regla de resolución y mira cuál gana, qué responde el asistente y qué queda en la auditoría.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-con-ia/07-memoria.html#07-lab-2

## Retención y consentimiento

La memoria de largo plazo es, casi siempre, un tratamiento de **datos personales** (*personal data*). Eso la somete a reglas que no dependen del gusto del equipo:

- **Retención por capa.** Cada capa tiene un plazo escrito: la sesión, horas; los episodios, los meses que pida la política; las preferencias, mientras se confirmen. Al vencer se borran solas, con un proceso que corre todos los días.
- **Consentimiento y transparencia.** Las personas saben qué se guarda. El asistente tiene una vista «lo que recuerdo de ti», donde cada recuerdo se puede corregir o borrar.
- **Borrado completo.** Pedir que se olvide algo borra el recuerdo, su embedding, los resúmenes que lo mencionan y las copias en cachés. Lo que se queda en el registro de auditoría por obligación legal se enmascara.
- **Minimización.** No se guarda lo que no se va a usar. Un asistente interno de atención no necesita recordar la vida personal de los agentes ni de los clientes.

La privacidad a fondo (bases legales, derechos de las personas, evaluaciones de impacto) está en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html). La memoria del lado del chatbot de cara al cliente, con su sesión y lo que nunca debe recordar, está en [Chatbots empresariales](https://aaramirez.github.io/chatbots-empresariales/temario.html).

> **Un caso real.** Un equipo de atención de una empresa de servicios de la región activó la memoria de largo plazo de su asistente interno sin una política de escritura: el modelo guardaba todo lo que le parecía importante. A las pocas semanas, el asistente empezó a saludar a un cliente con «veo que la última vez estaba molesto por su situación económica», una inferencia que el modelo había anotado de una conversación anterior y que nadie había revisado. El cliente se quejó con razón. La corrección fue doble: una política que descarta las inferencias sobre personas y los temas sensibles antes de escribir, y la vista «lo que recuerdo» para que los agentes vean y borren. La lección: el modelo puede proponer recuerdos, pero la decisión de guardarlos es del código y de una regla escrita.

> **En la práctica.** **El asistente, versión 0.5.** Lucía y Mateo agregaron las cuatro capas: la de trabajo en el proceso, la de sesión en el almacén clave-valor con un resumen cada ocho turnos, la de largo plazo en PostgreSQL con pgvector y la de equipo con permisos por rol. Los recuerdos candidatos salen del modelo con esquema y pasan por una política que descarta lo sensible, lo efímero y lo inferido. El contexto se arma con un presupuesto fijo por pieza y un registro de qué entró en cada turno. Los conflictos se resuelven con las cinco reglas y nada se sobrescribe. La queja del técnico desapareció: «visitas en la tarde» quedó como hecho de la cuenta, visible para quien atiende la orden 4471.

## La idea clave

Memoria por capas con políticas explícitas. El modelo no recuerda nada: la aplicación guarda, elige y reenvía. Cuatro capas (de trabajo, de sesión, de largo plazo y de equipo), cada una con lo que guarda, cuánto dura y quién la ve. El modelo propone los recuerdos y el código decide con una política. Lo que una persona no puede ver no entra al contexto. Cada turno arma su contexto con un presupuesto. Y los conflictos se resuelven con reglas, nunca al azar.

## Pruébate

### Pruébate

- **Si la API del modelo no guarda estado, ¿cómo «recuerda» un chat lo dicho tres mensajes atrás?**
  Respuesta: La aplicación vuelve a enviar los mensajes anteriores en cada llamada. El modelo los lee otra vez; no los recuerda.
- **¿En qué capa va «Carmen prefiere visitas en la tarde» y en cuál «el saldo de Carmen es US$ 35,00»?**
  Respuesta: La preferencia va en la memoria de largo plazo, como hecho de la cuenta. El saldo no va en la memoria: vive en facturación, que es la fuente de verdad, y se consulta cada vez.
- **El modelo propone guardar «el cliente parece tener problemas económicos». ¿Qué hace la política de memoria?**
  Respuesta: Lo descarta: es una inferencia sobre la persona, no algo que dijo, y además toca un tema sensible.
- **¿Por qué el filtro de permisos se aplica antes de armar el contexto y no se confía en una instrucción al modelo?**
  Respuesta: Porque lo que entra al contexto el modelo lo puede repetir; ninguna instrucción lo garantiza. El modelo no es una frontera de seguridad.
- **El contexto no cabe en el presupuesto. Nombra dos cosas que se recortan y una que nunca se recorta.**
  Respuesta: Se recortan los turnos más viejos (ya están en el resumen), los recuerdos de menor puntaje o los documentos menos relevantes. Nunca se recortan las instrucciones ni la pregunta.
- **Una persona pide que se olvide algo. ¿Qué hay que borrar además del recuerdo?**
  Respuesta: Su embedding, los resúmenes que lo mencionan y las copias en cachés; lo que la ley obliga a conservar en la auditoría se enmascara.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la búsqueda por similitud del coseno y por qué se usa para recuperar recuerdos parecidos a un mensaje?
   Pista: el capítulo 8 la usa; busca «cosine similarity embeddings».
2. ¿Qué es una base de datos bitemporal y en qué se diferencian el tiempo de validez y el tiempo de transacción?
3. ¿Qué es la seguridad a nivel de fila (*row-level security*) en PostgreSQL y cómo se escribe una política?
   Pista: mira «CREATE POLICY» en la documentación oficial.
4. ¿Qué problema describe el estudio «Lost in the Middle» sobre dónde ubicar la información dentro de un contexto largo?
5. ¿Cómo se borra un dato de un respaldo de base de datos cuando una persona ejerce su derecho a la supresión?

## Para saber más

### Para saber más

- [Documentación de la API de Ollama: el chat y la lista de mensajes](https://docs.ollama.com/api) · referencia, en inglés
- [pgvector: búsqueda vectorial en PostgreSQL](https://github.com/pgvector/pgvector) · repositorio oficial, en inglés
- [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html) · curso del sitio
