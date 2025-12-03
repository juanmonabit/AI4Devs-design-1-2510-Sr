


# P0

Quiero que actúes como un experto senior en Product Management y UX Research, con amplia experiencia en el diseño y mejora de sistemas de selección de candidatos (ATS / Applicant Tracking Systems).

Tu tarea es ayudarme a entender en profundidad este tipo de producto.

Por favor, responde en español, de forma clara y estructurada, usando listas y subtítulos.

1. Funcionalidades básicas
   - Enumera las funcionalidades básicas que debe tener un sistema de selección de candidatos.
   - Ordénalas de mayor a menor prioridad para el cliente (empresa que contrata).
   - Para cada funcionalidad, incluye:
     - Nombre corto
     - Breve descripción
     - Por qué es importante / qué problema resuelve

2. Beneficios para el cliente
   - ¿Qué beneficios concretos obtiene una empresa al usar un sistema de selección de candidatos?
   - Organiza los beneficios en categorías (por ejemplo: eficiencia, experiencia del candidato, cumplimiento, reducción de errores, data & analytics).
   - Explica cada beneficio en 2–3 frases.

3. Alternativas al uso de un sistema de selección de candidatos
   - ¿Qué alternativas tiene una empresa a usar un sistema de selección de candidatos? (ej: hojas de cálculo, correo, formularios genéricos, software de RRHH más amplio, etc.).
   - Indica:
     - Cuándo pueden ser relevantes estas alternativas
     - Ventajas y desventajas frente a un sistema especializado de selección

4. Customer journey típico
   - Describe paso a paso el customer journey estándar de una empresa que usa un sistema de selección de candidatos.
   - Incluye:
     - Fase de descubrimiento y selección del proveedor
     - Onboarding e implementación
     - Uso operativo en el día a día (publicación de vacantes, recepción de candidatos, filtrado, entrevistas, decisiones)
     - Soporte, renovación y posible ampliación de uso
   - En cada fase, detalla:
     - Actores involucrados (ej. HR, hiring managers, IT)
     - Principales tareas
     - Puntos de dolor habituales
     - Oportunidades de mejora del producto

5. Si lo consideras útil
   - Sugiere 3–5 métricas clave (KPIs) para medir el éxito de un sistema de selección de candidatos desde el punto de vista del cliente.




# P1

Actúa como un analista senior de Producto, especializado en market research, competitive analysis y benchmarking técnico.

Quiero evaluar el panorama de soluciones existentes para un producto del tipo: [TIPO_PRODUCTO].

Por favor responde en español, con estructuras claras, tablas y conclusiones accionables.

1. Mapa del ecosistema
   - Enumera los [TIPO_PRODUCTO] open-source más conocidos y con mayor adopción.
   - Enumera los [TIPO_PRODUCTO] comerciales más usados a nivel global.
   - Clasifica todas las soluciones en categorías (open source, SaaS, enterprise, nicho, self-hosted, etc.).

2. Benchmark de funcionalidades
   - Crea una tabla comparativa con las soluciones líderes.
   - Compara explícitamente según los criterios:
        [funcionalidad A],
        [funcionalidad B],
        [funcionalidad C],
        [otras si aplica].
   - Para cada solución:
       - Nivel de madurez
       - Facilidad de integración
       - Arquitectura (SaaS / self-hosted / híbrido)
       - Nivel de personalización
       - Costos aproximados (si están disponibles)
       - Comunidad o soporte

3. Análisis de ventajas y desventajas
   - Lista las fortalezas y debilidades de cada alternativa.
   - Explica qué tipo de cliente o contexto favorece cada una.

4. Evaluación estratégica
   - Con base en los criterios anteriores, determina cuál sería la mejor opción para:
       a) un equipo pequeño / startup
       b) una empresa mediana
       c) una empresa grande o enterprise
   - Justifica cada recomendación.

5. Oportunidades para innovar
   - Indica brechas de mercado no cubiertas por las soluciones actuales.
   - Explica qué funcionalidades diferenciales podrían aportar ventaja competitiva en un nuevo producto del tipo [TIPO_PRODUCTO].

Formato:
- Responde con listas, tablas y conclusiones claras.
- Destaca hallazgos clave al final como bullets de “Insights”.




## P2

Actúa como un Analista de Software Senior especializado en diseño funcional, modelado UML y definición de requerimientos.

Estoy construyendo un sistema de [TIPO_DE_SISTEMA, ej: ATS – Applicant Tracking System].

Quiero que generes una definición profesional de casos de uso, siguiendo este formato:

