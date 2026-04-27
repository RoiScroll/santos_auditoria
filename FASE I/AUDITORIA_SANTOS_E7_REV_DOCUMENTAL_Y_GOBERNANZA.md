# E7. Revisión documental y gobernanza

**Proyecto:** Auditoría tecnológica Santos — Fase 1  
**Versión:** v1.0  
**Fecha:** 15 oct 2025  
**Responsable:** ROI Scroll (consultoría técnica)  
**Validación:** Santos — Comunicación y Marketing / TI

## 1. Propósito

Evaluar el nivel de madurez documental y el estado de la gobernanza técnica en el ecosistema digital de Santos.

El objetivo es identificar carencias en documentación, roles, trazabilidad y control operativo, proponiendo una estructura sostenible y alineada con la evolución tecnológica prevista en la Fase 2.

## 2. Alcance

La revisión incluye:

- Documentación técnica (arquitectura, integraciones, despliegues, mantenimiento).
- Documentación funcional (procesos de registro, validación, reporting).
- Roles y responsabilidades.
- Estructura documental, versionado y control de cambios.

## 3. Estado actual

### 3.1 Estructura documental

| **Dimensión** | **Situación actual** | **Observaciones** |
|:---|:---|:---|
| Repositorio central | No existe | Documentación dispersa entre Drive, correos y proveedores. |
| Versionado | Manual (por fecha o nombre) | Sin control formal de versiones. |
| Autoría / validación | No definida | Documentos sin responsables asignados. |
| Indexado / búsqueda | Limitado | Sin metadatos ni estructura jerárquica. |
| Documentación técnica | Parcial | Entregada por proveedores sin consolidación. |
| Documentación funcional | Escasa | Procesos de registro y validación no actualizados. |

**Conclusión:** la documentación está fragmentada y sin una estructura formal de gobierno. No existe una fuente única de verdad que unifique la información técnica y funcional del ecosistema.

### 3.2 Tipología de documentos identificados

| **Tipo** | **Fuente** | **Estado** | **Observaciones** |
|:---|:---|:---|:---|
| Actas y reuniones | ROI Scroll / Santos | Correcto | No versionadas ni centralizadas. |
| Manuales de usuario (Intranet) | Proveedor técnico externo actual | Parciales | No actualizados desde 2023. |
| Procedimientos técnicos (ingestión de la base de datos de referencias de fábrica, scripts) | Proveedor técnico externo actual | Aislados | No compartidos ni auditados. |
| Checklists / QA | Inexistentes | N/A | Causa de errores repetitivos. |
| Diagramas / entregables F1 | ROI Scroll | Actualizados | Base de documentación validada. |
| Inventario de sistemas (E2) | ROI Scroll | Vigente | Fuente consolidada para fase 2. |

### 3.3 Gobernanza y roles actuales

> **Nota de identificación:** a efectos de esta auditoría, el "proveedor técnico externo actual" es **Hacce**, responsable del mantenimiento y soporte técnico del ecosistema digital de Santos en el momento de esta revisión (2025-2026). El resto del documento se refiere a este proveedor como "proveedor técnico externo actual".

| **Rol** | **Responsable actual** | **Nivel de formalización** | **Observaciones** |
|:---|:---|:---|:---|
| Dirección Santos | Comité dirección | Bajo | Sin estructura técnica definida. |
| Marketing Santos | Ángela Prieto / Esther Taboada | Medio | Gestionan HubSpot y contenidos, sin soporte técnico formal. |
| TI Santos | No designado | Bajo | Actúa de forma reactiva. |
| Proveedor técnico externo actual | Soporte técnico externo | Alto | Dependencia crítica en mantenimiento. |
| ROI Scroll | Consultoría técnica y documentación | Alto | No ownership operativo. |

**Diagnóstico:** falta de ownership interno. Santos depende de proveedores para decisiones técnicas, sin comité ni política de validación de cambios.

### 3.4 Procesos de comunicación y control

- Canales activos: Google Meet, correo electrónico y Drive compartido.
- No existe calendario de revisiones técnicas ni reuniones de validación documental.
- Decisiones comunicadas por email sin trazabilidad.
- No se emplea control de versiones ni registro de cambios.

## 4. Diagnóstico de madurez documental

