# E3. Mapa de flujos de datos e interacciones

**Proyecto:** Auditoría tecnológica Santos — Fase 1  
**Versión:** v1.0  
**Fecha:** 15 oct 2025  
**Responsable:** ROI Scroll (consultoría técnica)  
**Validación:** Santos — Comunicación y Marketing / TI

## 1. Propósito

Documentar de forma estructurada los **flujos de datos y las interacciones** entre los sistemas del ecosistema Santos, con foco en:

- Captación y registro de mobiliario.
- Validación técnica contra la base de datos de referencias de fábrica (CSV de fábrica).
- Operación del portal de distribuidores (Laravel 8) sobre distribuidores, garantías, archivos y consentimiento de imágenes.
- Integraciones con HubSpot y TPV Redsys.
- Trazabilidad, seguridad y observabilidad.

## 2. Alcance

Sistemas incluidos:

- **WordPress (WP)**: web pública y formulario de registro de mobiliario; integración HubSpot; scripts de ingestión de la base de datos de referencias de fábrica.
- **HubSpot (HS)**: CRM y automatización básica.
- **Portal de distribuidores (LV)**: Laravel 8 + Vue (Inertia.js). Módulos: distribuidores, garantías, archivos, consentimiento, pagos TPV.
- **Base de datos de referencias de fábrica (CSV de fábrica)**: origen maestro de referencias y distribuidores (exportación CSV desde fábrica).
- **Redsys (RS)**: TPV para pagos online (entornos test/prod).
- **Analytics/Reporting**: GA4, Looker Studio.

## 3. Inventario de entidades y objetos de datos

| **Dominio** | **Entidad / objeto** | **Sistema fuente** | **Sistemas consumidores** |
|:---|:---|:---|:---|
| Referencias | Mobiliario/garantía (referencia, tipología, fecha, estado) | Base de datos de referencias de fábrica → WP (stswpcsv) | WP, LV, HS |
| Distribución | Distribuidor (datos, estado, geolocalización) | Base de datos de referencias de fábrica → WP (stswpstores) | WP, LV |
| Registro | Formulario de registro de mobiliario (front público) | WP → HS | HS, WP |
| Usuario | Empleado/distribuidor (roles, acceso) | LV | LV |
| Consentimiento | Picture agreement (uso de imágenes) | LV | LV |
| Pagos | Transacciones TPV (estado, códigos error) | LV ↔ RS | LV |
| Archivos | Documentación y material gráfico (categorías, disclaimers) | LV | LV |

> Tablas clave WP: **stswpcsv** (mobiliario/garantías) y **stswpstores** (distribuidores). BBDD LV: **santo_hacce_1**.

## 4. Vista de interacciones (alto nivel)

![Diagrama](media/AUDITORIA_SANTOS_E3_FLUJO_DE_DATOS/image7.png)

## 5. Flujos de información principales

### Flujo a — captación y registro de mobiliario (WordPress → HubSpot)

- **Origen:** formularios embebidos de HubSpot en WP (multiidioma).
- **Validaciones previas en WP:** combinación referencia/identificador (ID), existencia en stswpcsv.
- **Destino:** HubSpot (creación/actualización de contacto y propiedades relacionadas al registro).
- **Observaciones:** sin webhooks de confirmación; gestión de errores por email; falta de logs centralizados.

![Diagrama](media/AUDITORIA_SANTOS_E3_FLUJO_DE_DATOS/image3.png)

### Flujo b — ingestión de la base de datos de referencias de fábrica (CSV de fábrica → WordPress)

- **Origen:** fábrica exporta CSV de referencias y distribuidores (base de datos de referencias de fábrica).
- **Proceso:** subir_cocinas.php y subir_distribuidorxs.php parsean, validan e insertan/actualizan.
- **Destino:** tablas WP stswpcsv y stswpstores.
- **Observaciones:** procesos batch sin control de reintentos; logs en ficheros locales de WP.

![Diagrama](media/AUDITORIA_SANTOS_E3_FLUJO_DE_DATOS/image4.png)

### Flujo c — operación del portal de distribuidores (Laravel ↔ WP / Laravel ↔ HubSpot)

- **Origen:** portal de distribuidores Laravel 8 para gestión de distribuidores, garantías, archivos y consentimiento.
- **Interacción con WP:** lectura y actualización de datos a través de acceso a sntswp524fgv.
- **Interacción con HubSpot:** lecturas/escrituras puntuales (cuando aplica al registro/contacto).
- **Observaciones:** no existe API interna autenticada; acoplamiento por acceso directo a BD WP.

![Diagrama](media/AUDITORIA_SANTOS_E3_FLUJO_DE_DATOS/image2.png)

### Flujo d — pagos online (Laravel ↔ Redsys)

- **Origen:** acciones de pago iniciadas por el distribuidor desde el portal de distribuidores.
- **Destino:** Redsys (entornos test y producción) mediante firma HMAC y callback de confirmación a una URL del portal.
- **Alcance funcional actual:**
  - Formulario de pago con validación de datos que redirige o integra con Redsys.
  - Gestión de respuestas del TPV con tres estados: aceptado, rechazado, pendiente.
  - URLs de retorno diferenciadas para éxito (OK) y error (KO), configurables por entorno.
  - Registro en base de datos de cada transacción (aceptada o rechazada) para trazabilidad.
  - Notificaciones por email al distribuidor y al administrador según el resultado.
  - Entornos test y producción separados con claves independientes.
  - Cumplimiento PCI-DSS en el manejo de datos de pago, delegando la captura de tarjeta a Redsys.
  - Confirmación visual del estado de pago al distribuidor tras el retorno.