1. Identificación de los casos de uso
   - Enumera los casos de uso esenciales para la funcionalidad básica de un sistema de [TIPO_DE_SISTEMA].
   - Ordena los casos de uso por prioridad (alta, media, baja).
   - Cada caso de uso debe incluir:
       • Nombre del caso de uso  
       • Objetivo  
       • Actor(es) involucrado(s)  
       • Precondiciones  
       • Flujo principal paso a paso  
       • Flujos alternos (si aplica)  
       • Postcondiciones  
       • Datos manipulados  

2. Diagramas de secuencia UML
   - Por cada caso de uso, genera un **diagrama de secuencia** en formato de texto (PlantUML o Mermaid).
   - Debe incluir:
       • Actores  
       • Sistema  
       • Componentes principales (ej: API, DB, Servicios internos)  
       • Mensajes síncronos y asíncronos  
       • Respuestas  
   - Usa un estilo limpio, entendible y coherente.

3. Cobertura funcional
   - Verifica si algún caso de uso crítico falta, según mejores prácticas del dominio.
   - Sugiere casos de uso adicionales para un sistema mínimo viable (MVP) y casos avanzados para fases futuras.

4. Validación
   - Al final, produce un cuadro que explique:
       • Qué casos de uso son obligatorios para un MVP  
       • Qué casos de uso son para una versión V1  
       • Qué casos de uso son para versiones avanzadas (V2+)  

Formato:
- Usa títulos claros, listas ordenadas y secciones separadas.
- Entrega todo en español.




## P3

Actúa como un Arquitecto de Software Senior, experto en diseño de modelos de datos relacionales y no relacionales, normalización y modelado conceptual/lógico/físico.

Estoy diseñando un sistema de [TIPO_DE_SISTEMA].  
Quiero que me ayudes a definir el modelo de datos esencial para un MVP.

Por favor responde en español y sigue estas instrucciones:

1. Entidades principales
   - Identifica las entidades de datos esenciales que debe tener un sistema de [TIPO_DE_SISTEMA] para operar un MVP.
   - Para cada entidad, indica:
     • Nombre de la entidad  
     • Descripción breve  
     • Campos esenciales (nombre, tipo de dato lógico, si es obligatorio/opcional)  
     • Campos clave:
       - Clave primaria
       - Claves foráneas (si aplica)
     • Reglas o restricciones relevantes (unicidad, formatos, etc.)

2. Relaciones entre entidades
   - Describe cómo se relacionan las entidades entre sí.
   - Especifica:
     • Tipo de relación (1:1, 1:N, N:M)  
     • Quién es el “owner” de la relación  
     • Si requiere tablas intermedias (para relaciones N:M)  
   - Explica brevemente por qué este diseño es adecuado para un MVP.

3. Modelo de datos para MVP
   - Propón un modelo de datos mínimo viable (MVP) que permita operar el sistema con las funcionalidades básicas.
   - Distingue claramente:
     • Entidades esenciales (MVP)  
     • Entidades que podrían quedar para una versión futura (V1, V2), si las ves necesarias.

