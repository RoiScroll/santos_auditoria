# E6. Informe de infraestructura y despliegue

**Proyecto:** Auditoría tecnológica Santos — Fase 1  
**Versión:** v1.0  
**Fecha:** 15 oct 2025  
**Responsable:** ROI Scroll (consultoría técnica)  
**Validación:** Santos — Comunicación y Marketing / TI

## 1. Propósito

Este informe documenta el estado actual de la **infraestructura técnica, seguridad y procesos de despliegue** del ecosistema digital de Santos.

El objetivo es identificar riesgos, dependencias y oportunidades de mejora que garanticen estabilidad, trazabilidad y escalabilidad a medio y largo plazo.

## 2. Alcance

Incluye:

- Hosting y entornos (producción, staging, desarrollo).
- Configuración de servidor y recursos asignados.
- Procesos de despliegue y control de versiones.
- Seguridad, backups, logs y monitorización.
- Dependencias técnicas y gobernanza de infraestructura.

## 3. Situación actual

### 3.1 Infraestructura general

| **Elemento** | **Descripción** | **Observaciones** |
|:---|:---|:---|
| Proveedor | Dinaserver (VPS compartido) | Entorno único de producción. |
| SO / Kernel | Linux Debian 11 | Sin hardening de seguridad. |
| Recursos | 4 vCPU / 8 GB RAM / 80 GB SSD | Correctos pero sin escalado automático. |
| Aplicaciones | WordPress + Laravel/Vue (portal de distribuidores actual, embebido en /intranet) | Ambas comparten host y base de datos. |
| Subdominios | www.santos.es, /intranet/ (portal de distribuidores actual) | No hay staging ni entorno dev. |
| IPs / DNS | Gestionadas por proveedor | Sin redundancia DNS. |

**Diagnóstico:** El entorno de producción centraliza toda la operación, sin aislamiento entre web pública (WordPress), portal de distribuidores actual (Laravel) y servicios externos (HubSpot, Redsys). Esto eleva los riesgos de seguridad y dificulta la gestión de despliegues.

### 3.2 Bases de datos

| **Elemento** | **Descripción** | **Observaciones** |
|:---|:---|:---|
| Instancia principal | MySQL 5.7 | Sin particionamiento. |
| Esquemas activos | sntswp524fgv (WordPress), santo_hacce_1 (Laravel) | Comparten host físico. |
| Tablas críticas WP | stswpcsv (registros de mobiliario), stswpstores (distribuidores) | Sin documentación ni índices. |
| Backups | Diarios (Dinaserver, retención 7 días) | No validados. |
| Accesos | Usuarios globales con permisos amplios | Riesgo alto. |

**Riesgos principales:** colisión de procesos, corrupción cruzada de datos y ausencia de pruebas de restauración.

### 3.3 Control de versiones y despliegue

| **Elemento** | **Estado actual**     | **Observaciones**                      |
|:-------------|:----------------------|:---------------------------------------|
| Repositorio  | Inexistente           | No se usa Git ni control de versiones. |
| Despliegues  | Manuales por FTP/SFTP | Sin trazabilidad.                      |
| Rollback     | No disponible         | Riesgo de corrupción.                  |
| Entornos     | Producción única      | Falta staging y testing.               |
| CI/CD        | No implementado       | No hay automatización.                 |

**Impacto:**

- Despliegues arriesgados, sin validación previa.
- No hay trazabilidad de cambios ni control de errores.
- Falta total de control de calidad (QA) antes de publicar.

### 3.4 Seguridad y configuración