| **Dimensión** | **Nivel actual** | **Descripción** |
|:---|:---|:---|
| Estructura documental | Bajo | No hay repositorio central ni jerarquía definida. |
| Control de versiones | Nulo | Se usa nomenclatura manual. |
| Accesibilidad / permisos | Medio | Drive compartido, sin roles formales. |
| Roles y responsabilidades | Bajo | No definidos. |
| Gobernanza técnica | Bajo | Falta de comités y políticas. |
| Revisión periódica | Inexistente | No hay calendario ni responsables. |

**Nivel global de madurez:** 2/5 (incipiente).

## 5. Hallazgos clave

1. No existe una **fuente única de verdad documental**.
2. Los entregables técnicos (E1–E6) son las únicas referencias estructuradas.
3. Falta control de cambios y versionado formal.
4. Dependencia total de proveedores para actualización técnica.
5. Roles no definidos y ausencia de comité técnico transversal.
6. Documentación de procesos de validación y consentimiento desactualizada.

## 6. Propuesta de modelo documental

### 6.1 Estructura de repositorio

Se propone la creación de un **repositorio centralizado** (Confluence o Google Drive empresarial) con estructura jerárquica y control de permisos:

```
/Santos_Digital
├── 01_Auditoría_Fase1
│ ├── E1_Arquitectura
│ ├── E2_Inventario
│ ├── E3_Flujos
│ ├── E4_PuntosDolor
│ ├── E5_HubSpot
│ ├── E6_Infraestructura
│ ├── E7_Gobernanza
│ └── E8_ObjRestricciones
├── 02_Técnico
│ ├── Procedimientos
│ ├── Integraciones
│ ├── Seguridad
│ └── CI_CD
├── 03_Funcional
│ ├── Procesos_Registro
│ ├── Formularios
│ ├── Validaciones
│ └── Reporting
├── 04_Gobernanza
│ ├── Roles_RACI
│ ├── Checklists
│ ├── Actas
│ └── Políticas
```

### 6.2 Convenciones de nomenclatura y versionado

| **Elemento**       | **Regla sugerida**                       |
|:-------------------|:-----------------------------------------|
| Prefijo de fase    | E1_, E2_, etc.                           |
| Versión            | v1.0, v1.1, v2.0                         |
| Formato            | DOCX / PDF / MD según naturaleza.        |
| Metadatos          | Autor, fecha, validador, versión.        |
| Control de cambios | Registro histórico y changelog asociado. |

### 6.3 Roles y responsabilidades (RACI)

| **Rol**          | **Responsible** | **Accountable** | **Consulted** | **Informed** |
|:-----------------|:----------------|:----------------|:--------------|:-------------|
| Dirección Santos | —               | Sí              | Sí            | Sí           |
| Marketing Santos | Sí              | Sí              | Sí            | Sí           |
| TI Santos        | Sí              | Sí              | —             | Sí           |
| ROI Scroll       | Sí              | Sí              | Sí            | Sí           |
| Proveedor técnico externo actual | Sí | — | Sí | – |

### 6.4 Gobernanza operativa

- **Periodicidad:** revisión documental trimestral.
- **Comité técnico:** Santos (TI + Marketing) + ROI Scroll.
- **Flujo de validación:** *Borrador → Revisión → Validación → Publicación*.
- **Control de cambios:** changelog versionado.
- **Repositorio vivo:** mantener entregables en formato editable (MD o DOCX) con exportaciones PDF.

## 7. Recomendaciones

### Corto plazo (0–3 meses)

- Crear repositorio central con estructura estándar.
- Migrar toda la documentación técnica vigente.
- Asignar responsables de bloques documentales.

### Medio plazo (3–6 meses)

- Establecer comité técnico de revisión.
- Aplicar nomenclatura y control de versiones formal.
- Integrar logs y evidencias técnicas en repositorio.

### Largo plazo (6–12 meses)

- Consolidar documentación viva conectada a CI/CD.
- Auditar anualmente la madurez documental.
- Formalizar manual de gobernanza digital (procesos + RACI).

## 8. Conclusión

La gestión documental actual se encuentra en una fase inicial, sin estructura ni roles definidos.

El establecimiento de un repositorio unificado, nomenclatura formal y control de versiones es clave para mejorar la eficiencia, la trazabilidad y el alineamiento técnico-funcional.

Con una gobernanza operativa clara y un comité técnico regular, Santos podrá mantener un conocimiento compartido y actualizado, reduciendo su dependencia de terceros y fortaleciendo la continuidad del proyecto digital.
