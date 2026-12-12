---
titulo: "Tabla de contenido"
curso: "Aplicaciones con IA"
url: https://aaramirez.github.io/aplicaciones-con-ia/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tabla de contenido

*Los 20 capítulos con sus secciones, sus laboratorios y el patrón de cada uno.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aplicaciones-con-ia/temario.html.

## Parte 1 · El mapa

Antes de escribir código: en qué nivel de madurez está cada caso y por qué un modelo probabilístico necesita un envoltorio determinista.

### 01. La escalera de la IA en una empresa

Cinco niveles de madurez, de generar con contexto a ajustar modelos propios, y lo que pide cada uno antes de empezar.

- Por qué un camino por niveles y no un gran proyecto
- Nivel 1, generación contextualizada: responder y producir con el conocimiento de la empresa
- Nivel 2, interacciones personalizadas: asistentes que recuerdan y se adaptan a cada rol
- Nivel 3, automatizaciones con herramientas: leer, decidir y actuar con supervisión
- Niveles 4 y 5: agentes con objetivos y modelos ajustados
- La lista de preparación: problema, datos, cumplimiento, plataforma y equipo
- Qué pide cada nivel de datos, herramientas y control (la estrategia de adopción, los KPIs y el plan de la empresa están en IA en la empresa)
- El asistente de atención que sube de nivel en todo el curso

**Laboratorios**

- Ubica 12 casos de distintas áreas en su nivel de la escalera y mira qué piden de datos, herramientas y control
- La lista de preparación: marca lo que tiene una organización y mira qué nivel puede abordar primero

**El patrón del capítulo:** Empezar angosto, medir y subir de nivel solo cuando el anterior funciona.

### 02. Un modelo probabilístico para necesidades deterministas

Por qué un LLM no responde siempre igual y cómo se envuelve para que el negocio pueda confiar en él.

- Por qué el mismo pedido da respuestas distintas: muestreo, versiones del modelo y contexto (el muestreo por dentro está en Modelos de IA)
- El modelo como «base de datos conversacional» frente a la base relacional
- Cuándo hace falta determinismo: cálculos, cumplimiento, auditoría y flujos repetibles
- Las capas del envoltorio: parámetros, plantillas, esquemas, contexto verificado, herramientas y validadores
- Separar planear, que hace el modelo, de ejecutar, que hace el código
- Verificar, reintentar o escalar a una persona
- Registrar todo para poder reproducir una respuesta

**Laboratorios**

- El mismo pedido 20 veces: activa cada capa del envoltorio y mira cómo baja la variabilidad
- La misma pregunta a una base relacional y a un modelo: qué responde cada uno y cuándo se equivoca

**El patrón del capítulo:** Envoltorio determinista alrededor de un núcleo probabilístico.

## Parte 2 · Nivel 1: generación contextualizada

El primer escalón: llamar a un modelo, darle el contexto de la empresa y pedirle salidas que un programa pueda leer.

### 03. Llamar a un modelo por API

Mensajes, parámetros, *streaming*, entradas multimodales y lo que cuesta cada llamada.

- Proveedores, modelos y claves: lo mínimo para la primera llamada
- Mensajes y roles: sistema, usuario y asistente
- Parámetros: temperatura, máximo de tokens y secuencias de parada
- *Streaming*: la respuesta que llega por partes
- Entradas multimodales: imágenes, PDF y audio
- Tokens, costo y latencia: cómo se cobra y cómo se mide
- Errores, límites de tasa y reintentos

**Laboratorios**

- El contador de tokens y costo: escribe un pedido, elige un modelo y mira el precio de mil llamadas
- La misma respuesta con y sin *streaming*: el tiempo hasta la primera palabra

**El patrón del capítulo:** El modelo como un servicio externo más, con presupuesto, límites y manejo de errores.

### 04. Contexto e instrucciones

Consolidar lo que la empresa sabe y diseñar instrucciones que el modelo siga.

