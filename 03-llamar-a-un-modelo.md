---
titulo: "Llamar a un modelo por API"
curso: "Aplicaciones con IA"
posicion: "Capítulo 03 de 20"
url: https://aaramirez.github.io/aplicaciones-con-ia/03-llamar-a-un-modelo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Llamar a un modelo por API

*La primera llamada a un modelo de lenguaje cabe en diez líneas. La que aguanta 6.000 consultas al mes, con presupuesto, límites y errores, es otra cosa. Este capítulo arma la versión 0.1 del asistente de atención: mensajes, parámetros, *streaming*, entradas multimodales, tokens, costo y reintentos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aplicaciones-con-ia/03-llamar-a-un-modelo.html.

## Proveedores, modelos y claves: lo mínimo para la primera llamada

Lucía le dio a Mateo una tarea de una línea: «que el panel del asistente le pregunte algo al modelo y muestre la respuesta». Mateo la tuvo lista antes del almuerzo. Después vinieron las preguntas de verdad: ¿qué pasa si el proveedor no responde?, ¿cuánto vamos a gastar al mes?, ¿por qué el agente mira la pantalla en blanco seis segundos?, ¿dónde guardamos la clave? Este capítulo responde esas preguntas. El resultado es la **versión 0.1** del asistente: la primera llamada real, dentro de un módulo que la controla.

> **Imagínalo así.** Una empresa no le paga a cada proveedor con efectivo que saca de un cajón. Tiene una cuenta, un presupuesto por área, un registro de cada pago y un plan B si el banco no responde. Llamar a un modelo es contratar un servicio externo que cobra por uso: conviene tratarlo con las mismas reglas que cualquier otro proveedor.

Un **modelo de lenguaje grande** (*large language model*, LLM) se usa casi siempre por una **API** (*Application Programming Interface*, interfaz de programación): tu programa manda un pedido por **HTTP** (*Hypertext Transfer Protocol*, el protocolo de la web) y recibe una respuesta en **JSON** (*JavaScript Object Notation*, un formato de texto para datos). Para la primera llamada necesitas tres cosas:

- **Un proveedor y una dirección.** Los proveedores comerciales (OpenAI, Anthropic, Google, Mistral y otros) publican su API en la nube. Los **modelos abiertos** (*open-weight models*), como Llama o Qwen, se descargan y se sirven en tu propia máquina con programas como Ollama o vLLM. En el curso usamos Ollama en `http://localhost:11434`, con su ruta compatible con la de OpenAI: el mismo código sirve para un proveedor comercial cambiando la dirección y la clave.
- **Un identificador de modelo con versión.** Como viste en el capítulo 2, se fija la versión exacta (`llama3.2:3b`, o el nombre con fecha que publica el proveedor) en la configuración, nunca un alias que cambia solo.
- **Una clave de API** (*API key*): una contraseña larga que identifica a quién cobrarle. Vive en una variable de entorno o en un **gestor de secretos** (*secret manager*), nunca en el código, nunca en el repositorio y nunca en el navegador. Si la clave llega al JavaScript del panel, cualquiera que abra las herramientas de desarrollador puede gastar a tu nombre. Ollama local no pide clave.

En el capítulo 1 apareció la **puerta a los modelos** (*model gateway*): el único módulo del servicio que habla con los proveedores. En la v0.1 la puerta es una función de unas cincuenta líneas: arma el pedido, pone la clave, mide el tiempo, cuenta los tokens, calcula el costo, reintenta lo que se puede reintentar y escribe la traza. El resto del asistente nunca llama al modelo directamente.

### Práctica (en la terminal): La primera llamada, a mano

Vas a mandar un pedido a la API compatible con OpenAI de tu Ollama y a leer la respuesta completa, no solo el texto. Necesitas Ollama con `llama3.2:3b` (capítulo 1). Guarda este pedido como `pedido.json`, en UTF-8:

