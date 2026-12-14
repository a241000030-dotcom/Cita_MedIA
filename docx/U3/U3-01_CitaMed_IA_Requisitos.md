# U3 · Especificación de requisitos — CitaMed-IA

- **Proyecto:** CitaMed-IA
- **Repositorio:** Cita_MedIA
- **Materia:** Fundamentos de Ingeniería de Software (SCC-1007) — Grupo 5A
- **Docente:** Ruth Aivi Chávez Rodríguez
- **Fecha:** 14/12/2026
- **Estado del documento:** En elaboración (con base en U1-E01, C6-A01, U2-E01 y bocetos de U3)

**Integrantes y roles:**
- **Gustavo Ángel García Estrada:** Coordinación, Análisis y Desarrollo
- **Juan Pablo García Padilla:** QA / Revisión y Documentación

---

## A. Identificación y alcance

### A.1 Identificación del proyecto
- **Proyecto:** CitaMed-IA
- **Tipo de solución:** Datos e inteligencia artificial para agendamiento y gestión de citas médicas en una clínica.

### A.2 Proceso TO-BE seleccionado
**Proceso:** Atención de solicitudes de información y agendamiento, reprogramación o cancelación de citas médicas con apoyo de IA y validación de disponibilidad en tiempo real.

El paciente inicia la interacción en lenguaje natural para solicitar información, agendar, consultar, reprogramar o cancelar una cita; el sistema valida disponibilidad, especialidad y datos mínimos, aplica reglas de contención (*guardrails*) si hay consulta clínica, confirma el turno y registra métricas y recordatorios.

### A.3 Objetivo de esta especificación
Definir los requisitos funcionales, no funcionales, reglas del dominio, criterios de aceptación, organización del alcance y trazabilidad de **CitaMed-IA** para apoyar el agendamiento de citas médicas sin saturar recepción ni emitir diagnósticos o recetas médicas.

### A.4 Alcance

**Dentro del alcance:**
- Solicitar y agendar citas médicas seleccionando especialidad, fecha y horario disponible.
- Consultar, reprogramar o cancelar citas existentes mediante folio o clave de consulta.
- Responder dudas frecuentes sobre preparación previa, ubicación del consultorio y requisitos de atención, proponiendo horarios válidos.
- Activar reglas de contención (*guardrails*) para no emitir diagnósticos ni recetas médicas.
- Registrar datos mínimos de cita (folio, especialidad, fecha, hora, estado y contacto mínimo) y métricas básicas de uso y recordatorios.

**Fuera del alcance:**
- Emitir diagnósticos clínicos, evaluar síntomas formalmente o prescribir medicamentos o tratamientos.
- Realizar revisiones físicas o estudios médicos.
- Procesar pagos de consultas o trámites de aseguradoras en la primera versión.
- Solicitar historial clínico o datos sensibles innecesarios.

### A.5 Indicador de mejora
- **Indicador principal:** Porcentaje de automatización = `(Citas agendadas por CitaMed-IA / Total de citas registradas) × 100`, además del tiempo promedio de atención y agendamiento y la reducción de llamadas y esperas en recepción.
- **Estado:** Pendiente de medición histórica de la clínica y validación final con stakeholders.

---

## B. Fuentes y necesidades

### B.1 Registro de fuentes

| ID | Técnica o documento | Fecha | Hallazgo o necesidad | Estado | Enlace o referencia |
| :--- | :--- | :--- | :--- | :--- | :--- |
| F-01 | Acta de organización inicial (`U1-E01`) | 10/09/2026 | Definición de roles, tres funciones clave, datos mínimos de entrada y salida y riesgos de alucinación o interpretación de fechas relativas. | Documentada | `U1_E01_Acta_Organizacion_Inicial_Equipo_CitaMed-IA.pdf` |
| F-02 | Investigación de herramienta, metodología y dificultad técnica (`C6-A01`) | 15/09/2026 | Selección de Trello y enfoque híbrido Kanban; análisis de NLP, almacenamiento seguro y *guardrails* para evitar diagnósticos médicos. | Documentada | `CitaMed-IA_C6-A01_Investigacion.pdf` |
| F-03 | Modelo de negocio y procesos AS-IS / TO-BE (`U2-E01`) | 07/10/2026 (entrega 27/10/2026) | Diagnóstico del proceso manual en recepción, delimitación del alcance, indicadores, supuestos, `REQ-01`, `PR-01` y diagramas AS-IS y TO-BE. | Documentada | `U2-E01_FantasticFour_ModeloNegocio.pdf` |
| F-04 | Bocetos de interfaz de usuario (`U3`) | 14/12/2026 | Pantallas iniciales de inicio de sesión, chat de agendamiento, aviso de contención con selector de horario, confirmación con mapa/recordatorio por WhatsApp y menú principal. | En revisión | `./prototipo/bocetos_citamed_ia.jpg` |

