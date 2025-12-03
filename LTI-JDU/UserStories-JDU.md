# LTI-JDU2 - Planificación de Producto

## Índice
1. [User Stories](#user-stories)
2. [Backlog de Producto](#backlog-de-producto)
3. [Tickets de Trabajo](#tickets-de-trabajo)
4. [Estimación de Esfuerzo](#estimación-de-esfuerzo)

---

## 1. User Stories

### UC01 – Crear y configurar vacante

#### US-001: Crear nueva vacante con información básica

**Como** Recruiter de RRHH,
**quiero** crear una nueva vacante ingresando título, descripción, ubicación y requisitos,
**para que** pueda iniciar el proceso de reclutamiento de manera estructurada y organizada.

**Criterios de Aceptación:**

- El sistema debe mostrar un formulario con campos: título (obligatorio), descripción (obligatorio), ubicación (opcional), tipo de contrato (opcional), rango salarial (opcional) y requisitos (obligatorio).
- El sistema debe validar que los campos obligatorios no estén vacíos antes de permitir guardar.
- Al guardar exitosamente, la vacante debe quedar registrada en estado "Borrador" por defecto.
- El sistema debe mostrar un mensaje de confirmación con el ID de la vacante creada.
- La vacante creada debe estar visible en el listado de vacantes del usuario.

#### US-002: Configurar pipeline y asignar responsables a la vacante

**Como** Recruiter de RRHH,
**quiero** seleccionar el flujo de etapas del proceso y asignar un Hiring Manager responsable,
**para que** el proceso de selección siga un flujo estructurado con roles claros definidos.

**Criterios de Aceptación:**

- El sistema debe mostrar una lista de pipelines disponibles (ej: Aplicado → Screening → Entrevista → Oferta → Contratado/Rechazado).
- Si no selecciono un pipeline específico, el sistema debe asignar automáticamente el pipeline por defecto configurado.
- El sistema debe permitir buscar y seleccionar un usuario con rol "Hiring Manager" para asignarlo a la vacante.
- La asignación del Hiring Manager debe ser opcional, permitiendo dejarla sin asignar.
- Al guardar la configuración, el sistema debe actualizar la vacante con el pipeline y el responsable seleccionados.

---

### UC02 – Publicar vacante y recibir candidatos

#### US-003: Publicar vacante en múltiples canales

**Como** Recruiter de RRHH,
**quiero** publicar una vacante en la career page, generar un enlace público e integrarla con job boards externos,
**para que** los candidatos puedan descubrir y postularse a la vacante desde diferentes fuentes.

**Criterios de Aceptación:**

- El sistema debe mostrar opciones de canales de publicación: career page interna, enlace público, y job boards integrados.
- Debo poder seleccionar uno o múltiples canales de publicación simultáneamente.
- Al confirmar la publicación, el sistema debe generar un enlace público único y funcional para la vacante.
- La vacante debe aparecer automáticamente en la career page interna si ese canal fue seleccionado.
- Si hay errores en la publicación a job boards externos, el sistema debe mostrar un mensaje específico del canal que falló, sin bloquear la publicación en otros canales.
- El estado de la vacante debe cambiar a "Activa" después de la publicación exitosa.

#### US-004: Candidato aplica a vacante publicada

**Como** Candidato,
**quiero** ver el detalle de una vacante publicada y completar un formulario de postulación con mis datos y CV,
**para que** mi candidatura sea registrada en el sistema y considerada para el proceso de selección.

**Criterios de Aceptación:**

- Debo poder visualizar el detalle completo de la vacante (título, descripción, ubicación, tipo de contrato, requisitos).
- El formulario de postulación debe solicitar: nombre completo (obligatorio), email (obligatorio), teléfono (opcional), CV (obligatorio), y preguntas adicionales si existen.
- El sistema debe validar el formato del email y la carga exitosa del archivo CV antes de permitir el envío.
- Al enviar la postulación exitosamente, debo recibir un mensaje de confirmación en pantalla.
- El sistema debe crear automáticamente mi perfil de candidato y mi candidatura asociada a la vacante en la etapa "Aplicado".
- Debo recibir un email de confirmación de postulación recibida.

---

### UC03 – Registrar/actualizar perfil de candidato

#### US-005: Actualizar información del perfil de candidato

**Como** Recruiter de RRHH,
**quiero** editar y actualizar los datos de un candidato incluyendo información de contacto, experiencia y notas internas,
**para que** mantengamos información precisa y actualizada para la toma de decisiones.

**Criterios de Aceptación:**

- Debo poder acceder al perfil completo del candidato desde su candidatura o mediante búsqueda.
- El sistema debe mostrar todos los datos actuales: nombre, email, teléfono, CV, experiencia, educación, skills, enlaces (LinkedIn, portafolio) y notas internas.
- Debo poder editar cualquier campo de información del candidato excepto el ID único.
- Debo poder agregar notas internas que solo sean visibles para el equipo de reclutamiento.
- Al guardar los cambios, el sistema debe validar los datos y mostrar confirmación de actualización exitosa.
- Los cambios deben reflejarse inmediatamente para todos los usuarios del sistema que consulten el perfil.

#### US-006: Consultar historial completo de candidato

**Como** Hiring Manager,
**quiero** visualizar el historial completo de un candidato incluyendo todas sus postulaciones anteriores y feedback recibido,
**para que** pueda tomar decisiones informadas sobre su candidatura actual basándome en interacciones previas.

**Criterios de Aceptación:**

- El perfil del candidato debe mostrar una sección de historial cronológico con todas sus postulaciones en la empresa.
- Para cada postulación histórica debo ver: vacante aplicada, fecha de postulación, etapas por las que pasó, y decisión final.
- El sistema debe mostrar todos los feedbacks y comentarios registrados en entrevistas anteriores.
- Debo poder ver las notas internas agregadas por otros miembros del equipo en procesos anteriores.
- El historial debe estar ordenado cronológicamente de más reciente a más antiguo.
- Si el candidato es nuevo y no tiene historial previo, el sistema debe mostrar un mensaje indicando "Primera postulación".

---

## 2. Backlog de Producto

### Metodología de Priorización: MoSCoW

- **Must** (Debe tener): Imprescindible para el MVP. Sin esto, el sistema no funciona.
- **Should** (Debería tener): Muy deseable, pero puede esperar una iteración.
- **Could** (Podría tener): Valor agregado, bajo impacto si se retrasa.
- **Won't** (No tendrá ahora): No se hará en este ciclo. Funcionalidad avanzada y compleja.

### Backlog Priorizado

| Prioridad | ID Item | Descripción | User Story | MoSCoW | Justificación |
|-----------|---------|-------------|------------|--------|---------------|
| 1 | PBI-001 | Crear vacante con datos básicos (título, descripción, ubicación, requisitos) | US-001 | **Must** | Sin vacantes no hay proceso de reclutamiento. Es la base del sistema. |
| 2 | PBI-002 | Validación de campos obligatorios al crear vacante | US-001 | **Must** | Garantiza calidad de datos desde el inicio. Evita vacantes incompletas. |
| 3 | PBI-003 | Formulario público de postulación para candidatos | US-004 | **Must** | Sin postulaciones no hay candidatos. Funcionalidad core del ATS. |
| 4 | PBI-004 | Carga y almacenamiento de CV del candidato | US-004 | **Must** | El CV es el documento principal para evaluar candidatos. |
| 5 | PBI-005 | Registro automático de candidato al aplicar | US-004 | **Must** | Centraliza información del candidato para evitar duplicados. |
| 6 | PBI-006 | Asignación automática a etapa "Aplicado" en pipeline | US-004 | **Must** | Inicia el tracking del candidato en el proceso de selección. |
| 7 | PBI-007 | Visualización del detalle completo de vacante pública | US-004 | **Must** | Los candidatos deben conocer la información antes de aplicar. |
| 8 | PBI-008 | Configurar pipeline de etapas para la vacante | US-002 | **Should** | Estructura el proceso, pero puede usarse un pipeline por defecto en MVP. |
| 9 | PBI-009 | Publicar vacante en career page interna | US-003 | **Should** | Necesario para atraer candidatos, pero puede ser manual inicialmente. |
| 10 | PBI-010 | Generar enlace público único para compartir vacante | US-003 | **Should** | Facilita la difusión, pero no bloquea la postulación directa. |
| 11 | PBI-011 | Email de confirmación de postulación al candidato | US-004 | **Should** | Mejora experiencia del candidato, pero el sistema funciona sin esto. |
| 12 | PBI-012 | Asignar Hiring Manager responsable a la vacante | US-002 | **Should** | Útil para colaboración, pero puede ser opcional en MVP. |
| 13 | PBI-013 | Editar y actualizar datos de candidato (contacto, experiencia) | US-005 | **Should** | Mantiene datos actualizados, importante pero no crítico para MVP. |
| 14 | PBI-014 | Agregar notas internas al perfil del candidato | US-005 | **Should** | Facilita colaboración del equipo, pero puede hacerse externamente. |
| 15 | PBI-015 | Pipeline por defecto configurable a nivel de cuenta | US-002 | **Could** | Mejora UX, pero se puede usar un pipeline fijo en MVP. |
| 16 | PBI-016 | Integración con job boards externos (LinkedIn, Indeed) | US-003 | **Could** | Amplía alcance, pero tiene complejidad técnica alta. |
| 17 | PBI-017 | Manejo de errores por canal en publicación múltiple | US-003 | **Could** | Mejora robustez, pero puede manejarse con try-catch simple. |
| 18 | PBI-018 | Búsqueda y selección de usuarios para asignar como Hiring Manager | US-002 | **Could** | UX mejorada, pero puede ser un dropdown simple inicialmente. |
| 19 | PBI-019 | Visualizar historial completo de postulaciones del candidato | US-006 | **Could** | Valor para decisiones informadas, pero no crítico en primeras versiones. |
| 20 | PBI-020 | Consultar feedbacks de entrevistas anteriores del candidato | US-006 | **Won't** | Requiere módulo de entrevistas completo. Fuera de alcance MVP. |
| 21 | PBI-021 | Dashboard de métricas por candidato (tasa de éxito histórica) | US-006 | **Won't** | Funcionalidad avanzada de analytics. No prioritario ahora. |
| 22 | PBI-022 | Portal de auto-gestión para candidatos editar su perfil | US-005 | **Won't** | Requiere autenticación de candidatos. Complejidad alta para MVP. |

### Resumen de Priorización

| Categoría | Cantidad de Items | % del Backlog |
|-----------|-------------------|---------------|
| **Must** (Prioridad 1-7) | 7 items | 31.8% |
| **Should** (Prioridad 8-14) | 7 items | 31.8% |
| **Could** (Prioridad 15-19) | 5 items | 22.7% |
| **Won't** (Prioridad 20-22) | 3 items | 13.7% |
| **TOTAL** | **22 items** | **100%** |

### Scope del MVP

Para el MVP, nos enfocaremos en los **7 items Must** (PBI-001 al PBI-007):

1. ✅ Crear y gestionar vacantes con validaciones
2. ✅ Formulario público de postulación
3. ✅ Gestión automática de candidatos y candidaturas
4. ✅ Almacenamiento de CVs
5. ✅ Inicio del pipeline en etapa "Aplicado"

Esto permite tener un **flujo end-to-end mínimo funcional**: crear vacante → publicar → recibir candidatos → registrar en pipeline.

---

## 3. Tickets de Trabajo

### Desglose de User Story US-001

**User Story:** US-001 - Crear nueva vacante con información básica

**Tickets generados:** 3 tickets técnicos que cubren backend, frontend y validaciones.

---

### 3.1 Simulación de Planning Poker

**Participantes:**
- **A (Frontend)**: Especialista en desarrollo frontend
- **B (Backend)**: Especialista en desarrollo backend y APIs
- **C (QA)**: Especialista en pruebas y calidad
- **D (Product)**: Product Owner / Analista funcional

**Escala Fibonacci utilizada:** 1, 2, 3, 5, 8, 13, 21

**Conversión:** 1 punto = 2 horas de trabajo

---

### 3.2 Tickets de Trabajo - Tabla Resumen

| Título | Descripción | Criterios de Aceptación | Tipo Ticket | Tags | Ptos A | Ptos B | Ptos C | Ptos D | Consenso | Puntos Final | Horas Final | Horas IA |
|--------|-------------|------------------------|-------------|------|--------|--------|--------|--------|----------|--------------|-------------|----------|
| **TKT-001: Implementar API REST para creación de vacantes** | Desarrollar endpoint POST /api/vacancies para crear vacantes. Incluye: validación de payload, mapeo a entidad JOB_OPENING, persistencia en BD, manejo de errores y respuestas HTTP apropiadas. Implementar DTOs (CreateVacancyRequest, VacancyResponse). Crear servicio VacancyService con lógica de negocio. Implementar repositorio con Prisma/TypeORM. Incluir validación de permisos (solo usuarios con rol recruiter/admin). | - Endpoint POST /api/vacancies responde 201 con vacante creada<br>- Validación de campos obligatorios retorna 400 con mensajes claros<br>- Usuario sin permisos recibe 403<br>- Vacante se persiste en DB con estado "draft"<br>- Response incluye: id, título, descripción, status, created_at<br>- Logs de errores en servidor | Feature | backend, api, database | 5 | 5 | 3 | 3 | 5 | 5 | 10h | 8h |
| **TKT-002: Desarrollar formulario de creación de vacante en UI** | Crear componente React "CreateVacancyForm" con formulario multi-sección. Campos: título (input), descripción (rich text editor), ubicación (input con autocomplete opcional), tipo de contrato (select), rango salarial (inputs numéricos min-max), requisitos (textarea). Implementar validaciones en cliente, manejo de estado con React Hook Form, llamada a API, loading states, mensajes de éxito/error. Diseño responsive según design system. | - Formulario renderiza todos los campos requeridos<br>- Validación en tiempo real de campos obligatorios<br>- Submit deshabilitado hasta que form sea válido<br>- Muestra spinner durante creación<br>- Mensaje de éxito con ID de vacante creada<br>- Manejo de errores de red con mensajes claros<br>- Responsive en mobile y desktop | Feature | frontend, ui, form | 8 | 3 | 5 | 5 | 5 | 5 | 10h | 12h |
| **TKT-003: Implementar validaciones de negocio y flujo de estados** | Desarrollar capa de validaciones de negocio para creación de vacantes. Reglas: título único por company_id en vacantes activas, descripción mínimo 50 caracteres, salario_min < salario_max si ambos están presentes, location válida contra catálogo de países/ciudades. Implementar máquina de estados para vacante (draft, active, closed). Crear tests unitarios para reglas de negocio. Agregar middleware de validación en API. | - Validación de título duplicado retorna error específico<br>- Validación de longitud mínima de descripción funciona<br>- Validación de rango salarial previene inconsistencias<br>- Estado inicial siempre es "draft"<br>- Cobertura de tests >80% en lógica de validación<br>- Mensajes de error descriptivos y traducibles | Technical Task | backend, validation, testing | 3 | 5 | 5 | 2 | 5 | 5 | 10h | 6h |

---

### 3.3 Detalle Completo de Tickets

#### TKT-001: Implementar API REST para creación de vacantes

**Descripción detallada:**

Desarrollar el endpoint backend POST /api/vacancies que permita a usuarios autenticados crear nuevas vacantes en el sistema.

**Tareas incluidas:**
1. Definir DTOs de entrada (CreateVacancyRequest) y salida (VacancyResponse)
2. Implementar controlador VacancyController con método createVacancy
3. Crear servicio VacancyService con lógica de orquestación
4. Implementar repositorio VacancyRepository con método save
5. Configurar validación de payload con class-validator o Joi
6. Implementar middleware de autenticación y autorización (verificar rol recruiter/admin)
7. Configurar manejo de excepciones y respuestas HTTP estándar
8. Agregar logging de operaciones
9. Documentar endpoint en Swagger/OpenAPI

**Criterios de Aceptación:**
- Endpoint POST /api/vacancies responde 201 con vacante creada exitosamente
- Validación de campos obligatorios (título, descripción) retorna 400 con mensajes claros
- Usuario sin permisos apropiados recibe 403 Forbidden
- Vacante se persiste en base de datos con estado "draft" por defecto
- Response JSON incluye: id, título, descripción, ubicación, tipo_contrato, estado, created_at, created_by_user_id
- Errores de servidor (500) son registrados en logs con contexto completo
- Documentación API actualizada con ejemplos de request/response

**Tipo:** Feature

**Tags:** backend, api, database, node, typescript

**Estimación Planning Poker:**
- **Participante A (Frontend):** 5 puntos - "Dependo de este endpoint, parece complejidad media con varios DTOs"
- **Participante B (Backend):** 5 puntos - "CRUD básico pero con validaciones, autenticación y repositorio, complejidad media"
- **Participante C (QA):** 3 puntos - "Endpoint simple para testear, casos de éxito y errores estándar"
- **Participante D (Product):** 3 puntos - "Funcionalidad core pero directa, no veo complejidad alta"

**Consenso:** 5 puntos (después de discusión, C y D aceptan que la implementación completa con repositorio, DTOs y seguridad justifica 5 puntos)

**Puntos Finales:** 5 puntos = **10 horas**

**Estimación IA:** 8 horas (considerando implementación de capas, validaciones y documentación)

---

#### TKT-002: Desarrollar formulario de creación de vacante en UI

**Descripción detallada:**

Crear la interfaz de usuario que permita a los reclutadores ingresar la información de una nueva vacante a través de un formulario intuitivo y validado.

**Tareas incluidas:**
1. Crear componente CreateVacancyForm.tsx con estructura base
2. Implementar campos del formulario con componentes UI del design system
3. Configurar React Hook Form para gestión de estado y validaciones
4. Integrar rich text editor para descripción (ej: TipTap, Quill)
5. Implementar campo de ubicación con autocompletado (opcional Google Places)
6. Crear select de tipo de contrato con opciones predefinidas
7. Implementar inputs de rango salarial con validación min < max
8. Desarrollar lógica de submit con llamada al endpoint POST /api/vacancies
9. Implementar estados de carga (loading, success, error)
10. Crear componentes de feedback visual (success toast, error messages)
11. Aplicar diseño responsive y estilos según design system
12. Agregar navegación post-creación a detalle de vacante

**Criterios de Aceptación:**
- Formulario renderiza correctamente todos los campos especificados en US-001
- Validación en tiempo real muestra errores bajo cada campo cuando pierde foco
- Botón "Guardar" permanece deshabilitado hasta que formulario sea válido
- Durante el submit se muestra spinner y el botón se deshabilita
- En caso de éxito, muestra toast de confirmación con ID de vacante y redirige
- Errores de API se muestran en toast con mensaje descriptivo
- Formulario es responsive y funciona correctamente en mobile (320px+) y desktop
- Campos opcionales están claramente marcados en la UI

**Tipo:** Feature

**Tags:** frontend, ui, react, form, typescript

**Estimación Planning Poker:**
- **Participante A (Frontend):** 8 puntos - "Formulario complejo con validaciones, rich editor, estados múltiples, bastante trabajo"
- **Participante B (Backend):** 3 puntos - "Es solo front, llamada API sencilla, pero entiendo que hay varios componentes"
- **Participante C (QA):** 5 puntos - "Muchos casos de test: validaciones, estados, responsive... complejidad media-alta"
- **Participante D (Product):** 5 puntos - "Formulario robusto con varios campos y validaciones, experiencia crítica"

**Consenso:** 5 puntos (A acepta bajar a 5 después de aclarar que el rich editor y autocomplete pueden ser versiones básicas en MVP)

**Puntos Finales:** 5 puntos = **10 horas**

**Estimación IA:** 12 horas (considerando integración de múltiples componentes, validaciones complejas y manejo de estados)

---

#### TKT-003: Implementar validaciones de negocio y flujo de estados

**Descripción detallada:**

Desarrollar la capa de lógica de negocio que garantice la integridad y consistencia de las vacantes creadas, incluyendo reglas de validación avanzadas y gestión de estados.

**Tareas incluidas:**
1. Crear clase VacancyValidator con métodos de validación
2. Implementar validación de título único por company_id en vacantes activas
3. Validar longitud mínima de descripción (50 caracteres)
4. Validar consistencia de rango salarial (min < max)
5. Validar formato y existencia de ubicación contra catálogo
6. Implementar enum VacancyStatus (draft, active, closed)
7. Crear máquina de estados con transiciones permitidas
8. Desarrollar tests unitarios para cada regla de validación
9. Implementar middleware de validación en capa API
10. Crear mensajes de error descriptivos e internacionalizables
11. Documentar reglas de negocio en código (JSDoc/TSDoc)

**Criterios de Aceptación:**
- Validación de título duplicado detecta conflictos y retorna error con código TIT_DUPLICATE
- Validación de descripción rechaza textos menores a 50 caracteres con mensaje claro
- Validación de rango salarial previene salario_min >= salario_max
- Toda vacante nueva se crea con estado inicial "draft" automáticamente
- Cobertura de tests unitarios es >80% en módulo de validaciones
- Mensajes de error son descriptivos, incluyen campo afectado y sugerencia de corrección
- Validaciones son consistentes entre API y frontend

**Tipo:** Technical Task (Tarea Técnica)

**Tags:** backend, validation, business-logic, testing, typescript

**Estimación Planning Poker:**
- **Participante A (Frontend):** 3 puntos - "No me impacta mucho, pero necesito conocer las reglas para validar en UI"
- **Participante B (Backend):** 5 puntos - "Varias validaciones, tests completos, máquina de estados... complejidad media"
- **Participante C (QA):** 5 puntos - "Muchos casos edge para validar, cobertura >80%, bastante testing"
- **Participante D (Product):** 2 puntos - "Son reglas simples, no veo gran complejidad funcional"

**Consenso:** 5 puntos (después de discusión, D acepta que la implementación de tests y máquina de estados añade complejidad técnica)

**Puntos Finales:** 5 puntos = **10 horas**

**Estimación IA:** 6 horas (tareas de validación son repetitivas pero requieren atención a detalle y testing)

---

### 3.4 Resumen de Estimaciones US-001

| Métrica | Valor |
|---------|-------|
| **Total Puntos de Historia** | 15 puntos |
| **Total Horas Estimadas (Planning Poker)** | 30 horas |
| **Total Horas Estimadas (IA)** | 26 horas |
| **Diferencia** | +4 horas (Planning Poker es 15% más conservador) |
| **Número de Tickets** | 3 tickets |
| **Promedio por Ticket** | 5 puntos / 10 horas |

### 3.5 Dependencias entre Tickets

```mermaid
graph LR
    TKT001[TKT-001: API Backend] --> TKT002[TKT-002: Formulario UI]
    TKT003[TKT-003: Validaciones] --> TKT001
    TKT003 -.feedback.-> TKT002
    
    style TKT001 fill:#a8dadc
    style TKT002 fill:#457b9d
    style TKT003 fill:#1d3557
```

**Orden de ejecución recomendado:**
1. **TKT-003** (Validaciones) - Define las reglas de negocio
2. **TKT-001** (API Backend) - Implementa endpoint con validaciones
3. **TKT-002** (Formulario UI) - Consume API y aplica validaciones en cliente

---

## 4. Estimación de Esfuerzo

### 4.1 Consolidado de Estimaciones - US-001

Esta sección consolida todas las estimaciones realizadas mediante Planning Poker y comparación con estimación basada en IA para la User Story **US-001: Crear nueva vacante con información básica**.

#### Resumen por Ticket

| ID Ticket | Título | Tipo | Tags Principales | Puntos | Horas (PP) | Horas (IA) | Δ |
|-----------|--------|------|------------------|--------|------------|------------|---|
| TKT-001 | API REST para creación de vacantes | Feature | backend, api, database | 5 | 10h | 8h | +2h |
| TKT-002 | Formulario de creación de vacante en UI | Feature | frontend, ui, react | 5 | 10h | 12h | -2h |
| TKT-003 | Validaciones de negocio y flujo de estados | Technical Task | backend, validation, testing | 5 | 10h | 6h | +4h |
| **TOTAL US-001** | | | | **15** | **30h** | **26h** | **+4h** |

**Leyenda:**
- **PP**: Planning Poker (estimación del equipo)
- **IA**: Estimación de Inteligencia Artificial
- **Δ**: Diferencia (positivo = equipo más conservador, negativo = IA más conservadora)

---

### 4.2 Análisis de Estimaciones por Participante

#### Detalle de Votaciones Planning Poker

| Ticket | Frontend (A) | Backend (B) | QA (C) | Product (D) | Promedio | Consenso Final |
|--------|--------------|-------------|--------|-------------|----------|----------------|
| TKT-001 | 5 | 5 | 3 | 3 | 4.0 | 5 |
| TKT-002 | 8 | 3 | 5 | 5 | 5.25 | 5 |
| TKT-003 | 3 | 5 | 5 | 2 | 3.75 | 5 |
| **Total Puntos por Rol** | **16** | **13** | **13** | **10** | **13.0** | **15** |

**Insights:**
- **Frontend (A)** tendió a estimar más alto (+21% sobre consenso), especialmente en TKT-002 donde es su área de expertise
- **Backend (B)** fue consistente con el consenso, estimaciones equilibradas
- **QA (C)** estimó conservadoramente pensando en cobertura de testing
- **Product (D)** estimó más bajo (-33% bajo consenso), enfoque más funcional que técnico
- El **consenso final** se inclinó hacia estimaciones conservadoras (+15% sobre el promedio)

---

### 4.3 Distribución de Esfuerzo por Categoría

#### Por Tipo de Trabajo

| Categoría | Tickets | Puntos | Horas | % del Total |
|-----------|---------|--------|-------|-------------|
| **Backend/API** | TKT-001, TKT-003 | 10 | 20h | 66.7% |
| **Frontend/UI** | TKT-002 | 5 | 10h | 33.3% |
| **TOTAL** | 3 | 15 | 30h | 100% |

#### Por Tipo de Ticket

| Tipo | Cantidad | Puntos | Horas | % del Total |
|------|----------|--------|-------|-------------|
| **Feature** | 2 | 10 | 20h | 66.7% |
| **Technical Task** | 1 | 5 | 10h | 33.3% |
| **TOTAL** | 3 | 15 | 30h | 100% |

---

### 4.4 Comparativa Planning Poker vs IA

#### Análisis de Desviaciones

| Métrica | Planning Poker | IA | Diferencia | % Variación |
|---------|----------------|-----|------------|-------------|
| **TKT-001 (Backend API)** | 10h | 8h | +2h | +25% |
| **TKT-002 (Frontend UI)** | 10h | 12h | -2h | -17% |
| **TKT-003 (Validaciones)** | 10h | 6h | +4h | +67% |
| **TOTAL** | 30h | 26h | +4h | +15% |

**Análisis:**
- La **IA es más optimista** en tareas backend y de validación (-40% en promedio)
- La **IA es más conservadora** en tareas de frontend complejas (+20%)
- El **equipo Planning Poker** es globalmente 15% más conservador
- Mayor discrepancia en **TKT-003** (validaciones): equipo estima +67% más tiempo

**Posibles razones:**
- IA puede subestimar complejidad de debugging y edge cases en backend
- IA reconoce complejidad de integración de componentes UI (rich editors, estados)
- Equipo considera tiempo de reuniones, code reviews y refinamiento
- Diferencias de contexto: experiencia del equipo vs patrones generales de IA

---

### 4.5 Velocidad y Capacidad del Equipo

#### Escenario de Planificación (Sprint de 2 semanas)

**Supuestos:**
- Sprint de 10 días laborables
- Equipo: 1 Frontend + 1 Backend + 1 QA
- Capacidad: 6h productivas/día por persona
- Overhead: 20% (reuniones, interrupciones)

| Rol | Días | Horas Brutas | Overhead | Horas Netas | Asignación US-001 |
|-----|------|--------------|----------|-------------|-------------------|
| Frontend | 10 | 60h | -12h | 48h | 10h (21%) |
| Backend | 10 | 60h | -12h | 48h | 20h (42%) |
| QA | 10 | 60h | -12h | 48h | 8h (17%) |
| **TOTAL** | | **180h** | **-36h** | **144h** | **38h (26%)** |

**Nota:** QA dedicaría ~8h a testing de los 3 tickets (incluido en las 30h pero distribuido)

**Conclusión:** US-001 representa el **26% de la capacidad** de un sprint, dejando espacio para:
- 2-3 User Stories adicionales de complejidad similar
- O 1 User Story adicional + bugs + refinamiento del backlog

---

### 4.6 Cronograma Estimado

#### Gantt Simplificado (Asumiendo desarrollo secuencial por dependencias)

```
Semana 1:
- TKT-003 (Validaciones): Días 1-2 ▓▓░░░░░░░░ (Backend, 10h)
- TKT-001 (API):         Días 2-3 ░▓▓░░░░░░░ (Backend, 10h)

Semana 2:
- TKT-002 (Frontend):    Días 4-5 ░░░▓▓░░░░░ (Frontend, 10h)
- QA & Testing:          Días 5-6 ░░░░▓▓░░░░ (QA + devs, 8h)
- Buffer & Refinement:   Días 7-8 ░░░░░░▓▓░░ (Equipo, 2h)
```

**Duración total estimada:** 8 días laborables (~1.5 semanas con buffer)

---

### 4.7 Factores de Riesgo en Estimaciones

| Riesgo | Probabilidad | Impacto | Mitigación |
|--------|--------------|---------|------------|
| Integración con rich text editor más compleja | Media | +4h | Usar librería battle-tested (TipTap) |
| Validaciones de negocio requieren más iteraciones con Product | Media | +3h | Definir reglas claras antes de dev |
| Testing E2E descubre regresiones | Baja | +2h | Mantener cobertura alta (>80%) |
| Cambios de diseño UI durante desarrollo | Media | +6h | Design review antes de implementar |
| **Total Contingencia** | | **+15h** | **Buffer del 50%** |

**Recomendación:** Considerar **30h base + 15h contingencia = 45h** para planificación conservadora

---

### 4.8 Métricas de Seguimiento Propuestas

Para validar estimaciones y mejorar en futuros sprints:

| Métrica | Objetivo | Cómo Medirla |
|---------|----------|--------------|
| **Accuracy de Estimación** | ±20% del real | Comparar horas estimadas vs. tracked |
| **Velocidad del Equipo** | 15 puntos/sprint | Story points completados |
| **Tiempo de Ciclo** | <3 días/ticket | Desde "In Progress" hasta "Done" |
| **Tasa de Re-estimación** | <10% | Tickets que requirieron ajuste |
| **Cobertura de Testing** | >80% | Reportes de coverage tools |

---

### 4.9 Resumen Ejecutivo de Estimaciones

#### Para US-001: Crear nueva vacante con información básica

| Indicador | Valor |
|-----------|-------|
| **Total Story Points** | 15 puntos |
| **Total Horas Estimadas** | 30 horas (Planning Poker) |
| **Rango de Confianza** | 26-45 horas (IA optimista - Con contingencia) |
| **Número de Tickets** | 3 tickets técnicos |
| **Duración Estimada** | 1.5 - 2 semanas |
| **Dependencias Críticas** | TKT-003 debe completarse antes de TKT-001 |
| **Riesgos Principales** | Complejidad UI, validaciones de negocio |
| **% Capacidad Sprint** | 26% (permite 3-4 stories más) |

#### Recomendaciones

1. ✅ **Comenzar con TKT-003** para definir reglas de negocio claras
2. ✅ **Pair programming** en TKT-002 (Frontend + Backend) para alinear validaciones
3. ✅ **Design review** antes de iniciar TKT-002 para evitar retrabajos
4. ✅ **Daily checks** en TKT-001 para asegurar que API cumple contratos
5. ✅ **Testing continuo** en cada ticket (no dejar QA para el final)

---

### 4.10 Lecciones para Siguientes User Stories

**Para US-002 y US-003:**
- Considerar el **overhead de integración** entre componentes (+15-20%)
- Incluir **tiempo de refinamiento** con Product Owner (especialmente en validaciones)
- Separar **testing** como subtareas explícitas en estimaciones
- Mantener **buffer de contingencia** del 40-50% para features nuevas
- Usar las **métricas reales de US-001** para calibrar siguientes estimaciones

---

## Notas y Referencias

_Espacio para notas adicionales durante el desarrollo..._

