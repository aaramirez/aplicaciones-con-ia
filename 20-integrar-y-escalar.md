---
titulo: "Integrar con el producto y llevarlo a la empresa"
curso: "Aplicaciones con IA"
posicion: "Capítulo 20 de 20"
url: https://aaramirez.github.io/aplicaciones-con-ia/20-integrar-y-escalar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Integrar con el producto y llevarlo a la empresa

*El asistente de atención ya responde, recuerda, actúa, persigue objetivos y se mide. Falta que los otros sistemas de la empresa puedan usarlo como cualquier otro servicio y que el camino recorrido se repita en otras áreas. Este capítulo expone el asistente como una API REST con los lineamientos de referencia, con SSE y 202 Accepted, ordena las herramientas de cada nivel y los casos por área, arma el plan técnico de 12 meses y cierra la ruta del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aplicaciones-con-ia/20-integrar-y-escalar.html.

El curso empezó con una demo de viernes por la tarde: un modelo, un documento de tarifas y una respuesta correcta en dos segundos. Después vino el pedido del lunes, «lo mismo, pero que atienda a todos, conozca las facturas y haga los reembolsos», y diecinueve capítulos para construirlo pieza por pieza.

Hoy el asistente de atención es otra cosa. Responde con citas o dice «no lo sé», conoce a Carmen Rojas y su factura F-88213, reprograma la visita 4471, propone el reembolso del ticket T-55190 y espera a la supervisora, atiende una avería masiva con un agente que tiene presupuesto y botón de parada, y cada respuesta tiene su traza. La directora de operaciones hizo la pregunta siguiente: «¿Pueden usarlo también la aplicación de técnicos, el portal de clientes y ventas? ¿Y cómo hacemos lo mismo en finanzas?». Este capítulo responde las dos partes: integrar y escalar.

## Exponer el asistente como API REST con los lineamientos de referencia

> **Imagínalo así.** En un banco, cualquier ventanilla recibe el mismo formulario de depósito, con los mismos campos en el mismo orden. No importa qué cajero te atienda ni en qué sucursal estés: el formulario es el contrato. Si cada ventanilla inventara el suyo, nadie sabría qué llenar.