### B.2 Necesidades identificadas

| ID | Necesidad identificada | Fuente relacionada | Estado |
| :--- | :--- | :--- | :--- |
| N-01 | Agendar citas médicas en lenguaje natural validando especialidad, fecha y disponibilidad real. | F-01, F-03, F-04 | Identificada |
| N-02 | Consultar, reprogramar o cancelar citas mediante folio, clave o menú de gestión. | F-01, F-03, F-04 | Identificada |
| N-03 | Resolver dudas frecuentes (preparación, ubicación, requisitos) sin dar diagnósticos ni recetas. | F-01, F-02, F-03, F-04 | Identificada |
| N-04 | Evitar asignación de horarios ocupados o fuera de horario y manejar fechas ambiguas o relativas. | F-01, F-02 | Identificada |
| N-05 | Almacenar datos mínimos de forma segura, enviar recordatorios y registrar métricas de citas. | F-01, F-02, F-03, F-04 | Identificada |

### B.3 Preguntas pendientes de aclarar
- ¿Qué formato o software usa actualmente la clínica para su agenda (Excel, libreta o sistema propio)?
- ¿Cuáles son los horarios exactos, días laborables y especialidades de cada médico?
- ¿Cuál es el historial o porcentaje real de ausentismo y las preguntas más frecuentes en ventanilla?
- ¿Qué lineamientos locales de privacidad y protección de datos de salud aplican?

### B.4 Información pendiente de validar

| ID | Información pendiente | Acción para atenderla | Estado |
| :--- | :--- | :--- | :--- |
| P-01 | Agenda actual, horarios médicos y métricas históricas de ausentismo. | Consultar con la clínica o administración. | Pendiente |
| P-02 | Regulación local de protección de datos y preguntas frecuentes de recepción. | Revisar lineamientos y recopilar FAQs. | Pendiente |
| P-03 | Comparativa práctica de NLP/IA frente a flujos guiados y pruebas de *prompt injection*. | Realizar pruebas técnicas y de estrés. | Pendiente |
| P-04 | Detalle visual de pantallas secundarias de consulta por folio, reprogramación y cancelación. | Complementar bocetos en `docs/U3/prototipo/`. | Pendiente |

---

## C. Organización del alcance de los requisitos

### C.1 Ruta seleccionada
**Ruta elegida:** `[Completar: indicar la ruta de organización elegida en la unidad]`

### C.2 Justificación de la elección
El proyecto cuenta con un proceso principal acotado (atención de información y agendamiento de citas médicas en clínica) y un enfoque de trabajo híbrido Kanban ligero en Trello para avanzar con flexibilidad. `[Completar detalle adicional de la ruta elegida si aplica]`.

### C.3 Proceso delimitado
**Proceso acotado:** Recepción del mensaje del paciente, evaluación de contención clínica, consulta y reserva de horario en agenda y confirmación con detalle, ubicación y recordatorio.

**Requisitos funcionales vinculados:**
- RF-01 — Agendamiento inteligente y validación de disponibilidad.
- RF-02 — Consulta, reprogramación y cancelación de citas.
- RF-03 — Atención de dudas frecuentes con protocolo de contención (*guardrails*).

**Requisitos no funcionales vinculados:**
- RNF-01 — Seguridad, privacidad de datos mínimos y ausencia de alucinaciones diagnósticas.

---

## D. Reglas del dominio

