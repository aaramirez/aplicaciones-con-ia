---
titulo: "Flujos de procesos con IA"
curso: "Aplicaciones con IA"
posicion: "Capítulo 12 de 20"
url: https://aaramirez.github.io/aplicaciones-con-ia/12-flujos-de-procesos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Flujos de procesos con IA

*Las herramientas, MCP y las aprobaciones resuelven acciones sueltas; un reclamo o un incidente es una cadena de pasos con responsables y plazos que dura horas o días. Este capítulo modela esos procesos como flujos orquestados, mete al modelo dentro de algunos pasos como cadena o enrutador y muestra cómo la IA ayuda a evaluarlos y mejorarlos sin cambiarlos por su cuenta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aplicaciones-con-ia/12-flujos-de-procesos.html.

Con la versión 0.9, el asistente propone el reembolso de Carmen Rojas, la política decide y la supervisora aprueba desde el chat interno. Aun así, el ticket T-55190 tardó tres días en cerrarse: esperó un día a que alguien lo clasificara, medio día a que alguien verificara el cobro y otro día porque nadie avisó a Carmen cuando el dinero salió.

«El asistente hace bien cada paso», dijo la jefa de reclamos, «pero nadie es dueño del proceso». Lucía propuso cerrar el nivel 3 con una pieza más: el **flujo orquestado**, que conoce todos los pasos del reclamo, sabe en cuál está cada caso, quién lo tiene y cuánto le queda de plazo. Dentro de ese flujo, el modelo hace algunos pasos; no decide el camino.

## Modelar el flujo: pasos, estados, responsables y plazos

> **Imagínalo así.** En la cocina de un restaurante cada pedido viaja en una comanda. La comanda pasa por la parrilla, por la estación de ensaladas y por el pase, donde el jefe revisa el plato antes de que salga. Nadie se pregunta en qué va la mesa 12: la comanda está colgada en la estación donde se encuentra y tiene la hora en que entró. Si un plato se demora, el jefe lo ve en el riel.

Un **flujo de trabajo** (*workflow*) es la descripción de un proceso como pasos con un orden, un responsable y un plazo. La forma más útil de modelarlo es como una **máquina de estados** (*state machine*): el caso siempre está en un solo estado («en verificación», «esperando aprobación») y solo pasa a otro cuando ocurre un **evento** (*event*) permitido («cobro verificado», «aprobado», «venció el plazo»). Cada estado tiene un responsable, que puede ser una persona, el código o el modelo, y un plazo, que suele salir de un **acuerdo de nivel de servicio** (*service level agreement*, SLA), el compromiso de tiempo con el cliente.

Así quedó el reclamo de cobro:

| Estado | Responsable | Plazo | Sale con |
|---|---|---|---|
| Recibido | código | inmediato | ticket registrado |
| Clasificado | modelo, validado por el código | 1 minuto | categoría y datos extraídos |
| En verificación | código (consulta facturación por MCP) | 5 minutos | cobro duplicado sí o no |
| Esperando aprobación | supervisora | 30 minutos, luego escala | aprobado, rechazado o vencido |
| Reembolso registrado | código, con clave de idempotencia | 10 minutos | identificador del reembolso |
| Cliente avisado | flujo de avisos | 1 hora | mensaje entregado |
| Cerrado | código, si se verifica el criterio | — | ticket resuelto |

Dos estados más, «escalado» y «rechazado», salen de cualquier punto cuando algo no cuadra. El modelo aparece en una sola fila: produce datos y el código decide con ellos a qué estado pasa el caso. La definición del flujo es un dato versionado, no código suelto:

```
FLUJO_RECLAMO_COBRO = {
    "version": 3,
    "estados": {
        "recibido": {"resp": "codigo", "plazo_min": 0,
                     "sigue": {"registrado": "clasificado"}},
        "clasificado": {"resp": "modelo", "plazo_min": 1,
                        "sigue": {"cobro": "en_verificacion", "otro": "escalado"}},
        "en_verificacion": {"resp": "codigo", "plazo_min": 5,
                            "sigue": {"duplicado": "esperando_aprobacion",
                                      "no_duplicado": "rechazado"}},
        "esperando_aprobacion": {"resp": "supervisora", "plazo_min": 30,
                                 "sigue": {"aprobado": "reembolso_registrado",
                                           "rechazado": "rechazado",
                                           "vencido": "escalado"}},
        # ... reembolso_registrado, cliente_avisado, cerrado
    },
}
```