Hasta aquí, el asistente tenía un solo cliente: el panel al costado de la pantalla de tickets. Para que lo usen otros equipos tiene que comportarse como cualquier servicio de la empresa, con una **API REST** (*Representational State Transfer*, el estilo de API que usa recursos y los verbos de HTTP) que siga las mismas reglas que las demás. El curso [Backend y APIs](https://aaramirez.github.io/backend/temario.html) presenta algunos lineamientos de referencia; aplicados al asistente, se ven así:

- **Recursos en plural y la versión en la ruta**: `POST /api/v1/consultas`, `GET /api/v1/operaciones/{id}`. La ruta corta `/v1/consultas` que usó el curso pasa a la forma completa.
- **JSON en `camelCase`**: `sinEvidencia`, `traceId`, `montoTotal`.
- **Un sobre para el éxito**: la respuesta va dentro de `data`, sin campos redundantes como `success`.
- **Un sobre para el error**: `error` con `code`, `message`, `details` y `traceId`, para que quien llama pueda reaccionar sin leer texto libre.
- **Dinero sin decimales flotantes**: los montos van como texto decimal con su moneda (`"35.00"`, `"USD"`), porque `0.1 + 0.2` no da `0.3` en coma flotante.

```
POST /api/v1/consultas
Content-Type: application/json
Authorization: Bearer <token de la persona>

{"pregunta": "¿Cuánto debe pagar Carmen para reconectar?", "ticketId": "T-55190"}

200 OK
X-Trace-Id: 6c2e91

{"data": {"respuesta": "Debe US$ 35,00: la factura F-88213 y el cargo de reconexión.",
          "fuentes": ["politica-reconexion-2026"],
          "montoTotal": {"valor": "35.00", "moneda": "USD"},
          "sinEvidencia": false}}
```

Los **códigos de estado** (*status codes*) dicen lo que pasó sin abrir el cuerpo. Una API con IA usa los de siempre, con algunos significados propios:

| Código | Cuándo lo devuelve el asistente |
|---|---|
| `200 OK` | Respuesta lista, incluida la abstención («no lo sé» es una respuesta válida) |
| `202 Accepted` | Recibió una tarea larga o una acción que espera aprobación |
| `401` / `403` | Sin token, o la persona no tiene permiso sobre ese ticket o esa cuenta |
| `422` | La entrada no cumple el contrato, o una clave de idempotencia repetida con otro cuerpo |
| `429` | Se agotó el límite de peticiones o el presupuesto |
| `503` | El modelo principal y el de respaldo no responden |

Antes de escribir código, el contrato se escribe en **OpenAPI**, el formato estándar para describir una API REST. Con él se generan la documentación y los clientes, y la batería del capítulo 19 prueba contra él.

*Diagrama: **El asistente como servicio de la empresa.** Arriba, los clientes: el panel de tickets, la aplicación de técnicos, el portal de clientes y la herramienta de ventas. Todos entran por la misma API REST (`/api/v1`), que autentica con el proveedor de identidad y aplica los límites. En el centro, el asistente con sus piezas por nivel, coloreadas como en el resto del curso, y la base común punteada: puerta a los modelos, trazas, evaluación y secretos. Abajo, los sistemas de la empresa, a los que solo se llega por herramientas y servidores MCP: CRM, tickets, órdenes de trabajo y facturación.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/20-integrar-y-escalar.html#20-diagrama-2))

## SSE para la respuesta en *streaming* y `202 Accepted` para las operaciones largas

Hay dos situaciones en las que el par «pregunta y respuesta» de HTTP no alcanza.

> **Imagínalo así.** En un restaurante, la sopa llega en cuanto está y el plato fuerte después: no esperas a que todo esté listo para empezar a comer. Y si pides una torta de cumpleaños para el sábado, no te quedas parado en el mostrador hasta el sábado: te dan un número de pedido y pasas a buscarla, o te llaman cuando está.

**Cuando la respuesta tarda unos segundos**, conviene mostrarla mientras se escribe, como en el capítulo 3. Para eso se usa **SSE** (*Server-Sent Events*, eventos enviados por el servidor): el cliente pide con `Accept: text/event-stream` y el servidor mantiene abierta la respuesta y manda eventos de texto, cada uno con un nombre y sus datos. El asistente usa cuatro: `delta` (un pedazo de la respuesta), `fuente` (una cita confirmada), `fin` (con el `traceId` y el uso de tokens) y `error`. SSE es HTTP común en un solo sentido, del servidor al cliente; pasa por los mismos proxies y balanceadores, y el navegador se reconecta solo. Un **WebSocket** (canal de dos vías sobre una sola conexión) solo hace falta si el cliente también tiene que mandar datos mientras recibe, como en la voz del capítulo 6.

Una regla nace de los **guardrails** (*guardrails*, los controles en código sobre lo que entra y sale del modelo): el texto que sale por `delta` todavía no pasó el guardrail de salida, que necesita la respuesta completa. Por eso el panel lo muestra como borrador, el evento `fin` confirma, y si el guardrail bloquea, llega un evento `error` que reemplaza el borrador.

**Cuando la tarea tarda minutos** o espera a una persona, mantener la conexión abierta es mala idea. La API responde **`202 Accepted`**: «recibí el pedido y lo voy a procesar». En el encabezado `Location` va la dirección de una **operación** (*operation*) que el cliente consulta cuando quiera, con su estado: `en-curso`, `esperando-aprobacion`, `terminada` o `fallida`. Así funcionan el informe del agente de avería masiva, que recorre 340 tickets, y el reembolso que espera a la supervisora. Si el cliente no quiere preguntar cada tanto, se registra un **webhook** (*webhook*, una URL del cliente a la que el servidor avisa cuando termina).

*Diagrama: **Dos formas de responder.** Participantes: el panel, la API del asistente, el modelo y el trabajador que procesa en segundo plano. Arriba, el *streaming*: ① el panel pide con `Accept: text/event-stream`; ② la API llama al modelo en modo *streaming*; ③ llegan eventos `delta` a medida que el modelo escribe; ④ un evento `fuente` con la cita; ⑤ el evento `fin` con el `traceId`. Abajo, la operación larga: ⑥ el panel pide el informe de una avería; ⑦ la API responde `202 Accepted` con `Location`; ⑧ el trabajador procesa los tickets; ⑨ el panel consulta y recibe `en-curso`; ⑩ vuelve a consultar y recibe `terminada` con el resultado. A la derecha, las fases: segundos y minutos.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/20-integrar-y-escalar.html#20-diagrama-1))

### Práctica (en la terminal): Una respuesta por partes y una operación que se consulta

Vas a levantar una API local de juguete con las dos formas de responder y a probarlas con `curl`. No necesitas Ollama: el modelo está simulado para que veas el protocolo. Guarda este programa como `api_local.py`:

```
import json, threading, time, uuid
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

OPERACIONES = {}
RESPUESTA = "Carmen debe US$ 35,00: la factura F-88213 más el cargo de reconexión."

def informe(op_id):
    time.sleep(8)  # el agente revisa los tickets de la avería
    OPERACIONES[op_id] = {"id": op_id, "estado": "terminada",
                          "resultado": {"ticketsRevisados": 340, "visitasNecesarias": 23}}

class Api(BaseHTTPRequestHandler):
    def enviar_json(self, estado, cuerpo, extra=None):
        datos = json.dumps(cuerpo, ensure_ascii=False).encode("utf-8")
        self.send_response(estado)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("X-Trace-Id", uuid.uuid4().hex[:6])
        for k, v in (extra or {}).items():
            self.send_header(k, v)
        self.end_headers()
        self.wfile.write(datos)

    def evento(self, nombre, datos):
        self.wfile.write(f"event: {nombre}\ndata: {json.dumps(datos, ensure_ascii=False)}\n\n".encode("utf-8"))
        self.wfile.flush()

    def do_POST(self):
        self.rfile.read(int(self.headers.get("Content-Length", 0)))
        if self.path == "/api/v1/consultas":
            if "text/event-stream" not in self.headers.get("Accept", ""):
                return self.enviar_json(200, {"data": {"respuesta": RESPUESTA,
                                              "fuentes": ["politica-reconexion-2026"]}})
            self.send_response(200)
            self.send_header("Content-Type", "text/event-stream; charset=utf-8")
            self.send_header("Cache-Control", "no-cache")
            self.end_headers()
            for palabra in RESPUESTA.split(" "):
                self.evento("delta", {"texto": palabra + " "})
                time.sleep(0.25)  # el modelo escribe
            self.evento("fuente", {"id": "politica-reconexion-2026"})
            self.evento("fin", {"traceId": uuid.uuid4().hex[:6], "tokensSalida": 21})
        elif self.path == "/api/v1/analisis-averia":
            op_id = f"op-{len(OPERACIONES) + 1:04d}"
            OPERACIONES[op_id] = {"id": op_id, "estado": "en-curso"}
            threading.Thread(target=informe, args=(op_id,), daemon=True).start()
            self.enviar_json(202, {"data": OPERACIONES[op_id]},
                             {"Location": f"/api/v1/operaciones/{op_id}"})
        else:
            self.enviar_json(404, {"error": {"code": "NO_EXISTE", "message": self.path}})

    def do_GET(self):
        op = OPERACIONES.get(self.path.rsplit("/", 1)[-1])
        if not self.path.startswith("/api/v1/operaciones/") or op is None:
            return self.enviar_json(404, {"error": {"code": "NO_EXISTE", "message": self.path}})
        self.enviar_json(200, {"data": op})

    def log_message(self, *args):
        pass

print("API en http://127.0.0.1:8791 (Ctrl+C para salir)", flush=True)
ThreadingHTTPServer(("127.0.0.1", 8791), Api).serve_forever()
```

En la misma carpeta, crea `consulta.json` con este contenido:

```
{"pregunta": "¿Cuánto debe pagar Carmen para reconectar?", "ticketId": "T-55190"}
```

Deja la API corriendo en una terminal:

```
# Windows
python api_local.py

# macOS y Linux
python3 api_local.py
```

En otra terminal, en la misma carpeta, pide la respuesta completa, después por partes, después lanza el informe y consulta la operación dos veces, la segunda pasados unos diez segundos:

```
# Windows (PowerShell)
curl.exe -s -X POST -H "Content-Type: application/json" --data-binary "@consulta.json" http://127.0.0.1:8791/api/v1/consultas
curl.exe -N -s -X POST -H "Accept: text/event-stream" -H "Content-Type: application/json" --data-binary "@consulta.json" http://127.0.0.1:8791/api/v1/consultas
curl.exe -i -s -X POST http://127.0.0.1:8791/api/v1/analisis-averia
curl.exe -s http://127.0.0.1:8791/api/v1/operaciones/op-0001

# macOS y Linux
curl -s -X POST -H "Content-Type: application/json" --data-binary "@consulta.json" http://127.0.0.1:8791/api/v1/consultas
curl -N -s -X POST -H "Accept: text/event-stream" -H "Content-Type: application/json" --data-binary "@consulta.json" http://127.0.0.1:8791/api/v1/consultas
curl -i -s -X POST http://127.0.0.1:8791/api/v1/analisis-averia
curl -s http://127.0.0.1:8791/api/v1/operaciones/op-0001
```

1. Compara la primera respuesta, un solo JSON dentro de `data`, con la segunda, que llega palabra por palabra.
2. En la tercera, busca el código `202` y el encabezado `Location`.
3. Consulta la operación enseguida y otra vez a los diez segundos. Detén la API con Ctrl+C.

**Qué observar:** con `Accept: text/event-stream` la respuesta llega en eventos `delta` y termina con `fuente` y `fin`; la opción `-N` le dice a `curl` que no espere el final para mostrar. El informe no bloquea a nadie: el `202` vuelve al instante con la dirección de la operación, que pasa de `en-curso` a `terminada` con su resultado. Es el mismo contrato que usaría el panel de tickets con el asistente real. Si el puerto 8791 está ocupado, cámbialo en el programa y en los comandos.

## Las herramientas que necesita cada nivel

Cada peldaño de la escalera agregó piezas. Esta tabla las junta con ejemplos del mercado, abiertos y comerciales. Ninguno es una recomendación: son nombres para buscar y comparar.

| Nivel | Pieza | Ejemplos del mercado |
|---|---|---|
| Base común | Puerta a los modelos, trazas, evaluación, secretos | LiteLLM; Langfuse, Arize Phoenix, OpenTelemetry; promptfoo, Ragas; Vault o el gestor de secretos de la nube |
| 1 · Generación contextualizada | Modelos, índice vectorial, lectura de documentos | Ollama y proveedores por API; pgvector, Qdrant, OpenSearch; Docling, Unstructured |
| 2 · Interacciones personalizadas | Identidad, sesión, memoria, canales | Keycloak o el proveedor de identidad de la empresa; Redis o Valkey; PostgreSQL |
| 3 · Automatizaciones con herramientas | Servidores **MCP** (*Model Context Protocol*), políticas, orquestación, colas | SDK oficiales de MCP; OPA, Cedar; Temporal, n8n; RabbitMQ |
| 4 · Agentes con objetivos | Marco de agentes, bus de eventos | LangGraph y los SDK de agentes de los proveedores; Kafka, NATS |
| 5 · Modelos ajustados | Ajuste, registro de modelos, servir modelos | Unsloth, Axolotl o los servicios de ajuste de los proveedores; MLflow; vLLM |

Dos observaciones. La fila de la base común es la más importante y la que menos se ve en las demos: sin ella, ninguna otra fila se puede medir. Y la mayoría de las piezas no son «de IA»: identidad, colas, bases relacionales, orquestadores. Un equipo que ya opera bien sus sistemas tiene la mitad del camino hecho. Cómo se opera un modelo propio en producción está en [IA en producción](https://aaramirez.github.io/mlops/temario.html), y el despliegue y el monitoreo en general, en [DevOps](https://aaramirez.github.io/devops/temario.html).

## Casos por área: dirección, red, sistemas, ventas, atención, finanzas, legal, personas y compras

La segunda parte de la pregunta de la directora era cómo repetir el camino en otras áreas. La buena noticia es que casi nada se construye de cero: la puerta, las trazas, la batería, el recuperador con permisos y el registro de herramientas ya existen. Cada caso nuevo reutiliza la plataforma y agrega lo propio.

| Área | Caso | Nivel inicial | Pieza técnica que más pesa |
|---|---|---|---|
| Dirección | Preguntas en lenguaje natural sobre los indicadores del mes | 1 | Consultas de solo lectura sobre un modelo de datos con definiciones fijas; la respuesta cita la consulta |
| Red (operaciones técnicas) | El agente de avería masiva | 4 | Eventos del monitoreo, presupuestos y un punto de control humano |
| Sistemas | Asistente de incidentes con los procedimientos de operación | 1 → 3 | **RAG** (*Retrieval-Augmented Generation*, responder con fragmentos recuperados) sobre procedimientos y herramientas de solo lectura sobre los registros |
| Ventas | Borrador de propuesta comercial con los datos del cliente | 2 | Plantillas versionadas y datos del CRM filtrados por permisos |
| Atención | El asistente de este curso | 1 → 4 | Todas las del curso |
| Finanzas | Extraer facturas de proveedores y conciliar pagos | 1 → 3 | Salidas estructuradas validadas contra el sistema contable; nada se paga sin aprobación |
| Legal | Revisar contratos contra las cláusulas estándar | 1 | Extracción con citas al párrafo; marca diferencias, no decide |
| Personas | Preguntas sobre políticas internas | 1 → 2 | RAG con permisos por rol; los datos personales de los empleados quedan fuera |
| Compras | Comparar cotizaciones de proveedores | 1 → 3 | Extracción a un esquema común y aprobación de la compra |

El catálogo completo de casos, con su valor y su prioridad para el negocio, está en [Casos por área de IA en la empresa](https://aaramirez.github.io/adopcion-de-ia/13-casos-por-area.html). La regla técnica es la misma que en el capítulo 1: cada caso empieza en el nivel más bajo que resuelve el problema y sube solo cuando el anterior cumple su meta.

## El plan técnico de 12 meses

> **Imagínalo así.** Una mudanza grande no se hace en un día. Primero se contrata el camión y se consiguen las cajas, después se embala por cuartos, se lleva lo esencial, se instala la cocina antes de traer las visitas, y recién al final se cuelgan los cuadros. Si cuelgas los cuadros antes de que lleguen las paredes, no tienes dónde colgarlos.

El plan técnico es el orden en que se construyen las piezas, con lo que tiene que estar listo para pasar a la siguiente etapa. El plan de adopción de la empresa (presupuesto, personas, comunicación y la decisión de seguir o cerrar cada piloto) está en [Pilotos que escalan](https://aaramirez.github.io/adopcion-de-ia/11-pilotos-que-escalan.html). Este es el de ingeniería:

| Meses | Etapa | Qué se construye | Para pasar a la siguiente |
|---|---|---|---|
| 1-2 | Fundación | Puerta a los modelos, trazas, secretos, identidad, la batería mínima en CI | Toda llamada pasa por la puerta y tiene traza |
| 3-4 | Nivel 1 | Plantillas versionadas, salidas con esquema, RAG con citas para el equipo de reclamos | 80 % de respuestas correctas y ninguna sin fuente |
| 5-6 | Nivel 2 | Sesión, memoria con permisos, canales, filtro por rol en la búsqueda | Ningún caso de permisos falla en la batería |
| 7-9 | Nivel 3 | Servidores MCP, herramientas, política, aprobaciones, flujos, revisión de seguridad | Dos semanas en modo sombra sin acciones incorrectas |
| 10-12 | Piloto de nivel 4 | Agente de avería masiva con presupuesto y botón de parada | Tres eventos reales en sombra y uno con ejecución supervisada |

Dos dependencias se rompen con frecuencia. La primera: empezar el nivel 3 antes de tener servidores MCP de facturación y órdenes, y terminar escribiendo integraciones a mano que después hay que tirar. La segunda: dejar la revisión de seguridad para después del piloto del agente, cuando el agente ya tiene permisos de escritura.

> **Laboratorio interactivo: El plan de 12 meses: mueve los hitos**
>
> Cada fila es un hito con su duración. Mueve el mes de inicio de cada uno y mira el diagrama de Gantt: las dependencias que se rompen se marcan, y la lectura explica qué hito empieza antes de que esté listo lo que necesita.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-con-ia/20-integrar-y-escalar.html#20-lab-2

## Principios de operación: empezar angosto, el modelo más pequeño, humano en el bucle y cambios reversibles

Cuatro principios resumen cómo se opera todo lo anterior, y valen para cualquier área:

- **Empezar angosto.** Un equipo, un tipo de consulta, una métrica con línea base. El asistente empezó con diez agentes y tres temas, no con los 90 agentes y todos los temas.
- **El modelo más pequeño que alcanza.** Se elige con la batería, no con la intuición, y el enrutador del capítulo 14 manda a un modelo más grande solo lo que lo necesita. Cada respuesta cuesta menos y llega antes.
- **Humano en el bucle donde importa.** No en todo, porque nadie aprueba mil cosas por día con atención, sino en lo irreversible, en lo caro y en lo nuevo. La política del capítulo 11 decide dónde.
- **Cambios reversibles.** Los prompts, los modelos y los umbrales se cambian por configuración, con versión, detrás de un interruptor y con la posibilidad de volver atrás en minutos. Un cambio que no se puede deshacer necesita más revisión que uno que sí.

> **En la práctica.** **El portal de clientes, sin escribir un asistente nuevo.** El equipo del portal integró el asistente en tres semanas. No construyó RAG, ni memoria, ni trazas: consumió `POST /api/v1/consultas` con SSE y su propio token de servicio, con un alcance distinto. Para el canal de clientes se agregó una versión de la plantilla con otro tono, un filtro que deja fuera los documentos internos y una regla en la política: desde el portal no se proponen reembolsos, solo se abre un ticket. La batería sumó 40 casos del canal nuevo, incluidos los intentos de inyección directa que en el panel interno eran raros. El piloto empezó con el 5 % de las visitas del portal.

## Riesgos y ética

Este curso trató la seguridad, la privacidad de los datos en el contexto y en los registros, y el control de las acciones. Hay otra familia de riesgos que no se resuelve con código: el sesgo en las decisiones que el asistente ayuda a tomar, la transparencia con los clientes sobre cuándo les responde una IA, los derechos sobre los textos generados y la regulación que ya alcanza a algunos usos. Una empresa que lleva la IA a todas sus áreas necesita una evaluación de impacto para cada caso y un responsable que la firme. Todo eso es el tema de [IA responsable](https://aaramirez.github.io/ia-responsable/temario.html), y conviene leerlo antes de abrir un asistente a los clientes, no después.

> **Un caso real.** **Avisar que hay una IA.** Varios marcos regulatorios recientes, entre ellos la Ley de IA europea, piden que una persona sepa cuándo está conversando con un sistema de IA y no con otra persona. Para el asistente interno es fácil: los agentes lo saben. Para el portal de clientes, el equipo agregó una línea fija al abrir la conversación, una marca en cada respuesta generada y la opción de pedir una persona en cualquier momento. Son tres cambios de interfaz, pero salen de una decisión que no es técnica.

## De la demo del viernes al producto

*Diagrama: **La ruta completa.** Es la misma figura del capítulo 1, ahora con lo que quedó construido en cada franja. Arriba, el mapa: la escalera y el envoltorio determinista. En cada nivel, las piezas que funcionan hoy: la puerta, las plantillas, el esquema y el RAG con citas (nivel 1); la sesión, la memoria y los canales (nivel 2); las herramientas, los servidores MCP, las aprobaciones y los flujos (nivel 3); el agente de averías y el clasificador propio (niveles 4 y 5). Abajo, la base que acompaña a todos: patrones, batería, trazas, defensa en capas, prompts de producción y la API. La flecha de la derecha vuelve al principio: un caso nuevo en otra área empieza otra vez por el nivel 1, con toda la base ya hecha.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/20-integrar-y-escalar.html#20-diagrama-3))

> **Laboratorio interactivo: Proyecto: el asistente sube del nivel 1 al 3**
>
> Elige el nivel del asistente y un pedido. Mira la petición HTTP, las piezas de la arquitectura que se encienden y la respuesta, en JSON o en eventos SSE. En el nivel 3, el reembolso devuelve `202 Accepted` y espera a que la supervisora apruebe.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-con-ia/20-integrar-y-escalar.html#20-lab-1

La demo del viernes y el asistente de hoy usan el mismo modelo pequeño. Lo que cambió es todo lo que hay alrededor: un contexto que se consolida y se versiona, salidas que el código valida, memoria con permisos, herramientas con contrato, aprobaciones, flujos, un agente con límites, una batería que decide qué se publica, trazas para cada respuesta, una defensa que no depende de que el modelo se porte bien y una API que cualquier equipo puede usar. Eso es una aplicación con IA.

## La idea clave

Un camino por niveles, cada uno con su arquitectura, sus KPIs y su plan. El asistente se integra como cualquier servicio, con una API REST predecible, SSE para mostrar la respuesta mientras se escribe y `202 Accepted` para lo que tarda o espera a una persona. Cada área nueva reutiliza la base común y sube la escalera desde el primer peldaño, con un plan técnico que respeta las dependencias y con cuatro principios: empezar angosto, el modelo más pequeño que alcanza, humano en el bucle donde importa y cambios reversibles.

## Pruébate

### Pruébate

- **¿Por qué la respuesta «no lo sé» del asistente se devuelve con `200 OK` y no con un código de error?**
  Respuesta: Porque es una respuesta válida y esperada: el servicio funcionó y decidió abstenerse por falta de evidencia. Los códigos de error son para cuando el pedido no se pudo atender (entrada inválida, sin permiso, modelo caído).
- **¿Cuándo conviene SSE y cuándo `202 Accepted`?**
  Respuesta: SSE, cuando la respuesta tarda segundos y se quiere mostrar mientras se escribe. `202 Accepted`, cuando la tarea tarda minutos o espera a una persona: se devuelve la dirección de una operación que el cliente consulta o que avisa por webhook.
- **¿Por qué el texto que llega en los eventos `delta` se muestra como borrador?**
  Respuesta: Porque el guardrail de salida necesita la respuesta completa para revisarla. El evento `fin` la confirma; si el guardrail la bloquea, un evento `error` reemplaza el borrador.
- **Un equipo quiere empezar el nivel 3 en el mes 6, pero los servidores MCP de facturación estarán listos en el mes 7. ¿Qué riesgo corre?**
  Respuesta: Escribir integraciones a mano con facturación para no esperar, que después hay que tirar o mantener en paralelo, y llegar al nivel 3 sin el control de permisos que da el servidor MCP.
- **Nombra los cuatro principios de operación del capítulo.**
  Respuesta: Empezar angosto, el modelo más pequeño que alcanza, humano en el bucle donde importa (lo irreversible, lo caro y lo nuevo) y cambios reversibles (por configuración, con versión y con vuelta atrás).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué hace el encabezado `Last-Event-ID` en SSE y cómo permite retomar un flujo de eventos después de una desconexión?
   Pista: mira la especificación de HTML sobre *server-sent events*.
2. ¿Qué es el formato de errores *Problem Details* ([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457)) y en qué se parece al sobre de error de los lineamientos?
3. ¿Qué es la limitación de tasa con cubeta de fichas (*token bucket*) y cómo se usaría para limitar los tokens de modelo por equipo?
4. ¿Qué es un despliegue canario (*canary release*) y en qué se diferencia de un despliegue azul-verde?
5. ¿Qué es la ley de Conway y qué dice sobre la forma de una plataforma compartida que usan varios equipos?

## Para saber más

### Para saber más

- [Usar eventos enviados por el servidor](https://developer.mozilla.org/es/docs/Web/API/Server-sent_events/Using_server-sent_events) · MDN, en español
- [RFC 9110: semántica de HTTP](https://www.rfc-editor.org/rfc/rfc9110.html) · el significado de cada código de estado, en inglés
- [Pilotos que escalan, en IA en la empresa](https://aaramirez.github.io/adopcion-de-ia/11-pilotos-que-escalan.html) · curso del sitio
- [IA responsable](https://aaramirez.github.io/ia-responsable/temario.html) · curso del sitio
