# CitaMed-IA — Asistente Conversacional y Gestión de Citas Médicas

* **Asignatura:** Fundamentos de Ingeniería de Software (`SCC-1007`) — Grupo 5A
* **Estado:** Propuesta de software y análisis/diseño en documentación (U1–U3); implementación pendiente.
* **Última actualización:** 14 de diciembre de 2026.

---

## 1. Contexto del proyecto

* **Problema:** En las clínicas médicas la solicitud de información y el agendamiento o confirmación de citas dependen de atención telefónica o presencial en recepción, lo que genera saturación de líneas, tiempos de espera, dudas sobre la especialidad adecuada y ausentismo por falta de seguimiento o recordatorios.
* **Objetivo:** Proponer una solución basada en datos e inteligencia artificial que oriente a los pacientes, consulte disponibilidad en tiempo real, permita agendar, reprogramar o cancelar citas y genere estadísticas operativas para la clínica, manteniendo reglas estrictas de contención (*guardrails*) sin emitir diagnósticos ni recetas.
* **Alcance:** Incluye consulta de horarios disponibles en tiempo real, agendamiento/reprogramación/cancelación asistida, orientación inicial de especialidad, envío de recordatorios automáticos con liberación de espacio ante cancelación (`RF-GUSTAVOANGEL-01`), registro de llegada y lista de espera ordenada por médico (`RF-GUSTAVOANGEL-02`), estadísticas básicas de demanda y protocolos de contención de IA. Quedan fuera diagnósticos clínicos, prescripción de medicamentos/tratamientos, revisiones o estudios médicos y procesamiento de pagos o seguros en la primera versión.
* **Logros del proyecto (puntos fuertes):** Se cuenta con propuesta inicial (`FantasticFour_Propuesta_Inicial.pdf`), acta de organización inicial (`U1_E01_Acta_Organizacion_Inicial_Equipo_CitaMed-IA.pdf`), investigación comparativa de herramientas (Trello vs. ClickUp), metodologías (Cascada, Scrum, Kanban híbrido) y riesgos de IA/privacidad (`CitaMed-IA_C6-A01_Investigacion.pdf`), modelo de negocio con diagramas AS-IS y TO-BE (`U2-E01_FantasticFour_ModeloNegocio.pdf`) y requisitos detallados con criterios de aceptación (`U3-E02_Gustavo_Garcia_ObtencioYRedaccion_corregido.pdf`).

---

## 2. Integrantes y roles por unidad

| Nombre y apellido | U1 (Acta / Inv.) | U2 (Modelo Negocio) | U3 |
| :--- | :--- | :--- | :--- |
| **GARCÍA ESTRADA Gustavo Ángel** | Desarrollo | Calidad y documentación | Coordinación, análisis y desarrollo |
| **GARCÍA PADILLA Juan Pablo** | Análisis | Coordinación | QA y documentación |

* **Cambios de integrantes o proyecto:** El equipo se redujo a dos integrantes activos (Juan Pablo García Padilla y Gustavo Ángel García Estrada), causando baja Gustavo Elías De La Cruz Castillo y Ángel David Pérez Sánchez.

---

## 3. Evidencias finales en `main`

| Unidad | Qué se trabajó y qué se logró | Enlace real |
| :--- | :--- | :--- |
| **U1** | Propuesta inicial, acta de organización inicial y comparativa de herramientas, metodología (Kanban híbrido) y dificultad técnica de IA. | [U1](https://github.com/a241000030-dotcom/Cita_MedIA/tree/main/docx/U1) |
| **U2** | Delimitación del proceso, acuerdo del equipo, matriz de supuestos, indicadores y diagramas de flujo AS-IS y TO-BE. | [U2](https://github.com/a241000030-dotcom/Cita_MedIA/tree/main/docx/U2) |
| **U3** | Requisitos individuales con criterios de aceptación (`RF-GUSTAVOANGEL-01` y `RF-GUSTAVOANGEL-02`) y catálogo del equipo. | [U3](https://github.com/a241000030-dotcom/Cita_MedIA/tree/main/docx/U3)` |

---

## 4. Originales y editables

| Trabajo | Enlace al original o carpeta |
| :--- | :--- |
| **U1: Propuesta inicial, acta e investigación** | `[Enlace a originales/editables U1]` |
| **U2: Procesos AS-IS y TO-BE** | Integrados en `U2-E01_FantasticFour_ModeloNegocio.pdf` (`[Enlace a editables si existen]`) |
| **U3: Requisitos y criterios de aceptación** | `[Enlace a editables U3]` |

> **Pruebas:** especificación de prueba de contención/reserva (`PR-01`) y criterios de aceptación definidos en documentación; ejecución y validación en entorno pendiente de confirmar en el repositorio.

---

## 5. Seguimiento y colaboración

* **Herramienta y metodología:** Trello (tablero Kanban con enfoque híbrido ligero tipo Scrum).
* **Trello:** `[Enlace al tablero del proyecto]`
* **Actividad principal / estado actual:** `[Completar actividad vigente o hito de U3]`
* **PRs / ramas:** `[Indicar ramas o Pull Requests del repositorio]`

---

## 6. Revisión cruzada y continuidad

* **Revisión cruzada:** `[Completar proyecto revisado / proyecto que revisó, si aplica]`
* **Observaciones y decisiones:** `[Completar o referenciar documento/apartado]`
* **Pendientes de continuidad:** Confirmar con la clínica el software actual de agenda, horarios por médico, tasa histórica de ausentismo, preguntas frecuentes, normativa de privacidad de datos de salud y canal oficial para recordatorios/confirmaciones.
* **Siguiente paso prioritario:** Validar los flujos conversacionales y reglas de contención (*guardrails*) frente a ambigüedad de fechas y consultas clínicas para evitar alucinaciones o reservas duplicadas antes de avanzar al desarrollo.
