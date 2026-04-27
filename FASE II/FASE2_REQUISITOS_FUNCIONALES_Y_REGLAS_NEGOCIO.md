# Requisitos funcionales y reglas de negocio (consolidado)

## Plataforma Santos — Fase 2

**Proyecto:** auditoría tecnológica Santos — Fase 2
**Versión:** v2.2 (agnóstico, alineado con briefing proveedor DEF)
**Fecha:** 24 abr 2026

## Historial de revisiones

- **v2.0** (22 oct 2025): versión inicial entregada al cliente.
- **v2.1** (23 abr 2026): incorporación del feedback de la reunión 16/12/2025 y de las notas AAP por módulo.
- **v2.2** (24 abr 2026): alineación con el briefing oficial DEF del cliente. El briefing prevalece sobre las notas AAP anteriores cuando hay conflicto. Cambios consolidados:
  - **Alcance**: se reconocen las cuatro partes de la plataforma (web pública, formulario de registro de mobiliario, Área profesional con programa de fidelización, Área distribuidor) y los siete roles descritos por el briefing.
  - **Principio de permisos**: usuario global con permisos granulares por punto de la aplicación.
  - **Idiomas**: 5 idiomas (español, inglés, francés, holandés y portugués). Se restaura el holandés respecto a la nota AAP.
  - **Patrón HubSpot**: formularios propios → capa lógica → API HubSpot. Un fallo en la sincronización nunca bloquea al usuario.
  - **SLA**: 99,9 % de uptime, carga < 3 s en móvil con 4G, validación de código < 0,5 s.
  - **Operaciones**: tres entornos separados (desarrollo, preproducción y producción), backups diarios con retención ≥ 30 días, Git desde el día 1 y repositorio propiedad de Santos.
  - **Programa de fidelización**: cuatro niveles (Bronce, Plata, Oro, Diamante), umbrales por zona, 500 puntos de bienvenida, media de 4.800 puntos por cocina, canje solo en Diamante y baja de nivel tras 1 año sin registrar.
  - **Migración**: sin cortes de servicio, con redirecciones 301 completas.
  - **Mantenimiento y diseño**: mantenimiento del WordPress actual como partida diferenciada; rediseño visual fuera de alcance, sustituible sin tocar lógica de negocio.

## Introducción

Requisitos funcionales y reglas de negocio de la plataforma Santos. Documento agnóstico a tecnologías. Describe QUÉ tiene que hacer el sistema, no CÓMO.

> **Nota:** este documento consolida requisitos transversales. Los requisitos por módulo están en `FASE2_DISTRIBUIDORES_FUNCIONAL.md`, `FASE2_PRESCRIPCION_FUNCIONAL.md`, `FASE2_SITIO_WEB_FUNCIONAL.md` y `FASE2_REGISTRO_MOBILIARIO_FUNCIONAL.md`, y la arquitectura general en `FASE2_ARQUITECTURA_PROPUESTA.md`.

## 1. Contexto y estado actual

### 1.0 Alcance y roles

La plataforma se compone de cuatro partes, todas sobre una misma base de autenticación, gestión de usuarios e integraciones:

1. **Web pública** — sitio corporativo (catálogo, contenido editorial, campañas, acceso al Área profesional y al Área distribuidor).
2. **Formulario de registro de mobiliario** — flujo por el que un consumidor registra su mobiliario tras la compra. Vive dentro de la web pública y se detalla por separado por su prioridad.
3. **Área profesional** — espacio privado para arquitectos, interioristas y diseñadores. Incluye el **Programa de fidelización** por niveles y recompensas.
4. **Área distribuidor** — área privada para distribuidores con documentación, referencias registradas, ampliaciones de garantía y referencias registradas por profesionales.

El modelo de permisos es **un usuario global con permisos granulares** por punto de la aplicación (web pública, Área distribuidor, Área profesional, panel admin, etc.). Un mismo individuo puede acumular capacidades según su relación con Santos. Los siete roles definidos son:

| Rol | Descripción |
|---|---|
| Administrador Santos | Control total de la plataforma. |
| Empleado Santos | Perfil operativo interno con acceso a visualización y descarga de contenidos del Área distribuidor. Sin permisos de gestión. |
| Empleado Santos con permisos | Perfil operativo interno con vista restringida. Ve los distribuidores asignados: ficha, actividad (garantías, puntos, canjes) y archivos. No gestiona usuarios ni configuración. No ve distribuidores de otros compañeros. |
| Distribuidor | Accede a su espacio privado. Ve sus referencias, referencias con ampliación de garantía, archivos autorizados y referencias registradas por sus prescriptores. |
| Profesional | Arquitecto, interiorista o diseñador registrado en el Área profesional sin haber prescrito. Accede a contenido exclusivo. |
| Prescriptor | Profesional que ha registrado al menos una referencia prescrita. Entra en el Programa de fidelización con nivel Bronce. |
| Usuario final (consumidor) | Persona que accede a la web pública para registrar su mobiliario. No necesita cuenta previa. |

### 1.1 Situación actual

**Métricas de tráfico (período 19/10/2024 - 19/10/2025):**

- Sesiones totales: 105.461 (22.484 bots - 21,3 %) *(filtrado de bots pendiente de definir; ver nota abajo)*
- Usuarios únicos: 76.496
- Páginas por sesión: 1,98
- **Tasa de rebote: 16,8 %** *pendiente de validación — el cliente (Esther) maneja un dato interno del orden del 42 %. Abel enviará tablas de GA para contrastar.*
- Tráfico móvil: 65,8 %
- Usuarios nuevos: 80,1 % (baja retención)

> **Filtrado de bots (rev. 16/12/2025):** el cliente señala que los bots desvirtúan la analítica. El proveedor debe definir e implementar una política explícita de filtrado (listas conocidas, heurísticas, filtros GA4), documentando el impacto del filtro para no introducir sesgos.

