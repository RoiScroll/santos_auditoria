# Requisitos funcionales y reglas de negocio

## Santos — módulo Formulario de registro de mobiliario

**Proyecto:** Auditoría tecnológica Santos — Fase 2
**Módulo:** Formulario de registro de mobiliario
**Versión:** v1.0 (agnóstico, alineado con briefing proveedor DEF)
**Fecha:** 24 abr 2026

## Historial de revisiones

- **v1.0** (24 abr 2026): creación del documento a partir del detalle que residía en `FASE2_SITIO_WEB_FUNCIONAL.md` (RFWEB030). Se normaliza la nomenclatura del briefing DEF y se consolidan los requisitos del flujo de registro de mobiliario. El acceso desde la web se mantiene en el documento de web pública (RFWEB030 remite aquí).

## Introducción

El formulario de registro de mobiliario es el flujo por el que un consumidor registra su mobiliario tras la compra. Vive dentro de la web pública pero el briefing DEF §6 lo trata como módulo independiente por su complejidad y prioridad.

El documento es agnóstico a tecnologías. Describe QUÉ tiene que hacer el módulo, no CÓMO.

> **Relación con otros documentos:**
>
> - `FASE2_SITIO_WEB_FUNCIONAL.md` — RFWEB030 describe el acceso al formulario desde la web pública (sin cuenta previa, accesible desde menú, páginas de producto, email de compra, QR).
> - `FASE2_REQUISITOS_FUNCIONALES_Y_REGLAS_NEGOCIO.md` — RF030 resume el flujo a nivel transversal.
> - `FASE2_ARQUITECTURA_PROPUESTA.md` — describe el flujo diferenciado consumidor/prescriptor y el patrón HubSpot.

## 1. Contexto y estado actual

### 1.1 Problema identificado

El formulario actual tiene una tasa de finalización muy baja por motivos técnicos. El briefing DEF prioriza su rehacimiento desde cero.

**Métricas de referencia (sistema actual, periodo 19/10/2024 - 19/10/2025):**

- Registros completados: aproximadamente 80/mes sobre ~500 intentos (tasa de conversión ≈ 16 %).
- Abandono estimado: 84 %.
- Tiempo medio de registro: 3-5 minutos.

> **Nota:** las cifras de partida están pendientes de validación con los datos reales del cliente. Esther reporta cifras internas distintas a las de GA4 y Abel enviará las tablas para contrastar. Los objetivos cuantitativos concretos se delegan al proveedor (ver §3.7).

### 1.2 Fuentes de datos

- **Base de datos de referencias de fábrica (CSV de fábrica)** — origen maestro de referencias, IDs, tipologías y distribuidores. Validación de código en tiempo real contra esta fuente.
- **HubSpot CRM** — destino de los contactos y del detalle del registro para marketing y postventa.

## 2. Requisitos funcionales

### 2.1 Acceso y vías de entrada

#### RFREG001: Acceso al formulario sin cuenta previa

- **Descripción:** el formulario es accesible desde cualquier punto de la web pública (menú, página de producto, email de compra, QR del producto) sin necesidad de cuenta previa.
- **Criterios de aceptación:**
  - Entradas directas desde web pública, campañas de email y QR.
  - No requiere autenticación previa para iniciar el registro.
  - El acceso directo se documenta en `FASE2_SITIO_WEB_FUNCIONAL.md` (RFWEB030).
- **Prioridad:** alta

#### RFREG002: Dos vías de inicio

- **Descripción:** el registro puede iniciarse por dos vías equivalentes.
- **Criterios de aceptación:**
  - **Vía QR:** la lectura del QR del producto lleva directamente a la landing de registro con el código precargado.
  - **Vía formulario previo:** introducción manual de la combinación Referencia + ID para acceder a la landing de registro.
  - Validación de la combinación antes de avanzar a la landing.
- **Prioridad:** alta

### 2.2 Estructura del flujo

#### RFREG003: Formulario multipaso con progreso visible

