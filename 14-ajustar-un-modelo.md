---
titulo: "¿Ajustar un modelo?"
curso: "Aplicaciones con IA"
posicion: "Capítulo 14 de 20"
url: https://aaramirez.github.io/aplicaciones-con-ia/14-ajustar-un-modelo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# ¿Ajustar un modelo?

*«Entrenemos nuestro propio modelo» suena a la solución definitiva, y casi nunca es el primer paso. Este capítulo ordena las alternativas por costo (instrucciones, RAG, enrutado y ajuste), dice cuándo sí conviene ajustar, cómo se preparan los datos, qué cambian la destilación y la cuantización, y cómo repartir el trabajo entre modelos con un enrutador y un respaldo. El ejemplo es el clasificador propio de la versión 1.0.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aplicaciones-con-ia/14-ajustar-un-modelo.html.

El clasificador de tickets nació en el capítulo 5, en la versión 0.3. En la versión 1.0 ya no lo usan diez agentes sino toda la empresa: clasifica los 40.000 contactos del mes y alimenta el enrutador del flujo del capítulo 12 y el disparador del agente del capítulo 13. A su lista se sumó la categoría `averia`.

Con un modelo mediano por API y un prompt largo con 30 ejemplos, el clasificador acierta el 91 % de los casos del conjunto de prueba, tarda 1,4 segundos y cuesta unos US$ 126 al mes. Los errores se concentran en dos categorías que se parecen: `cobro_duplicado` y `reconexion`. La gerencia preguntó lo de siempre: «¿por qué no entrenamos nuestro propio modelo?». Lucía no dijo que no. Dijo «primero, lo barato».

## Las alternativas en orden de costo: instrucciones, RAG, enrutado y ajuste

> **Imagínalo así.** Una empleada nueva clasifica mal algunos reclamos. Lo primero es explicarle mejor, con ejemplos. Si el problema es que no conoce las políticas, le das el manual para consultar. Si hay casos difíciles, los manda a una compañera con más experiencia. Solo si nada de eso alcanza, la mandas a un curso de tres meses. El curso funciona, pero es caro, tarda y, si la política cambia, hay que repetirlo.

Hay cuatro formas de mejorar lo que hace un modelo, y se prueban en orden, porque cada una suma piezas que mantener y cuesta más cambiarla que la anterior:

| Alternativa | Qué cambia | Costo de construir | Costo de cambiarla después | Alcanza cuando… |
|---|---|---|---|---|
| **Instrucciones** (*prompting*) | el prompt: reglas, formato, ejemplos | horas | un despliegue | el modelo sabe hacerlo y le faltaba que se lo pidieran bien |
| **RAG** | el contexto: documentos vigentes | días a semanas | reindexar | el problema son hechos de la empresa que cambian |
| **Enrutado** (*routing*) | qué modelo atiende cada pedido | días | una regla | unos pedidos son fáciles y otros difíciles |
| **Ajuste fino** (*fine-tuning*) | los pesos del modelo | semanas, con datos curados | reentrenar y volver a evaluar | ninguna de las anteriores logra el formato, el tono o la tarea con el costo y la latencia pedidos |

La regla que une la tabla es una: **cada paso se mide contra el mismo conjunto de prueba**. El **conjunto dorado** (*golden set*) del clasificador son 400 tickets reales, anonimizados, con la categoría correcta revisada por la jefa de reclamos. Sin él, «mejoró» es una impresión. El capítulo 16 trata cómo se arma y se mantiene.

*Diagrama: **La escalera de alternativas.** De izquierda a derecha, las cuatro formas de mejorar un modelo, cada una más alta que la anterior porque suma piezas que mantener y cuesta más cambiarla. Debajo de cada escalón, qué toca (el prompt, el contexto, la elección del modelo o los pesos) y un ejemplo del asistente. La línea punteada es el conjunto dorado: la misma vara para medir cada escalón antes de subir al siguiente.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/14-ajustar-un-modelo.html#14-diagrama-1))