**Canales principales:**

- Display: 166.077 usuarios
- Organic Search: 165.676 usuarios
- Paid Social: 99.468 usuarios
- Paid Search: 82.073 usuarios

**Funcionalidades existentes:**

- Contenido público: páginas corporativas, colecciones, catálogo
- Soporte multiidioma: 5 idiomas
- Formularios integrados con HubSpot
- Analítica: Google Analytics 4 + Microsoft Clarity

**Problemas identificados:**

- Solo entorno de producción (sin staging/desarrollo)
- Sin control de versiones
- Despliegues manuales
- Vulnerabilidades de seguridad
- Rendimiento no optimizado
- Arquitectura monolítica acoplada

## 2. Requisitos funcionales

### 2.1 Gestión de contenido

#### RF001: Sistema de gestión de contenido (CMS)

- **Descripción:** CMS para gestionar contenido público sin conocimientos técnicos
- **Incluye:**

  - Páginas corporativas estáticas y dinámicas
  - Colecciones de productos
  - Catálogo de productos con filtros y búsqueda
  - Contenido de blog/noticias (si aplica)

- **Criterios de aceptación:**

  - Interfaz de administración intuitiva para usuarios no técnicos
  - Editor WYSIWYG o similar
  - Gestión de medios (imágenes, videos, documentos)
  - Versionado de contenido
  - Borrador/publicación programada

- **Prioridad:** alta

#### RF002: Soporte multiidioma

- **Descripción:** gestión y publicación de contenido en los 5 idiomas del briefing.
- **Criterios de aceptación:**

  - Interfaz de administración multiidioma.
  - Traducción de cada pieza de contenido desde el CMS de forma independiente por idioma.
  - URLs localizadas por idioma: `/es/`, `/en/`, `/fr/`, `/nl/`, `/pt/`.
  - Detección automática del idioma del navegador del usuario.
  - Cambio manual de idioma.
  - Idiomas soportados: español, inglés, francés, holandés y portugués.

- **Prioridad:** alta

#### RF003: Migración de contenido existente

- **Descripción:** Migración gradual del contenido existente sin pérdida de datos
- **Criterios de aceptación:**

  - Herramientas o procesos para migración
  - Migración página por página o por lotes
  - Validación de integridad de datos migrados
  - Mapeo de relaciones entre contenido (categorías, tags, etc.)
  - Preservación de metadatos y SEO

- **Prioridad:** alta

#### RF004: Gestión de medios y assets

- **Descripción:** Gestión de archivos multimedia
- **Criterios de aceptación:**

  - Biblioteca de medios con búsqueda y filtros
  - Optimización automática de imágenes
  - Soporte para múltiples formatos (imágenes, videos, PDFs)
  - Generación de thumbnails y variantes de tamaño
  - CDN o almacenamiento optimizado para assets

- **Prioridad:** alta

### 2.2 Frontend y experiencia de usuario

#### RF005: Frontend con renderizado optimizado

- **Descripción:** El frontend debe implementar estrategias de renderizado que optimicen rendimiento y SEO
- **Criterios de aceptación:**

  - Renderizado del lado del servidor (SSR) para contenido dinámico
  - Generación estática (SSG) para páginas que no cambian frecuentemente
  - Regeneración incremental para contenido que cambia periódicamente
  - Pre-renderizado de páginas críticas
  - Hidratación eficiente en el cliente

- **Prioridad:** alta

#### RF006: Diseño responsive y optimización móvil

- **Descripción:** Está completamente optimizado para dispositivos móviles
- **Criterios de aceptación:**

  - Diseño responsive que se adapte a todos los tamaños de pantalla
  - Optimización específica para móviles (65,8 % del tráfico)
  - Touch-friendly (botones y elementos interactivos)
  - Imágenes adaptativas según dispositivo
  - Navegación móvil intuitiva
  - Tiempos de carga optimizados en conexiones móviles

- **Prioridad:** alta

#### RF007: Personalización de contenido por segmento

- **Descripción:** Permite mostrar contenido personalizado según segmento de usuario
- **Criterios de aceptación:**

  - Definición de segmentos de usuarios (geografía, comportamiento, origen, etc.)
  - Reglas de personalización configurables desde CMS
  - Personalización de contenido, CTAs, y ofertas
  - Tracking de comportamiento para segmentación
  - Fallback a contenido por defecto

- **Prioridad:** media

#### RF008: A/B testing y optimización

- **Descripción:** Permite realizar pruebas A/B para optimizar conversión
- **Criterios de aceptación:**

  - Configuración de variantes desde CMS o panel de control
  - Distribución de tráfico entre variantes
  - Tracking de métricas de conversión por variante
  - Análisis estadístico de resultados
  - Activación automática de variante ganadora

- **Prioridad:** media

#### RF009: Búsqueda y navegación

- **Descripción:** Proporciona búsqueda y navegación eficiente
- **Criterios de aceptación:**

  - Búsqueda en tiempo real con autocompletado
  - Filtros avanzados para catálogo/colecciones
  - Navegación por categorías y taxonomías
  - Breadcrumbs
  - Sitemap XML para SEO

- **Prioridad:** alta

### 2.3 API y arquitectura

#### RF010: Separación de responsabilidades

- **Descripción:** Arquitectura flexible que separe gestión de contenido, presentación y lógica de negocio
- **Criterios de aceptación:**

  - Separación entre gestión de contenido y presentación
  - Escalabilidad independiente de componentes
  - Facilidad para integrar con sistemas externos
  - Flexibilidad para futuras expansiones
  - El proveedor propone la arquitectura más adecuada

- **Prioridad:** alta
- **Nota:** El proveedor justifica su elección arquitectónica (monolítica, desacoplada, híbrida, etc.)

