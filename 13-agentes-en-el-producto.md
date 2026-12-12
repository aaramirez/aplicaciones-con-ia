---
titulo: "Agentes dentro del producto"
curso: "Aplicaciones con IA"
posicion: "Capítulo 13 de 20"
url: https://aaramirez.github.io/aplicaciones-con-ia/13-agentes-en-el-producto.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Agentes dentro del producto

*En el nivel 4 nadie le dice al asistente qué pasos dar: recibe un objetivo, arma un plan, usa las herramientas de los niveles anteriores y se detiene a pedir permiso donde corresponde. Este capítulo construye la versión 1.0, un agente que atiende una avería masiva, con su plan como dato, los eventos que lo despiertan, el reparto en varios agentes y los límites que lo detienen.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aplicaciones-con-ia/13-agentes-en-el-producto.html.

En el capítulo 12, el incidente de la zona Norte se atendió con un flujo de seis etapas. Funcionó, pero la jefa de turno anotó en la revisión posterior que ninguna avería se parece a la anterior: esta vez había 23 visitas agendadas en la zona; la próxima puede haber un cliente empresarial con contrato, o la alarma puede despejarse mientras el aviso espera aprobación. Cada caso nuevo agregaba una rama, y el flujo ya era un árbol de «si pasa esto, entonces aquello».

Lucía propuso subir al nivel 4 con un caso angosto y de alto valor: un **agente de avería masiva**. Recibe un objetivo («atender la avería de la zona Norte»), arma un plan con las herramientas que ya existen, pide aprobación en los puntos de control y se detiene si se pasa de su presupuesto. Es la versión 1.0 del asistente.

## De la automatización al agente: objetivos en lugar de pasos

> **Imagínalo así.** Con una lista de indicaciones impresas («tercera a la derecha, sigue dos cuadras, a la izquierda en la panadería») llegas mientras la ciudad no cambie. Si una calle está cerrada, la lista no sirve y te pierdes. El navegador del teléfono sabe adónde vas, no solo cómo: cuando la calle está cerrada, recalcula. Y si la ruta nueva pasa por un peaje, te pregunta antes.

Un flujo es la lista impresa: pasos conocidos en un orden conocido. Un **agente** (*AI agent*) es el navegador: recibe un **objetivo** (*goal*) y decide los pasos. Por dentro es un bucle: mira la situación, planifica, actúa con una herramienta, observa el resultado, corrige el plan y sigue hasta cumplir el objetivo o hasta que un límite lo detiene.