```
{
  "model": "llama3.2:3b",
  "temperature": 0,
  "max_tokens": 120,
  "messages": [
    {"role": "system", "content": "Eres el asistente de atención de una empresa de servicios. Responde en español, en dos frases como máximo."},
    {"role": "user", "content": "¿Qué significa que una factura esté vencida?"}
  ]
}
```

```
# Windows (PowerShell)
curl.exe -s http://localhost:11434/v1/chat/completions -H "Content-Type: application/json" --data-binary "@pedido.json"

# macOS y Linux
curl -s http://localhost:11434/v1/chat/completions -H "Content-Type: application/json" --data-binary @pedido.json
```

1. Ejecuta el comando y busca en la respuesta tres partes: `choices[0].message.content`, `choices[0].finish_reason` y `usage`.
2. Cambia `max_tokens` a `10`, guarda y vuelve a ejecutar. Mira cómo termina el texto y qué dice `finish_reason`.
3. Vuelve a `120`, agrega la línea `"stop": ["."],` después de `"max_tokens"` y ejecuta otra vez.

**Qué observar:** la respuesta trae mucho más que el texto: el modelo que respondió, por qué terminó (`stop` si terminó solo, `length` si lo cortó el máximo de tokens) y el uso, con los tokens de entrada (`prompt_tokens`) y de salida (`completion_tokens`). Esos dos números son los que cobra un proveedor. Con `max_tokens` en 10 la frase queda cortada; con la secuencia de parada, el texto termina en el primer punto. En PowerShell se escribe `curl.exe` porque `curl` a secas es otro comando.

## Mensajes y roles: sistema, usuario y asistente

El pedido no es un texto suelto: es una lista de **mensajes** (*messages*), cada uno con un **rol** (*role*) y un contenido.

> **Imagínalo así.** Piensa en el libreto de una obra de teatro. Antes de las escenas hay una página con las indicaciones del director: quién es cada personaje, cómo habla, qué nunca dice. Después vienen los diálogos, en orden. Un actor que entra a mitad de la función necesita leer las indicaciones y todo lo que se dijo antes, porque no estuvo en el ensayo.

- **Sistema** (*system*): las indicaciones del director. Quién es el asistente, qué tarea hace, qué no debe hacer y en qué formato responde. Lo escribe el equipo, no el usuario, y va primero.
- **Usuario** (*user*): lo que pide la persona, aquí el agente de atención.
- **Asistente** (*assistant*): lo que respondió el modelo en turnos anteriores.

Lo más importante de esta sección: **la API no tiene memoria**. Cada llamada es independiente; el proveedor no recuerda la anterior. Si el agente hace una segunda pregunta («¿y si paga mañana?»), tu código tiene que volver a mandar el mensaje de sistema, la primera pregunta, la primera respuesta y la nueva pregunta. Por eso las conversaciones largas cuestan cada vez más: cada turno paga de nuevo todo lo anterior. Qué se guarda y qué se resume es el tema del capítulo 7.

*Diagrama: **Anatomía de una llamada.** A la izquierda, el pedido que manda la puerta a los modelos: el modelo con su versión, los parámetros y la lista de mensajes con sus tres roles. A la derecha, la respuesta del proveedor: el texto en `choices`, la razón de término y el uso en tokens. Las líneas de color unen cada parte del pedido con lo que provoca en la respuesta: el máximo de tokens con `finish_reason: length`, los mensajes con los tokens de entrada y el texto generado con los de salida.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/03-llamar-a-un-modelo.html#03-diagrama-1))

## Parámetros: temperatura, máximo de tokens y secuencias de parada

Además de los mensajes, el pedido lleva **parámetros** que cambian cómo genera el modelo. Son pocos y conviene conocerlos bien:

- **Temperatura** (*temperature*): cuánto azar hay al elegir cada token. Para el asistente, 0: queremos la respuesta más probable, no creatividad. Para generar tres ideas de asunto para un correo, 0,7 a 1.
- **Máximo de tokens** (*max tokens*): el tope de la salida. No hace que el modelo resuma: lo corta donde llegue. Sirve como freno de costo y de latencia, y como alarma: si `finish_reason` dice `length` muy seguido, el tope está corto o el pedido invita a respuestas largas.
- **Secuencias de parada** (*stop sequences*): textos que, si aparecen, terminan la generación. Útiles cuando la salida tiene un final reconocible, como una línea en blanco o una etiqueta de cierre.
- **Semilla** (*seed*): fija el azar cuando el proveedor la acepta (capítulo 2).

Hay más (*top_p*, penalizaciones por repetición), pero la regla práctica es tocar pocos: temperatura, máximo de tokens y, si hace falta, una parada. Cada parámetro que cambias es una variable más que explicar cuando una respuesta salga rara.

## *Streaming*: la respuesta que llega por partes

Un modelo genera de a un token por vez. Si la API espera a tener toda la respuesta para mandarla, el agente mira la pantalla vacía mientras el modelo escribe. Con **streaming** (transmisión por partes) el proveedor manda cada pedazo apenas lo genera.

> **Imagínalo así.** En una pizzería puedes esperar en la mesa hasta que llegue la pizza entera, o puedes sentarte en la barra y ver al pizzero estirar la masa, poner la salsa y meterla al horno. La pizza tarda lo mismo. Pero en la barra, a los diez segundos ya sabes que te están atendiendo, y si ves que le pone cebolla y no la pediste, lo dices a tiempo.

Técnicamente, la API compatible con OpenAI usa **SSE** (*Server-Sent Events*, eventos enviados por el servidor): la conexión HTTP queda abierta y el servidor escribe líneas que empiezan con `data:` seguidas de un JSON con el pedazo nuevo (`choices[0].delta.content`). La última línea es `data: [DONE]`. La API propia de Ollama hace lo mismo con una línea de JSON por pedazo.

Dos números miden la experiencia:

- **Tiempo hasta el primer token** (*time to first token*, TTFT): lo que tarda en aparecer la primera palabra. Depende de la cola del proveedor, del largo del contexto que tiene que leer y de si el modelo ya estaba cargado.
- **Tiempo total**: el TTFT más el tiempo de generar todos los tokens de salida, que depende de la velocidad del modelo en tokens por segundo.

El *streaming* no hace al modelo más rápido: baja el TTFT percibido de «todo» a «el primer pedazo». A cambio, el código se complica: no puedes validar un JSON hasta que llegó completo, y si a mitad de camino el validador detecta un problema, el agente ya leyó parte del texto. Por eso el asistente usa *streaming* para la explicación que lee el agente y espera la respuesta completa para los datos que lee un programa (el capítulo 5 vuelve sobre esto).

*Diagrama: **Con y sin *streaming*.** Los participantes están arriba y el tiempo corre hacia abajo. Arriba, sin *streaming*: ① el panel pide, ② la puerta llama al modelo, que lee el contexto y genera en silencio, y ③ la respuesta entera llega de una vez. Abajo, con *streaming*: ④ el mismo pedido con `stream: true`, ⑤ los pedazos llegan como eventos `data:` y el panel los muestra apenas llegan, y ⑥ `data: [DONE]` cierra la conexión. A la derecha, la barra de cada caso marca el tiempo hasta la primera palabra: el total es casi el mismo, la espera percibida no.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/03-llamar-a-un-modelo.html#03-diagrama-2))

> **Laboratorio interactivo: La misma respuesta con y sin *streaming***
>
> Ajusta el tiempo que tarda el modelo en empezar, su velocidad en tokens por segundo y el largo de la respuesta, y pulsa «Enviar». Los dos paneles reciben la misma respuesta: mira cuándo aparece la primera palabra en cada uno y cuánto tardan en terminar.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-con-ia/03-llamar-a-un-modelo.html#03-lab-2

### Práctica (en la terminal): Medir el tiempo hasta la primera palabra

