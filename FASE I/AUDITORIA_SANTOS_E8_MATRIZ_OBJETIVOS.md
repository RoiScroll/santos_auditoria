# E8. Matriz de objetivos y restricciones

**Proyecto:** Auditoría tecnológica Santos — Fase 1  
**Versión:** v1.0  
**Fecha:** 15 oct 2025  
**Responsable:** ROI Scroll (consultoría técnica)  
**Validación:** Santos — Dirección / Marketing / TI

## 1. Propósito

Consolidar los **objetivos estratégicos, operativos y técnicos** identificados durante la auditoría y contrastarlos con las restricciones reales (presupuestarias, legales, tecnológicas y organizativas).

Esta matriz servirá como base para definir el **roadmap priorizado de la Fase 2**, garantizando la alineación entre capacidades técnicas, metas de negocio y recursos disponibles.

## 2. Alcance

Incluye los objetivos definidos por Santos y los detectados durante la auditoría, organizados en tres niveles:

- **Negocio / Estrategia:** evolución del modelo digital y Programa de fidelización.
- **Operativo / Procesos:** integración, automatización y trazabilidad.
- **Técnico / Infraestructura:** seguridad, escalabilidad y control de versiones.

## 3. Objetivos estratégicos identificados

| **Código** | **Objetivo** | **Descripción** | **Horizonte** | **Prioridad** |
|:---|:---|:---|:---|:---|
| O1 | Consolidar una visión unificada de datos | Integrar registros y validaciones entre HubSpot, la base de datos de referencias de fábrica y el portal de distribuidores actual (Laravel). | 2026 | Alta |
| O2 | Optimizar la captación y validación de registros de mobiliario | Simplificar el formulario de registro de mobiliario multipaso y automatizar validaciones contra la base de datos de referencias de fábrica. | 2025 | Alta |
| O3 | Alinear marketing y operaciones | Unificar nomenclaturas y KPIs entre áreas. | 2025 | Media |
| O4 | Mejorar seguridad y gobernanza documental | Implementar políticas, roles y trazabilidad de acceso. | 2025 | Alta |
| O5 | Escalar la arquitectura tecnológica | Desacoplar sistemas y habilitar CI/CD. | 2026 | Alta |
| O6 | Mejorar la experiencia de usuario | Simplificar acceso, registro de mobiliario y gestión de garantías. | 2025 | Media |
| O7 | Reducir dependencia de proveedores | Internalizar conocimiento técnico y estandarizar procesos. | 2026 | Alta |

## 4. Restricciones detectadas

| **Código** | **Restricción** | **Naturaleza** | **Impacto** | **Mitigación** |
|:---|:---|:---|:---|:---|
| R1 | Presupuesto acotado para desarrollo e infraestructura | Económica | Alta | Priorización por fases y ROI progresivo. |
| R2 | Dependencia del proveedor técnico externo actual | Operativa | Alta | SLA formal y transferencia de conocimiento. |
| R3 | Hosting único sin entornos segregados | Técnica | Alta | Migración progresiva a entornos aislados. |
| R4 | Recursos internos limitados en TI | Organizativa | Media | Refuerzo temporal externo + capacitación interna. |
| R5 | Cumplimiento RGPD parcial | Legal | Alta | Implementar DPIA, registro de consentimientos y políticas de retención. |
| R6 | Procesos manuales en validación y sincronización | Funcional | Media | Automatización vía middleware/API. |
| R7 | Falta de indicadores consolidados | Estratégica | Media | Centralización de reporting (BI/Looker). |
| R8 | Ausencia de entorno de staging y control de versiones | Técnica | Alta | Introducir CI/CD y Git. |
| R9 | Falta de logs y trazabilidad unificada | Técnica | Alta | Implementar observabilidad y logging centralizado. |

## 5. Mapa de alineación objetivos–restricciones

| **Objetivo** | **Restricciones asociadas** | **Observaciones** |
|:---|:---|:---|
| O1 | R2, R3, R9 | Requiere middleware para integración y logging unificado. |
| O2 | R3, R6 | Depende de automatización y reingeniería UX. |
| O3 | R4, R7 | Exige reporting operativo y colaboración interáreas. |
| O4 | R1, R5 | Alta rentabilidad en seguridad y cumplimiento. |
| O5 | R1, R3, R8 | Supone una modernización progresiva (infraestructura + CI/CD). |
| O6 | R6 | Implica rediseño funcional y mejoras de interfaz. |
| O7 | R2, R4 | Requiere plan de transferencia técnica y documentación viva. |

## 6. Priorización por impacto

| **Nivel** | **Criterios** | **Acciones clave** |
|:---|:---|:---|
| Alta prioridad | Riesgos críticos o impacto directo en operaciones | Separación de entornos, Git, CI/CD, seguridad y logs. |
| Media prioridad | Mejora eficiencia o visibilidad sin riesgo inmediato | Normalización HubSpot, reporting BI, UX. |
| Baja prioridad | Impacto diferido o dependiente de fases previas | Migración total de infraestructura y procesos avanzados. |

## 7. Recomendaciones

### Corto plazo (0–3 meses)

- Activar control de versiones (Git) y estructura documental.
- Corregir exposición de claves y debug.
- Plan DPIA + checklist RGPD.
- Centralizar logs de la ingestión del CSV de fábrica, TPV y portal de distribuidores (Laravel).

### Medio plazo (3–6 meses)

- Desplegar entorno de staging y pipeline CI/CD.
- Diseñar middleware de integración entre HubSpot, la base de datos de referencias de fábrica y el portal de distribuidores (Laravel).
- Normalizar propiedades HubSpot y modelo de datos.

### Largo plazo (6–12 meses)

- Desacoplar infraestructura hacia arquitectura API-first.
- Consolidar reporting operativo y estratégico.
- Formalizar plan de formación y transferencia técnica.

## 8. Representación visual (resumen gráfico)

![Diagrama](media/AUDITORIA_SANTOS_E8_MATRIZ_OBJETIVOS/image2.png)

## 9. Conclusión

La matriz evidencia que los objetivos estratégicos de Santos están claros y alineados con la evolución de su ecosistema digital, pero condicionados por restricciones estructurales (infraestructura, dependencia y cumplimiento legal).

El roadmap técnico de la Fase 2 debe priorizar la estabilidad operativa y la seguridad (entornos, control de versiones, gobernanza y observabilidad) antes de expandir capacidades funcionales.

Solo resolviendo los bloqueos críticos será posible avanzar hacia una arquitectura desacoplada, escalable y alineada con la estrategia de negocio de Santos.
