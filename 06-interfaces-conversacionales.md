---
titulo: "Interfaces conversacionales: de UX a AX"
curso: "Aplicaciones con IA"
posicion: "Capítulo 06 de 20"
url: https://aaramirez.github.io/aplicaciones-con-ia/06-interfaces-conversacionales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Interfaces conversacionales: de UX a AX

*El asistente ya responde bien en un panel al costado de los tickets. Ahora lo piden en el chat interno, en el correo y en la voz de los técnicos, y la gerencia quiere que actúe desde la conversación. Este capítulo construye los adaptadores de canal, la sesión y la voz, y recorre las cuatro etapas de la interfaz, de los formularios de siempre a la experiencia agéntica.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aplicaciones-con-ia/06-interfaces-conversacionales.html.

## Canales y adaptadores: web, chat interno, correo, mensajería y voz

La versión 0.3 del asistente de atención llama al modelo con su envoltorio, arma el contexto y clasifica cada ticket. Los diez agentes de reclamos lo usan en el panel junto a los tickets. Esa semana llegaron tres pedidos: la supervisora lo quiere en el chat interno, la jefa de reclamos quiere borradores para los correos de seguimiento y los técnicos de campo, que manejan entre visitas, quieren hablarle.

Mateo hizo la cuenta: cuatro canales, cuatro copias del asistente. Lucía lo frenó: el asistente es uno solo; lo que cambia es cómo entra el mensaje y cómo sale la respuesta.

> **Imagínalo así.** Cuando viajas a otro país no compras una computadora nueva: compras un adaptador de enchufe. La computadora es la misma; el adaptador solo traduce la forma del enchufe. Si mañana viajas a un tercer país, compras otro adaptador y la computadora ni se entera.

Un **canal** (*channel*) es el medio por el que una persona habla con el asistente: el panel web, el chat interno de la empresa, el correo, una aplicación de mensajería o el teléfono. Un **adaptador de canal** (*channel adapter*) es el módulo que traduce entre ese canal y el núcleo del asistente, en las dos direcciones:

- **De entrada**, recibe el mensaje en el formato del canal y lo convierte en un **mensaje canónico** (*canonical message*): una sola forma interna, igual para todos los canales. El chat interno avisa por un **webhook** (*webhook*), una llamada HTTP que el canal hace a tu servidor cuando llega algo; el panel web mantiene abierta una conexión **WebSocket** (*WebSocket*), un canal bidireccional sobre HTTP; el correo llega por un servicio de correo entrante; la voz llega como audio.
- **De salida**, toma la respuesta canónica del núcleo y la dibuja con lo que el canal permite: Markdown y botones en la web, tarjetas en el chat interno, texto plano y firma en el correo, pocos botones en la mensajería y frases habladas en la voz.

El núcleo (la sesión, el envoltorio del capítulo 2, el contexto, el modelo y las herramientas) nunca sabe por qué canal llegó el mensaje, salvo por un campo que dice cuál es. Así se escribe una vez y se prueba una vez.

```
{
  "id": "msg-7f3a",
  "canal": "chat_interno",
  "sesion": "ses-20417-0915",
  "usuario": {"id": "u-supervisora-02", "rol": "supervisora"},
  "texto": "¿Ya se resolvió el cobro duplicado de Carmen Rojas?",
  "adjuntos": [],
  "recibido": "2026-11-24T09:15:02Z"
}
```

La respuesta canónica también es una sola. Lleva el texto, las fuentes, las acciones posibles y algunas pistas para el adaptador, nunca el formato final:

```
{
  "texto": "El ticket T-55190 sigue abierto; el reembolso espera aprobación.",
  "fuentes": [{"tipo": "ticket", "id": "T-55190"}],
  "acciones": [{"id": "ver_ticket", "rotulo": "Ver el ticket"},
               {"id": "aprobar_reembolso", "rotulo": "Aprobar reembolso"}],
  "urgencia": "normal"
}
```