*Diagrama: **El reclamo de cobro como máquina de estados.** Cada recuadro es un estado; su borde dice quién es el responsable (código en verde azulado, modelo con borde rojo anaranjado y línea punteada, persona con borde rojo anaranjado continuo) y la etiqueta de abajo, su plazo. Las flechas son los eventos que mueven el caso de un estado a otro. En medio, la franja de salidas: «escalado» y «rechazado», a los que se llega desde varios estados. El modelo solo es responsable de un estado: clasificar.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/12-flujos-de-procesos.html#12-diagrama-1))

## Motores de orquestación: máquinas de estado, flujos durables y n8n

Un flujo que dura tres días no puede vivir en la memoria de un programa: el servidor se reinicia, la red falla a mitad de un paso. Alguien tiene que guardar en qué va cada caso y retomarlo donde quedó: el **orquestador** (*orchestrator*).

> **Imagínalo así.** Un mensajero lleva un paquete por cinco oficinas y anota en un cuaderno cada firma que recibe. Si se enferma a mitad de camino, otro mensajero toma el cuaderno, ve que ya pasó por tres oficinas y sigue por la cuarta. No vuelve a la primera ni entrega dos veces el mismo sobre.

Hay tres familias, y cada una sirve para algo distinto:

- **La máquina de estados en tu base de datos.** Una tabla con el caso, su estado, su versión de flujo y la hora del último cambio, más un proceso que revisa los plazos. Es simple y alcanza para flujos cortos con pocos pasos.
- **Los motores de ejecución durable** (*durable execution*). Guardan el historial de cada paso, reanudan después de una caída, reintentan con reglas, esperan horas o días por una aprobación sin ocupar un proceso y manejan temporizadores. Temporal, AWS Step Functions, Azure Durable Functions y Restate son ejemplos del mercado. Son para los procesos con dinero, con plazos legales o con muchas esperas.
- **Las plataformas de automatización visual**, como n8n, Make, Zapier o Power Automate. Se arman con nodos, tienen cientos de conectores y nodos con modelos. Brillan en la integración: avisar por cinco canales, copiar datos entre sistemas. En el capítulo 10 viste cómo n8n publica un flujo como una sola herramienta MCP.