### Práctica (en la terminal): Antes de ajustar, mide: sin ejemplos y con ejemplos

Vas a clasificar 12 tickets etiquetados dos veces con tu modelo local: primero solo con la lista de categorías y después con seis ejemplos en el prompt. El programa cuenta aciertos y tokens de entrada de cada forma. Necesitas Ollama con `llama3.2:3b`. Guarda este programa como `con_ejemplos.py`:

```
import json, urllib.request

URL = "http://localhost:11434/v1/chat/completions"
CATS = ["cobro_duplicado", "reconexion", "visita_tecnica", "cambio_de_plan", "averia", "otro"]
ESQUEMA = {"type": "object", "properties": {"categoria": {"type": "string", "enum": CATS}},
           "required": ["categoria"]}
DORADO = [  # mini conjunto dorado: texto y categoría correcta
    ("Me cobraron dos veces la factura de octubre", "cobro_duplicado"),
    ("Pagué ayer y sigo sin servicio, ¿cuándo me reconectan?", "reconexion"),
    ("En el estado de cuenta aparece el mismo cargo repetido", "cobro_duplicado"),
    ("Ya pagué la deuda, necesito que vuelvan a activar mi servicio", "reconexion"),
    ("Quiero cambiar la visita del técnico para el jueves", "visita_tecnica"),
    ("El técnico no vino a la cita de hoy", "visita_tecnica"),
    ("Quiero pasarme al plan de 500", "cambio_de_plan"),
    ("¿Puedo bajar a un plan más barato?", "cambio_de_plan"),
    ("Desde la mañana no hay servicio en todo mi edificio", "averia"),
    ("Se cayó el servicio en mi barrio, los vecinos tampoco tienen", "averia"),
    ("¿A qué hora abren las oficinas?", "otro"),
    ("Me debitaron el pago y además me cortaron el servicio", "reconexion"),
]
EJEMPLOS = ("Ejemplos:\n"
            "«Hay dos cargos iguales este mes» -> cobro_duplicado\n"
            "«Ya pagué, actívenme el servicio» -> reconexion\n"
            "«Muevan la cita del técnico» -> visita_tecnica\n"
            "«Quiero un plan con más velocidad» -> cambio_de_plan\n"
            "«No hay servicio en toda la cuadra» -> averia\n"
            "«¿Dónde queda la oficina?» -> otro\n")

def clasificar(texto, con_ejemplos):
    sistema = "Clasifica el ticket en una categoría: " + ", ".join(CATS) + ".\n"
    if con_ejemplos:
        sistema += EJEMPLOS
    cuerpo = {"model": "llama3.2:3b", "temperature": 0,
              "response_format": {"type": "json_schema", "json_schema": {"name": "c", "schema": ESQUEMA}},
              "messages": [{"role": "system", "content": sistema}, {"role": "user", "content": texto}]}
    pedido = urllib.request.Request(URL, data=json.dumps(cuerpo).encode("utf-8"),
                                    headers={"Content-Type": "application/json"})
    with urllib.request.urlopen(pedido, timeout=60) as r:
        resp = json.load(r)
    return json.loads(resp["choices"][0]["message"]["content"])["categoria"], resp.get("usage", {}).get("prompt_tokens", 0)

for con in (False, True):
    aciertos, tokens = 0, 0
    print("\nCON EJEMPLOS" if con else "SIN EJEMPLOS")
    for texto, esperada in DORADO:
        cat, t = clasificar(texto, con)
        tokens += t
        aciertos += cat == esperada
        if cat != esperada:
            print(f"  fallo: «{texto}» -> {cat} (era {esperada})")
    print(f"  aciertos: {aciertos} de {len(DORADO)} · tokens de entrada: {tokens}")
```

```
# Windows
python con_ejemplos.py

# macOS y Linux
python3 con_ejemplos.py
```