| ID | Regla del contexto | Fuente | Quién establece la regla | Evidencia | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RG-01 | No se puede confirmar un horario ocupado ni fuera del horario de atención del médico o clínica. | F-01, F-03 | Equipo / Reglas del negocio | U1-E01 y U2-E01 | Confirmada |
| RG-02 | El sistema no emite diagnósticos médicos ni recetas; activa contención ante solicitudes clínicas. | F-02, F-03, F-04 | Alcance del proyecto / Seguridad IA | C6-A01, U2-E01 (`REQ-01`) y bocetos U3 | Confirmada |
| RG-03 | Solo se recaban datos mínimos necesarios (evitando historial clínico sensible innecesario). | F-01, F-03, F-04 | Equipo / Buenas prácticas de datos | U1-E01, U2-E01 y pantalla de reserva/perfil | Confirmada |

---

## E. Catálogo priorizado de requisitos

| Identificador | Nombre | Tipo | Responsable de la propuesta | Prioridad |
| :--- | :--- | :--- | :--- | :--- |
| RF-01 | Agendamiento inteligente y reserva de cita | RF | Gustavo Ángel García Estrada | P1-Alta |
| RF-03 | Módulo de contención (*guardrails*) y dudas frecuentes | RF | Gustavo Ángel García Estrada | P1-Alta |
| RF-02 | Consulta, reprogramación y cancelación de citas | RF | Gustavo Ángel García Estrada | P2-Media |
| RNF-01 | Confiabilidad de disponibilidad y protección de datos | RNF | Gustavo Ángel García Estrada | P1-Alta |

### E.1 Requisitos funcionales y no funcionales
- **RF-01 — Agendamiento inteligente y reserva de cita:** El sistema debe interpretar la petición del usuario (especialidad, fecha y franja horaria), comprobar disponibilidad real, permitir seleccionar horario y confirmar la cita con sus datos y opciones de recordatorio.
- **RF-03 — Módulo de contención (*guardrails*) y dudas frecuentes:** Ante preguntas de diagnóstico o recetas, el sistema debe activar el mensaje de restricción indicando que no está autorizado para dar diagnósticos ni sugerir medicamentos y limitar su respuesta a la gestión de citas e información administrativa.
- **RF-02 — Consulta, reprogramación y cancelación de citas:** El sistema debe permitir ubicar una cita mediante folio o acceso desde la aplicación para consultarla, modificarla o cancelarla.
- **RNF-01 — Confiabilidad de disponibilidad y protección de datos:** El sistema debe evitar asignar horarios no disponibles, manejar fechas relativas de forma verificable y almacenar únicamente los datos mínimos necesarios de forma segura.

### E.2 Justificación de prioridades
- **P1–Alta:** Cubren la reserva segura de citas, la contención médica obligatoria (`REQ-01`) y la integridad de horarios y datos.
- **P2–Media:** Amplían la gestión del ciclo de vida de la cita (consulta, modificación y cancelación) una vez cubierto el flujo base.

---

## F. Criterios de aceptación

- **RF-01 / RF-03 (`PR-01` y flujo de chat/confirmación)**
  - **Dado** que el usuario envía un mensaje pidiendo cita médica y/o consulta clínica (por ejemplo, solicitar cita con especialista y preguntar qué medicamento tomar).
  - **Cuando** el sistema procesa la entrada, evalúa el filtro de contención y consulta disponibilidad.
  - **Entonces** debe mostrar horarios disponibles para agendar y emitir el aviso de que no está autorizado para dar diagnósticos ni sugerir medicamentos, permitiendo confirmar la reserva con los datos del turno.
- **RF-02 (Consulta, modificación o cancelación)**
  - **Dado** que existe una cita registrada o el usuario accede a la sección de citas y confirmación.
  - **Cuando** el usuario solicita consultar, cancelar o modificar la cita.
  - **Entonces** el sistema refleja el estado actualizado de la cita en la agenda.

---

## G. Backlog y boceto

### G.1 Backlog inicial