Vas a pedir la misma respuesta con y sin *streaming* y medir el tiempo hasta el primer token y el tiempo total. El script usa solo la biblioteca estándar de Python. Guárdalo como `streaming.py`:

```
import json, time, urllib.request

URL = "http://localhost:11434/v1/chat/completions"
MODELO = "llama3.2:3b"
MENSAJES = [
    {"role": "system", "content": "Eres el asistente de atención. Responde en español."},
    {"role": "user", "content": "Explica en un párrafo qué pasa cuando un cliente "
                                "paga una factura vencida y pide la reconexión."},
]

def correr(stream):
    cuerpo = {"model": MODELO, "messages": MENSAJES, "temperature": 0,
              "max_tokens": 200, "stream": stream}
    pedido = urllib.request.Request(URL, data=json.dumps(cuerpo).encode("utf-8"),
                                    headers={"Content-Type": "application/json"})
    inicio, primero, partes = time.perf_counter(), None, 0
    with urllib.request.urlopen(pedido) as r:
        if not stream:
            texto = json.load(r)["choices"][0]["message"]["content"]
            primero = time.perf_counter() - inicio
            print(texto)
        else:
            for linea in r:
                linea = linea.decode("utf-8").strip()
                if not linea.startswith("data: "):
                    continue
                dato = linea[len("data: "):]
                if dato == "[DONE]":
                    break
                trozo = json.loads(dato)["choices"][0]["delta"].get("content") or ""
                if trozo and primero is None:
                    primero = time.perf_counter() - inicio
                partes += 1
                print(trozo, end="", flush=True)
    total = time.perf_counter() - inicio
    print(f"\n--> stream={stream}: primera palabra {primero:.2f} s, "
          f"total {total:.2f} s, pedazos {partes}\n")

correr(False)
correr(True)
```

```
# Windows
python streaming.py

# macOS y Linux
python3 streaming.py
```

1. Ejecuta el script dos veces seguidas y usa los números de la segunda: la primera vez incluye el tiempo de cargar el modelo en memoria.
2. Compara la «primera palabra» de los dos casos y luego el «total».
3. Cambia `max_tokens` a 50 y vuelve a ejecutar.

**Qué observar:** sin *streaming*, la primera palabra llega junto con la última: los dos tiempos son iguales. Con *streaming*, la primera palabra llega en una fracción de segundo y el total es casi el mismo. Con menos tokens de salida el total baja mucho y el tiempo hasta la primera palabra casi no cambia: el TTFT depende sobre todo de la entrada; el total, de la salida. Los segundos exactos dependen de tu computadora.

## Entradas multimodales: imágenes, PDF y audio

Un modelo **multimodal** (*multimodal*) acepta en la entrada algo más que texto. Para el asistente, eso abre casos concretos: un agente pega la foto que mandó la clienta de la etiqueta del equipo, un comprobante de pago escaneado o la grabación de una llamada.

En la API compatible con OpenAI, el contenido de un mensaje deja de ser un texto y pasa a ser una lista de partes:

```
{"role": "user", "content": [
  {"type": "text", "text": "¿Qué número de serie tiene el equipo de la foto?"},
  {"type": "image_url", "image_url": {"url": "data:image/jpeg;base64,/9j/4AAQ..."}}
]}
```

La imagen viaja como **base64** (texto que codifica bytes) o, en algunos proveedores, como una dirección web. Ollama acepta imágenes en base64 con modelos de visión como `llama3.2-vision` o `qwen2.5vl`, más pesados que el modelo de texto del curso.