#### RF011: API o interfaz de integración

- **Descripción:** Interfaz para acceder a datos y funcionalidades para integraciones futuras
- **Criterios de aceptación:**

  - Interfaz documentada para acceso a datos
  - Soporte para integraciones con sistemas externos
  - Paginación y filtrado
  - Autenticación y autorización para accesos protegidos
  - Rate limiting
  - Documentación clara
  - El proveedor propone el tipo de interfaz (API REST, GraphQL, webhooks, etc.)

- **Prioridad:** alta
- **Nota:** El proveedor justifica su elección técnica

#### RF012: API gateway y gestión de tráfico

- **Descripción:** Incluye API Gateway para gestión centralizada de APIs
- **Criterios de aceptación:**

  - Rate limiting configurable
  - Throttling
  - Autenticación centralizada
  - Logging y monitoreo de requests
  - Caché de respuestas
  - Transformación de requests/responses

- **Prioridad:** media

### 2.4 Integraciones

#### RF013: Integración con HubSpot

- **Descripción:** HubSpot es el CRM central de Santos. La plataforma integra todos los puntos de captura (web pública, registro de mobiliario y registro de prescripción) con HubSpot.
- **Criterios de aceptación:**

  - Formularios propios de la plataforma (no embebidos de HubSpot): formulario → capa lógica → API HubSpot.
  - Sincronización en segundo plano con reintentos automáticos y logging de errores visible en el panel de administración.
  - Un fallo en la sincronización con HubSpot nunca impide al usuario completar un registro.
  - Sincronización bidireccional: HubSpot puede enviar eventos de vuelta para desencadenar acciones en la plataforma.
  - Tracking de eventos y conversiones con consentimiento de cookies según la normativa europea.

- **Prioridad:** alta

#### RF014: Integración futura con fábrica para consulta de pedidos

- **Descripción:** la arquitectura debe dejar preparada una integración futura con fábrica para que los distribuidores puedan consultar información de sus pedidos desde el Área distribuidor. El mecanismo concreto (otro CSV sobre FTP, API, o lo que fábrica pueda ofrecer en ese momento) se definirá cuando esta extensión se aborde.
- **Criterios de aceptación:**

  - Arquitectura con adaptador dedicado y separación clara de responsabilidades para esta integración.
  - Capacidad de sincronización programada o bajo demanda según proponga el proveedor.
  - Manejo de errores, reintentos y logging estructurado.

- **Prioridad:** media (futurible)

#### RF015: Integración con herramientas de analítica

- **Descripción:** herramientas de analítica en la web pública con respeto al consentimiento de cookies.
- **Criterios de aceptación:**

  - Google Analytics 4 (GA4) integrado.
  - Microsoft Clarity integrado.
  - Ambas integraciones condicionadas al consentimiento de cookies del usuario.
  - Tracking de eventos personalizados.
  - Configuración desde panel de control.

- **Prioridad:** alta

### 2.5 Autenticación y autorización

#### RF016: Servicio de autenticación

- **Descripción:** Incluye servicio de autenticación para usuarios registrados (si aplica)
- **Criterios de aceptación:**

  - Autenticación mediante tokens (JWT) o OAuth
  - Gestión de sesiones
  - Recuperación de contraseña
  - Roles y permisos
  - Integración con SSO (opcional, futuro)

- **Prioridad:** media

### 2.6 SEO y visibilidad

#### RF017: Optimización SEO avanzada

- **Descripción:** Implementa optimizaciones SEO avanzadas
- **Criterios de aceptación:**

  - Optimización de Core Web Vitals
  - Meta tags configurables por página
  - URLs amigables y configurables
  - Sitemap XML dinámico
  - Robots.txt configurable
  - Schema markup (JSON-LD) para datos estructurados
  - Open Graph y Twitter Cards
  - Canonical URLs
  - Optimización de imágenes (alt text, lazy loading)

- **Prioridad:** alta

#### RF018: Redirecciones y mantenimiento de urls

- **Descripción:** Permite gestión de redirecciones y mantener URLs existentes
- **Criterios de aceptación:**

  - Redirecciones 301 configurables desde CMS
  - Mantenimiento de estructura de URLs existente
  - Redirecciones automáticas para contenido migrado
  - Gestión de URLs canónicas
  - Prevención de contenido duplicado

- **Prioridad:** alta

### 2.7 Infraestructura y devops

#### RF019: Entornos separados

- **Descripción:** tres entornos separados: desarrollo, preproducción y producción.
- **Criterios de aceptación:**

  - Entorno de desarrollo, entorno de preproducción (idéntico a producción) y entorno de producción.
  - Cada entorno con su propia base de datos.
  - Configuración independiente por entorno.
  - Rama principal con despliegue automático a preproducción; pase a producción con aprobación manual.

- **Prioridad:** alta

#### RF020: Control de versiones

- **Descripción:** todo el código en Git desde el día 1, con repositorio propiedad de Santos.
- **Criterios de aceptación:**

  - Repositorio de código fuente en Git desde el primer día.
  - Santos es propietario del repositorio y tiene acceso completo en todo momento.
  - Historial de cambios, estrategia de ramas definida, revisión de código y documentación de versiones.

- **Prioridad:** alta

#### RF021: CI/CD automatizado

- **Descripción:** Implementa CI/CD para despliegues automatizados
- **Criterios de aceptación:**

  - Pipeline de integración continua
  - Tests automatizados (unitarios, integración, E2E)
  - Despliegue automático a staging
  - Despliegue a producción con aprobación
  - Rollback automático en caso de fallo
  - Notificaciones de estado de despliegue

- **Prioridad:** alta

#### RF022: CDN y estrategia de caché

