# E2. Inventario tecnológico

**Proyecto:** Auditoría tecnológica Santos — Fase 1  
**Versión:** v1.0  
**Fecha:** 15 oct 2025  
**Responsable:** ROI Scroll (consultoría técnica)  
**Validación:** Santos — Comunicación y Marketing / TI

## 1. Propósito

Este entregable documenta las tecnologías, frameworks, versiones y configuraciones empleadas en el ecosistema digital de Santos. Su objetivo es disponer de un inventario técnico único que facilite:

- La estandarización de entornos y dependencias.
- La trazabilidad de mantenimiento y despliegues.
- La base para el rediseño CI/CD, seguridad y arquitectura API-first.

## 2. Alcance

El inventario abarca los sistemas activos en producción:

- **WordPress** (web pública y formulario de registro de mobiliario).
- **Laravel 8 + Vue.js / Inertia.js** (portal de distribuidores actual).
- **HubSpot CRM** (gestión de contactos, propiedades y reporting).
- **Fábrica** (base de datos de referencias entregada como CSV, para validación de referencias y producción).
- **Integraciones externas:** Redsys TPV, Google Analytics 4, Looker Studio.

## 3. Inventario de tecnologías

### 3.1 WordPress (web pública y formulario de registro de mobiliario)

| **Componente** | **Descripción** | **Versión / Estado** | **Observaciones** |
|:---|:---|:---|:---|
| Core | WordPress CMS | 6.4.2 | Actualizado pero sin control de versiones. |
| Lenguaje | PHP | 8.2 | Compatible con Laravel; dependencias compartidas no controladas. |
| Base de datos | MySQL | 5.7 (sntswp524fgv) | Sin índices ni optimización. |
| Plugins clave | HubSpot, WPML, Contact Form 7, ACF | Activos | Algunos obsoletos o duplicados. |
| Scripts de ingestión de la base de datos de referencias de fábrica | subir_cocinas.php, subir_distribuidorxs.php | Manuales | Procesan CSV de fábrica. |
| Seguridad | HTTPS activo, debug ON | Riesgo medio | Claves API visibles. |
| Logs | /wp-content/uploads/\*.log | Activos | Sin rotación ni retención definida. |

### 3.2 Laravel 8 + Vue.js (portal de distribuidores actual)

| **Componente** | **Descripción** | **Versión / Estado** | **Observaciones** |
|:---|:---|:---|:---|
| Framework backend | Laravel | 8.12 | Operativo; sin CI/CD. |
| Frontend | Vue.js (Inertia.js) | 2.5 | Obsoleto, sin Composition API. |
| Lenguaje | PHP | 8.2 | Compatible con hosting actual. |
| Base de datos | MySQL (santo_hacce_1) | 5.7 | Comparte host con WordPress. |
| Autenticación | Sistema interno (roles admin, empleado, distribuidor) | Activo | Sin SSO ni OAuth. |
| Despliegue | Manual (FTP/SFTP) | Sin versionado | No hay rollback ni staging. |
| Módulos funcionales | Distribuidores, Garantías, Archivos, Consentimientos, TPV Redsys | Operativos | Acoplamiento fuerte con WordPress. |
| Logs | /storage/logs | Activos | No centralizados. |
| Backups | Automáticos (Dinaserver) | 7 días | No validados. |

### 3.3 HubSpot (CRM y automatización)

| **Componente** | **Descripción** | **Estado actual** | **Observaciones** |
|:---|:---|:---|:---|
| Portal ID | 4956988 | Activo | Estructura CRM funcional. |
| Objetos usados | Contactos, Empresas, Tickets | Parcial | Sin objetos personalizados. |
| Propiedades | p\_, d\_, r\_ (registro de mobiliario y validaciones) | Inconsistentes | Duplicidades y naming irregular. |
| Integración WP | Formularios embebidos + API v3 | Activa | No bidireccional. |
| Automatización | Workflows básicos | Limitados | Sin webhooks ni triggers externos. |
| Reporting | Looker Studio + dashboards internos | Manual | Sin consolidación centralizada. |

### 3.4 Fuente de datos de fábrica (CSV sobre FTP)

| **Componente** | **Descripción** | **Estado actual** | **Observaciones** |
|:---|:---|:---|:---|
| Tipo | Fichero CSV depositado periódicamente por fábrica en un FTP | Operativo | No es un sistema con API; es un fichero. |
| Interfaz | CSV sobre FTP | Manual | Procesado por scripts PHP (subir_cocinas.php, subir_distribuidorxs.php). |
| Frecuencia | Periódica, sin formalizar | — | Sin SLA documentado. |
| Datos clave | Referencias, estados, validaciones | Correctos | Sin logs estructurados. |
| Responsable | Área de Fábrica | Confirmado | Sin SLA técnico. |

### 3.5 Integraciones y servicios externos

| **Servicio** | **Función** | **Estado / Riesgo** | **Observaciones** |
|:---|:---|:---|:---|
| Redsys TPV | Pagos online (test / prod) | Activo | Logs en /log/tpv.log, sin rotación. |
| Google Analytics 4 | Analítica web | Activo | Integración básica. |
| Looker Studio | Reporting | Activo | Fuente HubSpot + CSV. |
| Make / Zapier | Automatización | Inactivos | Viables para fase 2. |
| Proveedor técnico externo actual | Integraciones técnicas | Activo | Dependencia operativa alta. |

## 4. Estructura de entornos y dependencias

| **Entorno** | **Dominio** | **Aplicación** | **Observaciones** |
|:---|:---|:---|:---|
| Producción | https://www.santos.es | WP + Laravel embebido | Entorno único. |
| Preproducción | — | No disponible | Requiere habilitación. |
| Desarrollo | Locales de proveedores | Inconsistente | Sin sincronización con prod. |
| Base de datos | MySQL única | WP y Laravel comparten instancia | Riesgo de colisión. |
| Gestión de secretos | .env locales | Visibles en código | Riesgo alto. |
| TPV Redsys | Entornos test/prod | Separados | Sin segregación de claves. |

## 5. Evaluación del entorno actual

| **Criterio** | **Nivel de madurez** | **Observaciones** |
|:---|:---|:---|
| Control de versiones | Bajo | No existe repositorio Git. |
| Documentación técnica | Bajo | Sin esquema ni comentarios. |
| Seguridad | Medio | HTTPS activo; claves expuestas. |
| Escalabilidad | Bajo | Monolito acoplado. |
| CI/CD | Nulo | Despliegues manuales. |
| Gobernanza | Bajo | Sin responsable técnico designado. |
| Monitorización | Nula | Logs sin alertas ni métricas. |

## 6. Recomendaciones de normalización

| **Categoría** | **Acción prioritaria** | **Plazo** |
|:---|:---|:---|
| Versionado | Implementar repositorios Git con ramas para desarrollo, preproducción y producción. | Corto plazo |
| Entornos | Separar preproducción en subdominio aislado. | Corto plazo |
| Bases de datos | Desacoplar instancias y documentar esquema relacional. | Medio plazo |
| Automatización | Configurar pipelines CI/CD (GitHub Actions). | Medio plazo |
| Monitorización | Centralizar logs y métricas (Sentry / Logtail). | Medio plazo |
| Documentación | Crear plantillas técnicas (README / Confluence). | Continuo |

## 7. Conclusión

El ecosistema técnico de Santos presenta una estructura funcional, pero con baja madurez operativa. Las integraciones funcionan, pero sin trazabilidad ni control de versiones. Se recomienda priorizar la separación de entornos, CI/CD y documentación técnica antes de acometer cambios de arquitectura o del Programa de fidelización.
