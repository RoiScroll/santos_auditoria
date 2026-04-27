# E5. Análisis funcional de HubSpot

**Proyecto:** Auditoría tecnológica Santos — Fase 1  
**Versión:** v1.0  
**Fecha:** 15 oct 2025  
**Responsable:** ROI Scroll (consultoría técnica)  
**Validación:** Santos — Comunicación y Marketing / TI

## 1. Propósito

Analizar el uso actual de **HubSpot** dentro del ecosistema digital de Santos, evaluando su configuración funcional, integraciones, modelo de datos y nivel de alineación con los procesos de negocio (captación, validación de registros de mobiliario, fidelización y reporting).

El objetivo es establecer una base para definir una integración más fiable, bidireccional y trazable durante la Fase 2.

## 2. Alcance

El análisis abarca:

- Estructura de objetos y propiedades.
- Uso de formularios y workflows.
- Integraciones con WordPress, la base de datos de referencias de fábrica y Laravel.
- Modelo de datos y trazabilidad.
- Limitaciones funcionales y oportunidades de mejora.

## 3. Contexto actual

HubSpot actúa como **núcleo CRM** para la captación y el registro de mobiliario, canalizando los formularios embebidos en WordPress.

Los datos proceden del flujo **base de datos de referencias de fábrica (CSV de fábrica) → WordPress → HubSpot**, con validaciones previas en WP y sincronización final vía API o formulario HubSpot embebido (js.hsforms.net/forms/embed/v2.js).

Laravel no interactúa directamente con HubSpot: accede a los datos almacenados en la BD de WordPress (stswpstores, stswpcsv) y solo actualiza indirectamente propiedades del CRM mediante validaciones o reporting.

## 4. Estructura funcional

### 4.1 Objetos utilizados

| **Objeto** | **Uso actual** | **Observaciones** |
|:---|:---|:---|
| Contactos | Objeto principal. Representa profesionales, prescriptores, distribuidores, usuarios finales (consumidores) y leads. | Datos heterogéneos; duplicidades por canal. |
| Empresas | Asociadas manualmente a contactos. | Relaciones incompletas. |
| Tickets | Usados parcialmente para incidencias o validaciones. | Sin estandarización ni automatización. |

> No existen **objetos personalizados** para representar registros de mobiliario, garantías o canjes. Esta limitación afecta a la trazabilidad y dificulta consolidar reporting operativo.

### 4.2 Propiedades principales

#### Sistema de nomenclatura actual

- Prefijos de uso:

  - `p_` → prescriptores.
  - `d_` → distribuidores.
  - `r_` → registros de mobiliario.

#### Ejemplos de propiedades activas:

- p_total_puntos, p_valor_puntos, p_nivel (legado del módulo fidelización; sin uso actual).
- p_referencia, p_identificador, p_distribuidor_santos, p_codigo_distribuidor, p_fecha_registro_mobiliario.
- pais_region_lista, provincia, city, como_conociste_cocinas_santos, indica_cuales_revistas_papel, indica_cual_redes_sociales.

**Observaciones:**

- Inconsistencia de prefijos y campos redundantes.
- Propiedades obsoletas o vacías (sin valor de negocio actual).
- Ausencia de control de calidad y de normalización por idioma.

### 4.3 Formularios activos

- Formularios nativos de HubSpot embebidos en WordPress (5 idiomas: español, inglés, francés, holandés, portugués).
- Formularios multipaso para registro de mobiliario.
- Validación básica de duplicados mediante código PHP en WP (no por HubSpot).
- Campos ocultos mapeados a propiedades HubSpot.

**Observaciones:**

- Falta validación en tiempo real y feedback contextual.
- No existen formularios específicos para prescriptores dentro del portal de distribuidores (Laravel).

### 4.4 Workflows y automatizaciones

| **Tipo** | **Estado actual** | **Observaciones** |
|:---|:---|:---|
| Marketing | Activos (emails de confirmación, newsletter). | Funcionan correctamente. |
| Validación/CRM | Inactivos o duplicados. | No integran con la base de datos de referencias de fábrica ni con Laravel. |
| Automatización técnica | No implementada. | Falta webhook o cola para actualizaciones WP→HS. |