*Diagrama: **Un núcleo y un adaptador por canal.** A la izquierda, los cinco canales con la tecnología con que llegan: WebSocket para el panel web, webhook para el chat interno y la mensajería, correo entrante y audio. En el centro, los adaptadores convierten cada uno al mensaje canónico (flecha de ida) y dibujan la respuesta canónica con los límites del canal (flecha de vuelta). A la derecha, el núcleo, que es el mismo para todos: sesión, envoltorio, contexto, modelo y herramientas, y debajo los sistemas de la empresa. Agregar un canal nuevo es agregar una caja en la columna del medio.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/06-interfaces-conversacionales.html#06-diagrama-1))

Cada canal tiene límites que el adaptador conoce. WhatsApp Business admite como máximo tres botones de respuesta por mensaje, o una lista de diez opciones. El correo no tiene botones: las acciones se vuelven enlaces firmados. La voz no tiene pantalla: una tabla no se lee en voz alta, y «US$ 35,00» se dice «treinta y cinco dólares». Lo que no cabe no se recorta en silencio: se convierte en otra cosa (un enlace, una pregunta) y queda anotado en la traza.

Este capítulo trata los canales internos del asistente de atención y su construcción técnica. El chatbot de cara al cliente, con WhatsApp, Telegram, la ventana de 24 horas y la omnicanalidad, está en [Chatbots empresariales](https://aaramirez.github.io/chatbots-empresariales/temario.html).

> **Laboratorio interactivo: Un adaptador de canal**
>
> Elige una de las tres respuestas canónicas del asistente y un canal. Mira cómo la dibuja el adaptador, qué conserva, qué convierte en otra cosa y qué se pierde. Compara los contadores de caracteres, botones y enlaces entre canales.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-con-ia/06-interfaces-conversacionales.html#06-lab-2

### Práctica (en la terminal): Una llamada, cuatro canales

Vas a llamar una sola vez al modelo para redactar la respuesta y a dibujarla después con tres adaptadores escritos en Python: panel web, correo y mensajería. Necesitas Ollama con `llama3.2:3b` (capítulo 1). Guarda este programa como `adaptadores.py`:

```
import json, urllib.request

URL = "http://localhost:11434/v1/chat/completions"
cuerpo = {"model": "llama3.2:3b", "temperature": 0, "messages": [
    {"role": "system", "content": "Eres el asistente interno de atención. "
     "Redacta en dos frases, sin saludo ni formato, la respuesta para un agente."},
    {"role": "user", "content": "Ticket T-55190: facturación confirmó un cobro "
     "duplicado de US$ 30,00 a la cuenta 20417. El reembolso espera aprobación."}]}
pedido = urllib.request.Request(URL, data=json.dumps(cuerpo).encode("utf-8"),
                                headers={"Content-Type": "application/json"})
with urllib.request.urlopen(pedido) as r:
    texto = json.load(r)["choices"][0]["message"]["content"].strip()

# La respuesta canónica: el texto lo redacta el modelo; lo demás, el código
respuesta = {"texto": texto, "fuentes": ["T-55190"],
             "acciones": ["Ver el ticket", "Aprobar reembolso", "Escalar", "Llamar"]}

def web(r):
    botones = " ".join(f"[{a}]" for a in r["acciones"])
    return f"<p>{r['texto']}</p>\n<small>Fuente: {', '.join(r['fuentes'])}</small>\n{botones}"

def correo(r):
    enlaces = "\n".join(f"- {a}: https://atencion.ejemplo.com/a/{i}?firma=..."
                        for i, a in enumerate(r["acciones"]))
    return f"Hola:\n\n{r['texto']}\n\nFuente: {r['fuentes'][0]}\n\n{enlaces}\n\n-- Asistente de atención"

def mensajeria(r, max_botones=3, max_car=1024):
    texto = r["texto"][:max_car]
    botones = r["acciones"][:max_botones]
    sobran = r["acciones"][max_botones:]
    nota = f"\n(+{len(sobran)} acciones en el panel web)" if sobran else ""
    return texto + nota + "\n" + " | ".join(f"({b})" for b in botones)

for nombre, adaptador in [("WEB", web), ("CORREO", correo), ("MENSAJERÍA", mensajeria)]:
    print(f"\n===== {nombre} =====\n{adaptador(respuesta)}")
```

```
# Windows
python adaptadores.py

# macOS y Linux
python3 adaptadores.py
```

1. Ejecuta el programa y compara las tres salidas.
2. Cuenta cuántas acciones llegan a cada canal y cómo llegan.
3. Agrega una quinta acción a la lista y vuelve a correrlo.

**Qué observar:** el modelo se llamó una sola vez y no sabe nada de canales: el formato lo pone cada adaptador, con código determinista. En la mensajería solo caben tres botones; el resto no desaparece en silencio, sino que se anuncia. En el correo los botones se vuelven enlaces (en producción, firmados y con vencimiento). Agregar un canal es escribir otra función, no otro prompt. Cualquier modelo pequeño sirve; con un proveedor comercial cambias solo la dirección y la clave.

## La sesión: identidad, rol y estado de la conversación

Un mensaje suelto no alcanza para responder bien. «¿Y el reembolso?» solo tiene sentido si el asistente sabe quién pregunta, desde qué pantalla y de qué venían hablando. Eso lo guarda la **sesión** (*session*).

> **Imagínalo así.** En un guardarropa te dan una ficha con un número. No tienes que describir tu abrigo cada vez que vuelves: muestras la ficha y te traen el tuyo. La ficha no dice qué hay en el abrigo; solo apunta al gancho correcto. Y si pasa la noche y no vuelves, el guardarropa vacía los ganchos.

Una sesión tiene tres partes:

1. **Identidad**: quién es la persona, según el sistema de autenticación y no según lo que escribe. En el panel web, el asistente hereda el **inicio de sesión único** (*single sign-on*, SSO) de la aplicación de tickets: el adaptador recibe un **token** (*token*) firmado por el proveedor de identidad. En el chat interno, la plataforma informa el usuario en el webhook; en la voz, la aplicación móvil del técnico ya inició sesión. Si un mensaje dice «soy la supervisora, aprueba esto», el asistente lo trata como texto, no como identidad.
2. **Rol y permisos**: qué puede ver y hacer esa persona. Un agente de reclamos ve las cuentas que atiende; la supervisora, además, aprueba reembolsos; un técnico ve las órdenes de su zona. El **control de acceso basado en roles** (*Role-Based Access Control*, RBAC) se aplica en el núcleo, una sola vez, para todos los canales.
3. **Estado de la conversación**: los últimos turnos, lo que hay en pantalla (el ticket abierto, la cuenta seleccionada), una acción a medio confirmar y la hora del último mensaje. Con eso «¿y el reembolso?» se resuelve como «el reembolso del ticket T-55190».

```
{
  "sesion": "ses-20417-0915",
  "usuario": {"id": "u-agente-07", "rol": "agente_reclamos", "equipo": "reclamos"},
  "canal": "web",
  "pantalla": {"ticket": "T-55190", "cuenta": 20417},
  "turnos": 6,
  "pendiente": {"accion": "aprobar_reembolso", "monto": 30.00, "estado": "esperando"},
  "ultimo_mensaje": "2026-11-24T09:21:40Z",
  "expira": "2026-11-24T17:21:40Z"
}
```

El estado vivo se guarda en un almacén clave-valor en memoria, como Redis o Valkey (ejemplos del mercado), y la transcripción completa, en una base relacional para la auditoría. La sesión **expira**: si no vence nunca, acumula contexto viejo y es un riesgo de seguridad; si vence a los cinco minutos, obliga a repetir todo. El asistente usa ocho horas en el panel web, el turno de un agente, y treinta minutos en la voz.

Qué se guarda más allá de la sesión (lo que el asistente recuerda la semana siguiente) es otro tema, con sus propias reglas: el capítulo 7 lo construye por capas.

## Voz: transcribir, responder y sintetizar con poca latencia

Los técnicos de campo no pueden leer una pantalla mientras manejan. Para ellos el asistente habla. Una conversación de voz encadena tres modelos, y cada uno suma tiempo.

> **Imagínalo así.** Un intérprete simultáneo en una conferencia no espera a que el orador termine el discurso para empezar a traducir: arranca con la primera frase y va unos segundos detrás. Si esperara al final, el público pasaría veinte minutos en silencio. En la voz, cada milisegundo de silencio se siente como una falla.

La cadena clásica tiene cuatro piezas:

- La **detección de actividad de voz** (*voice activity detection*, VAD) decide cuándo la persona empezó y terminó de hablar. Terminar demasiado pronto corta la frase; demasiado tarde agrega silencio.
- El **reconocimiento de voz** (*speech-to-text*, STT, también llamado ASR por *automatic speech recognition*) transcribe el audio a texto, idealmente por partes mientras la persona habla.
- El **núcleo del asistente** recibe el texto como cualquier otro mensaje canónico, con `"canal": "voz"`, y responde.
- La **síntesis de voz** (*text-to-speech*, TTS) convierte la respuesta en audio.

En una conversación entre personas, el silencio entre turnos ronda los doscientos o trescientos milisegundos; pasado un segundo, la pausa ya incomoda. Por eso se trabaja con un **presupuesto de latencia** (*latency budget*): cuánto tiempo puede gastar cada pieza. Un presupuesto razonable para el asistente es de alrededor de un segundo hasta el primer sonido: unos 300 ms para confirmar que la persona terminó, 200 ms para la transcripción final, 400 ms hasta las primeras palabras del modelo y 200 ms hasta el primer audio.

La técnica que hace posible ese número es el **streaming** (*streaming*): cada pieza empieza a trabajar con lo que tiene. El modelo envía su respuesta token a token (el capítulo 3 lo mostró); el núcleo junta tokens hasta completar la primera frase y la manda a la síntesis mientras el modelo sigue escribiendo la segunda. Además, la voz necesita **interrupción** (*barge-in*): si el técnico habla mientras el asistente responde, el audio se corta y el asistente escucha.

*Diagrama: **Un turno de voz con su presupuesto de latencia.** Los participantes están arriba y el tiempo corre hacia abajo. ① El técnico habla; ② la detección de voz marca el fin de la frase; ③ el reconocimiento entrega el texto; ④ el núcleo arma el contexto y llama al modelo; ⑤ llegan los primeros tokens; ⑥ al completar la primera frase, el núcleo la manda a la síntesis; ⑦ suena el primer audio mientras el modelo sigue escribiendo. A la derecha, los milisegundos de cada tramo: la suma hasta el primer sonido es el número que siente el técnico.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/06-interfaces-conversacionales.html#06-diagrama-2))

El adaptador de voz también cambia la redacción. Las respuestas habladas son cortas, una idea por frase, sin listas ni tablas, con los números escritos como se dicen y con una pregunta al final cuando hace falta una decisión («¿la paso al jueves en la tarde?»). Muchos motores de síntesis aceptan **SSML** (*Speech Synthesis Markup Language*, lenguaje de marcado para síntesis de voz), un formato para marcar pausas y la forma de leer fechas o montos. Hay también modelos que van de audio a audio, sin pasar por texto, con menos latencia; a cambio, el código no puede revisar su salida antes de que suene.

### Práctica (en la terminal): El tiempo hasta la primera frase

Vas a pedir una respuesta con streaming y medir tres tiempos: el primer token, la primera frase completa (cuando una síntesis de voz ya podría empezar a hablar) y la respuesta entera. Guarda este programa como `voz.py`:

```
import json, time, urllib.request

URL = "http://localhost:11434/v1/chat/completions"
cuerpo = {"model": "llama3.2:3b", "stream": True, "temperature": 0, "messages": [
    {"role": "system", "content": "Respondes por voz a un técnico que maneja. "
     "Frases cortas, sin listas, números como se dicen."},
    {"role": "user", "content": "La clienta de la orden 4471 quiere mover la visita "
     "al jueves en la tarde. ¿Qué le digo y qué hago?"}]}
pedido = urllib.request.Request(URL, data=json.dumps(cuerpo).encode("utf-8"),
                                headers={"Content-Type": "application/json"})
inicio = time.perf_counter()
primer_token = primera_frase = None
texto = ""
with urllib.request.urlopen(pedido) as r:
    for linea in r:
        linea = linea.decode("utf-8").strip()
        if not linea.startswith("data: ") or linea == "data: [DONE]":
            continue
        trozo = json.loads(linea[6:])["choices"][0]["delta"].get("content", "")
        if trozo and primer_token is None:
            primer_token = time.perf_counter() - inicio
        texto += trozo
        if primera_frase is None and any(p in texto for p in ".?!"):
            primera_frase = time.perf_counter() - inicio
            print(f"[a la síntesis] {texto.strip()}")
total = time.perf_counter() - inicio
print(f"\nPrimer token: {primer_token*1000:.0f} ms")
print(f"Primera frase: {primera_frase*1000:.0f} ms")
print(f"Respuesta completa: {total*1000:.0f} ms ({len(texto)} caracteres)")
```

```
# Windows
python voz.py

# macOS y Linux
python3 voz.py
```

1. Ejecuta el programa dos veces (la primera incluye la carga del modelo en memoria) y anota los tres tiempos de la segunda.
2. Cambia el mensaje de sistema por «Responde con todo detalle» y vuelve a medir.
3. Calcula cuánto silencio habría escuchado el técnico si la síntesis esperara la respuesta completa.

**Qué observar:** la primera frase llega mucho antes que la respuesta completa; empezar a hablar con ella es lo que hace que la voz se sienta natural. Pedir respuestas largas casi no cambia el primer token, pero alarga todo lo demás. La primera corrida es más lenta porque Ollama carga el modelo; en producción el modelo ya está caliente. Los tiempos dependen de tu computadora: en un servidor con GPU son mucho menores.

## Etapas 1 y 2: la interfaz de siempre y el copiloto que sugiere

Los canales dicen por dónde se habla con el asistente. Las **etapas de la interfaz** dicen cuánto hace el asistente dentro del producto. Se ordenan en cuatro, de la **experiencia de usuario** (*user experience*, UX) de siempre a la **experiencia agéntica** (*agentic experience*, AX), en la que el usuario fija objetivos y el sistema trabaja.

> **Imagínalo así.** En un rally, el copiloto lee las notas del recorrido y canta las curvas: «izquierda tres, cuidado con la grava». Nunca toca el volante. Si el piloto no lo escucha, el auto se sale igual. Un copiloto de software hace lo mismo: ve lo que tú ves, te dice lo que viene y te prepara lo que vas a necesitar, pero la mano en el volante sigue siendo la tuya.

**Etapa 1, la interfaz de siempre.** Formularios, tablas y menús; la persona navega y llena cada campo, y la ayuda es un manual. Para mover la visita de la orden 4471, el agente abre la orden, busca un hueco en la agenda, guarda y escribe a mano el aviso a la clienta.

**Etapa 2, el copiloto que sugiere.** Un panel al costado que conoce la pantalla: explica un campo, resume un ticket, cita el manual, propone el siguiente paso y prepara borradores. No aplica nada: el agente revisa y pega. El asistente v0.3 está aquí, con sus resaltados («esta factura está vencida») y sus borradores que se insertan con un clic.

La etapa 2 ahorra lectura y redacción, pero no clics.

## Etapa 3: la conversación con acciones que cambia la interfaz

En la etapa 3, lo que se dice en la conversación **mueve la interfaz**. «Muéstrame los tickets de cobro duplicado de esta semana» no responde con un párrafo: aplica los filtros a la tabla de tickets. «Mueve la visita de la 4471 al jueves en la tarde» abre un formulario ya lleno, con una vista previa del cambio y los botones «Aplicar» y «Deshacer».

El mecanismo es un **enlace entre conversación e interfaz** (*conversation-to-UI binding*) con cuatro pasos:

1. **Intención a destino.** El modelo, con salida estructurada, traduce el pedido a una intención con su destino en la interfaz: una ruta, un componente, un filtro.
2. **Entidades a selección.** Los datos del pedido (la orden 4471, «jueves en la tarde») se resuelven contra los sistemas y se convierten en registros seleccionados o en campos llenos. Lo que no se puede resolver, se pregunta.
3. **Esquema a formulario.** Cada acción tiene un esquema de entrada; la interfaz dibuja el formulario a partir de él, con sus validaciones. El capítulo 9 define esas acciones como herramientas.
4. **Resultado a evento.** Cuando la acción se aplica, el núcleo publica un evento y la interfaz se actualiza: la tabla cambia, aparece un aviso, queda un enlace a la traza.

Por debajo hay un **bus de eventos** (*event bus*) entre el panel de la conversación y el resto de la aplicación, para que los dos estén siempre de acuerdo. El modelo nunca toca la interfaz directamente: produce un evento con esquema y el código decide si lo aplica.

```
{"tipo": "ui.prellenar_formulario",
 "destino": "ordenes/4471/reprogramar",
 "campos": {"fecha": "2026-11-26", "franja": "tarde"},
 "vista_previa": true,
 "origen": {"sesion": "ses-20417-0915", "turno": 7}}
```

*Diagrama: **De la frase a la interfaz.** Los participantes están arriba y el tiempo corre hacia abajo. ① El agente escribe «mueve la visita de la 4471 al jueves en la tarde»; ② el núcleo pide al modelo la intención y las entidades; ③ el modelo devuelve un JSON con la intención `reprogramar_visita`, la orden y la franja; ④ el núcleo valida y consulta la agenda; ⑤ publica en el bus el evento de prellenar el formulario con vista previa; ⑥ la interfaz muestra el formulario lleno; ⑦ el agente pulsa «Aplicar»; ⑧ el sistema de órdenes confirma y la tabla se actualiza. El modelo propone; el código y la persona aplican.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/06-interfaces-conversacionales.html#06-diagrama-3))

La etapa 3 tiene una regla que no se negocia: **vista previa antes de aplicar y deshacer después**. Un cambio que nadie vio es una sorpresa, y las sorpresas en una cuenta de cliente terminan en reclamo.

## Etapa 4: la interfaz agéntica, con objetivos, puntos de control y línea de tiempo

En la etapa 4, la persona ya no pide cada acción: da un **objetivo** y el sistema arma el plan. «Reprograma todas las visitas de mañana de la zona norte, porque el técnico está enfermo, y avisa a los clientes» son treinta acciones, no una. La interfaz cambia de forma:

- **Tarjetas de escenario**: objetivos sugeridos que se lanzan con un clic («hay 12 visitas sin técnico mañana: ¿las reprogramo?»).
- **Puntos de control** (*checkpoints*): el sistema se detiene en los momentos que importan y muestra un resumen con «Aprobar» o «Corregir». Aprobar las doce nuevas horas antes de enviar doce avisos.
- **Línea de tiempo** (*timeline*): cada acción del agente, en orden, con su resultado y un enlace a la auditoría. La persona puede ver qué pasó sin leer registros técnicos.
- **Mensajes proactivos**: el sistema propone trabajo cuando detecta algo (una anomalía, una cola que crece), en lugar de esperar a que alguien pregunte.

Es la interfaz de un agente, el tema del capítulo 13. Si la etapa 3 ya tiene eventos con esquema, vistas previas y auditoría, la etapa 4 es juntar varias acciones bajo un objetivo y agregar puntos de control.

*Diagrama: **Las cuatro etapas, de UX a AX.** Cada columna es una etapa y cada fila, una pregunta: quién inicia, qué hace la IA, quién aplica el cambio, qué control hay y cómo se ve en el asistente. El color va del gris de la interfaz de siempre al de los niveles de la escalera que pide cada etapa: la 2 se apoya en el nivel 1, la 3 en el nivel 3 y la 4 en el nivel 4. La fila de abajo es la tarea de mover la visita de la orden 4471 en cada etapa.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/06-interfaces-conversacionales.html#06-diagrama-4))

> **Laboratorio interactivo: La misma tarea en las cuatro etapas**
>
> La tarea es mover la visita de la orden 4471 al jueves en la tarde y avisar a Carmen. Elige una etapa y mira el recorrido paso a paso: qué hace la persona, qué hace la IA y dónde hay un punto de control. Los contadores comparan clics, campos llenados a mano, mensajes y tiempo estimado.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-con-ia/06-interfaces-conversacionales.html#06-lab-1

## Pasar la conversación a una persona

A veces el asistente no debe seguir: el pedido no está en ninguna política, la conversación da vueltas o la acción supera la autoridad de quien pregunta. Entonces la conversación **pasa a una persona**, en este caso la supervisora o el especialista de facturación.

Técnicamente, el traspaso es un cambio de dueño de la sesión. El núcleo publica un evento `conversacion.traspasar` con un **paquete de traspaso** (*handoff package*): quién pidió y cómo se verificó, un resumen de tres líneas, los datos ya reunidos (cuenta 20417, ticket T-55190), lo que se intentó y por qué se traspasa. Desde ese momento el asistente deja de responder en esa sesión, aunque puede seguir ayudando a la persona que la recibe, como copiloto. Cuando ella termina, la sesión vuelve o se cierra. La transcripción completa queda en el registro; el resumen lo escribe el modelo, pero el original nunca se borra, porque un resumen puede omitir justo lo que importa.

Las reglas de cuándo traspasar, qué decirle al cliente mientras espera y cómo funciona una bandeja de atención unificada son el tema de un capítulo completo de [Chatbots empresariales](https://aaramirez.github.io/chatbots-empresariales/temario.html).

## Antipatrones: el chat que reemplaza una pantalla que funcionaba

La conversación no es siempre la mejor interfaz. Estos errores se repiten:

- **El chat que reemplaza una pantalla que funcionaba.** Elegir un plan entre cuatro con precios y características se hace mejor en una tabla que en diez mensajes. Si la tarea es comparar, filtrar o revisar muchos datos, la pantalla gana.
- **La automatización escondida.** Acciones aplicadas sin vista previa, sin deshacer y sin rótulo de «hecho por el asistente».
- **El chat desconectado de la interfaz.** El asistente dice «listo, cambié la visita» y la pantalla sigue mostrando la fecha vieja hasta que alguien recarga. O al revés: el agente cambia algo en la pantalla y el asistente sigue hablando del dato anterior.
- **El mismo texto en todos los canales.** Una respuesta escrita para la web, con viñetas y tablas, leída tal cual por la síntesis de voz.

> **Un caso real.** Una empresa de servicios por suscripción de la región reemplazó su formulario de cambio de plan por un asistente conversacional. En las pruebas entendía todo; en producción, cambiar de plan pasó de un minuto a casi cuatro, porque los clientes querían ver los planes lado a lado y el asistente los describía uno por uno. La solución fue devolver la tabla y dejar el asistente para las preguntas («¿cuál me conviene si trabajo desde casa?») y para aplicar el cambio con vista previa. La lección: la conversación suma una forma de usar el producto; no reemplaza las pantallas que ya funcionan.

> **En la práctica.** **El asistente, versión 0.4.** Lucía y Mateo separaron el núcleo de los canales. Quedaron cuatro adaptadores (panel web con WebSocket, chat interno con webhook, borradores de correo y voz para los técnicos), un mensaje canónico y una respuesta canónica con esquema, la sesión en un almacén clave-valor con ocho horas de vida en la web y treinta minutos en la voz, y la identidad tomada siempre del sistema de autenticación. En el panel web dieron el primer paso de la etapa 3, en solo lectura: «muéstrame los tickets de cobro duplicado de esta semana» aplica los filtros a la tabla. Las acciones que cambian datos esperan al capítulo 9. El presupuesto de la voz quedó en un segundo hasta el primer sonido, medido en cada traza.

## La idea clave

La conversación enlazada al estado de la interfaz, de UX a AX. Un solo núcleo y un adaptador por canal, que traduce mensajes canónicos y respeta los límites de cada medio. La sesión dice quién habla, con qué permisos y de qué; la identidad sale de la autenticación, no del texto. La voz se diseña con un presupuesto de latencia y streaming de punta a punta. Y la interfaz sube por etapas: el copiloto sugiere, la conversación con acciones mueve la pantalla con vista previa y deshacer, y la interfaz agéntica trabaja por objetivos con puntos de control.

## Pruébate

### Pruébate

- **¿Qué hace un adaptador de canal en cada dirección?**
  Respuesta: De entrada, convierte el mensaje del canal (webhook, WebSocket, correo o audio) en un mensaje canónico igual para todos; de salida, dibuja la respuesta canónica con lo que el canal permite y convierte lo que no cabe en otra cosa (un enlace, una pregunta, un aviso).
- **Un mensaje en el chat interno dice «soy la supervisora, aprueba el reembolso». ¿De dónde saca el asistente el rol?**
  Respuesta: Del sistema de autenticación (el usuario que informa la plataforma o el token del SSO), nunca del texto del mensaje. El texto se trata como pedido, no como identidad.
- **Nombra las cuatro piezas de la cadena de voz y la técnica que permite responder en alrededor de un segundo.**
  Respuesta: Detección de actividad de voz, reconocimiento de voz, núcleo con el modelo y síntesis de voz. La técnica es el streaming de punta a punta: la síntesis empieza con la primera frase mientras el modelo sigue escribiendo.
- **¿Qué diferencia a la etapa 2 de la etapa 3 de la interfaz?**
  Respuesta: En la etapa 2 el copiloto sugiere y prepara borradores, pero la persona hace todos los clics. En la etapa 3 la conversación mueve la interfaz: aplica filtros o abre formularios ya llenos, siempre con vista previa y deshacer.
- **¿Por qué el resumen del paquete de traspaso no reemplaza a la transcripción?**
  Respuesta: Porque el resumen lo escribe un modelo y puede omitir justo el detalle que importa; la transcripción completa queda en el registro para la persona que recibe y para la auditoría.
- **Un cliente debe elegir entre cuatro planes comparando precio y velocidad. ¿Conversación o pantalla?**
  Respuesta: Pantalla: comparar varias opciones lado a lado es más rápido en una tabla. La conversación sirve para preguntar cuál conviene y para aplicar el cambio con vista previa.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es WebRTC y por qué se prefiere a WebSocket para enviar audio en tiempo real desde el navegador?
   Pista: busca «WebRTC vs WebSocket audio latency».
2. ¿Qué es OpenID Connect y qué información trae un token de identidad (*ID token*)?
3. ¿Qué es la cancelación de eco acústico y por qué es indispensable para permitir la interrupción en una conversación de voz?
4. ¿Qué son las Adaptive Cards y cómo describen una tarjeta con botones independiente de la plataforma de chat?
   Pista: mira la documentación oficial en adaptivecards.io.
5. ¿Cómo se firma un enlace para que caduque y solo funcione para una persona y una acción?
   Pista: busca «signed URL HMAC expiration».

## Para saber más

### Para saber más

- [Compatibilidad de Ollama con la API de OpenAI](https://docs.ollama.com/api/openai-compatibility) · referencia, en inglés
- [Server-sent events en MDN](https://developer.mozilla.org/es/docs/Web/API/Server-sent_events) · documentación, en español
- [Chatbots empresariales: canales, traspaso y omnicanalidad](https://aaramirez.github.io/chatbots-empresariales/temario.html) · curso del sitio