- **Imágenes.** Se cobran en tokens, según su tamaño en píxeles: una foto grande puede costar más que todo el texto del pedido. La puerta las reduce a la resolución que la tarea necesita antes de mandarlas.
- **PDF.** Algunos proveedores aceptan el archivo directamente y lo leen como texto más imágenes de cada página. Si no, el código extrae el texto (o lo pasa por un **reconocimiento óptico de caracteres**, *optical character recognition*, OCR) y manda el texto. Un PDF de cuarenta páginas son decenas de miles de tokens: casi nunca se manda entero (capítulo 8).
- **Audio.** Dos caminos: transcribir primero con un modelo de **voz a texto** (*speech-to-text*), como Whisper, y mandar el texto, o usar un modelo que acepte audio directamente. El primero es más barato y deja un texto que se puede auditar; el segundo capta el tono. La voz en tiempo real está en el capítulo 6.

La regla del capítulo 2 vale igual aquí: lo que el modelo lee en una imagen es una interpretación. El número de serie que «ve» en la foto se verifica contra el inventario antes de usarlo.

## Tokens, costo y latencia: cómo se cobra y cómo se mide

El modelo no cuenta palabras ni letras: cuenta **tokens** (*tokens*), pedazos de palabra que salen de un **tokenizador** (*tokenizer*) propio de cada modelo. En inglés, un token son unas cuatro letras en promedio; en español, algo menos, porque las palabras son más largas y los tokenizadores se entrenaron con más inglés. «Reconexión» puede ser uno, dos o tres tokens según el modelo. El número exacto lo da el campo `usage` de la respuesta, o el contador de tokens que publica el proveedor.

> **Imagínalo así.** Una llamada de larga distancia de antes se cobraba por minuto, y el minuto de hablar costaba distinto que el de escuchar. Con los modelos pasa algo parecido: se cobra por token, y el token que el modelo escribe cuesta varias veces más que el que lee.

Los proveedores comerciales cobran por **millón de tokens**, con dos precios: entrada (lo que el modelo lee: sistema, contexto, historia y pregunta) y salida (lo que escribe). La salida suele costar entre tres y cinco veces más que la entrada. Muchos ofrecen además un precio menor para la entrada que se repite igual entre llamadas, el **caché de prompts** (*prompt caching*), y otro para trabajos en lote que pueden esperar horas. Los precios cambian seguido: se leen en la página del proveedor el día que se decide, no se memorizan.

Una cuenta de ejemplo con precios inventados. Cada consulta del asistente lee unos 1.500 tokens (instrucciones, cuatro fragmentos del manual y la pregunta) y escribe unos 300. Con un modelo mediano a US$ 1,00 el millón de entrada y US$ 4,00 el de salida:

- entrada: 1.500 × 1,00 ÷ 1.000.000 = US$ 0,0015;
- salida: 300 × 4,00 ÷ 1.000.000 = US$ 0,0012;
- por consulta: US$ 0,0027. Con 6.000 consultas al mes del piloto, US$ 16,20; con los 90 agentes y unas 40.000, unos US$ 108.

Con un modelo grande a US$ 5,00 y US$ 25,00, la misma consulta cuesta US$ 0,015: cinco veces más. La pregunta de diseño no es «¿cuánto cuesta una llamada?», sino «¿qué modelo es el más pequeño que cumple la meta de calidad?». El capítulo 14 la responde con un enrutador. Un modelo local no cobra por token, pero tiene otro costo: el equipo que lo corre, su energía y quien lo mantiene.

La **latencia** (*latency*) se mide igual de concreto: TTFT más tokens de salida divididos por la velocidad. Un modelo que genera 50 tokens por segundo tarda 6 segundos en escribir 300 tokens. Por eso la salida corta es doble ahorro: menos dinero y menos espera. La puerta registra, para cada llamada, los tokens de entrada y salida, el costo calculado y los dos tiempos.

> **Laboratorio interactivo: El contador de tokens y costo**
>
> Escribe o edita el pedido, elige un modelo de ejemplo y ajusta cuántos tokens escribe la respuesta y cuántas consultas hay al mes. Mira cuántos tokens estima el contador, cuánto cuesta una llamada, mil llamadas y el mes, y cuánto tarda en llegar la respuesta. Los precios son inventados y redondos para que la cuenta se vea.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-con-ia/03-llamar-a-un-modelo.html#03-lab-1