- Por qué el modelo no sabe nada de tu empresa
- Consolidar el contexto: fuentes, dueños, vigencia y sensibilidad
- Diseñar instrucciones para un programa: rol, tarea, restricciones, formato y ejemplos (pedir bien en el chat está en IA generativa)
- Plantillas versionadas y variables
- Esquemas mínimos: el documento, el caso y el cliente
- El orden y el presupuesto del contexto
- Cuando el contexto no alcanza: citar la fuente o abstenerse

**Laboratorios**

- Arma el contexto por capas (instrucciones, datos de la empresa, perfil e historia) y mira cómo cambia la respuesta
- Editor de plantillas: cambia una variable o el orden de las piezas y compara las salidas

**El patrón del capítulo:** El contexto como un producto que se consolida, se versiona y se mide.

### 05. Salidas estructuradas y esquemas JSON

Que el modelo devuelva datos y no prosa: esquemas, validación y reparación.

- Prosa frente a datos: por qué un programa necesita estructura
- JSON Schema en lo esencial
- Modo JSON, salidas estructuradas del proveedor y decodificación restringida
- Validar en el código con Zod o Pydantic
- Rechazar, reparar o reintentar
- Enumeraciones, unidades e identificadores canónicos
- Extraer datos de documentos: facturas, contratos y formularios

**Laboratorios**

- Valida la salida contra un esquema: rompe un campo y mira qué marca el validador
- Extrae los datos de una factura escaneada a JSON y compáralos con los reales

**El patrón del capítulo:** Salidas estructuradas: el modelo produce datos que el código valida.

## Parte 3 · Nivel 2: interacciones personalizadas

El asistente conversa por varios canales, reconoce a quién atiende, recuerda lo que importa y responde con los documentos de la empresa.

### 06. Interfaces conversacionales: de UX a AX

Canales, sesiones y voz, y las cuatro etapas de la interfaz: de los formularios a la experiencia agéntica.

- Canales y adaptadores: web, chat interno, correo, mensajería y voz (el chatbot de cara al cliente, con WhatsApp y el traspaso a humanos, está en Chatbots empresariales)
- La sesión: identidad, rol y estado de la conversación
- Voz: transcribir, responder y sintetizar con poca latencia
- Etapas 1 y 2: la interfaz de siempre y el copiloto que sugiere
- Etapa 3: la conversación con acciones que cambia la interfaz
- Etapa 4: la interfaz agéntica, con objetivos, puntos de control y línea de tiempo
- Pasar la conversación a una persona
- Antipatrones: el chat que reemplaza una pantalla que funcionaba

**Laboratorios**

- La misma tarea en las cuatro etapas, de UX a AX, con los clics y los mensajes que pide cada una
- Un adaptador de canal: el mismo mensaje formateado para la web, el correo y la mensajería

**El patrón del capítulo:** La conversación enlazada al estado de la interfaz, de UX a AX.

### 07. Memoria de los asistentes

Memoria de trabajo, de sesión, de largo plazo y de equipo: qué se guarda, quién la ve y qué entra al contexto.

- El modelo no recuerda: la memoria la pone la aplicación
- Las capas: de trabajo, de sesión, de largo plazo y de equipo
- Tareas y pendientes como contexto personal
- Operaciones de memoria: escribir, resumir, olvidar y expirar
- Permisos: qué puede ver cada actor
- Ensamblar el contexto en cada turno
- Conflictos: el dato viejo frente al nuevo
- Retención y consentimiento (la privacidad a fondo está en Protección de datos)

**Laboratorios**

- Conversa con el asistente y mira qué guarda cada capa y qué entra al contexto en cada turno
- Un conflicto de memoria: dos preferencias contradictorias y la regla que decide

**El patrón del capítulo:** Memoria por capas con políticas explícitas.

### 08. RAG: responder con los documentos de la empresa

Partir documentos, buscar por significado y por palabras, reordenar y citar la fuente.

- Por qué RAG antes que reentrenar
- Ingesta: partir los documentos y detectar cambios
- Embeddings y bases vectoriales (cómo se calcula un embedding está en Modelos de IA)
- Búsqueda híbrida: vectores y palabras clave
- Reordenar y filtrar por permisos, fecha y fuente
- Responder con citas y abstenerse cuando no hay evidencia
- Graph RAG y RAG agéntico
- Medir la recuperación: precisión, exhaustividad y fidelidad