La regla del equipo fue práctica: el reclamo, donde sale dinero y hay plazos, corre en un motor durable; los avisos son un flujo de n8n que el motor llama como un paso más. Cómo un arnés de agente guarda pasos durables y espera aprobaciones de días está en [Sesiones, eventos y ejecución durable](https://aaramirez.github.io/arneses/06-estado-y-eventos.html).

### Práctica (en la terminal): Un flujo durable de juguete que se cae y se reanuda

Vas a correr el reclamo T-55190 como un flujo de seis pasos que guarda su estado en un archivo después de cada paso, a tumbarlo a propósito y a ver cómo se reanuda sin repetir el reembolso. No necesitas Ollama. Guarda este programa como `flujo_durable.py`:

```
import json, sys, time
from pathlib import Path

ESTADO = Path("reclamo_T-55190.json")   # el «cuaderno» del orquestador
EFECTOS = Path("efectos.log")           # lo que sale del sistema: aquí se ve si algo se repite
PASOS = ["clasificar", "verificar_cobro", "pedir_aprobacion",
         "registrar_reembolso", "avisar_clienta", "cerrar_ticket"]

def ejecutar(paso, clave):
    """Cada paso es idempotente: si su clave ya está en los efectos, no se repite."""
    hechos = EFECTOS.read_text(encoding="utf-8").splitlines() if EFECTOS.exists() else []
    if clave in hechos:
        return "ya estaba hecho, no se repite"
    time.sleep(0.4)
    with EFECTOS.open("a", encoding="utf-8") as f:
        f.write(clave + "\n")
    return "hecho"

if ESTADO.exists():
    estado = json.loads(ESTADO.read_text(encoding="utf-8"))
    print(f"Reanudando el flujo en el paso {estado['siguiente'] + 1} de {len(PASOS)}")
else:
    estado = {"ticket": "T-55190", "version_flujo": 3, "siguiente": 0, "historial": []}
    print("Flujo nuevo para el ticket T-55190")

caer_en = int(sys.argv[1]) if len(sys.argv) > 1 else None
for i in range(estado["siguiente"], len(PASOS)):
    paso = PASOS[i]
    resultado = ejecutar(paso, f"{estado['ticket']}-{paso}")
    if caer_en == i + 1:
        print(f"  {i + 1}. {paso}: {resultado}")
        print("*** El proceso se cae justo después del efecto y antes de guardar el estado ***")
        raise SystemExit(1)
    estado["historial"].append({"paso": paso, "resultado": resultado, "hora": time.strftime("%H:%M:%S")})
    estado["siguiente"] = i + 1
    ESTADO.write_text(json.dumps(estado, ensure_ascii=False, indent=2), encoding="utf-8")
    print(f"  {i + 1}. {paso}: {resultado}")
print("Flujo terminado. Efectos registrados:", len(EFECTOS.read_text(encoding="utf-8").splitlines()))
```

```
# Windows (PowerShell)
python flujo_durable.py 4
python flujo_durable.py
Get-Content efectos.log
Get-Content reclamo_T-55190.json
Remove-Item reclamo_T-55190.json, efectos.log

# macOS y Linux
python3 flujo_durable.py 4
python3 flujo_durable.py
cat efectos.log
cat reclamo_T-55190.json
rm reclamo_T-55190.json efectos.log
```

1. Corre la primera línea: el flujo se cae en el paso 4, después de registrar el reembolso y antes de anotarlo en su estado.
2. Corre la segunda línea, sin número: el flujo se reanuda. Mira qué dice del paso 4.
3. Mira los dos archivos. Cuenta cuántas veces aparece `T-55190-registrar_reembolso` en los efectos.
4. Con la última línea borras los dos archivos para empezar de cero. Prueba a tumbarlo en otro paso.

**Qué observar:** al reanudar, el flujo no vuelve al principio: lee el estado y sigue en el paso 4. Como se cayó después del efecto y antes de guardar, el paso 4 se intenta otra vez, pero su clave ya está en los efectos y el reembolso no se repite. Estado guardado después de cada paso más pasos idempotentes: eso hace confiable a un orquestador. Un motor durable real lo hace por ti, con el historial en una base de datos.

## Patrones canónicos: escalamiento, aprobación en cadena y trabajo en paralelo

Casi todos los procesos se arman con tres patrones, y los motores de orquestación los traen resueltos.

> **Imagínalo así.** En una carrera de relevos, cada corredor espera el testigo del anterior. En la parada de una carrera de autos, cuatro mecánicos cambian las cuatro ruedas al mismo tiempo y el auto sale cuando el último levanta la mano. El primero es una cadena; el segundo, trabajo en paralelo con una espera al final.

- **Escalamiento por plazo** (*escalation*). Un temporizador corre desde que el caso entra a un estado; si vence, el caso pasa al siguiente responsable. Es la regla de los 30 minutos del capítulo 11, pero ahora vive en el flujo y vale para cualquier estado.
- **Aprobación en cadena** (*approval chain*). Varias personas aprueban en orden y cualquiera puede rechazar. Un reembolso de más de US$ 100,00 ya no se niega sin más: primero aprueba la supervisora y después Finanzas, cada una con su plazo.
- **Trabajo en paralelo** (*fan-out / fan-in*). Registrado el reembolso, el flujo lanza a la vez el aviso a Carmen, la actualización del ticket y la nota en el CRM, y espera a que terminen todas antes de cerrar. Si una falla, se reintenta sola, con su clave; si no se puede, se compensa, como en la saga del capítulo 11.

## Cadenas y enrutadores: pasos con modelo dentro del flujo

Hay pasos que sí conviene darle al modelo: entender el texto libre del cliente, resumir un caso para quien aprueba, redactar un aviso. Dentro de un flujo se usa de dos formas.

Una **cadena de prompts** (*prompt chaining*) parte una tarea en varias llamadas pequeñas, cada una con su plantilla y su esquema de salida, y entre una y otra pone una **compuerta** (*gate*): código que valida el resultado antes de pasarlo al siguiente paso. Tres llamadas cortas y verificables son más confiables que una larga que intenta todo.

Un **enrutador** (*router*) es un paso de clasificación cuya salida, una enumeración cerrada, elige la rama del flujo. El modelo dice «esto es un cobro duplicado» y el flujo, no el modelo, toma la rama de cobros. Si la salida no pasa la validación o la confianza es baja, la rama por defecto es una persona.

Cada paso con modelo tiene su esquema de entrada y de salida, un tiempo límite, reintentos y un camino de respaldo: el flujo nunca queda colgado porque el modelo respondió algo raro. En el capítulo 14 verás otro enrutador, que elige entre modelos; este elige entre caminos del proceso.

*Diagrama: **Una cadena con un enrutador dentro del flujo.** De izquierda a derecha: el ticket entra; el paso 1, con modelo (borde rojo anaranjado), lo clasifica con un esquema; la compuerta, en código (verde azulado), valida la categoría y la confianza; el enrutador manda cada caso a su rama: cobros, visitas, averías o la cola humana. En la rama de cobros, el paso 2 con modelo resume el caso para la supervisora y una segunda compuerta revisa que el resumen cite el ticket y el monto del sistema. Las flechas grises punteadas son la salida a una persona cuando algo no pasa.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/12-flujos-de-procesos.html#12-diagrama-2))

### Práctica (en la terminal): Una cadena con enrutador sobre tu modelo local

Vas a pasar tres tickets por una cadena: el modelo los clasifica con un esquema, una compuerta en código los valida, el enrutador elige la rama y, solo en la rama de cobros, una segunda llamada resume el caso. Necesitas Ollama con `llama3.2:3b`. Guarda este programa como `cadena.py`:

```
import json, urllib.request

URL = "http://localhost:11434/v1/chat/completions"
MODELO = "llama3.2:3b"
RAMAS = ["cobro_duplicado", "reconexion", "visita_tecnica", "averia", "otro"]
ESQUEMA = {"type": "object", "properties": {
    "categoria": {"type": "string", "enum": RAMAS},
    "confianza": {"type": "number"}},
    "required": ["categoria", "confianza"]}
TICKETS = {
    "T-55190": "Me cobraron dos veces los US$ 30,00 de octubre en la cuenta 20417.",
    "T-55204": "El técnico no vino ayer a la visita y nadie me avisó. Cuenta 40981.",
    "T-55231": "Desde las 7 de la mañana no tengo servicio y mis vecinos tampoco.",
}
MONTOS_DEL_SISTEMA = {"T-55190": 30.00}   # facturación: el monto nunca sale del modelo

def llamar(mensajes, esquema=None):
    cuerpo = {"model": MODELO, "temperature": 0, "messages": mensajes}
    if esquema:
        cuerpo["response_format"] = {"type": "json_schema",
                                     "json_schema": {"name": "paso", "schema": esquema}}
    pedido = urllib.request.Request(URL, data=json.dumps(cuerpo).encode("utf-8"),
                                    headers={"Content-Type": "application/json"})
    with urllib.request.urlopen(pedido, timeout=60) as r:
        return json.load(r)["choices"][0]["message"]["content"]

def paso_clasificar(texto):
    return llamar([{"role": "system", "content": "Clasifica el ticket. Responde solo el JSON. "
                    "La confianza va de 0 a 1."},
                   {"role": "user", "content": texto}], ESQUEMA)

def compuerta(salida):
    """Código, no modelo: valida antes de dejar pasar."""
    try:
        d = json.loads(salida)
    except json.JSONDecodeError:
        return None, "la salida no es JSON"
    if d.get("categoria") not in RAMAS:
        return None, "categoría fuera de la lista"
    if float(d.get("confianza", 0)) < 0.6:
        return None, f"confianza baja ({d.get('confianza')})"
    return d["categoria"], "ok"

def rama_cobros(ticket, texto):
    monto = MONTOS_DEL_SISTEMA.get(ticket)
    if monto is None:
        return "cola humana: no hay cobro registrado para verificar"
    resumen = llamar([{"role": "system", "content": "Resume el caso para la supervisora en dos frases. "
                       f"Usa el ticket {ticket} y el monto US$ {monto:.2f} del sistema."},
                      {"role": "user", "content": texto}])
    if ticket not in resumen:
        return "cola humana: el resumen no cita el ticket"
    return "flujo de reembolso -> esperando_aprobacion\n      " + resumen.strip()

ENRUTADOR = {"cobro_duplicado": rama_cobros,
             "visita_tecnica": lambda t, x: "flujo de visitas (sin modelo)",
             "averia": lambda t, x: "flujo de incidentes: se agrupa con otros tickets de la zona"}

for ticket, texto in TICKETS.items():
    salida = paso_clasificar(texto)
    categoria, motivo = compuerta(salida)
    print(f"{ticket}: modelo -> {salida}")
    if categoria is None:
        print(f"   compuerta: {motivo} -> cola humana\n")
        continue
    rama = ENRUTADOR.get(categoria, lambda t, x: "cola humana: rama sin flujo automático")
    print(f"   compuerta: ok -> {rama(ticket, texto)}\n")
```

```
# Windows
python cadena.py

# macOS y Linux
python3 cadena.py
```

1. Ejecuta el programa y anota la categoría, la confianza y la rama de cada ticket.
2. Sube el umbral de la compuerta de `0.6` a `0.9` y vuelve a correrlo.
3. Escribe un cuarto ticket ambiguo («quiero hablar con alguien») y mira a qué rama va.

**Qué observar:** el modelo solo produce una categoría y una confianza; la rama la elige el diccionario `ENRUTADOR`, y lo que no pasa la compuerta termina en una persona. El segundo paso con modelo corre solo en la rama de cobros, con el monto del sistema, y su salida también se revisa. Con el umbral en 0,9 más casos van a la cola humana: la compuerta es una perilla de riesgo. Un modelo pequeño suele dar confianzas altas aunque se equivoque, así que en producción el umbral se calibra con casos etiquetados. Los resultados cambian según el modelo.

## La IA en el flujo: asistir, evaluar y optimizar

La cadena y el enrutador son la IA **dentro** de un paso. Pero el modelo puede ayudar al proceso de dos formas más, desde afuera.

> **Imagínalo así.** En un equipo de fútbol hay jugadores, un árbitro y un cuerpo técnico que mira el video del partido el lunes. Los jugadores hacen las jugadas, el árbitro revisa que se cumplan las reglas y el cuerpo técnico decide qué cambiar para el próximo partido. Nadie cambia el reglamento a mitad del juego.

- **Asistir.** El modelo hace parte del trabajo de un paso: clasifica, extrae, resume, redacta un borrador. Es lo que viste en la cadena.
- **Evaluar.** El modelo revisa casos cerrados: ¿la respuesta citó la política vigente?, ¿se cumplió el plazo?, ¿el monto coincide con facturación? Las personas revisan el 5 % de los casos; el evaluador con modelo, todos, y marca los dudosos para que una persona los mire. El capítulo 16 trata cómo se confía en un modelo como juez.
- **Optimizar.** Cada transición de estado deja un registro con su hora. Con miles de casos, ese **registro de eventos** (*event log*) dice dónde se pierde el tiempo. La **minería de procesos** (*process mining*) reconstruye el proceso real desde esos registros; Celonis, Apromore y la biblioteca abierta PM4Py son ejemplos del mercado. El modelo ayuda a leer el resultado y a proponer cambios, pero no los aplica.

El caso más exigente es un **incidente crítico** (*critical incident*): una falla que afecta a muchos clientes a la vez. Un martes a las 7:40, el sistema de monitoreo marca una alarma en la zona Norte y en diez minutos llegan 40 tickets que dicen lo mismo con otras palabras. El flujo de incidentes tiene seis etapas, y en cada una hay que decidir qué hace la IA y qué decide una persona.

*Diagrama: **Un incidente crítico, de la alarma a la lección aprendida.** Participantes: el sistema de monitoreo, el orquestador del flujo, el modelo, la jefa de turno y los canales de aviso. ① La alarma y los primeros tickets llegan al orquestador; ② el orquestador abre el incidente y le pide al modelo que agrupe los tickets; ③ el modelo devuelve el grupo y una severidad propuesta; ④ la jefa de turno confirma la severidad 1; ⑤ el modelo redacta el aviso a los clientes de la zona; ⑥ la jefa lo aprueba, sin hora estimada inventada; ⑦ el orquestador lo manda por todos los canales; ⑧ cuando la alarma se despeja, el código verifica el servicio cliente por cliente y cierra los tickets; ⑨ el modelo redacta el borrador del informe posterior y ⑩ el comité aprueba los cambios. A la derecha, las fases: detectar, decidir, comunicar, resolver y aprender.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/12-flujos-de-procesos.html#12-diagrama-3))

> **Laboratorio interactivo: Un incidente crítico paso a paso**
>
> Recorre las seis etapas del incidente de la zona Norte con «Siguiente». En cada etapa, elige quién decide: la IA sola, la IA propone y una persona decide, o una persona sola. Mira cuánto tarda el primer aviso a los clientes, cuántos minutos de trabajo humano cuesta y qué errores llegan al cliente con cada reparto. Prueba los tres repartos de ejemplo.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-con-ia/12-flujos-de-procesos.html#12-lab-1

## El ciclo de lecciones aprendidas

Un flujo que nunca cambia envejece; uno que cambia sin método se rompe. El puente es el **ciclo de lecciones aprendidas**: después de cada incidente, y una vez al mes para los procesos repetidos, se mira lo que pasó y se decide qué cambiar.

La pieza central es la **revisión posterior al incidente** (*post-incident review*), escrita **sin culpas** (*blameless*): describe qué pasó y qué condiciones lo permitieron, no quién se equivocó. La IA ahorra la parte pesada:

1. **Arma la línea de tiempo** desde el registro de eventos, las trazas del asistente y los mensajes enviados.
2. **Redacta el borrador** con el impacto (clientes y horas sin servicio) y las preguntas abiertas.
3. **Propone cambios**, cada uno con su efecto esperado: «con una plantilla de aviso sin hora estimada, el aviso sale 12 minutos antes».
4. **Una persona decide**: el comité acepta, cambia o descarta cada propuesta.
5. **Se simula y se mide**: el cambio se prueba con los casos del último mes antes de publicarlo.

El paso 5 es el que el laboratorio siguiente pone en tus manos.

> **Laboratorio interactivo: Cambia una regla del flujo y mira los tiempos simulados**
>
> Mueve el límite de reembolso automático y el plazo de escalamiento, y decide si la clasificación la hace el modelo o una persona y si los avisos salen en paralelo. El laboratorio repite el mes con los mismos 300 reclamos simulados y muestra el tiempo de cierre, cuántas aprobaciones recibe la supervisora y cuánto dinero sale sin que nadie lo revise.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-con-ia/12-flujos-de-procesos.html#12-lab-2

## Gobierno del flujo: quién cambia qué y con qué control

Cada pieza del flujo tiene su dueño. Mezclarlas es la forma más rápida de que alguien cambie un monto creyendo que cambiaba un texto.

| Pieza del flujo | Quién la cambia | Control antes de publicar |
|---|---|---|
| Umbrales de dinero (límite automático, cadena de aprobación) | jefa de reclamos con Finanzas | simulación con el último mes y firma de las dos |
| Plazos y destinos de escalamiento | jefa de reclamos | simulación de tiempos |
| Plantillas de mensajes a clientes | equipo de atención | revisión de texto y de canal |
| Prompts y esquemas de los pasos con modelo | equipo de IA | batería de evaluación del capítulo 16 |
| Estructura del flujo (estados y transiciones) | equipo de IA con la dueña del proceso | pruebas del flujo y revisión de las dos partes |

Tres reglas completan el gobierno. La definición del flujo está **versionada** y cada cambio pasa por una revisión con la simulación adjunta. Los casos en curso **terminan con la versión con que empezaron**: un reclamo abierto a las 9:00 no cambia sus reglas porque el plazo cambió a las 10:00; los motores durables traen mecanismos de versión para esto. Y cada cambio queda en el registro de auditoría con quién lo pidió y quién lo aprobó. La mirada de negocio sobre los procesos que la IA ayuda a mejorar, con revisión antes de cambiar, está en [De UX a AX](https://aaramirez.github.io/adopcion-de-ia/14-de-ux-a-ax.html).

> **En la práctica.** **El reclamo de cobro, como flujo.** En la versión 0.9 final, el reclamo corre en un motor durable y los avisos son un flujo de n8n que el motor llama en paralelo. El modelo trabaja en dos pasos, clasificar y resumir, cada uno con su compuerta. En el primer mes, la minería de procesos mostró que la espera más larga ya no era la aprobación sino la verificación del cobro, porque facturación respondía lento a fin de mes. La mejora que salió de la revisión no tocó la IA: fue un índice nuevo en la base de facturación. Con el nivel 3 cerrado, el equipo ya tenía lo que un agente necesita: herramientas, MCP, aprobaciones y flujos.

## La idea clave

Cadenas y enrutadores dentro de un flujo orquestado. El proceso se modela como una máquina de estados con responsables y plazos, y corre en un orquestador que guarda el estado y reanuda sin repetir. El modelo hace pasos concretos (clasificar, resumir, redactar), siempre detrás de una compuerta en código y con una persona como rama por defecto. Afuera de los pasos, la IA evalúa casos cerrados y propone mejoras; las personas deciden, simulan y publican cada cambio con su versión.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre un estado y un evento en una máquina de estados?**
  Respuesta: El estado es dónde está el caso en un momento («esperando aprobación»); el evento es lo que ocurre y lo mueve a otro estado («aprobado», «venció el plazo»). Solo los eventos permitidos para ese estado lo mueven.
- **¿Por qué el orquestador guarda el estado después de cada paso y, además, cada paso debe ser idempotente?**
  Respuesta: Guardar el estado permite reanudar donde quedó; la idempotencia cubre el caso en que el proceso se cae después del efecto y antes de guardar, cuando el paso se repite al reanudar.
- **¿Qué hace una compuerta en una cadena de prompts?**
  Respuesta: Es código que valida la salida de un paso con modelo (formato, valores permitidos, confianza, datos que debe citar) antes de pasarla al siguiente; si no pasa, el caso va a una persona.
- **En un enrutador, ¿quién decide la rama: el modelo o el flujo?**
  Respuesta: El flujo. El modelo produce una categoría de una lista cerrada y el código, con una tabla, elige la rama; lo que no se reconoce va a la rama por defecto, que es una persona.
- **La IA propone bajar el plazo de escalamiento de 30 a 20 minutos. ¿Qué pasa antes de que el cambio llegue a producción?**
  Respuesta: Una persona con autoridad sobre esa pieza lo acepta o lo descarta; se simula con los casos del último mes, se publica como una versión nueva del flujo y los casos en curso terminan con la versión anterior.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es BPMN 2.0 y qué representan sus compuertas exclusivas y paralelas?
   Pista: busca «BPMN gateway exclusive parallel».
2. ¿Qué es DMN (*Decision Model and Notation*) y cómo se escribe una tabla de decisión?
3. ¿Qué diferencia hay entre orquestación y coreografía en un sistema de microservicios?
4. ¿Qué es la ley de Little y cómo relaciona los casos en curso, el tiempo de ciclo y el ritmo de llegada?
5. ¿Qué es el *event sourcing* y en qué se parece al historial que guarda un motor de ejecución durable?

## Para saber más

### Para saber más

- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) · flujos, cadenas, enrutadores y agentes, en inglés
- [Flujos en Temporal](https://docs.temporal.io/workflows) · documentación de un motor durable del mercado, en inglés
- [Esperas en los flujos de n8n](https://docs.n8n.io/flow-logic/waiting/) · documentación, en inglés
- [Postmortem culture](https://sre.google/sre-book/postmortem-culture/) · la revisión sin culpas, en inglés