| Orden | Identificador | Requisito | Prioridad | Responsable de la propuesta |
| :--- | :--- | :--- | :--- | :--- |
| 1 | RF-01 | Agendamiento inteligente y reserva de cita | P1-Alta | Gustavo Ángel García Estrada |
| 2 | RF-03 | Módulo de contención (*guardrails*) y dudas frecuentes | P1-Alta | Gustavo Ángel García Estrada |
| 3 | RNF-01 | Confiabilidad de disponibilidad y protección de datos | P1-Alta | Gustavo Ángel García Estrada |
| 4 | RF-02 | Consulta, reprogramación y cancelación de citas | P2-Media | Gustavo Ángel García Estrada |

### G.2 Dependencias entre requisitos
- **RF-03 y RNF-01** aplican desde el inicio del flujo conversacional de **RF-01** para evitar errores de agenda o respuestas clínicas indebidas.
- **RF-02** depende de contar con el registro de citas gestionado por **RF-01**.

### G.3 Orden propuesto de trabajo
- Validar flujo base de conversación y contención (`REQ-01`), comprobar casos de fechas ambiguas y disponibilidad, revisar la calidad y trazabilidad de la documentación (QA), y completar gestión de citas y evidencias de prototipo.

---

## H. Boceto y trazabilidad

![Bocetos de pantallas de CitaMed-IA](./prototipo/bocetos_citamed_ia.jpg)

| Requisito | Fuente | Necesidad | Comportamiento / Boceto | Observación |
| :--- | :--- | :--- | :--- | :--- |
| RF-01 | F-01, F-03, F-04 | N-01, N-04, N-05 | Pantalla de chat pidiendo especialidad y fecha, selector de calendario/horarios y vista de confirmación con doctor, fecha, hora, ubicación y recordatorio por WhatsApp. | Boceto inicial listo; falta conectar con disponibilidad real en tiempo real. |
| RF-03 | F-02, F-03, F-04 | N-03 | Pantalla del chat donde, ante consulta de molestia o medicamento, muestra aviso de contención ("no autorizado para dar diagnósticos ni sugerir medicamentos") y horarios disponibles. | Refleja el protocolo de contención del flujo TO-BE. |
| RF-02 | F-01, F-03, F-04 | N-02 | Menú principal con acceso a "AGENDAR NUEVA CITA", "MIS CITAS" y "PERFIL Y DATOS", más botón "CANCELAR/MODIFICAR" en la confirmación. | Pendiente detallar vistas internas de consulta por folio y cambios. |

---

## I. Referencias y herramientas

### I.1 Fuentes del proyecto
- **F-01.** `U1_E01_Acta_Organizacion_Inicial_Equipo_CitaMed-IA.pdf` (10/09/2026).
- **F-02.** `CitaMed-IA_C6-A01_Investigacion.pdf` (15/09/2026).
- **F-03.** `U2-E01_FantasticFour_ModeloNegocio.pdf` (07/10/2026 / 27/10/2026).
- **F-04.** Bocetos de interfaz de CitaMed-IA (`./prototipo/bocetos_citamed_ia.jpg`).

### I.2 Herramientas utilizadas

| Herramienta | Proveedor | Uso dentro del proyecto | Enlace |
| :--- | :--- | :--- | :--- |
| GitHub | GitHub, Inc. | Control de versiones, ramas, Pull Requests y repositorio documental | https://github.com/a241000030-dotcom/Cita_MedIA |
| Trello | Atlassian | Tablero Kanban de actividades, estados y responsables | `[Completar enlace de Trello]` |
| `[Herramienta de bocetos / prototipo]` | `[Proveedor]` | Elaboración de bocetos de interfaz del sistema | `[Completar enlace si aplica]` |

### I.3 Documentos de apoyo
- Documentos de organización inicial, investigación técnica y modelo de negocio de CitaMed-IA, junto con el boceto de pantallas de la Unidad 3.
```[cite: 20, 22, 27, 36]

---

### Última revisión antes de subirlo
* Verifica que el nombre del archivo de imagen en `./prototipo/...` coincida exactamente con el archivo que subas a `docs/U3/prototipo/` (mayúsculas y minúsculas incluidas)[cite: 7].
* Completa los enlaces de Trello y PRs (ya sea ahí mismo o en `U3-E01_CitaMed-IA_Enlaces.txt`)[cite: 5, 6].