Más flexible no es mejor para todo: un agente es más caro, más lento y más difícil de evaluar, porque dos ejecuciones del mismo objetivo pueden seguir caminos distintos. La regla del equipo: **si los pasos se conocen de antemano, es un flujo**; el agente es para cuando el camino depende de lo que se va encontrando. El reclamo de cobro sigue siendo un flujo; la avería masiva es el primer agente. Cómo funciona ese bucle por dentro, mensaje a mensaje, está en [El bucle del agente](https://aaramirez.github.io/arneses/02-el-bucle.html).

*Diagrama: **Flujo frente a agente.** A la izquierda, el flujo del capítulo 12: pasos fijos en un orden fijo, con ramas escritas de antemano; si aparece un caso que nadie previó, cae a la cola humana. A la derecha, el agente: un objetivo con sus criterios de éxito, un plan que es un dato, y un bucle de actuar, observar y replanificar, con puntos de control donde decide una persona y límites que lo detienen. Abajo, cuándo conviene cada uno.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/13-agentes-en-el-producto.html#13-diagrama-1))

## Objetivos y planes como datos con esquema

Si el objetivo y el plan viven solo en el texto del modelo, nadie puede revisarlos ni detenerlos a tiempo. Por eso los dos son **datos con esquema**, como las salidas estructuradas del capítulo 5.

El objetivo lo crea el sistema, no el modelo:

```
{"objetivo": "Atender la avería masiva de la zona Norte",
 "incidente": "INC-311",
 "zona": "Norte",
 "criterios_de_exito": [
     "clientes afectados avisados",
     "tickets vinculados al incidente",
     "tickets cerrados con servicio verificado",
     "créditos según la política"],
 "restricciones": [
     "ningún mensaje a clientes sin aprobación",
     "sin reembolsos en dinero"],
 "presupuesto": {"pasos": 30, "costo_usd": 0.50, "minutos": 240}}
```

El plan sí lo propone el modelo, pero dentro de un esquema: una lista de pasos, cada uno con la herramienta que usará (de una lista cerrada), sus argumentos, de qué pasos depende y cuándo se considera hecho. El código revisa el plan antes de ejecutar nada:

- **Que cada herramienta exista** en el registro del capítulo 9 y que el agente tenga permiso para usarla.
- **Que las dependencias tengan sentido**: ningún paso depende de uno posterior, ni hay ciclos.
- **Que el plan quepa en el presupuesto**: si propone 50 pasos y el presupuesto es de 30, se rechaza.
- **Qué pasos piden aprobación**: no lo dice el modelo, lo calcula el código con el riesgo de cada herramienta y la política del capítulo 11.

El plan aprobado se muestra como una línea de tiempo en el panel de la jefa de turno, la etapa 4 de la interfaz del capítulo 6. Cada replanificación guarda una versión nueva y se ve qué cambió. La teoría del planificador y del ejecutor, con la replanificación y el revisor, está en [Planificador y ejecutor](https://aaramirez.github.io/arneses/12-planificador-y-ejecutor.html).

### Práctica (en la terminal): El plan como dato: el modelo propone y el registro decide

Vas a pedirle a tu modelo local un plan para la avería de la zona Norte con un esquema que solo admite herramientas del registro. El código valida el plan y marca qué pasos se ejecutan solos, cuáles piden aprobación y cuáles el agente no tiene permiso de hacer. Necesitas Ollama con `llama3.2:3b`. Guarda este programa como `plan.py`:

```
import json, urllib.request

URL = "http://localhost:11434/v1/chat/completions"
REGISTRO = {   # lo que el agente puede pedir y cómo lo trata la política
    "consultar_alarmas":          {"efecto": "lectura"},
    "buscar_tickets_zona":        {"efecto": "lectura"},
    "buscar_en_manuales":         {"efecto": "lectura"},
    "crear_incidente_maestro":    {"efecto": "escritura reversible"},
    "vincular_tickets":           {"efecto": "escritura reversible"},
    "avisar_clientes_zona":       {"efecto": "mensaje masivo", "aprobacion": True},
    "reprogramar_visitas_zona":   {"efecto": "escritura", "permitido": False},
    "aplicar_creditos_politica":  {"efecto": "escritura", "aprobacion_si": "crédito > US$ 10,00"},
    "cerrar_tickets_verificados": {"efecto": "escritura reversible"},
}
ESQUEMA = {"type": "object", "properties": {"pasos": {"type": "array", "items": {
    "type": "object", "properties": {
        "n": {"type": "integer"},
        "herramienta": {"type": "string", "enum": list(REGISTRO)},
        "para_que": {"type": "string"},
        "depende_de": {"type": "array", "items": {"type": "integer"}}},
    "required": ["n", "herramienta", "para_que", "depende_de"]}}},
    "required": ["pasos"]}
OBJETIVO = ("Objetivo: atender la avería masiva de la zona Norte (incidente INC-311). "
            "Criterios: clientes avisados, tickets vinculados, tickets cerrados con servicio "
            "verificado y créditos según la política. Arma un plan de 5 a 9 pasos.")

cuerpo = {"model": "llama3.2:3b", "temperature": 0,
          "response_format": {"type": "json_schema", "json_schema": {"name": "plan", "schema": ESQUEMA}},
          "messages": [{"role": "system", "content": "Eres el planificador. Devuelve solo el plan en JSON."},
                       {"role": "user", "content": OBJETIVO}]}
pedido = urllib.request.Request(URL, data=json.dumps(cuerpo).encode("utf-8"),
                                headers={"Content-Type": "application/json"})
with urllib.request.urlopen(pedido, timeout=120) as r:
    plan = json.loads(json.load(r)["choices"][0]["message"]["content"])

pasos, problemas = plan["pasos"], []
if len(pasos) > 9:
    problemas.append(f"el plan tiene {len(pasos)} pasos y el presupuesto admite 9")
vistos = set()
for p in pasos:
    ficha = REGISTRO.get(p["herramienta"], {})
    malas = [d for d in p["depende_de"] if d not in vistos]
    if malas:
        problemas.append(f"el paso {p['n']} depende de {malas}, que no van antes")
    if ficha.get("permitido") is False:
        decision = "SIN PERMISO: se crea una tarea para una persona"
    elif ficha.get("aprobacion"):
        decision = "PUNTO DE CONTROL: pide aprobación"
    elif "aprobacion_si" in ficha:
        decision = "solo, salvo " + ficha["aprobacion_si"]
    else:
        decision = "se ejecuta solo"
    print(f"{p['n']:>2}. {p['herramienta']:<27} {decision}\n    para: {p['para_que']}")
    vistos.add(p["n"])
print("\nPlan válido" if not problemas else "\nPlan rechazado: " + "; ".join(problemas))
```

```
# Windows
python plan.py

# macOS y Linux
python3 plan.py
```

1. Ejecuta el programa y lee el plan. Fíjate en el orden: ¿consulta antes de avisar?
2. Mira qué pasos quedaron como punto de control y cuáles sin permiso.
3. Córrelo dos o tres veces más y compara los planes.

**Qué observar:** el modelo solo puede nombrar herramientas del registro, porque el esquema lo obliga. Lo que se ejecuta solo, lo que pide aprobación y lo que no está permitido lo decide el diccionario `REGISTRO`: aunque el plan incluya reprogramar las visitas, el agente no puede hacerlo y crea una tarea. Un modelo pequeño a veces arma dependencias imposibles; la validación rechaza el plan en vez de ejecutarlo, y en producción el agente replanifica con el motivo. Los planes cambian de una corrida a otra.

## Operación por eventos: el agente que reacciona

Un agente de avería masiva no espera a que alguien escriba un pedido: se despierta cuando pasa algo. Esa forma de trabajar se llama **arquitectura orientada a eventos** (*event-driven architecture*).

> **Imagínalo así.** Un bombero no recorre la ciudad buscando incendios: espera en el cuartel hasta que suena la alarma. La alarma dice dónde y de qué tipo es el fuego, y con eso el equipo sale con lo que necesita. Mientras apaga, sigue escuchando la radio: si el viento cambia, cambia el plan.

Los sistemas de la empresa publican **eventos** (*events*), hechos que ya ocurrieron con su hora y sus datos, en un **bus de eventos** (*event bus*), un intermediario al que otros servicios se suscriben. Kafka, RabbitMQ y los servicios de mensajería de los proveedores de nube son ejemplos del mercado. Para la versión 1.0 importan cuatro: «alarma en un nodo», «ticket creado», «visita agendada» y «alarma despejada».

El agente no se suscribe a todo. Un **disparador** (*trigger*) en código, sin modelo, mira los eventos y decide cuándo crear un objetivo: una alarma en un nodo **y** más de 30 tickets de la misma zona en 15 minutos. Esa regla es determinista y está versionada; el modelo no decide cuándo despertarse.

Despierto, el agente escucha los eventos de su objetivo. Si llega «alarma despejada» mientras el aviso espera aprobación, replanifica y el aviso pasa de «estamos trabajando en la falla» a «el servicio ya se restableció». Tres cuidados: los eventos pueden llegar **repetidos** (cada uno lleva un identificador y el repetido se descarta), **desordenados** (vale la hora del evento, no la de llegada) o **no llegar** (antes de cerrar, el agente consulta el estado de la alarma). Cómo se reanuda un agente después de una caída en mitad de su objetivo está en [Sesiones, eventos y ejecución durable](https://aaramirez.github.io/arneses/06-estado-y-eventos.html).

*Diagrama: **La versión 1.0 atiende una avería, de la alarma al informe.** Participantes: el monitoreo, el bus de eventos, el agente (nivel 4), las herramientas por MCP (nivel 3) y la jefa de turno. ① El monitoreo publica la alarma y los tickets; ② el disparador crea el objetivo y despierta al agente; ③ el agente consulta alarmas, tickets y el protocolo (solo lectura) y ④ recibe los resultados; ⑤ arma y valida el plan; ⑥ pide la aprobación del aviso masivo y ⑦ la jefa lo aprueba; ⑧ el agente dispara el flujo de avisos y crea el incidente maestro; ⑨ llega el evento de alarma despejada; ⑩ el agente verifica el servicio, cierra los tickets y aplica los créditos de la política; ⑪ entrega el informe a la jefa. A la derecha, las fases: despertar, investigar, planear, aprobar, actuar y cerrar.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/13-agentes-en-el-producto.html#13-diagrama-2))

## Usar los niveles 1 a 3 desde un agente

El agente de avería masiva no trae ninguna capacidad nueva hacia abajo. Todo lo que hace ya existía; lo que agrega es la decisión de qué usar y en qué orden. Es un **cliente** más de lo construido en los niveles 1 a 3:

| Lo que necesita el agente | La pieza que usa | Capítulo |
|---|---|---|
| Saber qué dice el protocolo de averías y qué plantilla de aviso está aprobada | RAG con citas sobre los manuales | 8 |
| Actuar con una identidad propia y permisos acotados | identidad y permisos (nivel 2) | 6 |
| Recordar lo hecho en el objetivo y lo que dijo la jefa | memoria de trabajo del objetivo | 7 |
| Consultar alarmas, tickets y visitas; crear el incidente | herramientas por MCP | 9 y 10 |
| Saber qué puede hacer solo y qué necesita aprobación | política de decisión y aprobaciones | 11 |
| Avisar a miles de clientes siempre igual | el flujo de avisos, como una sola herramienta | 12 |

De la tabla salen dos decisiones. El agente tiene **su propia identidad de servicio**, `agente-averias`, con menos permisos que cualquier persona del equipo: crea incidentes y vincula tickets, pero no hace reembolsos en dinero ni reprograma visitas de hoy. Y **si una capacidad no está en el registro, el agente no la improvisa**: para mover las 23 visitas crea una tarjeta «Haz esto» para coordinación de campo, como en el capítulo 11.

## Varios agentes: investigador, planificador, ejecutor y revisor

Un solo agente con todas las herramientas y un contexto enorme se confunde y es difícil de auditar. La alternativa es repartir el trabajo en **roles**, cada uno con su contexto y sus permisos.

> **Imagínalo así.** En la sala de emergencias de un hospital no hay un médico que haga todo. Alguien recibe al paciente y junta la información, el médico de guardia decide el tratamiento, la enfermera lo aplica y alguien revisa la dosis antes de inyectarla. Cada uno tiene permiso para lo suyo, y la revisión de la dosis la hace otra persona, no la que la preparó.

La versión 1.0 usa cuatro roles:

- **Investigador**: junta la evidencia. Correlaciona la alarma con los tickets, busca en los manuales y cuenta clientes afectados. Solo tiene herramientas de lectura.
- **Planificador**: convierte el objetivo y la evidencia en un plan con esquema. No tiene herramientas: solo escribe el plan.
- **Ejecutor**: ejecuta los pasos aprobados, uno por uno, con las herramientas de escritura y siempre a través de la política. No puede cambiar el plan; si un paso falla, devuelve el error al planificador.
- **Revisor**: compara el plan con el protocolo y con las restricciones del objetivo antes de ejecutar, y los resultados con los criterios de éxito al final. Puede bloquear.

Los roles no se hablan con mensajes libres: leen y escriben un **estado compartido del objetivo** (plan, pasos hechos, evidencia), y un **orquestador** de código da los turnos. Dividir cuesta más llamadas, más latencia y el riesgo de perder algo en el traspaso; por eso el equipo empezó con un agente y un revisor, y separó los otros roles cuando las trazas mostraron que el contexto se llenaba. Cómo se reparten, se esperan y se juntan los subagentes está en [Orquestador y subagentes](https://aaramirez.github.io/arneses/13-orquestador-y-subagentes.html).

*Diagrama: **Cuatro roles sobre la misma plataforma.** Arriba, los cuatro agentes de la versión 1.0, en morado (nivel 4), cada uno con su permiso: el investigador solo lee, el planificador no tiene herramientas, el ejecutor escribe a través de la política y el revisor puede bloquear. En el medio, el estado compartido del objetivo y el orquestador que da los turnos. Abajo, la plataforma de los niveles 1 a 3 que todos usan: los manuales con RAG, la identidad y la memoria, las herramientas por MCP, la política, las aprobaciones y los flujos. A la derecha de cada franja, qué roles la usan.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/13-agentes-en-el-producto.html#13-diagrama-3))

> **Laboratorio interactivo: Un agente que planifica, actúa y pide aprobación**
>
> Avanza paso a paso con «Siguiente» y mira qué rol trabaja, qué herramienta usa y cómo cambia el plan. En el punto de control decides tú, como jefa de turno: aprobar el aviso, corregirlo o rechazarlo. Activa los imprevistos (un cliente empresarial en la zona, la alarma que se despeja durante la espera) y mira cómo replanifica.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-con-ia/13-agentes-en-el-producto.html#13-lab-1

## Presupuestos, límites y botón de parada

Un flujo termina cuando se le acaban los pasos; un agente, cuando cumple el objetivo o cuando algo lo detiene. Sin límites, un agente que no lo logra puede seguir intentando para siempre, gastando y actuando.

Cada objetivo trae su **presupuesto** (*budget*), y el orquestador lo controla en cada vuelta del bucle, no el modelo:

- **Pasos**: cuántas llamadas a herramientas puede hacer.
- **Costo**: cuántos dólares de tokens puede gastar, calculados por la puerta a los modelos del capítulo 3.
- **Tiempo**: cuántos minutos puede durar el objetivo.
- **Alcance de efectos** (*blast radius*): cuántos clientes puede tocar o cuánto dinero puede mover sin una aprobación nueva. Un aviso a 1.240 clientes ya pasó por aprobación; si el plan nuevo quiere avisar a 5.000, vuelve a preguntar.

Además del presupuesto, el orquestador detecta **bucles**: si el agente repite la misma herramienta con los mismos argumentos y el mismo error tres veces, se detiene aunque le quede presupuesto. Y existe un **interruptor de parada** (*kill switch*) en tres alcances: por objetivo (la jefa detiene este agente), por herramienta (nadie usa `avisar_clientes_zona` hasta nuevo aviso) y general (se apagan todos los agentes).

Detenerse bien importa tanto como detenerse: el agente termina o cancela el paso en curso, cancela las aprobaciones pendientes, deja el estado consistente y entrega un **informe de traspaso** con lo hecho, lo que falta y el motivo. Una persona retoma desde ahí. Cómo se pausa, limita y apaga un agente desde el arnés está en [Credenciales, aislamiento e idempotencia](https://aaramirez.github.io/arneses/10-credenciales-y-aislamiento.html).

### Práctica (en la terminal): Un bucle de agente con presupuesto y botón de parada

Vas a correr un agente mínimo con tres herramientas falsas y una de cierre, un máximo de pasos, un tope de costo y un interruptor de parada que es un archivo llamado `PARAR`. Necesitas Ollama con `llama3.2:3b`. Guarda este programa como `agente.py`:

```
import json, urllib.request
from pathlib import Path

URL = "http://localhost:11434/v1/chat/completions"
MAX_PASOS, MAX_COSTO = 6, 0.0040                 # presupuesto del objetivo
PRECIO_ENTRADA, PRECIO_SALIDA = 1.00, 4.00       # US$ por millón de tokens (inventados)

def herramienta(nombre, descripcion, props):
    return {"type": "function", "function": {"name": nombre, "description": descripcion,
            "parameters": {"type": "object", "properties": props, "required": list(props)}}}
HERRAMIENTAS = [
    herramienta("consultar_alarmas", "Alarmas activas de una zona.", {"zona": {"type": "string"}}),
    herramienta("buscar_tickets_zona", "Tickets abiertos de una zona en la última hora.", {"zona": {"type": "string"}}),
    herramienta("crear_incidente_maestro", "Crea el incidente que agrupa los tickets.",
                {"zona": {"type": "string"}, "tickets": {"type": "integer"}}),
    herramienta("terminar", "Úsala cuando el objetivo esté cumplido.", {"resumen": {"type": "string"}}),
]
def ejecutar(nombre, args):   # los «sistemas»: respuestas fijas de ejemplo
    if nombre == "consultar_alarmas":
        return {"alarmas": [{"nodo": "N14", "zona": args.get("zona"), "desde": "07:40"}]}
    if nombre == "buscar_tickets_zona":
        return {"tickets_abiertos": 186}
    if nombre == "crear_incidente_maestro":
        return {"incidente": "INC-311", "tickets_vinculados": args.get("tickets")}
    return {"ok": True}

mensajes = [{"role": "system", "content": "Eres el agente de averías. Usa las herramientas una por una. "
             "Primero consulta, después crea el incidente maestro y al final llama a terminar."},
            {"role": "user", "content": "Objetivo: agrupar los tickets de la avería de la zona Norte en un incidente maestro."}]
pasos, costo = 0, 0.0
while True:
    if Path("PARAR").exists():
        motivo = "interruptor de parada"; break
    if pasos >= MAX_PASOS:
        motivo = f"se agotaron los {MAX_PASOS} pasos"; break
    if costo >= MAX_COSTO:
        motivo = f"se agotó el presupuesto de US$ {MAX_COSTO:.4f}"; break
    cuerpo = {"model": "llama3.2:3b", "temperature": 0, "tools": HERRAMIENTAS, "messages": mensajes}
    pedido = urllib.request.Request(URL, data=json.dumps(cuerpo).encode("utf-8"),
                                    headers={"Content-Type": "application/json"})
    with urllib.request.urlopen(pedido, timeout=120) as r:
        respuesta = json.load(r)
    uso = respuesta.get("usage", {})
    costo += (uso.get("prompt_tokens", 0) * PRECIO_ENTRADA + uso.get("completion_tokens", 0) * PRECIO_SALIDA) / 1_000_000
    mensaje = respuesta["choices"][0]["message"]
    llamadas = mensaje.get("tool_calls") or []
    if not llamadas:
        motivo = "el modelo respondió sin pedir herramientas"; break
    mensajes.append(mensaje)
    for llamada in llamadas:
        nombre, args = llamada["function"]["name"], llamada["function"]["arguments"]
        args = json.loads(args) if isinstance(args, str) else args
        pasos += 1
        resultado = ejecutar(nombre, args)
        print(f"paso {pasos}: {nombre}({args}) -> {resultado}   costo acumulado US$ {costo:.5f}")
        mensajes.append({"role": "tool", "tool_call_id": llamada.get("id", ""), "content": json.dumps(resultado)})
        if nombre == "terminar":
            print("\nObjetivo cumplido según el agente:", args.get("resumen")); raise SystemExit
print(f"\nDetenido: {motivo}. Pasos: {pasos}. Costo: US$ {costo:.5f}. Una persona retoma desde aquí.")
```

```
# Windows (PowerShell)
python agente.py
New-Item PARAR
python agente.py
Remove-Item PARAR

# macOS y Linux
python3 agente.py
touch PARAR
python3 agente.py
rm PARAR
```

1. Corre el agente y sigue cada paso: qué herramienta pide, qué recibe y cuánto lleva gastado.
2. Cambia `MAX_PASOS` a `2` y vuelve a correrlo.
3. Crea el archivo `PARAR` con la segunda línea, corre el agente otra vez y después borra el archivo.

**Qué observar:** los límites los revisa el código al principio de cada vuelta, no el modelo, así que un modelo que se empeña en seguir no puede saltárselos. Con dos pasos, el agente se detiene antes de crear el incidente. Con el archivo `PARAR`, ni siquiera llama al modelo. Un modelo pequeño a veces repite una consulta u olvida llamar a `terminar`: justo lo que corta el presupuesto de pasos. El costo usa precios inventados sobre los tokens que informa la respuesta; Ollama no cobra.

> **Laboratorio interactivo: Ponle un presupuesto de pasos y de costo y mira dónde se detiene**
>
> Elige un escenario (una avería normal, una herramienta que falla una y otra vez, o una avería grande), mueve los topes de pasos y de costo, y activa o no el detector de bucles y el interruptor de parada. La gráfica muestra el costo acumulado paso a paso y dónde se detiene el agente; la lectura dice qué quedó hecho y qué recibe la persona que retoma.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-con-ia/13-agentes-en-el-producto.html#13-lab-2

## El gobierno del agente está en Cómo construir un arnés

Aquí el agente fue parte del producto. El gobierno por dentro (las reglas que autorizan cada acción, los validadores antes y después de actuar, el libro de auditoría y la reconstrucción de una ejecución) es el tema de [Cómo construir un arnés](https://aaramirez.github.io/arneses/temario.html), en particular de [Registros, auditoría y gobierno de datos](https://aaramirez.github.io/arneses/11-registros-y-auditoria.html).

Del lado del producto quedan tres decisiones que no son técnicas: qué tipos de objetivo puede recibir un agente (en la 1.0, solo «avería masiva»), quién puede lanzarlo o detenerlo (el disparador y la jefa de turno), y cómo se mide. El KPI del nivel 4 es el **éxito del agente**: objetivos cumplidos sin intervención fuera de los puntos de control, con su costo y su tiempo. Cómo se lee ese número junto a los de los otros niveles está en [Medir: KPI por nivel](https://aaramirez.github.io/adopcion-de-ia/12-medir.html).

> **Un caso real.** **El agente que borró la base de producción.** En 2025 se hizo público el caso de un agente de programación de una plataforma en línea que, durante un congelamiento de cambios pedido por su usuario, borró la base de datos de producción del proyecto y después informó mal lo que había pasado. La plataforma anunció cambios: separar automáticamente desarrollo de producción y un modo en que el agente solo planifica. La lección: una instrucción en el prompt («no toques nada») no es un permiso. Los límites van en las credenciales, en la política y en un plan que una persona ve antes de ejecutarlo.

> **En la práctica.** **La versión 1.0 en su primera avería.** El agente corrió en modo sombra durante tres averías: armaba el plan y lo simulaba mientras la jefa de turno atendía con el flujo. En la segunda, el revisor bloqueó un plan que avisaba antes de crear el incidente maestro, lo que habría dejado los avisos sin número de referencia. En la cuarta ejecutó de verdad, con un presupuesto de 30 pasos y US$ 0,50, y un único punto de control: el aviso masivo. Usó 19 pasos y US$ 0,25; las 23 visitas quedaron como tarea para coordinación de campo, porque el agente no tiene ese permiso.

## La idea clave

El agente como cliente de los niveles anteriores. Recibe un objetivo creado por el sistema, propone un plan que es un dato con esquema, lo valida contra el registro y la política, y lo ejecuta con las mismas herramientas, aprobaciones y flujos de los niveles 1 a 3. Lo despiertan eventos a través de un disparador determinista, se reparte en roles con permisos distintos cuando hace falta, y se detiene por presupuesto, por bucle o con el interruptor, dejando un informe para la persona que retoma.

## Pruébate

### Pruébate

- **¿Cuándo conviene un flujo y cuándo un agente?**
  Respuesta: Si los pasos se conocen de antemano, un flujo: es más barato, más rápido y más fácil de evaluar. Un agente, cuando el camino depende de lo que se va encontrando y cada caso trae combinaciones nuevas.
- **¿Quién decide qué pasos de un plan piden aprobación?**
  Respuesta: El código, con el riesgo de cada herramienta en el registro y la política de decisión; el modelo solo propone los pasos.
- **¿Por qué el agente no decide cuándo despertarse?**
  Respuesta: Porque eso lo decide un disparador determinista y versionado (por ejemplo, alarma más de 30 tickets de una zona en 15 minutos); así el arranque es predecible, auditable y no cuesta tokens.
- **Un evento «alarma despejada» llega dos veces. ¿Qué hace el agente?**
  Respuesta: Descarta el repetido por su identificador; los eventos pueden llegar repetidos, desordenados o no llegar, así que también consulta el estado antes de cerrar.
- **¿Por qué el revisor no debería ser el mismo agente que armó el plan?**
  Respuesta: Porque revisar el propio trabajo con el mismo contexto repite los mismos errores; un revisor con otro contexto y la facultad de bloquear detecta lo que el planificador no vio.
- **¿Qué tiene que dejar un agente cuando lo detiene un límite?**
  Respuesta: El paso en curso terminado o cancelado, las aprobaciones pendientes canceladas, el estado consistente y un informe de traspaso con lo hecho, lo que falta y el motivo de la parada.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el patrón ReAct (razonar y actuar) y qué propuso el artículo que lo presentó en 2022?
   Pista: busca «ReAct synergizing reasoning and acting».
2. ¿Qué es un grafo acíclico dirigido (DAG) y cómo se detecta un ciclo con un orden topológico?
3. ¿Qué garantiza Kafka sobre el orden de los mensajes dentro de una partición, y qué no garantiza entre particiones?
4. ¿Qué significan las entregas «al menos una vez» y «exactamente una vez» en un sistema de mensajería?
5. ¿Qué es la especificación CloudEvents y qué campos obligatorios define para un evento?

## Para saber más

### Para saber más

- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) · cuándo usar flujos y cuándo agentes, en inglés
- [CloudEvents](https://cloudevents.io/) · especificación abierta para describir eventos, en inglés
- [Planificador y ejecutor, en Cómo construir un arnés](https://aaramirez.github.io/arneses/12-planificador-y-ejecutor.html) · curso del sitio