- **Descripción:** flujo corto y claro, con máximo 2-3 pasos y barra de progreso.
- **Criterios de aceptación:**
  - Máximo 2-3 pasos (validación del código + datos personales + consentimientos).
  - Barra o indicador visual de progreso visible en todos los pasos.
  - Navegación adelante y atrás entre pasos sin perder lo introducido.
  - Diseño mobile-first: el briefing indica > 65 % de tráfico móvil.
  - Accesible con teclado y compatible con lectores de pantalla (WCAG 2.1 AA).
- **Prioridad:** alta

### 2.3 Validación en tiempo real

#### RFREG004: Validación de campos al momento

- **Descripción:** cada campo se valida en el momento, no al final del flujo.
- **Criterios de aceptación:**
  - Feedback visual inmediato (válido/no válido) en todos los campos.
  - Validación de formato antes de consultar la base de datos (email, teléfono, códigos).
  - Mensajes de error específicos y útiles; nunca un genérico del tipo "código incorrecto".
  - Sugerencias de corrección cuando proceda (p. ej. email con typo).
- **Prioridad:** alta

#### RFREG005: Validación de Referencia + ID contra la base de datos de referencias de fábrica

- **Descripción:** en cuanto el usuario introduce Referencia + ID, el sistema comprueba si existe en la base de datos de referencias de fábrica y devuelve el resultado.
- **Criterios de aceptación:**
  - Respuesta de validación en menos de **0,5 segundos** (briefing §10).
  - Mensajes diferenciados: "código no encontrado", "código ya registrado", "formato incorrecto".
  - Caché local o servidor de códigos activos para minimizar latencia.
  - Prevención de registros duplicados: si la Referencia + ID ya está marcada como "used", el formulario no permite continuar y muestra aviso.
- **Prioridad:** alta

### 2.4 Persistencia y recuperación

#### RFREG006: Guardado automático del progreso

- **Descripción:** el progreso se guarda automáticamente para que el usuario pueda retomar el registro si cierra el navegador o se interrumpe.
- **Criterios de aceptación:**
  - Guardado automático a intervalos regulares mientras el usuario completa el formulario.
  - Persistencia en cliente (p. ej. almacenamiento local del navegador) y en servidor para habilitar recuperación cruzada de dispositivo.
  - Recuperación automática al volver al formulario desde el mismo navegador.
  - Retención del estado guardado durante al menos **7 días**.
  - Idempotencia: la misma Referencia + ID no genera duplicados.
- **Prioridad:** alta

#### RFREG007: Continuación desde otro dispositivo

- **Descripción:** si el usuario dejó su email, puede recibir un enlace para continuar el registro.
- **Criterios de aceptación:**
  - Si el usuario introduce email en el primer paso y abandona, recibe recordatorio con enlace único para retomar.
  - El enlace es válido mientras dure el estado guardado (≥ 7 días) y de un solo uso.
  - Al abrir el enlace, el flujo muestra los datos ya completados y deja continuar donde quedó.
- **Prioridad:** alta

### 2.5 Recordatorios de registro incompleto

#### RFREG008: Recordatorios por email configurables

- **Descripción:** el usuario que deja email e interrumpe puede recibir recordatorios para completar el registro.
- **Criterios de aceptación:**
  - Número de recordatorios y frecuencia configurables por el administrador.
  - Plantillas de email gestionables desde el CMS, traducibles a los 5 idiomas.
  - Cada email incluye enlace único de continuación y resumen de lo completado.
  - Opción de baja de la serie de recordatorios en cada email.
- **Prioridad:** media

### 2.6 Consentimientos y privacidad

#### RFREG009: Consentimientos legales antes de completar

- **Descripción:** antes de enviar el registro, el usuario acepta los términos y la política de privacidad.
- **Criterios de aceptación:**
  - Cada aceptación queda guardada con fecha, IP y versión del texto aceptado.
  - Almacenamiento seguro de la evidencia.
  - Derecho al olvido: el sistema permite borrar todos los datos de un usuario a petición.
  - Exportación de datos del usuario a petición.
- **Prioridad:** alta

### 2.7 Atribución y marketing

#### RFREG010: Captura de parámetros UTM

- **Descripción:** el sistema captura los parámetros UTM de la URL para atribuir cada registro a la campaña de origen.
- **Criterios de aceptación:**
  - Persistencia de `utm_source`, `utm_medium`, `utm_campaign`, `utm_term`, `utm_content` por registro.
  - Captura estable si el usuario retoma el flujo desde un enlace de recordatorio.