- **Descripción:** Implementa CDN y estrategia de caché multicapa
- **Criterios de aceptación:**

  - CDN para assets estáticos (imágenes, CSS, JS)
  - Caché en edge/CDN
  - Caché en la aplicación
  - Caché de sesiones
  - Invalidación de caché cuando se actualiza contenido
  - Estrategia de caché para contenido estático y dinámico

- **Prioridad:** alta

#### RF023: Observabilidad y monitoreo

- **Descripción:** Tiene observabilidad completa
- **Criterios de aceptación:**

  - Logs centralizados y estructurados
  - Sistema de alertas configurable
  - Monitoreo de rendimiento (APM)
  - Monitoreo de uptime
  - Dashboards de métricas
  - Alertas proactivas ante problemas

- **Prioridad:** media

### 2.8 Seguridad

#### RF024: Hardening de seguridad

- **Descripción:** medidas de seguridad exigidas por el briefing.
- **Criterios de aceptación:**

  - Ninguna contraseña, clave de API o credencial en el código fuente ni en el repositorio.
  - HTTPS obligatorio en todo el tráfico.
  - Desactivación de modo debug en producción.
  - Protección frente a inyección SQL, XSS, CSRF y ataques web comunes.
  - Headers de seguridad (CSP, HSTS, etc.), validación y sanitización de inputs.
  - Rate limiting y protección DDoS.
  - Auditoría de seguridad.

- **Prioridad:** alta

#### RF025: Backup y recuperación

- **Descripción:** estrategia de backup y recuperación conforme al briefing.
- **Criterios de aceptación:**

  - Copias de seguridad automáticas diarias.
  - Retención mínima de 30 días.
  - Backups de base de datos y archivos.
  - Proceso de restauración documentado y probado.
  - Backup antes de despliegues importantes.

- **Prioridad:** alta

### 2.9 Inteligencia y automatización (largo plazo)

#### RF026: Chatbot/ia para atención

- **Descripción:** Permite implementar chatbot o asistente IA para atención al cliente
- **Criterios de aceptación:**

  - Integración con chatbot/IA
  - Respuestas contextuales
  - Escalamiento a humano cuando sea necesario
  - Integración con sistema de tickets (opcional)

- **Prioridad:** baja (largo plazo)

#### RF027: Sistema de recomendaciones

- **Descripción:** Permite implementar sistema de recomendaciones personalizadas
- **Criterios de aceptación:**

  - Algoritmo de recomendaciones basado en comportamiento
  - Personalización de productos/contenido
  - Tracking de efectividad de recomendaciones

- **Prioridad:** baja (largo plazo)

#### RF028: Automatización de marketing

- **Descripción:** Permite automatización de flujos de marketing
- **Criterios de aceptación:**

  - Flujos de email marketing
  - Segmentación automática
  - Triggers basados en comportamiento
  - Integración con herramientas de marketing

- **Prioridad:** baja (largo plazo)

### 2.10 Registro de mobiliario

#### RF029: Flujo de registro de mobiliario

- **Descripción:** flujo por el que un consumidor registra su mobiliario tras la compra. Vive dentro de la web pública.
- **Criterios de aceptación:**

  - Dos vías de entrada: lectura de **QR** (acceso directo a la landing de registro) o **ID + Referencia** (formulario previo).
  - Máximo 2-3 pasos con barra de progreso visible.
  - Validación en el momento por cada campo, con mensajes de error útiles.
  - Validación de Referencia + ID contra la base de datos de referencias de fábrica en menos de 0,5 s.
  - Guardado automático del progreso y retomable durante ≥ 7 días.
  - Recordatorios por email si el registro queda incompleto; número y frecuencia configurables.
  - Consentimientos legales guardados con fecha, IP y versión del texto.
  - Atribución UTM a nivel de registro.
  - Sincronización con HubSpot en segundo plano con reintentos; un fallo no impide completar el registro.
  - Al completar el registro, la referencia se marca automáticamente como "used" en la base de datos de referencias de fábrica.
  - Funciona en los 5 idiomas.
  - El administrador puede comprobar si una Referencia + ID está en el sistema, descargar el listado de distribuidores de fábrica y marcar manualmente referencias como "used" o "no used".

- **Prioridad:** alta

### 2.11 Área distribuidor

#### RF030: Acceso, gestión y puntos del distribuidor

- **Descripción:** área privada de distribuidores con documentación, referencias, ampliaciones de garantía y seguimiento de prescripción.
- **Criterios de aceptación:**

  - Login con usuario y contraseña, recuperación por email (enlace válido una sola vez) y alta por enlace de invitación generado por el administrador.
  - Timeout de sesión configurable por inactividad.
  - Cambio de contraseña periódico obligatorio (al menos cada 6 meses).
  - Cada distribuidor vinculado a un código de fábrica que referencia sus registros.
  - Distribuidores asignables a empleados responsables.
  - Biblioteca de archivos por categorías y subcategorías (PDF, imágenes, vídeos, presentaciones, ZIP) con restricción por rol o distribuidores específicos, previsualización de PDF e imágenes y descarga individual o en ZIP.
  - Nombre, descripción y metadatos de los archivos traducibles a los 5 idiomas.
  - Archivos con condiciones de uso requieren aceptación previa, registrada con fecha.
  - Vista del distribuidor: sus referencias, referencias con ampliación de garantía, archivos autorizados y referencias registradas por sus prescriptores.
  - Sistema de puntos por prescripción: el distribuidor ve saldo y historial del mobiliario prescrito por sus prescriptores. Recompensa anual prevista por puntos acumulados.
  - Sección de prescriptores: explicación del programa, buscador de referencias con prescriptor asociado, materiales de apoyo y consulta de registros de prescripción de su red.
  - Vista restringida del rol "Empleado Santos con permisos": únicamente sus distribuidores asignados (ficha, actividad de garantías, puntos y canjes, y archivos).
  - Panel de administración con registros recientes, garantías, errores de sincronización HubSpot pendientes y gestión de usuarios, archivos, recompensas y canjes.
  - Emails automáticos en el idioma del distribuidor: bienvenida y activación, recordatorio de cambio de contraseña, confirmación de garantía registrada, confirmación de canje aprobado y aviso al administrador de canjes pendientes.