1. Ejecuta el programa y compara aciertos y tokens de las dos formas.
2. Mira en qué tickets falla cada una. ¿Se confunden `cobro_duplicado` y `reconexion`?
3. Agrega un ejemplo que distinga esas dos categorías y vuelve a medir.

**Qué observar:** los ejemplos suelen subir los aciertos, pero cada llamada lee muchos más tokens, y con 40.000 contactos al mes ese prompt largo pesa en el costo y en la latencia. Ahí empieza a tener sentido el ajuste: enseñar con miles de ejemplos una sola vez en lugar de mandar seis en cada llamada. Con 12 casos la medida es ruidosa; en producción se mide con cientos. Los resultados cambian según el modelo.

## Cuándo sí ajustar: formato, tono, dominio y costo por tarea

El **ajuste fino** (*fine-tuning*) sigue entrenando un modelo ya entrenado con ejemplos de entrada y salida, para que aprenda a hacer una tarea de cierta manera. Hoy casi siempre se hace con **LoRA** (*Low-Rank Adaptation*, adaptación de bajo rango): en lugar de cambiar todos los pesos, se entrenan unas piezas pequeñas que se suman al modelo, que queda congelado. Es más barato y permite varios adaptadores para un mismo modelo base.

> **Imagínalo así.** Un músico de conservatorio sabe leer cualquier partitura. Si entra a una banda de salsa, no vuelve a estudiar música desde cero: ensaya el repertorio de la banda hasta que le sale con el estilo de la banda, sin pensar. El ajuste fino es ese ensayo: no enseña música, enseña un repertorio.

Hay cuatro buenas razones para ajustar:

- **Formato.** Una salida muy estricta que el modelo no logra de forma estable solo con instrucciones, o que pide un prompt enorme para lograrla.
- **Tono.** Un estilo de escritura consistente, por ejemplo el de los avisos a clientes, que las instrucciones solo aproximan.
- **Dominio.** Jerga, códigos de productos y formas de escribir de los clientes que un modelo general no conoce. Ojo: **dominio no es hechos**. Las tarifas, políticas y planes cambian; eso va por RAG, no en los pesos.
- **Costo y latencia por tarea.** Una tarea angosta y de mucho volumen que un modelo pequeño ajustado hace tan bien como uno grande con un prompt largo, más rápido y por menos.

Y hay malas razones: «que se sepa nuestras tarifas» (cambian; es RAG), «que no invente» (el ajuste no quita las alucinaciones; las citas y la abstención del capítulo 8 ayudan) y «que sea nuestro» (un modelo ajustado hay que evaluarlo, versionarlo y reentrenarlo).