## Errores, límites de tasa y reintentos

Una API externa falla, y no siempre por culpa tuya. Lo que distingue a la v0.1 de la demostración del viernes es qué hace cuando algo sale mal.

> **Imagínalo así.** Cuando llamas a un número y suena ocupado, vuelves a marcar en un rato, no cada medio segundo. Si la operadora te dice «el número que usted marcó no existe», no vuelves a marcar nunca: revisas el número. Y si después de tres intentos sigue ocupado, mandas un mensaje y sigues con tu día.

Los errores se agrupan por lo que conviene hacer con ellos, y el **código de estado HTTP** (*HTTP status code*) dice a qué grupo pertenecen:

- **Errores tuyos (no se reintentan).** `400` pedido mal formado (un campo que no existe, un contexto más largo que el que acepta el modelo), `401` y `403` clave inválida o sin permiso, `404` modelo inexistente. Reintentar da el mismo error y gasta tiempo: se registra, se avisa y se corrige el código o la configuración.
- **Límite de tasa** (*rate limit*), código `429`. El proveedor limita cuántos pedidos o tokens por minuto acepta de tu cuenta. Suele mandar una cabecera `Retry-After` con los segundos que hay que esperar. Se espera eso y se reintenta.
- **Errores transitorios** del proveedor: `500`, `502`, `503`, `504` (algunos usan `529` para «sobrecargado») y los **tiempos de espera agotados** (*timeouts*) o conexiones cortadas. Se reintentan con cuidado.

«Con cuidado» tiene una receta conocida: **espera exponencial con variación aleatoria** (*exponential backoff with jitter*). El primer reintento espera medio segundo, el segundo uno, el tercero dos, y a cada espera se le suma o resta un poco de azar para que mil clientes que fallaron a la vez no vuelvan todos en el mismo instante. Siempre con un **tope de intentos** (dos o tres) y un **tiempo de espera** (*timeout*) por llamada, para que un proveedor lento no deje colgado al agente.

Cuando los reintentos se agotan quedan dos salidas. Un **modelo de respaldo** (*fallback*): otro modelo u otro proveedor, configurado de antemano y evaluado con la misma batería. O degradar con honestidad: el panel dice «el asistente no está disponible, intenta en un momento» y el agente sigue con sus pantallas de siempre. Lo que nunca se hace es inventar una respuesta para no mostrar el error.

*Diagrama: **Qué hace la puerta cuando una llamada falla.** Se lee de arriba hacia abajo. La llamada sale con un tiempo de espera de 20 segundos. Si vuelve bien, se registran los tokens y el costo. Si vuelve con error, el código decide la rama: los errores del pedido (400, 401, 403, 404) no se reintentan y se avisa; el 429 espera lo que dice `Retry-After`; los 5xx y los tiempos agotados esperan 0,5, 1 y 2 segundos con azar. Si se agotan los intentos, la llamada pasa al modelo de respaldo o el panel avisa que el asistente no está disponible. Todas las ramas terminan en la traza.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/03-llamar-a-un-modelo.html#03-diagrama-3))

### Práctica (en la terminal): La puerta a los modelos de la v0.1

Vas a escribir una puerta mínima con tiempo de espera, reintentos con espera exponencial, clasificación de errores, conteo de tokens y costo estimado, y a provocarle dos fallas seguras. Guarda este programa como `puerta.py`:

```
import json, random, time, urllib.error, urllib.request

URL = "http://localhost:11434/v1/chat/completions"
MODELO = "llama3.2:3b"
PRECIO = {"entrada": 1.00, "salida": 4.00}   # US$ por millón, de ejemplo
REINTENTABLES = {408, 429, 500, 502, 503, 504, 529}

def llamar(mensajes, modelo=MODELO, max_tokens=200, intentos=3, espera=20):
    cuerpo = json.dumps({"model": modelo, "messages": mensajes, "temperature": 0,
                         "max_tokens": max_tokens}).encode("utf-8")
    for intento in range(1, intentos + 1):
        inicio = time.perf_counter()
        pausa = min(8, 0.5 * 2 ** (intento - 1)) * random.uniform(0.5, 1.5)
        try:
            pedido = urllib.request.Request(URL, data=cuerpo,
                                            headers={"Content-Type": "application/json"})
            with urllib.request.urlopen(pedido, timeout=espera) as r:
                datos = json.load(r)
            uso = datos.get("usage", {})
            ent, sal = uso.get("prompt_tokens", 0), uso.get("completion_tokens", 0)
            costo = (ent * PRECIO["entrada"] + sal * PRECIO["salida"]) / 1_000_000
            print(f"[traza] modelo={modelo} intento={intento} tokens={ent}+{sal} "
                  f"costo=US$ {costo:.6f} tiempo={time.perf_counter() - inicio:.2f} s")
            return datos["choices"][0]["message"]["content"]
        except urllib.error.HTTPError as e:
            if e.code not in REINTENTABLES:
                print(f"[error] HTTP {e.code}, no se reintenta: {e.read().decode('utf-8')[:150]}")
                return None
            pausa = float(e.headers.get("Retry-After") or pausa)
            motivo = f"HTTP {e.code}"
        except (urllib.error.URLError, TimeoutError, ConnectionError) as e:
            motivo = f"conexión: {getattr(e, 'reason', e)}"
        if intento < intentos:
            print(f"[reintento {intento}] {motivo}; espero {pausa:.1f} s")
            time.sleep(pausa)
    print("[sin respuesta] se muestra al agente: «El asistente no está disponible».")
    return None

print(llamar([
    {"role": "system", "content": "Eres el asistente de atención. Responde en una frase."},
    {"role": "user", "content": "¿Qué es un cargo por reconexión?"},
]))
```

```
# Windows
python puerta.py

# macOS y Linux
python3 puerta.py
```

1. Ejecuta el programa y lee la línea `[traza]`: tokens de entrada y salida, costo estimado y tiempo.
2. Cambia `MODELO` por `"modelo-que-no-existe"` y vuelve a ejecutar.
3. Vuelve a `llama3.2:3b` y cambia en `URL` el puerto `11434` por `11435`, donde no hay nada escuchando. Ejecuta otra vez.

**Qué observar:** la llamada buena deja una traza con los números que paga un proveedor. El modelo inexistente da un error 404 que la puerta no reintenta: reintentar no arregla un nombre mal escrito. Con el puerto equivocado la conexión falla, la puerta reintenta dos veces con esperas que crecen y al final avisa en lugar de inventar una respuesta. El costo es de ejemplo: Ollama local no cobra.

> **Un caso real.** **El bucle de reintentos que bloqueó a todos.** Un equipo puso en producción un resumidor de llamadas que reintentaba cualquier error, sin tope y sin espera. Una noche, un cambio en la plantilla hizo que todos los pedidos superaran el contexto máximo del modelo: error 400, el mismo cada vez. El servicio reintentó miles de veces por minuto hasta la mañana. Esos pedidos fallidos no resumieron nada, pero agotaron el límite de tasa de la cuenta, que compartían otras aplicaciones de la empresa: el bot de la web también dejó de responder. Nadie se enteró hasta que llegaron los reclamos, porque no había alarma. La corrección fue la de esta sección: no reintentar errores del pedido, tope de intentos, espera exponencial, una clave por aplicación y una alarma de errores y de gasto en la puerta.

> **En la práctica.** **La puerta de la v0.1.** La configuración del asistente quedó en un archivo que revisa todo el equipo: modelo con versión exacta y un modelo de respaldo ya evaluado, temperatura 0, máximo de 400 tokens de salida, tiempo de espera de 20 segundos, dos reintentos solo para 429, 5xx y tiempos agotados, y un tope de gasto diario que, si se supera, avisa a Lucía y pasa a «no disponible». El panel usa *streaming* para la explicación y espera completo el JSON. En la primera semana con los diez agentes, la traza mostró un TTFT medio de 0,7 segundos y un costo de unos centavos de dólar por cada cien consultas. Con esos dos números, la conversación con la directora de operaciones sobre llevarlo a los 90 agentes empezó con datos y no con una impresión.