- **Prioridad:** media

### 2.8 Integración con HubSpot

#### RFREG011: Sincronización asíncrona con HubSpot

- **Descripción:** cada registro completado crea o actualiza un contacto en HubSpot con los datos del cliente y del mobiliario. El patrón obligatorio es **formulario propio → capa lógica → API HubSpot** (sin formularios embebidos).
- **Criterios de aceptación:**
  - Creación/actualización del contacto con nombre, email, país, código de mobiliario, tipología, distribuidor, fecha, cómo conoció la marca, etc.
  - La sincronización ocurre en segundo plano. El usuario no espera a HubSpot.
  - Reintentos automáticos con retroceso (backoff) ante fallos transitorios.
  - Si la sincronización sigue fallando, queda registrada como error y es visible en el panel admin.
  - **Un fallo en HubSpot nunca bloquea al usuario ni impide completar el registro.**
  - Mapeo de propiedades normalizado (nombres canónicos `p_*` definidos en el anexo HubSpot).
- **Prioridad:** alta

### 2.9 Efecto en la base de datos de referencias

#### RFREG012: Marcado automático como "used"

- **Descripción:** al completar el registro, la Referencia queda marcada automáticamente como "used" en la base de datos de referencias de fábrica.
- **Criterios de aceptación:**
  - Actualización de estado en la BD de referencias de fábrica.
  - Registro de la marca con timestamp.
- **Prioridad:** alta

### 2.10 Trazabilidad y panel administrativo

#### RFREG013: Registro de cada intento

- **Descripción:** cada intento de registro queda registrado, sea completado o no.
- **Criterios de aceptación:**
  - Logging de eventos: inicio, paso alcanzado, validación correcta/incorrecta, abandono, completación, error.
  - Datos de sesión por intento: IP, user agent, UTMs, idioma, timestamp por paso.
  - Logging de errores de validación y de sincronización.
- **Prioridad:** alta

#### RFREG014: Panel administrativo del formulario

- **Descripción:** el equipo Santos puede consultar el estado del módulo y resolver incidencias.
- **Criterios de aceptación:**
  - Métricas: registros iniciados, completados, tasa de conversión por paso, abandono por paso, tiempo medio por paso, errores más comunes, registros por día/semana/mes.
  - Estado de sincronizaciones HubSpot (completadas, pendientes, fallidas) con capacidad de reintento manual.
  - Comprobación manual de si una combinación Referencia + ID existe en la base de datos de referencias de fábrica.
  - Descarga del listado de distribuidores de fábrica.
  - Marcado manual de referencias como "used" o "no used".
  - Exportación de datos en formatos estándar.
- **Prioridad:** alta

### 2.11 Idiomas y disponibilidad

#### RFREG015: Formulario en los 5 idiomas

- **Descripción:** el formulario está disponible en los 5 idiomas soportados.
- **Criterios de aceptación:**
  - Idiomas: español, inglés, francés, holandés y portugués.
  - Detección del idioma del navegador y posibilidad de cambio manual.
  - Plantillas de email de recordatorio traducidas.
  - Mensajes de error y consentimientos traducidos.
- **Prioridad:** alta

## 3. Reglas de negocio

### 3.1 Reglas de rendimiento

#### RNREG001: Tiempo de respuesta de validación

- **Regla:** la validación de Referencia + ID contra la base de datos de referencias de fábrica responde en menos de 0,5 s (briefing §10).
- **Prioridad:** alta

#### RNREG002: Rendimiento del flujo en móvil

- **Regla:** tiempo de carga inicial del formulario < 3 s en móvil con 4G.
- **Prioridad:** alta

### 3.2 Reglas de experiencia

#### RNREG003: Sin cuenta previa

- **Regla:** el registro se puede iniciar y completar sin crear cuenta.
- **Prioridad:** alta

#### RNREG004: Retención del progreso

- **Regla:** el estado guardado del registro se mantiene durante al menos 7 días.
- **Prioridad:** alta

#### RNREG005: Recordatorios configurables