Para el clasificador, la cuenta honesta no salió por costo: US$ 126 al mes no justifican un ajuste. Salió por tres razones juntas: latencia (clasificar mientras el cliente escribe), exactitud en las dos categorías que se confunden y que el texto de los clientes no saliera de la empresa. Comprar o construir, mirado desde el negocio, está en [Comprar, construir o combinar](https://aaramirez.github.io/adopcion-de-ia/08-comprar-o-construir.html).

> **Laboratorio interactivo: El árbol de decisión: ¿instrucciones, RAG, enrutado o ajuste?**
>
> Responde las preguntas de un caso, o carga uno de los casos de ejemplo, y mira el camino que sigue el árbol, la opción recomendada, por qué, y una estimación de su costo de construir y de operar.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-con-ia/14-ajustar-un-modelo.html#14-lab-1

## Los datos para ajustar: registros de producción, con consentimiento y curaduría

Un ajuste es tan bueno como sus ejemplos, y una aplicación que ya funciona los genera todos los días: cada ticket que el clasificador etiquetó y un agente confirmó o corrigió es un par de entrada y salida. Las versiones 0.3 a 0.9 dejaron decenas de miles en las trazas.

> **Imagínalo así.** Un recetario familiar no se escribe copiando cualquier receta de internet: se anotan las que salieron bien, se corrigen las que salieron saladas y se pide permiso antes de publicar la receta secreta de la tía. Un conjunto de entrenamiento se arma igual: se elige, se corrige y se pide permiso.

Los registros no se usan tal cual. Pasan por una cadena de pasos, cada uno con su dueño:

1. **Base legal y consentimiento.** Los términos y la política de privacidad tienen que permitir este uso; se excluye a quien no lo permite o pidió borrado (la retención del capítulo 7). La privacidad a fondo está en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html).
2. **Anonimización.** Nombres, números de cuenta, documentos, teléfonos y direcciones se reemplazan por marcadores (`[NOMBRE]`, `[CUENTA]`). El modelo aprende la tarea, no los datos de Carmen.
3. **Etiqueta.** La categoría correcta es la que dejó el agente al cerrar, no la que propuso el modelo. Así se aprende de las correcciones.
4. **Limpieza.** Se quitan duplicados, vacíos y contradicciones, y se equilibran las categorías para que `averia`, que es rara, no quede ahogada.
5. **Curaduría.** La jefa de reclamos revisa una muestra, en especial los casos donde el modelo y el agente no coincidieron.
6. **División.** Entrenamiento, validación y prueba, separados de antemano. El conjunto dorado **nunca** entra al entrenamiento: si entra, el examen ya no mide nada.
7. **Versión.** El conjunto queda con una ficha: de dónde salió, qué fechas cubre, cuántos casos por categoría y qué se excluyó.

¿Cuántos ejemplos? Para una clasificación como esta, de unos cientos a unos pocos miles bien curados dan más que decenas de miles sucios. El equipo usó 6.000.

*Diagrama: **De los registros al modelo en producción.** De izquierda a derecha y en dos filas: los registros de producción pasan por el filtro de consentimiento, la anonimización, la etiqueta del agente y la curaduría; se dividen en entrenamiento, validación y prueba (el conjunto dorado, aparte y sin tocar); se ajusta el modelo con LoRA; se evalúa contra el modelo actual con el mismo conjunto dorado; si gana, entra al registro de modelos con su versión, corre en modo sombra y recién después lo usa el enrutador. Las flechas de vuelta muestran que, si pierde, se vuelve a los datos.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/14-ajustar-un-modelo.html#14-diagrama-2))

### Práctica (en la terminal): Del registro al conjunto de entrenamiento

Vas a convertir unos registros de producción inventados en dos archivos JSONL, uno de entrenamiento y otro de prueba, con el formato de chat que usan las herramientas de ajuste: filtrar por consentimiento, anonimizar, tomar la etiqueta del agente, quitar duplicados y dividir. No necesitas Ollama. Guarda este programa como `preparar_datos.py`:

```
import hashlib, json, re

REGISTROS = [  # lo que dejaron las trazas: texto, lo que dijo el modelo, lo que cerró el agente
    {"texto": "Soy Carmen Rojas, cuenta 20417: me cobraron dos veces octubre", "modelo": "reconexion", "agente": "cobro_duplicado", "consiente": True},
    {"texto": "Cuenta 31552, ya pagué, reconéctenme por favor", "modelo": "reconexion", "agente": "reconexion", "consiente": True},
    {"texto": "Luis Pérez aquí, el técnico no llegó a la visita", "modelo": "visita_tecnica", "agente": "visita_tecnica", "consiente": False},
    {"texto": "Cuenta 40981: el técnico no vino, ticket T-55204", "modelo": "visita_tecnica", "agente": "visita_tecnica", "consiente": True},
    {"texto": "No hay servicio en mi calle desde las 7, cuenta 20990", "modelo": "averia", "agente": "averia", "consiente": True},
    {"texto": "No hay servicio en mi calle desde las 7, cuenta 20990", "modelo": "averia", "agente": "averia", "consiente": True},
    {"texto": "Quiero subir al plan de 500, cuenta 51234", "modelo": "cambio_de_plan", "agente": "cambio_de_plan", "consiente": True},
    {"texto": "Aparece el mismo cargo dos veces, cuenta 22871", "modelo": "cobro_duplicado", "agente": "cobro_duplicado", "consiente": True},
    {"texto": "Pagué y además me cortaron, cuenta 33410", "modelo": "cobro_duplicado", "agente": "reconexion", "consiente": True},
    {"texto": "¿Dónde pago en efectivo?", "modelo": "otro", "agente": "otro", "consiente": True},
]
NOMBRES = ["Carmen Rojas", "Luis Pérez", "Ana Gómez"]  # en producción: un detector de datos personales
SISTEMA = "Clasifica el ticket en una categoría."

def anonimizar(t):
    for n in NOMBRES:
        t = t.replace(n, "[NOMBRE]")
    t = re.sub(r"\b\d{5}\b", "[CUENTA]", t)
    return re.sub(r"\bT-\d+\b", "[TICKET]", t)

vistos, entrenamiento, prueba, excluidos = set(), [], [], {"sin consentimiento": 0, "duplicado": 0}
for r in REGISTROS:
    if not r["consiente"]:
        excluidos["sin consentimiento"] += 1; continue
    texto = anonimizar(r["texto"])
    if texto in vistos:
        excluidos["duplicado"] += 1; continue
    vistos.add(texto)
    ejemplo = {"messages": [{"role": "system", "content": SISTEMA},
                            {"role": "user", "content": texto},
                            {"role": "assistant", "content": r["agente"]}]}   # la etiqueta del agente
    # División estable por huella del texto: más o menos uno de cada cuatro va a prueba
    lado = prueba if int(hashlib.sha256(texto.encode()).hexdigest(), 16) % 4 == 3 else entrenamiento
    lado.append(ejemplo)

for nombre, filas in (("entrenamiento.jsonl", entrenamiento), ("prueba.jsonl", prueba)):
    with open(nombre, "w", encoding="utf-8") as f:
        for fila in filas:
            f.write(json.dumps(fila, ensure_ascii=False) + "\n")
corregidos = sum(r["modelo"] != r["agente"] for r in REGISTROS if r["consiente"])
print(f"entrenamiento: {len(entrenamiento)} · prueba: {len(prueba)} · excluidos: {excluidos}")
print(f"casos donde el agente corrigió al modelo: {corregidos}")
print("ejemplo:", json.dumps(entrenamiento[0], ensure_ascii=False))
```

```
# Windows (PowerShell)
python preparar_datos.py
Get-Content entrenamiento.jsonl

# macOS y Linux
python3 preparar_datos.py
cat entrenamiento.jsonl
```

1. Ejecuta el programa y lee el resumen: cuántos quedaron de cada lado y cuántos se excluyeron.
2. Abre `entrenamiento.jsonl` y busca algún nombre o número de cuenta.
3. Busca el caso «Pagué y además me cortaron»: el modelo dijo `cobro_duplicado` y el agente, `reconexion`. ¿Cuál quedó?

**Qué observar:** el registro sin consentimiento y el duplicado no entran; nombres, cuentas y tickets quedan como marcadores; y la etiqueta es la del agente, así que los casos que el modelo clasificó mal se vuelven lecciones. La división por huella del texto es estable: cada caso cae siempre del mismo lado y un mismo texto nunca queda en los dos. Con diez registros la división es desigual; con miles se acerca al 75 % y 25 %. La lista de nombres es un atajo: en producción se usa un detector de datos personales.

## Destilar y cuantizar como decisión de producto

Dos técnicas más aparecen con los modelos propios, y las dos son decisiones de producto.