- **Prioridad:** alta

### 2.12 Área profesional y programa de fidelización

#### RF031: Área profesional y programa de fidelización

- **Descripción:** espacio privado para arquitectos, interioristas y diseñadores. El Área profesional tiene un nivel abierto (Profesional) y un nivel privado (Área de prescriptores) que activa el Programa de fidelización con la primera referencia prescrita.
- **Criterios de aceptación:**

  - Registro del Profesional con datos (nombre, empresa, CIF/NIF, sector, país, ciudad, distribuidor Santos con el que trabaja).
  - Al registrar la primera referencia prescrita, el Profesional pasa a Prescriptor y entra en nivel Bronce. Un único usuario, sin doble registro.
  - Registro de referencias prescritas con **prefijo `P-`** (ejemplo: `P-22-4/25` vs `22-4/25` del consumidor). La `P` se coloca por programación.
  - Validación previa contra la base de datos de referencias de fábrica: la combinación Referencia + ID existe y no está registrada.
  - Al completar un registro de prescripción: los puntos se suman al saldo del prescriptor, el estado de la referencia pasa a "prescrita" y los puntos se suman también al saldo del distribuidor asociado.
  - Dashboard del prescriptor: total de registros, puntos acumulados y nivel actual, puntos hasta el siguiente nivel, último registro validado y recompensa más próxima.
  - Historial de registros con filtros por fecha, distribuidor, estado y referencia; buscador; exportación a PDF y Excel.
  - Recompensas y canje: panel con recompensas disponibles según nivel. Canje en un clic con confirmación modal. Historial de canjes consultable.
  - Integración con HubSpot: cada registro crea o actualiza el contacto con propiedades del programa (referencia, identificador, distribuidor, código de distribuidor, puntos del registro, tipología, fecha de compra, fecha de registro y puntos totales). Nivel y puntos totales se actualizan en HubSpot con cada registro o canje.
  - FAQs editables desde el CMS.
  - Disponible en los 5 idiomas.

- **Prioridad:** alta

#### RF032: Gestión de profesionales existentes

- **Descripción:** en el lanzamiento, el sistema da soporte a tres situaciones de profesionales ya existentes en la base de datos de Santos.
- **Criterios de aceptación:**

  - Profesionales ya identificados como prescriptores en la base de datos de Santos: email con invitación para completar perfil y registrar una referencia, accediendo al Programa de fidelización.
  - Profesionales registrados sin identificar como prescriptores: invitación por email para completar el perfil.
  - Profesionales presentes en HubSpot pero no registrados en el área: campaña de captación diferenciada.

- **Prioridad:** alta

### 2.13 Accesibilidad y privacidad

#### RF033: Accesibilidad

- **Descripción:** cumplimiento de accesibilidad en la web pública.
- **Criterios de aceptación:**

  - WCAG 2.1 nivel AA en la web pública.
  - Formularios navegables por teclado y compatibles con lectores de pantalla.

- **Prioridad:** alta

#### RF034: Privacidad (RGPD)

- **Descripción:** cumplimiento de RGPD para usuarios y contactos.
- **Criterios de aceptación:**

  - Consentimientos guardados con fecha, IP y versión del texto.
  - Derecho al olvido: borrado total de datos de un usuario a petición.
  - Derecho de exportación de datos del usuario.
  - Borrado automático configurable de datos pasado un periodo definido.
  - Gestor de cookies conforme a la normativa europea.

- **Prioridad:** alta

## 3. Reglas de negocio

### 3.1 Reglas de rendimiento

#### RN001: Tiempo de carga

- **Regla:** la web pública carga en menos de 3 segundos en móvil con conexión 4G.
- **Medición:** tiempo hasta carga completa (FCP, LCP) en dispositivos móviles con 4G simulado.
- **Prioridad:** alta

#### RN002: Core web vitals

- **Regla:** cumplimiento de Core Web Vitals de Google:

  - LCP (Largest Contentful Paint): < 2,5 segundos.
  - FID (First Input Delay): < 100 milisegundos.
  - CLS (Cumulative Layout Shift): < 0,1.

- **Medición:** Google PageSpeed Insights, Search Console.
- **Prioridad:** alta

#### RN003: Lighthouse score

- **Regla:** Lighthouse Score mayor a 90 en todas las categorías (Performance, Accessibility, Best Practices, SEO).
- **Medición:** Google Lighthouse.
- **Prioridad:** alta

#### RN004: Uptime y disponibilidad

- **Regla:** uptime mayor al 99,9 % (menos de 45 minutos de caída al mes).
- **Medición:** monitoreo continuo.
- **Prioridad:** alta

#### RN004b: Validación de código

- **Regla:** la validación de Referencia + ID (formulario de registro de mobiliario y registro de prescripción) responde en menos de 0,5 segundos.
- **Medición:** tiempo de respuesta p95 del endpoint de validación.
- **Prioridad:** alta

### 3.2 Reglas de experiencia de usuario

#### RN005: Páginas por sesión

- **Regla:** Promedio de páginas por sesión mayor a 3,0 (objetivo: 3,5+)
- **Estado actual:** 1,98 páginas/sesión
- **Mejora esperada:** +76 % (de 1,98 a 3,5+)
- **Medición:** Google Analytics 4
- **Prioridad:** alta

#### RN006: Tasa de rebote

