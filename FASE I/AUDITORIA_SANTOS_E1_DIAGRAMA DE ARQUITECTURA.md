# E1. Diagrama de arquitectura actual

**Proyecto:** Auditoría tecnológica Santos — Fase 1  
**Versión:** v1.0  
**Fecha:** 15 oct 2025  
**Responsable:** ROI Scroll (consultoría técnica)  
**Validación:** Santos — Comunicación y Marketing / Dirección

## 1. Propósito

Este entregable representa de forma visual y estructurada la arquitectura técnica y lógica del ecosistema digital de Santos, integrando tanto el entorno público WordPress ↔ HubSpot como el portal de distribuidores Laravel/Vue y la fábrica (base de datos de referencias, entregada como CSV).

El objetivo es identificar:

- Dependencias entre plataformas (WordPress, Laravel/Vue, HubSpot, fábrica, Redsys).
- Flujos de datos e integraciones (APIs, scripts, sincronizaciones directas).
- Riesgos de acoplamiento, redundancia o ausencia de trazabilidad.
- Elementos prioritarios para la evolución hacia una arquitectura desacoplada y segura (API-first, CI/CD, control de versiones).

## 2. Alcance

Incluye:

- Infraestructura física (hosting, dominios, entornos).
- Arquitectura lógica de aplicaciones y bases de datos.
- Integraciones de datos (base de datos de referencias de fábrica, HubSpot, Redsys).
- Flujos funcionales de registro, validación, fidelización y garantías.
- Elementos de seguridad, despliegue y monitorización.

## 3. Descripción general

### 3.1 Infraestructura y entornos

| **Elemento** | **Descripción** | **Observaciones** |
|:---|:---|:---|
| Proveedor de hosting | Dinaserver (VPS compartido) | Sin entornos staging/dev. Solo producción. |
| Aplicaciones alojadas | WordPress + Laravel/Vue (intranet en /intranet) | Ambas en el mismo servidor. Riesgo de colisión. |
| Bases de datos | sntswp524fgv (WP) y santo_hacce_1 (Laravel) | Compartidas. Sin documentación ni optimización. |
| Control de versiones | No implementado | Despliegues manuales por FTP/SFTP. |
| Seguridad | HTTPS activo, debug ON, claves API en código | Riesgo medio-alto. Sin rotación de credenciales. |
| Backups | Automáticos por hosting (7 días) | Sin pruebas de restauración ni redundancia. |

### 3.2 Arquitectura lógica actual

![Diagrama](media/AUDITORIA_SANTOS_E1_DIAGRAMA_DE_ARQUITECTURA/image2.png)

**Descripción del flujo:**

- El consumidor registra su mobiliario en la web (formulario embebido HubSpot).
- WordPress valida el código contra su base local (stswpcsv).
- HubSpot recibe los datos y actualiza propiedades personalizadas (p\_, d\_, r\_).
- La fábrica alimenta las tablas de WordPress mediante scripts PHP que ingestan el CSV de referencias.
- Laravel consulta y actualiza ambas bases (WP y su propia).
- Redsys gestiona los pagos con logs en /log/tpv.log.
- Picture Agreement valida el consentimiento antes de descargas.
- El sistema de archivos sirve documentos con control por roles.

### 3.3 Flujos de datos principales

![Diagrama](media/AUDITORIA_SANTOS_E1_DIAGRAMA_DE_ARQUITECTURA/image3.png)

### 3.4 Componentes de negocio específicos

| **Componente** | **Descripción** | **Riesgos actuales** |
|:---|:---|:---|
| Códigos de cocina | Formato WW-REF/YY o año;semana;referencia;dist;puntos;tipo | Validaciones limitadas; sin logs centralizados. |
| Garantías | Estándar / adicional. Fecha mínima 27/01/2020. | Sin control automático de duplicados. |
| TPV Redsys | Integración directa con logs y entornos test/prod. | Falta de idempotencia y rotación de claves. |
| Picture Agreement | Control de consentimiento para uso de imágenes. | Sin auditoría ni evidencias firmadas. |
| Sistema de archivos | Jerárquico, multiidioma, con disclaimers por subcategoría. | Descargas sin control previo de consentimiento. |
| Multiempresa / Multiidioma | SCB y SEI con plantillas y notificaciones separadas. | Lógica de correo y logs dispersa. |

## 4. Diagnóstico arquitectónico

| **Dimensión** | **Evaluación** | **Evidencia / Riesgo** |
|:---|:---|:---|
| Diseño general | Arquitectura monolítica anidada | Laravel embebido en WP. |
| Escalabilidad | Crítica | Sin separación de servicios ni API Gateway. |
| Mantenimiento | Crítica | Sin control de versiones ni QA. |
| Seguridad | Media-alta | Credenciales en código, debug activo. |
| Testing | Inexistente | Sin staging ni automatización. |
| Monitorización | Limitada | Logs locales, sin alertas ni dashboards. |

## 5. Principales riesgos

1. Acoplamiento circular entre WordPress y Laravel.
2. Ingestión manual de la base de datos de referencias de fábrica (CSV) con errores no trazados.
3. Dependencia del proveedor técnico externo actual en tareas críticas.
4. Falta de logs consolidados para pagos y consentimientos.
5. Carencia de API Gateway y autenticación interna.
6. Riesgos de seguridad por exposición de claves y debug activo.

## 6. Recomendaciones inmediatas

| **Horizonte** | **Acción prioritaria** |
|:---|:---|
| Corto plazo (0–3 meses) | Separar entornos (prod/staging/dev), implementar Git y cifrado de secretos. |
| Medio plazo (3–6 meses) | Diseñar API Gateway + middleware de validación, automatizar logs y backups. |
| Largo plazo (6–12 meses) | Migrar hacia arquitectura modular API-first con CI/CD y observabilidad unificada. |

## 7. Conclusión

El ecosistema digital de Santos es funcional y avanzado en automatización comercial, pero presenta una arquitectura acoplada, sin trazabilidad ni entorno de desarrollo seguro.

La coexistencia de WordPress, Laravel, HubSpot y la base de datos de referencias de fábrica bajo un mismo entorno impide escalar con garantías. La adopción de una arquitectura desacoplada (API-first), junto con CI/CD y gobierno de datos, es prioritaria para garantizar la evolución del programa de fidelización y la sostenibilidad técnica del ecosistema Santos.