- **Logs:** `/log/tpv.log` (transacciones) y logs de aplicación Laravel.
- **Observaciones:** falta de idempotencia en los callbacks (riesgo de doble procesamiento si Redsys reintenta), ausencia de rotación de claves documentada, ausencia de alertas automáticas ante error, logs sin centralizar.
- **Relación con el alcance futuro:** el briefing DEF no contempla pasarela de pago en la nueva plataforma. La pasarela queda registrada aquí como parte del AS-IS por si Santos decide reincorporarla en una fase posterior.

![Diagrama](media/AUDITORIA_SANTOS_E3_FLUJO_DE_DATOS/image5.png)

### Flujo e — consentimiento de imágenes (picture agreement)

- **Origen:** solicitud de descarga de archivos desde el portal de distribuidores.
- **Proceso:** validación de consentimiento por ámbito (web/rrss) y subcategoría.
- **Resultado:** autorización/denegación antes de la descarga.

![Diagrama](media/AUDITORIA_SANTOS_E3_FLUJO_DE_DATOS/image6.png)

### Flujo f — archivos y descargas (jerarquía y disclaimers)

- **Origen:** repositorio de archivos categorizado (multiidioma), con permisos por rol.
- **Guardas:** disclaimers por subcategoría; tracking de descargas y progreso.
- **Observaciones:** riesgo de bypass si no se integra con el consentimiento; logs locales sin retención definida.

### Flujo g — analítica y reporting

- **Origen:** HubSpot (registros) y WP/LV (actividad operativa).
- **Destino:** GA4 y Looker Studio.
- **Observaciones:** reporting fragmentado; falta de indicadores operativos (tiempos de validación, ratio error TPV, etc.).

## 6. Riesgos por flujo y controles recomendados

| **Flujo** | **Riesgo actual** | **Control propuesto** |
|:---|:---|:---|
| A Registro | Falta de webhook/confirmación y auditoría | Webhooks/colas + log estructurado; panel de errores |
| B CSV de fábrica → WP | Procesos batch sin reintentos ni trazabilidad | Idempotencia + reintentos + logs centralizados + métricas |
| C LV↔WP | Acoplamiento por acceso directo a BD | API interna autenticada + gateway + scopes por endpoint |
| D Pagos | Callbacks no idempotentes; claves sin rotación | Idempotency keys + rotación y vault de secretos + alertas |
| E Consentimiento | Descargas sin evidencia de aceptación | Registro firmado (timestamp, IP, versión de términos) |
| F Archivos | Bypass de disclaimers/consentimiento | Middleware unificado de autorización/descarga |
| G Reporting | Indicadores incompletos y dispersos | Modelo de eventos + ETL a BI con métricas operativas |

## 7. Trazabilidad y observabilidad (eventos mínimos)

| **Evento** | **Sistema** | **Datos mínimos** | **Retención** |
|:---|:---|:---|:---|
| registro.creado | WP→HS | referencia, identificador, idioma, resultado | 12 meses |
| referencias.fabrica.sync.ejecucion | WP | fichero, filas, insert/update, errores | 12 meses |
| garantia.actualizada | LV | id, estado, fuente, usuario | 24 meses |
| tpv.tx | LV | idempotency_key, importe, código, estado | 24 meses |
| consent.accepted | LV | user, ámbito, categoría, ip, version | 36 meses |
| descarga.realizada | LV | user, archivo, categoría, hash | 12 meses |

## 8. Recomendaciones (Fase 2)

1. **API-first + gateway**: eliminar acceso directo de LV a BD WP; introducir autenticación por servicio y scopes.
2. **Colas/eventos**: introducir bus (p. ej. SQS/Rabbit) para registro, validaciones y callbacks TPV.
3. **Idempotencia y reintentos**: clave idempotente en pagos y en cargas de la base de datos de referencias de fábrica; política de retry exponencial.
4. **Logs centralizados**: Sentry/ELK/Datadog, con retención y scrubbing de datos sensibles.
5. **Webhooks HS**: activar confirmaciones y reconciliación automática de resultados.
6. **DPO/RGPD**: registro de consentimiento con evidencias y ciclo de vida de datos.
7. **Indicadores operativos**: tiempos de validación, % KO registro, ratio KO TPV, SLA de ingestión de la base de datos de referencias de fábrica.

## 9. Conclusión

El ecosistema actual **funciona**, pero la ausencia de APIs internas, webhooks y observabilidad limita la trazabilidad y la escalabilidad. Las medidas propuestas orientan la transición a una arquitectura desacoplada y auditable, reduciendo riesgos operativos y fortaleciendo el gobierno de datos. Esta base desacoplada es precisamente la que habilita la incorporación del Programa de fidelización y de las nuevas áreas (Área profesional, Área distribuidor) sin acoplarlas al monolito WordPress/Laravel actual.