- **Regla:** Tasa de rebote menor al 10 %
- **Estado actual:** 16,8 % *pendiente de validación con datos internos del cliente (~42 % según Esther, rev. 16/12/2025)*
- **Reducción esperada:** -40 % (de 16,8 % a < 10 %) — *provisional hasta validar el estado actual real*
- **Medición:** Google Analytics 4
- **Prioridad:** alta

#### RN007: Retención de usuarios

- **Regla:** Porcentaje de usuarios recurrentes mayor al 30 %
- **Estado actual:** 19,9 % usuarios recurrentes
- **Mejora esperada:** +51 % (de 19,9 % a 30 %+)
- **Medición:** Google Analytics 4
- **Prioridad:** alta

#### RN008: Conversión de formularios

- **Regla:** Tasa de conversión de formularios mejora en al menos 20 % respecto al estado actual
- **Medición:** HubSpot + Google Analytics
- **Prioridad:** media

### 3.3 Reglas operativas

#### RN009: Tiempo de despliegue

- **Regla:** Tiempo de despliegue desde commit hasta producción menor a 15 minutos
- **Incluye:** Build, tests, despliegue
- **Prioridad:** media

#### RN010: Tiempo de recuperación (MTTR)

- **Regla:** Tiempo medio de recuperación (MTTR) ante un incidente menor a 1 hora
- **Incluye:** Detección, diagnóstico, resolución
- **Prioridad:** media

#### RN011: Incidentes críticos

- **Regla:** Número de incidentes críticos menor a 2 por año
- **Definición:** Incidente crítico = downtime > 15 min o pérdida de datos
- **Prioridad:** media

### 3.4 Reglas de migración

#### RN012: Migración sin pérdida de SEO

- **Regla:** Migración sin pérdida de posicionamiento SEO
- **Requisitos:**

  - Redirecciones 301 para todas las URLs existentes
  - Mantenimiento de estructura de URLs existente
  - Implementación de schema markup
  - Preservación de meta tags y contenido SEO
  - Sitemap actualizado

- **Prioridad:** alta

#### RN013: Migración sin downtime

- **Regla:** Migración sin downtime significativo para usuarios
- **Requisitos:**

  - Migración gradual (Strangler Pattern o similar)
  - Plan de rollback disponible y probado
  - Ventanas de mantenimiento mínimas (< 1 hora si es necesario)
  - Comunicación proactiva a usuarios si hay mantenimiento

- **Prioridad:** alta

#### RN014: Feature parity

- **Regla:** El nuevo sistema mantiene todas las funcionalidades del sistema actual
- **Requisitos:**

  - Inventario completo de funcionalidades actuales
  - Testing exhaustivo de feature parity
  - Documentación de diferencias (si las hay)
  - Plan de migración de funcionalidades faltantes

- **Prioridad:** alta

#### RN015: Migración de contenido sin pérdida de datos

- **Regla:** Migración de contenido completa y sin pérdida de datos
- **Requisitos:**

  - Validación de integridad de datos migrados
  - Preservación de relaciones entre contenido
  - Preservación de metadatos
  - Reporte de migración con estadísticas

- **Prioridad:** alta

### 3.5 Reglas de arquitectura

#### RN016: Separación frontend/backend

- **Regla:** Separación completa entre frontend y backend
- **Requisitos:**

  - Frontend y backend como sistemas independientes
  - Comunicación mediante API
  - Escalabilidad independiente
  - Despliegues independientes

- **Prioridad:** alta

#### RN017: Arquitectura api-first

- **Regla:** Arquitectura API-first
- **Requisitos:**

  - API pública bien documentada
  - API como interfaz principal de acceso a datos
  - Facilidad para integraciones futuras
  - Versionado de API

- **Prioridad:** alta

#### RN018: Escalabilidad horizontal

- **Regla:** Escalabilidad horizontal
- **Requisitos:**

  - Capacidad de agregar instancias/servidores
  - Balanceo de carga
  - Sin estado en servidores (stateless)
  - Base de datos escalable

- **Prioridad:** media

### 3.6 Reglas de seguridad

#### RN019: Debug desactivado en producción

- **Regla:** Modo debug y herramientas de desarrollo desactivadas en producción
- **Prioridad:** alta

#### RN020: Protección de credenciales

- **Regla:** Claves, credenciales y secretos no expuestos en código, configuración o logs
- **Requisitos:**

  - Uso de variables de entorno o gestores de secretos
  - Rotación de credenciales
  - Acceso restringido a credenciales

- **Prioridad:** alta

#### RN021: Cumplimiento de estándares de seguridad

- **Regla:** Cumplimiento de estándares de seguridad web (OWASP Top 10)
- **Prioridad:** alta

### 3.7 Reglas de contenido

#### RN022: Soporte multiidioma

- **Regla:** soporte simultáneo de 5 idiomas en toda la plataforma (web pública y áreas privadas: Área distribuidor y Área profesional).
- **Idiomas requeridos:** español, inglés, francés, holandés y portugués.
- **Prioridad:** alta

#### RN023: Gestión de contenido por usuarios no técnicos

- **Regla:** CMS utilizable por usuarios sin conocimientos técnicos
- **Requisitos:**

  - Interfaz intuitiva
  - Editor visual (WYSIWYG)
  - Documentación y formación
  - Soporte técnico disponible

- **Prioridad:** alta

### 3.8 Reglas de integración

#### RN024: Integración con HubSpot

- **Regla:** HubSpot es el CRM central; integración obligatoria mediante formularios propios y API.
- **Requisitos:**

  - Formularios propios → capa lógica → API HubSpot (sin embebidos).
  - Sincronización bidireccional operativa.
  - Un fallo en la sincronización con HubSpot nunca impide al usuario completar un registro.
  - Tracking de conversiones respetando el consentimiento de cookies.

- **Prioridad:** alta

#### RN025: Compatibilidad con analítica existente