**Laboratorios**

- Un RAG sobre un manual: haz una pregunta y mira los fragmentos que encontró, su puntaje y la respuesta con citas
- Cambia el tamaño de los fragmentos y el número de resultados y mira cómo cambia la respuesta

**El patrón del capítulo:** RAG en sus variantes: simple, con reordenamiento, agéntico y Graph RAG.

## Parte 4 · Nivel 3: automatizaciones con herramientas

El asistente deja de solo responder: llama funciones, se conecta por MCP, pide aprobación y participa en procesos.

### 09. Herramientas: el modelo que pide ejecutar funciones

*Tool calling*, el registro de herramientas y cada slice de la aplicación como herramienta.

- El ciclo: el modelo propone una llamada, el código la ejecuta y devuelve el resultado
- Definir una herramienta: nombre, descripción y esquema de entrada
- El registro de herramientas: metadatos, riesgo, permisos y dueño
- Cada slice de VSA como herramienta (la arquitectura está en Backend y APIs)
- Diseñar la aplicación para agentes (*agent-ready*): acciones que un modelo puede usar
- Herramientas de lectura y de escritura
- Errores como datos y llamadas en paralelo
- Cuántas herramientas son demasiadas

**Laboratorios**

- El ciclo de una llamada a herramienta, paso a paso, con los mensajes que van y vienen
- Escribe la descripción de una herramienta y mira si el modelo la elige bien

**El patrón del capítulo:** Herramientas como funciones con contrato.

### 10. MCP primero

Un protocolo para conectar modelos con datos y sistemas: servidores, herramientas, recursos y flujos.

- El problema de N aplicaciones por M sistemas
- Cliente, servidor y transporte
- Herramientas, recursos y prompts
- Escribir un servidor MCP pequeño
- Acceso a bases de datos por MCP, con permisos y en solo lectura
- Componer servidores y orquestar flujos con n8n
- Seguridad: autenticación, alcance y servidores de terceros

**Laboratorios**

- Conecta un servidor MCP de ejemplo y mira qué herramientas y recursos anuncia
- Un servidor MCP sobre una base de datos: la misma consulta con permiso y sin permiso

**El patrón del capítulo:** MCP primero: una integración, muchos clientes.

### 11. Aprobaciones y mensajería con humano en el bucle

Cuándo el asistente actúa y cuándo pregunta, por qué canal avisa y cómo se repite una acción sin duplicarla.

- Políticas de decisión: actuar, preguntar o negarse
- Tipos de mensaje: aviso, recordatorio, aprobación y resumen
- Canales, preferencias de cada persona y escalamiento
- De la conversación a la acción: botones, formularios y enlaces seguros
- Idempotencia, reintentos y compensación (los patrones a fondo están en Backend y APIs)
- Tareas y tarjetas «Haz esto»: qué hacer, por qué, cómo y cuándo está hecho
- Modo simulación: ensayar antes de actuar

**Laboratorios**

- Un reembolso que espera aprobación: aprueba, rechaza o deja vencer el plazo y mira el estado
- Envía la misma acción tres veces, con clave de idempotencia y sin ella

**El patrón del capítulo:** Aprobación humana (HITL) y tarjetas «Haz esto».

### 12. Flujos de procesos con IA

Modelar el proceso, orquestarlo y dejar que la IA asista, evalúe y proponga mejoras.

- Modelar el flujo: pasos, estados, responsables y plazos
- Motores de orquestación: máquinas de estado, flujos durables y n8n
- Patrones canónicos: escalamiento, aprobación en cadena y trabajo en paralelo
- Cadenas y enrutadores: pasos con modelo dentro del flujo
- La IA en el flujo: asistir, evaluar y optimizar
- El ciclo de lecciones aprendidas
- Gobierno del flujo: quién cambia qué y con qué control

**Laboratorios**

- Un incidente crítico recorrido paso a paso, con lo que hace la IA y lo que decide una persona en cada etapa
- Cambia una regla del flujo y mira el efecto en los tiempos simulados

**El patrón del capítulo:** Cadenas y enrutadores dentro de un flujo orquestado.

## Parte 5 · Niveles 4 y 5: agentes y modelos propios