La **destilación** (*distillation*) usa un modelo grande, el maestro, para etiquetar o responder miles de casos, y con esas salidas ajusta uno pequeño, el estudiante. Sirve cuando faltan etiquetas humanas: el modelo grande etiqueta, una persona revisa una muestra y el pequeño aprende. Antes de destilar hay que leer los términos de uso: varios proveedores comerciales prohíben usar las salidas de sus modelos para entrenar modelos que compitan con ellos, y las licencias de algunos modelos abiertos también ponen condiciones.

La **cuantización** (*quantization*) guarda los pesos del modelo con menos bits: de 16 a 8 o a 4 bits por número. El modelo ocupa la mitad o la cuarta parte de memoria, corre más rápido en equipos modestos y pierde algo de calidad, a veces casi nada y a veces mucho en tareas delicadas. Los modelos que descarga Ollama ya vienen cuantizados.

> **Imagínalo así.** Una foto en máxima resolución pesa mucho; comprimida, cabe en un mensaje y casi no se nota la diferencia, salvo si haces zoom en un detalle. Cuantizar es comprimir el modelo: para la mayoría de las tareas no se nota, pero hay que mirar con zoom justo la tarea que te importa.

Son decisiones de producto porque definen **dónde corre** el modelo (un servidor propio con una tarjeta gráfica pequeña en vez de una API), **cuánto tarda** y **qué datos salen** de la empresa. Y se aceptan igual que todo: midiendo con el conjunto dorado la versión destilada o cuantizada, no la original. Con números de ejemplo:

| Modelo | Memoria | Latencia | Exactitud en el conjunto dorado |
|---|---|---|---|
| Mediano por API, prompt con 30 ejemplos | — (externo) | 1,4 s | 91 % |
| 3B ajustado con LoRA, 16 bits | unos 7 GB | 0,4 s | 95,5 % |
| 3B ajustado con LoRA, 4 bits | unos 2,5 GB | 0,25 s | 95,0 % |

### Práctica (en la terminal): ¿Cuánto pesa un modelo cuantizado?

Vas a mirar los datos del modelo que ya descargaste: cuántos parámetros tiene, con qué cuantización viene y cuánto ocupa en disco. Necesitas Ollama con `llama3.2:3b`.

```
ollama show llama3.2:3b
ollama list
```

1. En la salida de `ollama show`, busca las líneas de parámetros y de cuantización.
2. En `ollama list`, anota el tamaño del modelo.
3. Haz la cuenta: parámetros por 2 bytes (16 bits) y compárala con el tamaño real.

**Qué observar:** un modelo de unos 3.200 millones de parámetros a 16 bits ocuparía unos 6,4 GB; el que descargaste pesa unos 2 GB porque viene cuantizado a unos 4 bits por peso. Esa diferencia es la que permite correrlo en una computadora común. Si descargaste otro modelo pequeño, los números cambian, pero la proporción se parece.

## Enrutado entre modelos: el más pequeño que alcanza

Tener un modelo pequeño y bueno no obliga a mandarle todo. Un **enrutador de modelos** (*model router*) decide, pedido por pedido, qué modelo lo atiende. Hay tres formas:

- **Por reglas**: según la tarea o el canal. Las clasificaciones van al pequeño; los resúmenes para la supervisora, al mediano.
- **Por un clasificador**: un modelo muy barato estima la dificultad del pedido y lo manda al modelo que corresponde.
- **En cascada** (*cascade*): todo va primero al pequeño; si su respuesta no pasa la validación o su **confianza** es baja, el pedido sube al siguiente. La confianza sale de un campo del esquema o de las probabilidades que da el modelo, y el umbral se **calibra** con el conjunto dorado: se elige el que da la exactitud pedida con el menor costo.

> **Imagínalo así.** En una clínica, la enfermera de triaje atiende lo simple y deriva al médico general lo que no puede resolver; el general deriva al especialista solo lo que lo necesita. Nadie manda una gripe al cardiólogo, y nadie deja un infarto en el triaje.