- **Regla:** Mantener integración con Google Analytics 4 y Microsoft Clarity sin interrupciones
- **Requisitos:**

  - Continuidad de tracking
  - Sin pérdida de datos históricos
  - Configuración correcta de eventos

- **Prioridad:** alta

### 3.9 Reglas de formación y documentación

#### RN026: Formación del equipo

- **Regla:** El proveedor proporciona formación al equipo de Santos
- **Requisitos:**

  - Formación en uso del CMS
  - Formación en gestión de contenido
  - Documentación técnica y de usuario
  - Sesiones de formación presenciales o virtuales
  - Material de referencia

- **Prioridad:** media

#### RN027: Documentación técnica

- **Regla:** documentación técnica completa como entregable.
- **Requisitos:**

  - Documentación de arquitectura.
  - Documentación de API.
  - Guías de despliegue.
  - Runbooks operativos.
  - Diagramas de arquitectura.
  - Manual de usuario para el equipo de Santos (CMS y panel de administración).
  - Formación al equipo de Santos.

- **Prioridad:** media

### 3.10 Reglas del programa de fidelización

#### RN028: Niveles y umbrales por zona

- **Regla:** el programa tiene cuatro niveles (Bronce, Plata, Oro y Diamante) con umbrales distintos por zona geográfica.
- **Umbrales (puntos):**

  | Nivel | España y Portugal | Resto de mercados |
  |---|---|---|
  | Bronce | 0 – 20.000 | 0 – 30.000 |
  | Plata | 20.001 – 40.000 | 30.001 – 60.000 |
  | Oro | 40.001 – 60.000 | 60.001 – 90.000 |
  | Diamante | ≥ 60.001 | ≥ 90.001 |

- **Prioridad:** alta

#### RN029: Reglas de puntos

- **Regla:** los puntos se acumulan con cada referencia prescrita registrada.
- **Requisitos:**

  - 500 puntos extra de bienvenida al registrar la primera referencia.
  - Media de 4.800 puntos por cocina (valor de referencia; el valor concreto viene de la base de datos de referencias de fábrica).
  - Más de 1 año sin registrar: baja un nivel. Si estaba en Bronce, sale del programa.

- **Prioridad:** alta

#### RN030: Canje de recompensas

- **Regla:** los niveles Bronce, Plata y Oro funcionan con beneficios automáticos acumulables (cada nivel incluye los del anterior). Solo el nivel **Diamante** canjea puntos por recompensas específicas.
- **Prioridad:** alta

### 3.11 Reglas de datos de fábrica

#### RN031: Ingestión de CSV de fábrica

- **Regla:** la plataforma consume los CSV de fábrica (base de datos de referencias y listado de distribuidores) de forma automática al menos una vez al día.
- **Requisitos:**

  - Validación de formato del fichero.
  - Registro de filas procesadas y filas fallidas.
  - Alerta ante problemas en la ingestión.
  - Referencias e IDs disponibles para validación en tiempo real (< 0,5 s) en los formularios de registro de consumidor y de prescripción.

- **Prioridad:** alta

### 3.12 Reglas de mantenimiento y diseño

#### RN032: Mantenimiento del WordPress actual

- **Regla:** mientras se construye la nueva plataforma, el proveedor mantiene operativo el WordPress actual como partida diferenciada.
- **Requisitos:**

  - Actualizaciones críticas de seguridad.
  - Supervisión de disponibilidad.
  - Intervención ante incidencias que comprometan el funcionamiento básico.
  - No incluye desarrollo de nuevas funcionalidades ni corrección de bugs existentes.

- **Prioridad:** alta

#### RN033: Rediseño visual fuera de alcance

- **Regla:** el rediseño visual se aborda en una segunda fase posterior al lanzamiento, fuera del alcance y presupuesto de este proyecto.
- **Requisitos:**

  - La arquitectura debe permitir sustituir la capa visual sin modificar la lógica de negocio ni la estructura de datos.
  - El proveedor indica en su propuesta cómo resuelve la capa visual inicial (sistema de componentes propio, tema base u otra solución) y cómo garantiza su reemplazo.

- **Prioridad:** alta

### 3.13 Reglas de garantía post-lanzamiento

#### RN034: Garantía post-lanzamiento

- **Regla:** el proveedor ofrece una garantía post-lanzamiento de mínimo 3 meses con SLA de respuesta definido.
- **Prioridad:** alta

## 4. Priorización

### Prioridad alta (crítico - debe cumplirse)

**Requisitos funcionales:**

- RF001 a RF006, RF009, RF010, RF011, RF013, RF016, RF017, RF018, RF019 a RF022, RF024, RF025, RF029 a RF034.

**Reglas de negocio:**

- RN001, RN002, RN003, RN004, RN004b, RN005, RN006, RN007, RN012 a RN017, RN019 a RN021, RN022 a RN025, RN028 a RN034.

### Prioridad media (importante - recomendado)

**Requisitos funcionales:**

- RF007, RF008, RF012, RF014, RF015, RF023.

**Reglas de negocio:**

- RN008 a RN011, RN018, RN026, RN027.

### Prioridad baja (deseable - largo plazo)

**Requisitos funcionales:**

- RF026, RF027, RF028.

## 5. Dependencias

### Dependencias técnicas

- **RF005** (frontend optimizado) depende de **RF010** (arquitectura desacoplada).
- **RF011** (API pública) depende de **RF010** (arquitectura desacoplada).
- **RF019, RF020, RF021** (infraestructura) son prerrequisitos para **RF003** (migración).
- **RF022** (CDN/caché) es necesario para cumplir **RN001, RN002** (rendimiento).
- **RF029** (registro de mobiliario) y **RF031** (registro de prescripción) dependen de **RN031** (ingestión de CSV de fábrica) para la validación en tiempo real.
- **RF031** (programa de fidelización) depende de **RN028, RN029, RN030** (niveles, puntos y canje).
- **RF030** (Área distribuidor) depende del mismo catálogo de referencias gestionado por **RN031**.