| **Elemento** | **Estado** | **Observaciones** |
|:---|:---|:---|
| Certificados SSL | Activos (Let's Encrypt) | Renovación automática OK. |
| HTTPS | Forzado en WP | No verificado en Laravel. |
| Debug | Activo en producción | Riesgo crítico. |
| Gestión de secretos | .env locales | Claves expuestas en servidor. |
| Permisos archivos | 755 / 644 | Sin política de restricción. |
| Firewall/WAF | No configurado | Recomendado activar. |
| 2FA Hosting | No disponible | Añadir en acceso panel. |
| Política contraseñas | No definida | Sin expiración ni complejidad. |

**Conclusión:** seguridad media-baja. Falta segmentación de servicios y control de accesos seguro.

### 3.5 Monitorización y alertas

| **Elemento** | **Estado** | **Observaciones** |
|:---|:---|:---|
| Logs servidor | Locales | Sin recolección ni análisis. |
| Logs aplicación | /storage/logs (Laravel), /log/tpv.log (Redsys), /wp-content/uploads/\*.log | Sin rotación ni centralización. |
| Alertas | Inexistentes | Sin detección de caídas o fallos transaccionales. |
| Métricas APM | No implementadas | Falta visibilidad de rendimiento. |

**Riesgo operativo:** el sistema carece de observabilidad. No se detectan errores críticos en tiempo real (pagos fallidos, validaciones, fallos en la ingestión del CSV de fábrica).

### 3.6 Backups y restauración

| **Elemento** | **Estado**     | **Observaciones**           |
|:-------------|:---------------|:----------------------------|
| Frecuencia   | Diaria         | OK.                         |
| Retención    | 7 días         | Insuficiente.               |
| Validación   | No realizada   | Riesgo alto.                |
| Ubicación    | Mismo servidor | Sin redundancia geográfica. |

**Conclusión:** backups automáticos no garantizan recuperación ante desastre. Falta plan de contingencia (DRP).

## 4. Diagnóstico resumido

| **Dimensión**        | **Nivel actual** | **Riesgo**                          |
|:---------------------|:-----------------|:------------------------------------|
| Entornos y hosting   | Bajo             | Alto                                |
| Control de versiones | Inexistente      | Alto                                |
| Seguridad            | Media-baja       | Crítico (debug, secretos expuestos) |
| Monitorización       | Nula             | Alto                                |
| Backups              | Parcial          | Medio                               |
| Gobernanza técnica   | Débil            | Alto                                |

## 5. Recomendaciones

### Corto plazo (0–3 meses)

- Desactivar debug en producción.
- Implementar Git con ramas main, staging, dev.
- Crear entorno de staging (staging.santos.es).
- Segregar bases de datos (portal de distribuidores actual en Laravel y WP).
- Aplicar cifrado y vault para secretos.

### Medio plazo (3–6 meses)

- Implementar pipeline CI/CD (GitHub Actions o Jenkins).
- Configurar firewall/WAF y revisión de permisos.
- Centralizar logs (Sentry / ELK / CloudWatch).
- Configurar alertas automáticas (TPV, ingestión del CSV de fábrica, sincronizaciones).

### Largo plazo (6–12 meses)

- Migrar a entorno escalable (AWS / Azure / DigitalOcean).
- Introducir Infrastructure as Code (Terraform / Ansible).
- Implementar DRP y auditoría anual de seguridad.

## 6. Riesgos operativos prioritarios

| **Riesgo** | **Impacto** | **Probabilidad** | **Severidad** |
|:---|:---|:---|:---|
| Pérdida de datos por fallo servidor | Muy alto | Media | Crítica |
| Acceso no autorizado (claves expuestas) | Alto | Alta | Crítica |
| Error humano en despliegue | Alto | Alta | Crítica |
| Caída de la web pública o del portal de distribuidores actual | Medio | Media | Alta |
| Fallo en la ingestión del CSV de fábrica | Medio | Alta | Alta |
| Pérdida de logs de TPV o consentimientos | Alto | Media | Alta |

## 7. Conclusión

El ecosistema actual cumple un propósito funcional, pero carece de las garantías mínimas de trazabilidad y seguridad que se esperan en un entorno corporativo.

La ausencia de entornos, control de versiones y monitorización convierte la operación en frágil y dependiente del factor humano.

La evolución hacia una infraestructura moderna y segura —basada en CI/CD, segregación de entornos, logging centralizado y gobierno técnico— debe ser la prioridad inmediata de la Fase 2.
