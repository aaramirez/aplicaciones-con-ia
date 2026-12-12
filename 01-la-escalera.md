---
titulo: "La escalera de la IA en una empresa"
curso: "Aplicaciones con IA"
posicion: "Capítulo 01 de 20"
url: https://aaramirez.github.io/aplicaciones-con-ia/01-la-escalera.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La escalera de la IA en una empresa

*Una demostración con un modelo de lenguaje se arma en una tarde; un producto que la empresa usa todos los días, no. Este capítulo presenta la escalera de cinco niveles vista desde la arquitectura: qué piezas de software agrega cada nivel, qué datos y controles pide antes de empezar y cómo un mismo asistente de atención la sube a lo largo del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aplicaciones-con-ia/01-la-escalera.html.

## Por qué un camino por niveles y no un gran proyecto

Un viernes por la tarde, alguien del equipo de sistemas conecta un modelo de lenguaje a un documento de tarifas y le pregunta cuánto cuesta una reconexión. La respuesta es correcta, bien escrita y llega en dos segundos. El lunes, la gerencia pide «lo mismo, pero que atienda a todos los clientes, que conozca sus facturas y que haga los reembolsos». Esa frase junta, sin saberlo, cuatro sistemas distintos, y cada uno tiene sus propias formas de fallar.

> **Imagínalo así.** Construir una casa no empieza por el techo. Primero van los cimientos, después las paredes, después la instalación eléctrica y al final el techo. Un arquitecto puede dibujar la casa completa el primer día, pero el maestro de obras la levanta por pisos y no pone el siguiente hasta que el anterior aguanta el peso. Si alguien pone el techo sobre paredes sin fraguar, la casa se ve terminada una semana y se cae la siguiente.

Este curso trata de construir productos con un **modelo de lenguaje grande** (*large language model*, LLM): un programa entrenado con enormes cantidades de texto que, dada una entrada, produce la continuación más plausible. Lo usas por una **API** (*Application Programming Interface*, interfaz de programación): tu programa le manda un pedido por la red y recibe una respuesta. Llamar a esa API es fácil. Lo difícil es todo lo que va alrededor para que la empresa pueda confiar en el resultado.

