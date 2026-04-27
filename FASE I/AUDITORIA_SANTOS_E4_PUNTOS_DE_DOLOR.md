# E4. Informe de puntos de dolor y necesidades

**Proyecto:** Auditoría tecnológica Santos — Fase 1  
**Versión:** v1.0  
**Fecha:** 15 oct 2025  
**Responsable:** ROI Scroll (consultoría técnica)  
**Validación:** Santos — Comunicación y Marketing / TI

## 1. Propósito

Este informe consolida los principales **puntos de dolor técnicos, funcionales y operativos** detectados durante la auditoría del ecosistema Santos.

El análisis busca ofrecer una visión integral de los **problemas estructurales y carencias** en infraestructura, integraciones, gobernanza y seguridad, para orientar la definición de prioridades en la Fase 2.

## 2. Alcance

La revisión abarca tres niveles interdependientes:

- **Infraestructura y despliegue:** hosting, entornos, CI/CD y seguridad.
- **Aplicaciones y flujos funcionales:** WordPress ↔ HubSpot ↔ base de datos de referencias de fábrica, portal de distribuidores actual (Laravel), Redsys y módulos de archivos/consentimiento.
- **Gobernanza y documentación:** roles, trazabilidad, logs y procesos operativos.

## 3. Principales puntos de dolor

### 3.1 Infraestructura y despliegue

**Problemas detectados:**

- Único entorno de producción sin separación staging/dev.
- Despliegues manuales vía FTP/SFTP sin control de versiones.
- Falta de gestión de secretos y credenciales en texto plano.
- Backups automáticos sin validación de restauración.
- Debug activo en producción.

**Impacto:**

- Riesgo crítico de pérdida o corrupción de datos.
- Imposibilidad de auditoría ni rollback de versiones.
- Vulnerabilidad frente a fallos humanos o accesos indebidos.

**Necesidades:**

- Implementar pipeline CI/CD.
- Separar entornos y entornos seguros de staging.
- Centralizar gestión de secretos.

### 3.2 Aplicaciones e integraciones

**Problemas:**

- Arquitectura monolítica: Laravel embebido dentro de WordPress.
- Sin APIs internas; acceso directo de Laravel a BD WP.
- Ingestión de la base de datos de referencias de fábrica → WP por CSV y scripts PHP sin logs estructurados.
- Integración HubSpot unidireccional, sin webhooks ni confirmaciones.
- Dependencia operativa del proveedor técnico externo actual para despliegues y mantenimiento.

**Impacto:**

- Alto riesgo de inconsistencias entre WP, Laravel y HubSpot.
- Dificultad para escalar y mantener.
- Pérdida de visibilidad sobre procesos críticos.

**Necesidades:**

- Desacoplar Laravel en subdominio y API Gateway autenticado.
- Sustituir scripts CSV por sincronización vía API.
- Introducir middleware de validación y logs centralizados.

### 3.3 Flujos funcionales específicos

#### Registro y validación de mobiliario

- Falta de control en el proceso multipaso WP-HubSpot (abandono del 84 %).
- Validaciones incompletas del código de cocina (WW-REF/YY).
- Sin feedback en tiempo real al usuario.

**Necesidad:** refactorizar formularios de registro, añadir validación de códigos y mensajes de error dinámicos.

#### Pagos online (TPV Redsys)

- Callbacks sin idempotencia ni validación de firma.
- Logs locales no rotados; sin alertas de error.
- Falta de monitorización transaccional.

**Necesidad:** centralizar logs y aplicar control de reintentos; habilitar métricas de fallo/success.

#### Consentimiento de imágenes (picture agreement)

- Validaciones dispersas por subcategoría.
- No existe trazabilidad del consentimiento (fecha, IP, versión de términos).

**Necesidad:** registrar evidencia legal en base de datos con timestamp e IP; generar auditoría RGPD.

#### Sistema de archivos

- Descargas sin middleware unificado de autorización.
- Disclaimers estáticos sin vinculación al consentimiento.