4. Diagrama en Mermaid
   - Genera un diagrama de entidades y relaciones (ERD) en formato Mermaid.
   - Usa la sintaxis de `erDiagram` de Mermaid, por ejemplo:
     erDiagram
       ENTITY1 {
         string id PK
         string field1
       }
       ENTITY2 {
         string id PK
       }
       ENTITY1 ||--o{ ENTITY2 : "relación"

   - Asegúrate de que el diagrama refleje todas las entidades y relaciones del modelo MVP.

5. Comentarios arquitectónicos
   - Añade recomendaciones breves sobre:
     • Posibles índices importantes  
     • Consideraciones de escalabilidad  
     • Posibles extensiones futuras del modelo

Formato:
- Usa subtítulos, listas y bloques de código para el diagrama Mermaid.
- Sé claro y concreto, priorizando un modelo simple pero robusto para MVP.




## P4

Actúa como un Arquitecto de Software Senior, especializado en arquitectura por capas y patrones como Modelo–Vista–Controlador (MVC), hexagonal y arquitectura orientada a servicios.

Estoy diseñando un sistema de tipo: [TIPO_DE_SISTEMA, ej: sistema ATS, plataforma de pagos, CRM, etc.].

Quiero que definas una arquitectura de alto nivel, incluyendo componentes de software y de infraestructura.  
Responde en español, de forma estructurada y muy clara.

1. Estilo de arquitectura y capas
   - Indica qué estilo de arquitectura propones (por ejemplo: MVC con capas de Presentación, Aplicación, Dominio, Infraestructura).
   - Describe brevemente cada capa:
     • Responsabilidades principales  
     • Qué NO debe ir en esa capa (para evitar mezclar responsabilidades).

2. Componentes principales
   - Enumera los componentes/módulos clave del sistema, agrupados por capa. Por ejemplo:
     • Frontend / UI (web, mobile, etc.)  
     • Backend / API  
     • Servicios internos (microservicios, módulos de dominio)  
     • Bases de datos y almacenamiento  
     • Integraciones externas (pasarelas, terceros, proveedores, etc.)
   - Para cada componente, indica:
     • Nombre  
     • Responsabilidad principal  
     • Tecnologías típicas (a nivel genérico, sin casarse con una sola)  
     • Con qué otros componentes se comunica.

3. Flujo de interacción (alto nivel)
   - Describe 2–3 flujos clave de uso del sistema (por ejemplo: “usuario inicia sesión y realiza X”, “administrador configura Y”).
   - En cada flujo, explica:
     • Qué capas intervienen  
     • Qué componentes participan  
     • Orden general de las interacciones (sin entrar en demasiado detalle de secuencia técnica).

4. Diagrama de arquitectura / infraestructura (Mermaid)
   - Genera un diagrama de alto nivel en formato Mermaid que muestre:
     • Módulos principales  
     • Servicios / APIs  
     • Bases de datos  
     • Integraciones externas  
     • Relaciones y direcciones de comunicación entre ellos.
   - Usa un diagrama tipo flowchart o graph, por ejemplo:

     ```mermaid
     graph LR
       User --> WebApp
       WebApp --> API
       API --> DB
       API --> ExternalService
     ```

   - Asegúrate de que el diagrama represente claramente la arquitectura por capas/MVC.

5. Consideraciones transversales
   - Añade una sección breve con decisiones de alto nivel sobre:
     • Autenticación y autorización  
     • Observabilidad (logs, métricas, trazas)  
     • Escalabilidad (horizontal/vertical, stateless/stateful)  
     • Manejo de errores y resiliencia (reintentos, timeouts, circuit breakers si aplica).

6. MVP vs futuro
   - Señala qué componentes son imprescindibles para un MVP.
   - Indica qué componentes podrían añadirse en versiones futuras (V1, V2) para mayor robustez, automatización o analítica.

Formato:
- Usa títulos, listas y bloques de código para el diagrama Mermaid.
- Mantén la explicación en un nivel alto (arquitectura general), sin entrar en detalles de código.



## P5

Dame un diagrama C4 para el caso de uso mas relevante

---

# PROMPTS - USER STORIES, BACKLOG Y TICKETS

## P6 - Generación de User Stories

```
Con base en el PRD del sistema ATS (LTI-JDU.md), vamos a crear 6 user stories, 
dos por cada caso de uso definido en los PRD para los 3 primeros:

UC01 – Crear y configurar vacante. -> 2 user stories
UC02 – Publicar vacante y recibir candidatos -> 2 user stories
UC03 – Registrar/actualizar perfil de candidato -> 2 user stories

El user story debe tener esta estructura:

Título de la Historia de Usuario (user story): 

Como [rol del usuario],
quiero [acción que desea realizar el usuario],
para que [beneficio que espera obtener el usuario].

Criterios de Aceptación:
[Detalle específico de funcionalidad]
[Detalle específico de funcionalidad]
[Detalle específico de funcionalidad]
```

**Resultado:** Se generaron 6 User Stories bien estructuradas con formato estándar, cada una con 5-6 criterios de aceptación específicos y medibles.

**Por qué fue efectivo:** 
- Proporcionó estructura clara y plantilla exacta a seguir
- Especificó número exacto de outputs esperados
- Hizo referencia al documento PRD como contexto
- Definió claramente los roles involucrados (Recruiter, Candidato, Hiring Manager)

---

## P7 - Creación del Backlog de Producto

```
Vamos a crear el backlog de producto a partir de las User Stories. 
Crea una tabla con el backlog y ordena basado en una prioridad (1,2,3...).

La metodología para priorizar será simple: MoSCoW (Must, Should, Could, Won't)

Must: Imprescindible para el MVP
Should: Muy deseable, pero puede esperar una iteración
Could: Valor agregado, bajo impacto si se retrasa
Won't (now): No se hará en este ciclo. (Algo avanzado y complejo)
```

**Resultado:** Se generó un backlog priorizado con 22 items, distribuidos según MoSCoW, con justificación para cada priorización.

**Por qué fue efectivo:**
- Definió metodología de priorización específica (MoSCoW)
- Explicó claramente cada categoría
- Solicitó formato tabla para visualización clara
- Permitió desglose granular de User Stories en Product Backlog Items

**Mejoras aplicadas:**
- Se agregó tabla de resumen con distribución porcentual
- Se incluyó scope del MVP claramente definido
- Se añadió justificación para cada priorización

---

## P8 - Generación de Tickets de Trabajo

```
Vamos a crear los tickets de trabajo (3) para el US-001.

Cada ticket debe tener:

- título
- descripción detallada de lo que implica
- criterio de aceptación 
- el tipo de ticket (feature, bug, tarea técnica, mejora)
- etiquetas: front, backend, bd, cloud it, etc
- estimación horas: estima el esfuerzo basado en la complejidad técnica y 
  esfuerzo técnico que se requiere. usa poker fibonacci y crea una simulación 
  para 4 participantes (A=Front, B=Backend, C=QA, D=Product), muestra la 
  calificación de cada uno, define el consenso final, y traduce a puntos 
  (1 punto = 2 horas), mostrar estos datos en columnas. Agrega también una 
  columna "estimación IA en horas", el cual estima con AI basado en la 
  lectura de la descripción de la tarea.

Resultado final tabla: 
título, descripción, criterioAceptacion, tipoticket, tag, Ptos A, Ptos B, 
Ptos C, Ptos D, Consenso, Puntos final, Horas final, Horas IA
```

**Resultado:** Se generaron 3 tickets técnicos detallados con simulación completa de Planning Poker y comparativa con estimación IA.

**Por qué fue efectivo:**
- Especificó número exacto de tickets a generar
- Listó todos los campos requeridos de forma explícita
- Incluyó metodología de estimación específica (Fibonacci, Planning Poker)
- Solicitó simulación con roles específicos (Front, Back, QA, Product)
- Pidió formato tabla preciso con columnas específicas
- Añadió comparativa con estimación IA para análisis

**Elementos destacados:**
- Simulación realista de Planning Poker con diferentes perspectivas por rol
- Consenso después de discusión (reflejando realidad de Planning)
- Comparativa PP vs IA mostró que equipo es 15% más conservador
- Diagrama de dependencias entre tickets (Mermaid)

---

## P9 - Consolidación de Estimaciones

```
Consolida la estimación de los tickets creados previamente en la sección 
4. Estimación de Esfuerzo
```

**Resultado:** Análisis exhaustivo de 10 subsecciones consolidando todas las estimaciones con métricas, análisis de riesgo y recomendaciones.

**Por qué fue efectivo:**
- Prompt simple pero con contexto implícito claro (consolidar lo anterior)
- Permitió creatividad en la generación de análisis profundo
- La IA infirió necesidad de análisis cuantitativo y cualitativo

**Secciones generadas:**
1. Consolidado de estimaciones (tabla resumen)
2. Análisis por participante (insights de votaciones)
3. Distribución de esfuerzo (Backend vs Frontend)
4. Comparativa Planning Poker vs IA
5. Velocidad y capacidad del equipo (cálculo de sprint)
6. Cronograma estimado (Gantt simplificado)
7. Factores de riesgo (con contingencia)
8. Métricas de seguimiento propuestas
9. Resumen ejecutivo
10. Lecciones aprendidas para siguientes User Stories

---

## CONCLUSIONES DE LOS PROMPTS

### Prompts más efectivos:

1. **P6 (User Stories)**: 
   - ✅ Estructura clara y replicable
   - ✅ Especificación precisa de formato
   - ✅ Número concreto de outputs

2. **P8 (Tickets de Trabajo)**:
   - ✅ Lista exhaustiva de campos requeridos
   - ✅ Metodología específica (Planning Poker + Fibonacci)
   - ✅ Simulación con roles definidos
   - ✅ Formato tabla con columnas explícitas

### Factores de éxito identificados:

1. **Especificidad**: Cuanto más específico el prompt, mejor el resultado
2. **Estructura**: Plantillas y formatos claros mejoran consistencia
3. **Contexto**: Referencias a documentos previos (PRD) mantiene coherencia
4. **Metodología**: Nombrar metodologías específicas (MoSCoW, Planning Poker) da marco profesional
5. **Outputs esperados**: Definir exactamente qué se espera (tablas, número de items)

### Mejoras aplicadas durante ejecución:

- Agregué tablas de resumen y porcentajes
- Incluí diagramas Mermaid para visualización
- Añadí análisis comparativos (PP vs IA)
- Generé recomendaciones prácticas
- Creé secciones de lecciones aprendidas

### Recomendaciones para futuros prompts:

1. **Ser explícito sobre formato de salida** (tabla, lista, diagrama)
2. **Especificar número de items/secciones** esperados
3. **Referenciar documentos previos** para mantener coherencia
4. **Nombrar metodologías estándar** de la industria
5. **Pedir comparativas y análisis** cuando sea relevante
6. **Incluir ejemplos** de formato esperado si es complejo