> La mayoría de workflows no tienen triggers basados en eventos externos (p. ej. validación, garantía, pago), lo que impide automatizar respuestas o sincronizaciones.

### 4.5 Integraciones detectadas

| **Sistema** | **Tipo** | **Dirección** | **Mecanismo** | **Observaciones** |
|:---|:---|:---|:---|:---|
| WordPress | Registro mobiliario | Unidireccional | API / Forms embebidos | Correcto, pero sin bidireccionalidad. |
| Base de datos de referencias de fábrica (CSV de fábrica) | Validación de referencias | Automático | Scripts PHP (subir_cocinas.php, subir_distribuidorxs.php) | No documentado. |
| Laravel (portal de distribuidores) | Lectura de datos WP | Indirecta | Lectura directa BD WP (stswpstores, stswpcsv) | Riesgo por acoplamiento. |
| Looker Studio | Reporting | Unidireccional | Conector HubSpot / CSV exportado | Falta consistencia entre métricas. |

### 4.6 Reporting y analítica

- Dashboards internos en HubSpot (limitados a marketing y leads).
- Looker Studio con datos combinados WP + HubSpot.
- Sin trazabilidad entre registros validados, pagos o consentimientos.

**Debilidades:**

- Reporting manual y fragmentado.
- Falta de KPIs operativos (tiempo de validación, ratio de error, conversiones efectivas).
- Inexistencia de dashboards unificados por rol (marketing / TI / dirección).

## 5. Diagnóstico funcional

| **Dimensión** | **Evaluación** | **Evidencia** |
|:---|:---|:---|
| Estructura de objetos | Limitada | Sin objetos personalizados. |
| Integraciones | Parciales | Sincronización unidireccional WP→HS. |
| Modelo de datos | Inconsistente | Propiedades duplicadas y prefijos irregulares. |
| Automatización | Escasa | Sin webhooks ni colas. |
| Reporting | Fragmentado | Dashboards no operativos. |
| Trazabilidad | Baja | Sin logs de integración. |
| Cumplimiento RGPD | Parcial | Consentimientos gestionados fuera de HubSpot. |

## 6. Hallazgos clave

1. **HubSpot se usa como CRM de registro, no como fuente maestra de datos.** Los datos validados y los históricos residen en WordPress.
2. **Sincronización unidireccional WP→HubSpot.** No existe flujo inverso de actualización de propiedades o status.
3. **Modelo de propiedades sin estandarización.** Prefijos incoherentes y duplicidades limitan explotación analítica.
4. **Automatizaciones de negocio inactivas o parciales.** Falta integración con las validaciones contra la base de datos de referencias de fábrica y con acciones en Laravel.
5. **Falta de trazabilidad y auditoría.** No hay logs ni control de errores en las inserciones API.

## 7. Necesidades y oportunidades de mejora

### Corto plazo (0–3 meses)

- Auditoría de propiedades y eliminación de duplicados.
- Estandarización de nomenclaturas (`p_`, `d_`, `r_`).
- Activar logs de API para trazabilidad de errores.

### Medio plazo (3–6 meses)

- Definir objetos personalizados: registro de mobiliario, garantía, consentimiento.
- Implementar webhooks o colas para sincronización WP↔HS.
- Crear dashboard único de seguimiento operativo (validaciones, errores, consentimientos).

### Largo plazo (6–12 meses)

- Consolidar HubSpot como **fuente maestra de contactos (profesionales, prescriptores, distribuidores, usuarios finales)**.
- Integrar HubSpot y la base de datos de referencias de fábrica vía middleware API-first.
- Incorporar modelo de gobierno de datos y trazabilidad legal (RGPD/DPIA).

## 8. Conclusión

HubSpot cumple un rol operativo clave, pero se encuentra infrautilizado como CRM central. Su modelo de datos carece de consistencia y las integraciones con WordPress y la base de datos de referencias de fábrica dependen de procesos manuales o unidireccionales.

La Fase 2 debe centrarse en:

1. Normalizar el modelo de datos.
2. Establecer integraciones bidireccionales seguras.
3. Centralizar reporting y trazabilidad de flujos.

Solo con estas medidas podrá HubSpot convertirse en el eje de la gestión de profesionales, prescriptores, distribuidores y registros de mobiliario del ecosistema Santos.