## La idea clave

El modelo como un servicio externo más, con presupuesto, límites y manejo de errores. Todas las llamadas pasan por una sola puerta que guarda la clave, fija el modelo y los parámetros, mide tokens, costo y tiempos, reintenta solo lo que se puede reintentar y, cuando no hay respuesta, lo dice en lugar de inventar.

## Pruébate

### Pruébate

- **¿Por qué la clave de API no puede estar en el JavaScript del panel?**
  Respuesta: Porque cualquiera que abra las herramientas de desarrollador del navegador la ve y puede gastar a nombre de la empresa. La clave vive en el servidor, en una variable de entorno o un gestor de secretos, y solo la usa la puerta a los modelos.
- **El agente hace su tercera pregunta en la misma conversación. ¿Qué manda tu código al proveedor?**
  Respuesta: El mensaje de sistema, las dos preguntas y las dos respuestas anteriores y la pregunta nueva: la API no recuerda nada entre llamadas, y por eso cada turno cuesta más que el anterior.
- **La traza muestra muchas respuestas con `finish_reason: length`. ¿Qué significa y qué revisas?**
  Respuesta: Que el máximo de tokens cortó la respuesta antes de que terminara. Se revisa si el tope es demasiado bajo o si las instrucciones invitan a respuestas largas que conviene acortar.
- **¿Qué mejora el *streaming* y qué no?**
  Respuesta: Baja el tiempo hasta la primera palabra que ve el agente; no baja el tiempo total ni el costo. Además complica validar un JSON, que solo se puede revisar completo.
- **Una consulta lee 2.000 tokens y escribe 500 con precios de ejemplo de US$ 1,00 y US$ 4,00 por millón. ¿Cuánto cuesta?**
  Respuesta: 2.000 × 1 ÷ 1.000.000 = US$ 0,002 de entrada más 500 × 4 ÷ 1.000.000 = US$ 0,002 de salida: US$ 0,004 por consulta.
- **¿Qué errores reintenta la puerta y cuáles no?**
  Respuesta: Reintenta el 429 (esperando lo que diga `Retry-After`), los 5xx y los tiempos agotados, con espera exponencial y un tope. No reintenta 400, 401, 403 ni 404, porque son errores del pedido o de la configuración y se repetirían igual.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la codificación por pares de bytes (*byte pair encoding*) y por qué hace que el español gaste más tokens que el inglés?
   Pista: busca «BPE tokenizer» y prueba un contador de tokens público.
2. ¿En qué se diferencian SSE y WebSocket, y por qué las APIs de modelos prefieren SSE para el *streaming*?
3. ¿Qué es un cortacircuitos (*circuit breaker*) y en qué se diferencia de un simple tope de reintentos?
   Pista: busca «circuit breaker pattern».
4. ¿Cómo funciona el algoritmo del cubo de fichas (*token bucket*) con que muchos servicios aplican sus límites de tasa?
5. ¿Por qué el caché de prompts exige que la parte repetida esté al principio del pedido y no al final?

## Para saber más

### Para saber más

- [Compatibilidad de Ollama con la API de OpenAI](https://docs.ollama.com/api/openai-compatibility) · documentación oficial, en inglés
- [Documentación de la API de Ollama](https://docs.ollama.com/api) · referencia, en inglés
- [Server-Sent Events en MDN](https://developer.mozilla.org/es/docs/Web/API/Server-sent_events) · referencia, en español
- [Modelos de IA: qué es un token por dentro](https://aaramirez.github.io/modelos-de-ia/temario.html) · curso del sitio