**Necesidad:** implementar middleware común de control y trazabilidad.

### 3.4 Datos y trazabilidad

**Problemas:**

- Logs dispersos (WP, Laravel, TPV) sin un punto centralizado.
- Sin métricas de error ni dashboards de observabilidad.
- Propiedades HubSpot duplicadas y sin nomenclatura estandarizada.
- Falta de validación de duplicados en registros.

**Impacto:**

- Imposibilidad de analizar rendimiento real del sistema.
- Dificultad para auditoría técnica o funcional.

**Necesidades:**

- Normalizar modelo de datos HubSpot (prefijos p_, d_, r_).
- Crear centro de logs y métricas (Sentry/ELK).
- Activar reconciliación automática WP↔HS.

### 3.5 Seguridad y cumplimiento RGPD

**Problemas:**

- Claves API y .env expuestos en servidor.
- Debug activo en Laravel/WordPress.
- No existe DPIA documentado ni política de retención de logs.
- Consentimientos sin trazabilidad legal.

**Impacto:**

- Riesgo de brecha de datos personales.
- Cumplimiento RGPD parcial.

**Necesidades:**

- Aplicar políticas de roles y permisos.
- Desactivar debug y registrar logs críticos.
- Documentar DPIA y checklist RGPD.

### 3.6 Gobernanza y documentación

**Problemas:**

- Sin repositorio unificado (Drive/Confluence dispersos).
- Roles y responsables técnicos no formalizados.
- Falta de plantillas de actas, logs y validaciones.

**Impacto:**

- Re-trabajos y falta de continuidad del conocimiento.
- Dependencia total de proveedores externos.

**Necesidades:**

- Repositorio documental único.
- Definición de RACI técnico-funcional.
- Versionado formal de documentos (E1–E8).

## 4. Matriz de criticidad

| **Área** | **Severidad** | **Impacto** | **Dependencia** | **Prioridad** |
|:---|:---|:---|:---|:---|
| Despliegues sin control de versiones | Alta | Muy alto | Alta | 1 |
| Falta de separación de entornos | Alta | Alto | Alta | 2 |
| Sin API Gateway ni autenticación interna | Alta | Alto | Media | 3 |
| Procesos CSV manuales | Media | Alto | Alta | 4 |
| Falta de logs y observabilidad | Media | Alto | Media | 5 |
| Consentimientos sin trazabilidad | Alta | Medio | Media | 6 |
| Claves expuestas y debug activo | Alta | Muy alto | Media | 7 |
| Ausencia de gobierno documental | Media | Alto | Alta | 8 |

## 5. Clasificación por impacto

- **Impacto técnico (60 %)**

  - Arquitectura y despliegues: 40 %
  - Seguridad y logs: 20 %

- **Impacto funcional (25 %)**

  - Integraciones y validaciones: 15 %
  - UX de registro y paneles: 10 %

- **Impacto organizativo (15 %)**

  - Gobernanza documental y dependencia: 15 %

## 6. Necesidades priorizadas

### Corto plazo (0–3 meses)

- Repositorio Git y separación de entornos.
- Corrección de exposición de claves y debug.
- Activación de logs unificados y alertas básicas.

### Medio plazo (3–6 meses)

- API Gateway + middleware validación.
- Normalización de propiedades HubSpot.
- Trazabilidad de consentimiento y archivos.

### Largo plazo (6–12 meses)

- Migración hacia arquitectura modular API-first.
- Integración CI/CD y monitorización completa.
- Formalización de gobierno documental y DPIA.

## 7. Conclusión

El ecosistema Santos presenta una operación funcional, pero con fragilidad estructural. Los problemas clave provienen de acoplamientos entre sistemas, ausencia de automatización, y déficit de trazabilidad y seguridad.

La Fase 2 deberá enfocarse en la consolidación técnica y documental: CI/CD, middleware, logs centralizados y cumplimiento RGPD, estableciendo bases sólidas para la evolución del ecosistema sin introducir complejidad innecesaria.