Por eso el curso no propone un gran proyecto, sino una **escalera de madurez** (*maturity ladder*) de cinco niveles. Cada nivel agrega una capacidad y un conjunto de piezas de software, y se apoya en las del nivel anterior. La misma escalera, mirada desde el negocio (qué habilita cada nivel, cómo se decide y cómo se mide la adopción), está en [IA en la empresa](https://aaramirez.github.io/adopcion-de-ia/temario.html). Aquí la miramos desde el código: qué componentes construyes en cada peldaño y qué tiene que existir antes de empezar.

Hay tres razones técnicas para subir por niveles:

- **Cada nivel reutiliza las piezas del anterior.** El asistente que reprograma una visita necesita la identidad de quien pide (nivel 2) y la política de visitas recuperada de los documentos (nivel 1). Si esas piezas no existen, se improvisan dentro del prompt.
- **Cada nivel se puede medir por separado.** Un nivel 1 se evalúa con preguntas y respuestas esperadas. Si saltas al nivel 4, cuando el agente falla no sabes si falló la búsqueda, la memoria, la herramienta o el plan.
- **El riesgo crece con cada peldaño.** En el nivel 1 un error es una respuesta equivocada que una persona lee. En el nivel 3 es un cambio en un sistema. Conviene llegar ahí con trazas, evaluación y controles probados en los niveles de abajo.

*Diagrama: **La arquitectura que se acumula.** Se lee de abajo hacia arriba. La franja gris del fondo es la base que comparten todos los niveles: la puerta a los modelos, las trazas, los costos, los secretos y la evaluación. Cada fila de color es un nivel, con los componentes que agrega. Ninguna fila reemplaza a la de abajo: el nivel 3 sigue usando el recuperador del nivel 1 y la identidad del nivel 2. A la derecha, el verbo de cada nivel: responde, recuerda, actúa, persigue y especializa; la base común, mide.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/01-la-escalera.html#01-diagrama-1))

## Nivel 1, generación contextualizada: responder y producir con el conocimiento de la empresa

En el nivel 1 la aplicación **responde y produce contenido con el conocimiento de la empresa**: manuales, políticas, tarifas, tickets resueltos. El modelo no sabe nada de tu empresa: aprendió de textos públicos hasta cierta fecha. Todo lo que necesita saber se lo das tú, en cada llamada, dentro del **contexto** (*context*): el texto que el modelo lee antes de responder.

> **Imagínalo así.** Un traductor experto que llega a una empresa nueva sabe el idioma, pero no sabe cómo se llaman los productos ni qué dice el contrato. Si le das el glosario y el documento, traduce perfecto. Si no se lo das, traduce con lo que se imagina, y lo hace con la misma seguridad.

Las piezas de software del nivel 1 son pocas y muy concretas:

- **La puerta a los modelos** (*model gateway*): un módulo propio por el que pasan todas las llamadas. Guarda las claves, elige el modelo, aplica límites de gasto y registra cada llamada. Es lo primero que se construye y lo usan los cinco niveles.
- **Las plantillas de instrucciones** (*prompt templates*): el texto fijo que le dice al modelo su rol, su tarea y su formato, con variables que el código llena. Se versionan como código.
- **El recuperador** (*retriever*): busca en los documentos los fragmentos que responden la pregunta. Detrás suele haber un **índice vectorial** (*vector index*), donde cada fragmento está guardado como un **embedding** (vector de significado): una lista de números que permite buscar por parecido de significado y no solo por palabras exactas. La técnica completa se llama **RAG** (*Retrieval-Augmented Generation*, generación aumentada con recuperación).
- **El validador de salida**: comprueba que la respuesta tenga el formato pedido, por ejemplo un JSON con los campos `respuesta` y `fuentes`, antes de mostrarla.

También es nivel 1 lo **multimodal** (*multimodal*): leer un PDF escaneado, la foto de la etiqueta de un equipo o el audio de una llamada, y convertirlo en texto o en datos.

En código, el nivel 1 es una función que arma un pedido y valida lo que vuelve. Más o menos así (es un esbozo; los capítulos 3 a 5 lo construyen de verdad):

```
def responder(pregunta: str) -> Respuesta:
    fragmentos = recuperador.buscar(pregunta, k=4)
    mensajes = plantilla("respuesta-agente@v1", pregunta=pregunta, fragmentos=fragmentos)
    salida = puerta.llamar(modelo="pequeno", mensajes=mensajes, temperatura=0)
    return validar(salida, esquema=Respuesta)  # respuesta + fuentes, o "no lo sé"
```

### Práctica (en la terminal): El modelo no sabe nada de tu empresa

Vas a hacerle la misma pregunta a un modelo local dos veces: primero sola y después con un párrafo de contexto. Necesitas Ollama con un modelo pequeño descargado (la práctica de la sección «La lista de preparación» lo instala; si ya lo tienes, sigue).

```
ollama run llama3.2:3b "¿Cuánto cobra la empresa por reconectar el servicio después de un corte por falta de pago?"
ollama run llama3.2:3b "Contexto: Política de reconexión vigente desde 2026: el cargo por reconexión es de US$ 5,00 y se suma a la factura vencida. Pregunta: ¿Cuánto cobra la empresa por reconectar el servicio después de un corte por falta de pago? Responde solo con el contexto y cita la política."
```

1. Ejecuta la primera línea y lee la respuesta completa. Anota si da un monto y de dónde dice que lo saca.
2. Ejecuta la segunda línea y compara. Anota si cita la política y si agrega algo que no está en el contexto.
3. Repite la primera línea dos veces más y mira si el monto cambia.

**Qué observar:** sin contexto, el modelo responde algo genérico o inventa un monto con total seguridad, y puede cambiar de una vez a otra. Con el párrafo de contexto, responde US$ 5,00 y lo atribuye a la política. Eso es el nivel 1 en miniatura: el conocimiento lo pone la aplicación, no el modelo. Cualquier modelo pequeño sirve (`qwen2.5:3b`, por ejemplo); las palabras exactas cambian de un modelo a otro.

## Nivel 2, interacciones personalizadas: asistentes que recuerdan y se adaptan a cada rol

En el nivel 2 la aplicación **sabe con quién habla**: conoce su rol, sus permisos y su historia, recuerda lo que importa y lo atiende por el canal que use.

> **Imagínalo así.** El mesero de tu restaurante de siempre te saluda por tu nombre, sabe que no comes picante y te pregunta si quieres «lo de siempre». No es más inteligente que un mesero nuevo: tiene memoria y sabe quién eres. Y si un día llamas para pedir a domicilio, te reconoce igual.

El salto técnico es que el contexto ya no es igual para todos. Cada turno, la aplicación arma un contexto distinto según quién pregunta. Las piezas nuevas:

- **Identidad y permisos.** La persona entra con la cuenta de la empresa por **inicio de sesión único** (*single sign-on*, SSO), y la aplicación aplica un **control de acceso basado en roles** (*Role-Based Access Control*, RBAC). Un agente de atención ve la ficha del cliente que atiende; un técnico, las órdenes de su zona. El recuperador del nivel 1 filtra por esos mismos permisos.
- **El almacén de sesión y de memoria.** La conversación en curso vive en un almacén de sesión; lo que conviene recordar más allá de la conversación (una preferencia, un pendiente) va a un almacén de memoria con reglas de retención y de borrado.
- **Los adaptadores de canal** (*channel adapters*): traducen la misma respuesta a la web, al chat interno, al correo o a la mensajería. El chatbot de cara al cliente, con WhatsApp y el traspaso a una persona, es tema de [Chatbots empresariales](https://aaramirez.github.io/chatbots-empresariales/temario.html).

En código, la firma de la función cambia: ya no recibe solo la pregunta, sino también quién la hace.

```
def responder(pregunta: str, usuario: Usuario, sesion: Sesion) -> Respuesta:
    perfil = identidad.perfil(usuario)            # rol y permisos
    recuerdos = memoria.leer(usuario, sesion)     # lo que importa de antes
    fragmentos = recuperador.buscar(pregunta, k=4, permisos=perfil.permisos)
    ...
```

## Nivel 3, automatizaciones con herramientas: leer, decidir y actuar con supervisión

En el nivel 3 la aplicación **deja de solo hablar y empieza a actuar**: consulta una factura, reprograma una visita, prepara un reembolso. El modelo nunca toca un sistema. Lo que hace es proponer, en un formato estructurado, qué función llamar y con qué datos. A eso se le llama **llamada a herramientas** (*tool calling*). Tu código decide si la ejecuta.

> **Imagínalo así.** En un quirófano, la instrumentista no opera, pero sabe qué va a necesitar el cirujano y se lo prepara. El cirujano pide «bisturí del 10» y ella se lo pasa; nadie toma un instrumento por su cuenta. Y antes de cerrar, alguien cuenta las gasas en voz alta: hay un protocolo para que nada salga mal sin que se note.

Las piezas nuevas del nivel 3:

- **El registro de herramientas** (*tool registry*): la lista de funciones que el modelo puede pedir, cada una con su nombre, su descripción, su esquema de entrada, su nivel de riesgo y su dueño. Muchas se publican con el **MCP** (*Model Context Protocol*, protocolo de contexto de modelos), un estándar abierto para conectar modelos con sistemas.
- **El motor de políticas** (*policy engine*): decide, con reglas escritas en código, si una acción se ejecuta sola, pide aprobación o se rechaza. OPA y Cedar son ejemplos del mercado.
- **La cola de aprobaciones**: donde esperan las acciones que una persona debe confirmar. Es el **humano en el bucle** (*human in the loop*).
- **El orquestador** (*orchestrator*): encadena los pasos de una tarea, reintenta los que fallan y deshace lo hecho si algo sale mal a mitad de camino. Temporal, las funciones durables de los proveedores de nube y n8n son ejemplos del mercado.

Para que una acción no se aplique dos veces por un reintento, cada llamada lleva una **clave de idempotencia** (*idempotency key*); y cada acción deja su huella en un **registro de auditoría** (*audit log*). El capítulo 11 lo construye.

## Niveles 4 y 5: agentes con objetivos y modelos ajustados

Hasta el nivel 3, una persona pide cada acción. En el nivel 4 la persona da un **objetivo** y la aplicación decide los pasos. Un **agente** (*AI agent*) es un programa que, con un modelo, planifica, usa las herramientas del nivel 3, mira el resultado, corrige el plan y sigue hasta terminar o hasta que un límite lo detiene. Las piezas nuevas son un **planificador** que produce planes como datos con esquema, una fuente de **eventos** (*events*) que despierta al agente (un ticket nuevo, una alarma), **presupuestos** de pasos, dinero y tiempo, un revisor y un **interruptor de parada** (*kill switch*). Cómo se gobierna un agente por dentro (su bucle, sus reglas y sus validadores) es el tema de [Cómo construir un arnés](https://aaramirez.github.io/arneses/temario.html); aquí el agente es un cliente más de lo que construiste en los niveles 1 a 3.

En el nivel 5 cambia el modelo mismo. El **ajuste fino** (*fine-tuning*) sigue entrenando un modelo existente con miles de ejemplos propios para que aprenda un formato, un tono o una tarea. Pide piezas que nada tienen que ver con las anteriores: un **conjunto dorado** (*golden set*) de ejemplos con su respuesta correcta, un registro de modelos con versiones y un **enrutador** (*router*) que manda cada pedido al modelo más pequeño que alcanza la calidad. Cómo se entrena un modelo por dentro está en [Modelos de IA](https://aaramirez.github.io/modelos-de-ia/temario.html).

Los dos niveles altos son los que más se piden y los que menos se necesitan al principio. El laboratorio siguiente pone doce casos reales de distintas áreas frente a la escalera.

> **Laboratorio interactivo: Doce casos en la escalera**
>
> Doce casos de distintas áreas de una empresa de servicios. Elige el nivel de cada uno (N1 a N5) y mira, abajo, qué componentes de la arquitectura se encienden con lo que elegiste. Pulsa «Revisar» para ver el nivel correcto de cada caso y qué pide de datos, herramientas y control.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-con-ia/01-la-escalera.html#01-lab-1

## La lista de preparación: problema, datos, cumplimiento, plataforma y equipo

Antes de escribir una línea de código conviene revisar una **lista de preparación** (*readiness checklist*). No es burocracia: cada punto que falta se convierte, más adelante, en un problema técnico que nadie puede arreglar con un mejor prompt.

> **Imagínalo así.** Un piloto revisa la lista antes de despegar aunque haya volado mil veces: combustible, flaps, instrumentos, permiso de la torre. No lo hace porque dude de su habilidad, sino porque un olvido que en tierra se arregla en un minuto, en el aire no tiene arreglo.

La lista tiene cinco grupos:

1. **Problema.** Un problema escrito con una métrica y una **línea base** (*baseline*), la medición de cómo se hace hoy. «Que los agentes respondan más rápido las preguntas de tarifas» no alcanza; «bajar de 4 a 2 minutos el tiempo medio de las consultas de tarifas, medido en el sistema de tickets» sí.
2. **Datos.** Documentos con dueño, fecha y permisos para el nivel 1; perfiles y roles en los sistemas para el nivel 2; **APIs** documentadas con un ambiente de pruebas para el nivel 3; eventos para el nivel 4; ejemplos etiquetados para el nivel 5.
3. **Cumplimiento.** Una regla clara sobre los **datos personales** (*personally identifiable information*, PII): cuáles pueden salir hacia un proveedor de modelos, cuáles se enmascaran antes y cuáles nunca salen. Sin esa regla, el primer piloto se detiene en la revisión legal.
4. **Plataforma.** Qué proveedor o modelo se usa, dónde viven las claves, qué base vectorial, cómo se registran las trazas y los costos, y cómo se evalúa. Es la base gris de la figura del principio.
5. **Equipo.** Un dueño de producto y un experto del área como mínimo, más un ingeniero que construya la plataforma. El nivel 3 suma a alguien de integración, y el nivel 5, a alguien de datos y aprendizaje automático.

### Práctica (en la terminal): Tu plataforma mínima: un modelo local

Todas las prácticas del curso usan Ollama, un programa gratuito y sin cuenta que corre modelos abiertos en tu computadora y los expone con una API compatible con la de OpenAI en `http://localhost:11434`. Vas a instalarlo, descargar un modelo pequeño y comprobar que la API responde. El modelo pesa unos 2 GB.

```
# Windows (PowerShell)
irm https://ollama.com/install.ps1 | iex
ollama pull llama3.2:3b
ollama list
curl.exe -s http://localhost:11434/api/tags
curl.exe -s http://localhost:11434/v1/models

# macOS y Linux
curl -fsSL https://ollama.com/install.sh | sh
ollama pull llama3.2:3b
ollama list
curl -s http://localhost:11434/api/tags
curl -s http://localhost:11434/v1/models
```

1. Instala Ollama con la primera línea (o descarga el instalador desde [ollama.com/download](https://ollama.com/download)) y abre una terminal nueva.
2. Descarga el modelo y lista los modelos instalados. Anota el tamaño que muestra `ollama list`.
3. Consulta las dos rutas de la API. La primera es la API propia de Ollama; la segunda imita la de OpenAI.

**Qué observar:** las dos rutas devuelven un JSON con el modelo que descargaste: la misma información en dos formatos. La segunda es la que usa el curso, porque el mismo código sirve para un proveedor comercial cambiando solo la dirección y la clave. Si tu computadora es lenta, prueba `qwen2.5:1.5b`; cualquier modelo pequeño sirve. Un proveedor comercial (OpenAI, Anthropic, Google y otros) es una alternativa, no un requisito.

El laboratorio convierte la lista en un tablero: marcas lo que tiene una organización y ves hasta qué nivel puede llegar hoy y qué le falta para el siguiente.

> **Laboratorio interactivo: La lista de preparación**
>
> Marca lo que ya tiene una organización, o carga uno de los perfiles de ejemplo. Las barras muestran cuánto está listo para cada nivel y la lectura dice qué nivel se puede abordar primero y qué falta para subir.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-con-ia/01-la-escalera.html#01-lab-2

## Qué pide cada nivel de datos, herramientas y control

Cada peldaño suma exigencias a las anteriores; ninguna desaparece al subir. La tabla junta lo que necesitas construir o tener, nivel por nivel. La estrategia de adopción, los KPIs de negocio y el plan de la empresa para recorrer la escalera están en [IA en la empresa](https://aaramirez.github.io/adopcion-de-ia/temario.html); aquí está lo técnico.

| Nivel | Datos | Herramientas y piezas | Control | Capítulos |
|---|---|---|---|---|
| 1 · Generación contextualizada | Documentos con dueño, fecha, sensibilidad y permisos | Puerta a los modelos, plantillas versionadas, recuperador e índice vectorial, validador de esquemas | Citar o abstenerse, filtro de datos personales, evaluación de fidelidad | 3, 4, 5 y 8 |
| 2 · Interacciones personalizadas | Perfiles, roles, historial con retención | SSO y RBAC, almacén de sesión y memoria, adaptadores de canal | Memoria acotada y visible, consentimiento, permisos heredados | 6, 7 |
| 3 · Automatizaciones con herramientas | APIs documentadas, datos de prueba, ambiente aislado | Registro de herramientas, servidores MCP, motor de políticas, cola de aprobaciones, orquestador | Simulación, aprobación humana, idempotencia, auditoría | 9 a 12 |
| 4 · Agentes con objetivos | Eventos en tiempo real, relaciones entre entidades | Planificador, revisor, bus de eventos | Presupuestos, puntos de control, interruptor de parada, trazas completas | 13 |
| 5 · Modelos ajustados | Ejemplos etiquetados con consentimiento, conjunto dorado | Infraestructura de entrenamiento, registro de modelos, enrutador | Evaluación contra el modelo base, respaldo y vuelta atrás | 14 |

Una aclaración sobre el RAG: es una técnica del nivel 1, pero su versión completa (capítulo 8) llega en la parte del nivel 2, porque en producción el recuperador filtra por los permisos de quien pregunta. Mientras tanto, el nivel 1 empieza con un contexto armado a mano, como en la práctica de la sección del nivel 1.

Debajo de todas las filas va la base común: trazas de cada llamada, costo por pedido, evaluación automática y manejo de secretos. Los capítulos 15 a 20 la cubren, pero no se construye al final: empieza el primer día, con la primera llamada al modelo.

*Diagrama: **Una petición de nivel 3 que usa los niveles de abajo.** Los participantes están arriba y el tiempo corre hacia abajo; cada flecha lleva el color del nivel que la hace posible. ① El agente de atención escribe «reprograma la visita de la orden 4471 para el jueves en la tarde»; ② la aplicación consulta la identidad y los permisos (nivel 2); ③ el recuperador trae la política de visitas (nivel 1); ④ la puerta a los modelos manda el contexto al modelo; ⑤ el modelo propone la herramienta `reprogramar_visita` con sus datos (nivel 3); ⑥ el motor de políticas pide aprobación; ⑦ la supervisora aprueba; ⑧ el sistema de órdenes ejecuta con una clave de idempotencia y todo queda en la traza. A la derecha, las fases: entender, decidir, aprobar y ejecutar.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/01-la-escalera.html#01-diagrama-2))

## El asistente de atención que sube de nivel en todo el curso

Para que cada pieza tenga un ejemplo concreto, el curso construye una sola aplicación de principio a fin. La empresa es la misma de [IA en la empresa](https://aaramirez.github.io/adopcion-de-ia/temario.html): una **empresa de servicios ficticia** que vende un servicio por suscripción a hogares y pequeños negocios, lo instala, lo mantiene y lo cobra cada mes. Tiene 800 empleados, 150.000 clientes activos, 90 agentes de atención que reciben unos 40.000 contactos al mes y 120 técnicos que hacen unas 9.000 visitas. Sus sistemas son el **CRM** (*Customer Relationship Management*, gestión de la relación con clientes), el sistema de tickets, el de órdenes de trabajo, el de facturación y unas carpetas compartidas con manuales y políticas. Todos los datos son inventados.

Allá, la directora de operaciones es la patrocinadora y decidió subir la escalera en orden. Aquí conocemos al equipo que lo construye: **Lucía**, la líder técnica del pequeño equipo de producto de IA, y **Mateo**, el desarrollador que escribe el servicio. Su usuaria principal es la jefa del equipo de reclamos, con diez agentes que serán los primeros en usarlo.

La aplicación se llama, sin mucha imaginación, **el asistente de atención**. Es un servicio con una API REST (`POST /v1/consultas`) que se muestra como un panel al costado de la pantalla de tickets. Empieza respondiendo preguntas de los agentes con los manuales y termina actuando con aprobación. Los datos de ejemplo se repiten en todo el curso:

| Dato de ejemplo | Valor |
|---|---|
| Clienta | Carmen Rojas, cuenta 20417, plan Hogar 200 a US$ 30,00 al mes |
| Factura | F-88213, de octubre, por US$ 30,00, vencida |
| Cargo de reconexión | US$ 5,00, según la política de reconexión vigente desde 2026 |
| Ticket | T-55190: Carmen reclama un cobro duplicado de US$ 30,00 |
| Orden de trabajo | 4471: visita técnica que Carmen quiere mover al jueves en la tarde |
| Regla de reembolsos | hasta US$ 10,00 pasa sola; más, con aprobación de una supervisora |

*Diagrama: **La ruta del curso.** Cada franja de color es un nivel de la escalera, con los capítulos que lo construyen y la versión del asistente de atención que sale de ellos: de la v0.1, que llama al modelo, a la v1.0, que atiende una avería masiva con un agente. La franja de arriba es el mapa (capítulos 1 y 2) y la de abajo, la calidad y la operación (capítulos 15 a 20), que acompaña a todas. Usa esta figura para saber, en cualquier capítulo, qué pieza del asistente se está construyendo.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/01-la-escalera.html#01-diagrama-3))

> **En la práctica.** **El primer corte del asistente.** La gerencia quería «un asistente que atienda todo». Lucía propuso algo mucho más angosto: un nivel 1 para los diez agentes del equipo de reclamos, solo para las preguntas sobre tarifas, reconexión y cobros, con respuesta citada o «no lo sé». La línea base ya existía en el sistema de tickets: esas consultas tardaban 4 minutos en promedio. La regla para subir al nivel 2 quedó escrita antes de empezar: al menos 80 % de respuestas correctas según la jefa de reclamos en una muestra semanal, y ninguna respuesta sin fuente. Es el patrón de este capítulo hecho plan.

## La idea clave

Empezar angosto, medir y subir de nivel solo cuando el anterior funciona. Cada nivel agrega piezas de software concretas (la puerta a los modelos y el recuperador, la identidad y la memoria, las herramientas y las aprobaciones, el planificador, el enrutador) y se apoya en las de abajo. La base común de trazas, costos y evaluación empieza con la primera llamada.

## Pruébate

### Pruébate

- **¿Qué pieza de software se construye primero y por qué la usan los cinco niveles?**
  Respuesta: La puerta a los modelos: todas las llamadas pasan por ella, y ahí viven las claves, la elección del modelo, los límites de gasto y el registro de cada llamada.
- **¿Qué cambia en la firma de la función `responder` al pasar del nivel 1 al nivel 2?**
  Respuesta: Además de la pregunta, recibe quién pregunta y su sesión; con eso se leen el perfil, los permisos y la memoria, y el recuperador filtra por permisos.
- **En el nivel 3, ¿quién ejecuta la acción en el sistema?**
  Respuesta: El código de la aplicación. El modelo solo propone la llamada a una herramienta con datos estructurados; el motor de políticas decide si se ejecuta, pide aprobación o se rechaza.
- **Un caso clasifica 40.000 contactos al mes con un modelo pequeño entrenado con ejemplos propios. ¿En qué nivel está y qué pieza nueva exige?**
  Respuesta: Nivel 5. Exige ejemplos etiquetados, un conjunto dorado para compararlo contra el modelo base, un registro de modelos y un enrutador con respaldo.
- **¿Por qué un problema sin línea base bloquea el proyecto aunque la tecnología funcione?**
  Respuesta: Porque sin la medición de cómo se hace hoy no hay forma de demostrar la mejora ni de decidir si se sube de nivel: solo queda una impresión.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es pgvector y en qué se diferencia de una base de datos vectorial dedicada?
   Pista: busca «pgvector vs vector database».
2. ¿Qué es SCIM y por qué se usa junto con el inicio de sesión único en las aplicaciones de empresa?
3. ¿Qué es Open Policy Agent y cómo se escribe una regla en su lenguaje Rego?
   Pista: mira los ejemplos de la documentación oficial.
4. ¿Qué significan sufijos como `Q4_K_M` en los modelos que descarga Ollama?
   Pista: busca «GGUF quantization types».
5. ¿Qué es una ejecución durable (*durable execution*) y qué problema resuelve en un flujo de varios pasos?

## Para saber más

### Para saber más

- [Documentación de la API de Ollama](https://docs.ollama.com/api) · referencia, en inglés
- [Model Context Protocol: introducción oficial](https://modelcontextprotocol.io/) · documentación del estándar, en inglés
- [IA en la empresa: la escalera vista desde el negocio](https://aaramirez.github.io/adopcion-de-ia/temario.html) · curso del sitio