### Dependencias de negocio

- **RN005, RN006, RN007** (UX) dependen de **RN001, RN002** (rendimiento).
- **RN012** (SEO) depende de **RF018** (redirecciones y mantenimiento de URLs).
- **RN013** (sin downtime) depende de **RF003** (migración gradual).
- **RN014** (feature parity) requiere inventario completo de funcionalidades actuales.
- **RN030** (canje) depende de **RN028** (nivel Diamante alcanzado).
- **RN034** (garantía post-lanzamiento) es independiente pero condiciona el cierre formal del proyecto.

## 6. Métricas de éxito

### KPIs técnicos (obligatorios)

- Tiempo de carga de la web pública en móvil con 4G: < 3 s.
- Validación de Referencia + ID: < 0,5 s.
- Core Web Vitals: LCP < 2,5 s, FID < 100 ms, CLS < 0,1.
- Uptime > 99,9 % (menos de 45 minutos al mes).
- Lighthouse Score > 90 en Performance, Accessibility, Best Practices y SEO.

### KPIs de negocio (objetivos)

- Páginas/sesión: 1,98 → 3,5+ (+76 %)
- Tasa rebote: 16,8 % → < 10 % (-40 %)
- Usuarios recurrentes: 19,9 % → 30 %+ (+51 %)
- Conversión formularios: +20 %

### KPIs operativos (recomendados)

- Tiempo de despliegue: < 15 min
- MTTR: < 1h
- Incidentes críticos: < 2/año

## 7. Información para dimensionamiento

### Volumen de contenido actual

- **Páginas:** A inventariar
- **Productos/Colecciones:** A inventariar
- **Idiomas:** 5
- **Base de datos:** ~2,0 GB
- **Tráfico mensual:** ~8.788 sesiones/mes (105.461 anuales)

### Funcionalidades a migrar

1. Páginas estáticas (Home, Sobre nosotros, etc.)
2. Catálogo y colecciones de productos
3. Formularios y registro
4. Contenido dinámico y blog (si aplica)

### Integraciones requeridas

- HubSpot CRM (obligatoria): CRM central, formularios propios y sincronización bidireccional vía API.
- Base de datos de referencias de fábrica (obligatoria): ingestión automática de CSV al menos una vez al día.
- Google Analytics 4 (obligatoria, con consentimiento).
- Microsoft Clarity (obligatoria, con consentimiento).
- Fábrica — consulta de pedidos (futuro): arquitectura preparada para una integración futura que permita a los distribuidores consultar datos de sus pedidos. Mecanismo concreto a definir cuando se aborde.

### Equipo de Santos

- Usuarios del CMS: a definir (usuarios no técnicos)
- Equipo técnico: a definir
- Necesidad de formación: sí

## 8. Notas importantes

1. **Agnóstico a tecnologías:** no se especifican tecnologías concretas. El proveedor propone el stack.
2. **Condiciones no negociables del briefing:**
   - Escalabilidad: la arquitectura debe soportar el doble o triple de tráfico y usuarios sin reescritura.
   - Idiomas: 5 (español, inglés, francés, holandés y portugués) en web pública y áreas privadas (Área distribuidor y Área profesional).
   - HubSpot como CRM central: integración obligatoria.
   - WCAG 2.1 AA en la web pública.
   - Migración sin cortes de servicio: el sistema actual sigue funcionando mientras se construye el nuevo.
   - Git desde el día 1 y entornos separados.
   - Ninguna credencial en el código.
   - Santos es propietario del código y del repositorio.
3. **Migración gradual:** sin cortes de servicio y con redirecciones 301 completas antes del lanzamiento.
4. **Preservación de SEO:** mantenimiento del posicionamiento con apoyo de la empresa SEO con la que ya trabaja Santos.
5. **Feature parity:** el nuevo sistema mantiene todas las funcionalidades del sistema actual.
6. **Formación:** el proveedor incluye formación al equipo de Santos.
7. **Documentación:** documentación técnica y de usuario completa como entregable.
8. **Mantenimiento WordPress:** partida diferenciada limitada a actualizaciones críticas, supervisión de disponibilidad e intervención ante incidencias.
9. **Rediseño visual:** fuera de alcance de este proyecto; la capa visual debe poder reemplazarse sin tocar lógica de negocio ni modelo de datos.
10. **Garantía post-lanzamiento:** mínimo 3 meses con SLA definido.

## 9. Preguntas para el proveedor

El proveedor responde en su propuesta:

1. ¿Qué stack tecnológico propone y por qué, incluyendo razonamiento sobre escalabilidad?
2. ¿Cómo resuelve la arquitectura de infraestructura, despliegue y escalado, y qué proveedor cloud o de hosting propone?
3. ¿Cómo garantiza el cumplimiento de las métricas de rendimiento (< 3 s móvil 4G, < 0,5 s validación, 99,9 % uptime)?
4. ¿Cuál es su estrategia de migración sin cortes de servicio y de mapeo de URLs con redirecciones 301?
5. ¿Cómo asegura la preservación de SEO en coordinación con la empresa especializada de Santos?
6. ¿Cómo integra HubSpot vía API con formularios propios, reintentos y visibilidad de errores?
7. ¿Cómo resuelve la capa visual inicial de forma que sea reemplazable sin tocar la lógica de negocio?
8. ¿Qué plan de rollback, continuidad y soporte post-implementación ofrece, incluida la garantía de 3 meses con SLA?
9. ¿Cómo dimensiona la infraestructura para el escenario inicial, al doble de carga y en crecimiento a 2-3 años, incluido el coste mensual en cada escenario?
10. ¿Cómo aborda el mantenimiento del WordPress actual como partida diferenciada mientras se construye la nueva plataforma?