Cuando el asistente persigue objetivos por su cuenta, y cuando conviene tener un modelo propio.

### 13. Agentes dentro del producto

Objetivos, planes, eventos y varios agentes que usan lo construido en los niveles 1 a 3.

- De la automatización al agente: objetivos en lugar de pasos
- Objetivos y planes como datos con esquema
- Operación por eventos: el agente que reacciona
- Usar los niveles 1 a 3 desde un agente
- Varios agentes: investigador, planificador, ejecutor y revisor
- Presupuestos, límites y botón de parada
- El gobierno del agente (reglas, validadores y auditoría) está en Cómo construir un arnés

**Laboratorios**

- Un agente que planifica, actúa y pide aprobación: mira su plan, cada paso y el punto de control
- Ponle un presupuesto de pasos y de costo y mira dónde se detiene

**El patrón del capítulo:** El agente como cliente de los niveles anteriores.

### 14. ¿Ajustar un modelo?

Cuándo conviene ajustar frente al prompt, el RAG o el enrutado, y cómo repartir el trabajo entre modelos.

- Las alternativas en orden de complejidad: instrucciones, RAG, enrutado y ajuste
- Cuándo sí ajustar: formato, tono, dominio y costo por tarea
- Los datos para ajustar: registros de producción, con consentimiento y curaduría
- Destilar y cuantizar como decisión de producto
- Enrutado entre modelos: el más pequeño que alcanza
- Respaldo entre modelos y entre proveedores
- Cómo se ajusta un modelo por dentro está en Modelos de IA, y cómo se opera, en IA en producción

**Laboratorios**

- El árbol de decisión: responde las preguntas de un caso y mira la opción recomendada con su costo
- Un enrutador: manda 100 pedidos a modelos de distinto tamaño y mira calidad, costo y latencia

**El patrón del capítulo:** Enrutado y respaldo entre modelos: el modelo más pequeño que cumple.

## Parte 6 · Calidad y operación

Lo que separa una demostración de un producto: los patrones, la evaluación, la observabilidad, la seguridad y la integración con el resto de la empresa.

### 15. Patrones de aplicaciones con LLM: el catálogo

Todos los patrones del curso en un solo lugar, con el problema que resuelve cada uno.

- Envoltorio determinista y salidas estructuradas
- RAG en sus variantes y memoria por capas
- Cadenas, enrutadores y herramientas como funciones
- MCP primero y aprobación humana
- *Guardrails* de entrada y de salida
- *Caching* semántico
- Respaldo entre modelos
- Cómo combinarlos según el nivel

**Laboratorios**

- Mapa de patrones: elige un problema y mira qué patrones lo resuelven, en qué nivel y en qué capítulo nacieron
- *Caching* semántico: haz preguntas parecidas y mira cuáles se sirven del caché y cuánto se ahorra

**El patrón del capítulo:** El catálogo completo, ordenado por el problema que resuelve cada patrón.

### 16. Evaluar una aplicación con IA

Conjuntos de prueba, métricas, jueces y pruebas de regresión para cambiar sin miedo.

- Por qué «se ve bien» no es una evaluación
- El conjunto dorado: casos reales, difíciles y de borde
- Métricas: exactitud, fidelidad a la fuente, validez de estructura y éxito de herramientas
- Jueces: personas, reglas y un modelo como juez
- Regresiones: evaluar cada cambio de modelo, de prompt o de recuperación
- Evaluar en línea: retroalimentación de usuarios y pruebas A/B
- Leer benchmarks públicos está en Modelos de IA

**Laboratorios**

- Una batería de evaluación que detecta un cambio malo de prompt antes de publicarlo
- Calibra un juez: compara sus notas con las de una persona y mira dónde discrepan

**El patrón del capítulo:** Evaluación primero: ningún cambio sin su batería.

### 17. Observabilidad y KPIs

Trazas de cada conversación, costos, latencia y los KPIs de cada nivel.