- **Regla:** número de recordatorios por email y frecuencia son configurables por el administrador.
- **Prioridad:** media

### 3.3 Reglas de integración

#### RNREG006: HubSpot no bloqueante

- **Regla:** un fallo en la sincronización con HubSpot nunca impide al usuario completar el registro. Los fallos quedan registrados y son visibles en el panel admin.
- **Prioridad:** alta

#### RNREG007: Patrón de formularios

- **Regla:** el formulario no usa formularios embebidos de HubSpot. Se implementa como formulario propio con una capa lógica que invoca la API de HubSpot.
- **Prioridad:** alta

### 3.4 Reglas de privacidad

#### RNREG008: Consentimientos trazables

- **Regla:** cada aceptación de términos y política se guarda con fecha, IP y versión del texto. El sistema permite borrar todos los datos de un usuario a petición (derecho al olvido) y exportar sus datos.
- **Prioridad:** alta

#### RNREG009: RGPD

- **Regla:** cumplimiento de RGPD: consentimiento explícito, minimización, retención documentada, gestión de derechos.
- **Prioridad:** alta

### 3.5 Reglas de accesibilidad y seguridad

#### RNREG010: Accesibilidad

- **Regla:** el formulario cumple WCAG 2.1 nivel AA. Navegación por teclado y compatibilidad con lectores de pantalla.
- **Prioridad:** alta

#### RNREG011: Protección frente a ataques

- **Regla:** protección frente a inyección SQL, XSS y CSRF; sanitización de entradas y rate limiting para prevenir abuso.
- **Prioridad:** alta

### 3.6 Reglas de idiomas

#### RNREG012: Soporte multiidioma

- **Regla:** el formulario, sus mensajes de error y sus emails se entregan en los 5 idiomas soportados (español, inglés, francés, holandés, portugués).
- **Prioridad:** alta

### 3.7 Objetivos de negocio del rediseño

El rediseño del formulario persigue tres objetivos cualitativos, derivados del diagnóstico del briefing DEF §6 ("el formulario actual tiene una tasa de finalización muy baja") y de la revisión con el cliente (16/12/2025):

- **Aumentar** la tasa de finalización del registro.
- **Reducir** el abandono, especialmente por paso.
- **Acortar** el tiempo medio de registro.

#### RNREG013: Propuesta de umbrales cuantitativos por el proveedor

- **Regla:** el proveedor debe proponer umbrales cuantitativos a 3 y 6 meses post-lanzamiento para (a) tasa de finalización, (b) abandono por paso y (c) tiempo medio de registro, soportados por un dato base validado con GA4.
- **Estado de partida:** los datos del sistema actual están en contraste con las cifras internas del cliente (Esther). Abel enviará las tablas de GA4 para consolidar la línea base. Hasta ese cierre, los umbrales cuantitativos se gestionan internamente y no forman parte del contrato.
- **Medición:** panel administrativo del formulario (RFREG014) + GA4.
- **Prioridad:** alta

## 4. Priorización

### Prioridad alta (crítico, debe cumplirse)

**Requisitos funcionales:** RFREG001-RFREG007, RFREG009, RFREG011-RFREG015.

**Reglas de negocio:** RNREG001-RNREG004, RNREG006-RNREG012.

### Prioridad media (importante, recomendado)

**Requisitos funcionales:** RFREG008, RFREG010.

**Reglas de negocio:** RNREG005.

## 5. Dependencias con otros módulos

- **Base de datos de referencias de fábrica** (ver `FASE2_REQUISITOS_FUNCIONALES_Y_REGLAS_NEGOCIO.md` §3.11): la validación de Referencia + ID depende de la ingestión diaria del CSV de fábrica.
- **HubSpot CRM** (ver `FASE2_REQUISITOS_FUNCIONALES_Y_REGLAS_NEGOCIO.md` §3.8): la sincronización de contactos es asíncrona y no bloqueante.
- **Web pública** (ver `FASE2_SITIO_WEB_FUNCIONAL.md` RFWEB030): punto de entrada del formulario.
- **Arquitectura** (ver `FASE2_ARQUITECTURA_PROPUESTA.md`): el flujo de consumidor y el patrón HubSpot están descritos en la propuesta de arquitectura.