El equipo eligió la cascada: el 3B ajustado atiende todo y, si su confianza baja de 0,7, el ticket pasa al mediano por API. Se miden juntos la exactitud global, el costo por mil pedidos y el porcentaje que sube; si sube demasiado, el pequeño no alcanza y hay que volver a los datos. Cómo se elige y enruta el modelo desde el lado del arnés de un agente está en [La puerta a los modelos](https://aaramirez.github.io/arneses/04-puerta-a-los-modelos.html).

*Diagrama: **El enrutador con cascada y respaldo.** El ticket entra a la puerta a los modelos (código). Primero va al modelo propio ajustado de 3B, en el servidor de la empresa; una compuerta revisa el esquema y la confianza. Si pasa, la categoría sale; si no, el ticket sube al modelo mediano por API. Debajo, el camino de respaldo: si el servidor propio no responde, todo va al mediano; si el proveedor tampoco, a un clasificador de reglas por palabras clave y a la cola de clasificación manual. A la derecha, qué porcentaje de los tickets toma cada camino en un mes normal.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-con-ia/14-ajustar-un-modelo.html#14-diagrama-3))

> **Laboratorio interactivo: Un enrutador: 100 pedidos y tres tamaños de modelo**
>
> Elige una estrategia (todo al grande, todo al pequeño, por reglas o en cascada), mueve el umbral de confianza y la proporción de pedidos difíciles, y simula la caída del proveedor. Mira, pedido por pedido, qué modelo atendió y si acertó, y compara exactitud, costo y latencia.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-con-ia/14-ajustar-un-modelo.html#14-lab-2

## Respaldo entre modelos y entre proveedores

El modelo propio puede fallar (el servidor se reinicia, una versión nueva sale mal) y el proveedor de la API también se cae o limita el tráfico. El **respaldo** (*fallback*) es el plan escrito para esos momentos.

Cuatro reglas lo hacen confiable:

- **El respaldo se evalúa antes de necesitarlo.** El modelo mediano se mide con el mismo conjunto dorado y con su propio prompt. Los prompts no son portátiles: el que funciona en un modelo puede rendir peor en otro, así que cada modelo tiene su versión de plantilla.
- **Un cortacircuitos decide cuándo cambiar.** El **cortacircuitos** (*circuit breaker*) cuenta los errores y tiempos agotados del modelo principal; si pasan de un umbral, deja de mandarle pedidos por un rato y usa el respaldo, y después prueba de a poco si volvió.
- **La degradación es elegante.** Si fallan todos los modelos, el clasificador no se cae: un clasificador de reglas por palabras clave atiende lo obvio (`averia` cuando dice «sin servicio» y «vecinos») y lo demás va a la cola manual. El flujo del capítulo 12 sigue funcionando, más lento.
- **Todo queda en la traza.** Qué modelo atendió cada pedido y por qué. Sin eso, una baja de calidad un martes no se explica.

El respaldo entre proveedores tiene un costo que no sale en la factura: dos contratos, dos revisiones de seguridad y la regla de datos del capítulo 1 aplicada a los dos. Por eso al proveedor externo solo llega texto ya anonimizado.

## Cómo se ajusta por dentro y cómo se opera

Lo que pasa dentro del entrenamiento (la función de pérdida, el aprendizaje por preferencias, cómo funciona LoRA por dentro) está en [Modelos de IA](https://aaramirez.github.io/modelos-de-ia/temario.html). Cómo se opera un modelo propio en producción (el registro de modelos, el despliegue, la vigilancia de la deriva y el reentrenamiento) está en [IA en producción](https://aaramirez.github.io/mlops/temario.html).

> **En la práctica.** **El clasificador propio de la versión 1.0.** El equipo subió la escalera de alternativas en orden. Mejores instrucciones con ejemplos que separaban `cobro_duplicado` de `reconexion`: del 91 % al 93 %. Después, el ajuste con LoRA de un modelo abierto de 3B con 6.000 tickets curados, cuantizado a 4 bits en un servidor propio: 95,0 % en el conjunto dorado, en 0,25 segundos y sin que el texto salga de la empresa. Corrió dos semanas en modo sombra junto al clasificador anterior. Hoy atiende el 92 % de los tickets; el 8 % con confianza baja sube al modelo mediano por API, ya anonimizado. Cada trimestre se reentrena con los casos que los agentes corrigieron, y el modelo nuevo entra solo si gana en el conjunto dorado.

## La idea clave

Enrutado y respaldo entre modelos: el modelo más pequeño que cumple. Antes de ajustar se prueban, en orden de costo, mejores instrucciones, RAG y enrutado, todos medidos con el mismo conjunto dorado. Se ajusta por formato, tono, dominio o costo y latencia por tarea, nunca para meter hechos que cambian. Los datos salen de los registros de producción, con consentimiento, anonimizados, con la etiqueta de la persona y curados. Destilar y cuantizar deciden dónde corre el modelo y qué datos salen. Un enrutador en cascada manda cada pedido al más pequeño que alcanza, y un respaldo evaluado de antemano evita que una caída detenga el producto.

## Pruébate

### Pruébate

- **¿En qué orden conviene probar las alternativas para mejorar un modelo y por qué?**
  Respuesta: Instrucciones, RAG, enrutado y ajuste, porque cada una suma piezas que mantener y cuesta más cambiarla que la anterior; se sube solo si la anterior no alcanza en el conjunto dorado.
- **La gerencia quiere ajustar un modelo para que «se sepa las tarifas nuevas». ¿Qué le respondes?**
  Respuesta: Que las tarifas son hechos que cambian y van por RAG; ajustar los pesos las dejaría desactualizadas en el próximo cambio y obligaría a reentrenar.
- **En un conjunto de entrenamiento armado con registros, ¿qué etiqueta se usa: la del modelo o la del agente?**
  Respuesta: La del agente que cerró el caso; así el modelo aprende de las correcciones y no repite sus propios errores.
- **¿Por qué el conjunto dorado nunca entra al entrenamiento?**
  Respuesta: Porque es el examen: si el modelo lo vio al entrenar, acertarlo no mide si generaliza a casos nuevos.
- **En una cascada, ¿cuándo sube un pedido al modelo grande?**
  Respuesta: Cuando la respuesta del pequeño no pasa la validación o su confianza está por debajo del umbral, que se calibra con el conjunto dorado.
- **¿Por qué el prompt del modelo de respaldo no puede ser una copia del principal sin más?**
  Respuesta: Porque los prompts no son portátiles entre modelos: cada uno rinde distinto con la misma plantilla, así que el respaldo tiene su versión y se evalúa antes de necesitarlo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el rango (*rank*) en LoRA y qué cambia en memoria y calidad al subirlo?
   Pista: busca «LoRA rank alpha».
2. ¿Qué es la entropía cruzada (*cross-entropy*) y por qué es la pérdida habitual al ajustar un modelo de lenguaje?
3. ¿Qué es un diagrama de fiabilidad (*reliability diagram*) y cómo muestra si la confianza de un clasificador está bien calibrada?
4. ¿Qué es QLoRA y en qué se diferencia de ajustar con LoRA un modelo a 16 bits?
5. ¿Qué dicen las licencias de Llama y de Qwen sobre usar sus salidas para entrenar otros modelos?

## Para saber más

### Para saber más

- [PEFT: ajuste eficiente de parámetros](https://huggingface.co/docs/peft/index) · documentación de la biblioteca, en inglés
- [Cuantización en Transformers](https://huggingface.co/docs/transformers/main/en/quantization/overview) · panorama de los métodos, en inglés
- [Modelos de IA](https://aaramirez.github.io/modelos-de-ia/temario.html) · curso del sitio