- Qué registrar: entrada, contexto, modelo, parámetros, herramientas y salida
- Trazas y tramos de una conversación, al estilo Langfuse
- Costos por usuario, por función y por nivel
- Latencia: tiempo hasta la primera palabra y percentil 95
- Señales de calidad: votos, escalamientos y correcciones
- Los KPIs de cada nivel
- Datos personales en los registros (la observabilidad en general está en DevOps)

**Laboratorios**

- Sigue la traza de una conversación: abre cada tramo y mira contexto, tokens, costo y tiempo
- Un tablero de KPIs por nivel con datos simulados: encuentra el nivel que está fallando

**El patrón del capítulo:** Cada respuesta se puede reconstruir y cada nivel tiene su número.

### 18. Seguridad de las aplicaciones con IA

Inyección de prompts, fuga de datos y permisos mínimos.

- El OWASP Top 10 para aplicaciones con LLM
- Inyección directa e indirecta: el documento que da órdenes
- Fuga de datos: el contexto que no debía salir
- Permisos mínimos para cada herramienta y cada usuario
- *Guardrails* de entrada y de salida
- Defensa en capas: aislar, validar, aprobar y registrar
- Pruebas de ataque (*red teaming*)

**Laboratorios**

- Un ataque de inyección escondido en un correo y las defensas que lo detienen, una por una
- Permisos mínimos: quita permisos a una herramienta hasta que el ataque deja de funcionar

**El patrón del capítulo:** *Guardrails* y permisos mínimos: el modelo no es una frontera de seguridad.

### 19. Prompts para generar una aplicación con IA de producción

Qué pedirle a un asistente para que la aplicación con LLM que genera traiga evaluación, límites, costos y trazas, y no sea una demo.

- La demo que encanta y falla en producción: lo que el asistente omite si no se pide
- El archivo de instrucciones de la aplicación: modelos permitidos, herramientas, datos que no salen y comandos (el método general está en Ingeniería de software)
- Prompt para la llamada al modelo: salida estructurada con esquema, tiempos límite, reintentos y respaldo cuando el modelo falla
- Prompt para el RAG: fuentes citadas, filtros por permisos y respuesta «no lo sé»
- Prompt para las herramientas: permisos mínimos, confirmación humana en lo irreversible e idempotencia
- Prompt para la batería de evaluación y los *guardrails* de entrada y salida
- Prompt para la operación: presupuesto por petición, trazas, registro de conversaciones y versiones de prompts
- Revisar lo generado: la lista de criterios y la evaluación que debe pasar antes de publicar

**Laboratorios**

- Demo o producción: el mismo asistente generado con un prompt corto y con uno completo, frente a preguntas trampa, documentos con órdenes ocultas y un modelo caído
- Arma el prompt por piezas: activa cada criterio y mira cómo cambian la evaluación, el costo por respuesta y las trazas

**Prácticas**

- Pide a un asistente un endpoint de preguntas sobre documentos con el prompt del capítulo y córrele la batería de evaluación. Qué observar: qué casos falla y qué criterio faltó pedir

**El patrón del capítulo:** Una aplicación con IA no está lista sin evaluación, límites, costo medido y un plan para cuando el modelo falla.

### 20. Integrar con el producto y llevarlo a la empresa

La API REST con los lineamientos de referencia, SSE para *streaming*, las herramientas de cada nivel y un plan de 12 meses.

- Exponer el asistente como API REST con los lineamientos de referencia (el diseño a fondo está en Backend y APIs)
- SSE para la respuesta en *streaming* y `202 Accepted` para las operaciones largas
- Las herramientas que necesita cada nivel
- Casos por área: dirección, red, sistemas, ventas, atención, finanzas, legal, personas y compras
- El plan técnico de 12 meses: la fundación y los niveles 1 a 4 (el plan de adopción de la empresa está en IA en la empresa)
- Principios de operación: empezar angosto, el modelo más pequeño, humano en el bucle y cambios reversibles
- Riesgos y ética: el recuadro que enlaza a IA responsable

**Laboratorios**

- Proyecto: un asistente que sube del nivel 1 al 3, con su API, su RAG, una herramienta y una aprobación
- El plan de 12 meses: mueve los hitos y mira qué dependencias se rompen

**El patrón del capítulo:** Un camino por niveles, cada uno con su arquitectura, sus KPIs y su plan.
