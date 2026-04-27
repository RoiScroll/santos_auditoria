# Requisitos funcionales y reglas de negocio

## Santos — módulo Web pública

**Proyecto:** Auditoría tecnológica Santos — Fase 2  
**Módulo:** Web pública  
**Versión:** v2.2 (agnóstico, alineado con briefing proveedor DEF)  
**Fecha:** 24 abr 2026

## Historial de revisiones

- **v2.0** (22 oct 2025): versión inicial entregada al cliente.
- **v2.1** (23 abr 2026): incorporación de feedback de la reunión 16/12/2025. Cambios principales:
  - **Descarga de catálogos (RFWEB027)**: se explicita que la descarga es directa en la web tras introducir el email, sin envío del PDF por correo (propuesta de Esther).
  - **Métricas de tráfico**: la tasa de rebote (16,8 %) queda marcada como **pendiente de validación**, ya que el cliente reporta un dato interno distinto (≈ 42 %). Abel enviará las tablas de GA para que Esther contraste.
  - **Filtrado de bots**: se añade requisito explícito de políticas de filtrado de tráfico no humano (bots), con definición cuidadosa para no introducir sesgos.
  - **Personalización por segmento (RFWEB007)**: confirmada y reforzada como requisito a mantener.
  - **Sistema de recordatorios para registros incompletos**: confirmado (ya contemplado en RFWEB030).
- **v2.2** (24 abr 2026): alineación con el briefing oficial DEF. Cambios:
  - Nomenclatura de módulos: **Web pública**, **Formulario de registro de mobiliario**, **Área profesional**, **Área distribuidor**.
  - **5 idiomas** explicitados: español, inglés, francés, holandés y portugués. URLs `/es/`, `/en/`, `/fr/`, `/nl/`, `/pt/` (se restaura holandés, que había quedado fuera en notas previas).
  - Rendimiento: carga móvil 4G **< 3 s** (briefing) y validación del código **< 0,5 s**.
  - HubSpot: se retira cualquier referencia a formularios embebidos. Patrón obligatorio **formulario propio + capa lógica + API HubSpot** en todos los formularios del sitio. Fallos de sincronización nunca bloquean al usuario.
  - Entornos: **tres entornos separados** (dev, preproducción, producción) con BD independiente. Pase a producción con aprobación manual.
  - Backups: automáticos diarios, retención mínima 30 días.
  - SEO y migración de URLs: responsabilidad del proveedor, redirecciones 301 antes del lanzamiento, documento de mapa completo, coordinación con la empresa SEO externa de Santos.
  - Gestión de contenido: borradores, programación de publicaciones, versiones anteriores, archivos organizados en carpetas.
  - Accesos desde web pública alineados con briefing §5: Formulario de registro sin cuenta previa, Área profesional con login/registro diferenciado, Área distribuidor mediante login.

## Introducción

Requisitos funcionales y reglas de negocio para la modernización de la Web pública de Santos. Documento agnóstico a tecnologías. Se enfoca en QUÉ debe hacer el sistema, no en CÓMO.

**Estructura:**

- Secciones 2.1-2.7: requisitos técnicos y arquitectónicos (CMS, frontend, API, integraciones, SEO, infraestructura, seguridad).
- Sección 2.8: requisitos funcionales por sección del sitio web.
- Sección 6: objetivos de negocio por sección.
- Sección 7: métricas de éxito transversales y KPIs operativos.

## 1. Contexto y estado actual

### 1.1 Situación actual

**Métricas de tráfico (período 19/10/2024 - 19/10/2025):**

- Sesiones totales: 105.461 (22.484 bots - 21,3 %) *(volumen alto de bots: su filtrado en analítica es una decisión pendiente, ver nota abajo)*
- Usuarios únicos: 76.496
- Páginas por sesión: 1,98
- **Tasa de rebote: 16,8 %** *Dato pendiente de validación.* El cliente (Esther) reporta un dato interno del orden del 42 %. Abel enviará las tablas de Google Analytics para contrastar con los datos de Esther. Hasta cerrar la validación, las metas derivadas de esta cifra (p.ej. "reducir de 16,8 % a < 10 %") deben tratarse como provisionales.
- Tráfico móvil: 65,8 %
- Usuarios nuevos: 80,1 % (baja retención)

> **Nota sobre bots (revisión 16/12/2025):** el cliente señala que los bots desvirtúan la analítica. El proveedor debe proponer e implementar una política de filtrado de tráfico no humano (listas conocidas, heurísticas, filtros en GA4), **documentando el impacto del filtro** para no introducir sesgos contraproducentes en las métricas de negocio.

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

#### RFWEB001: Sistema de gestión de contenido (CMS)

- **Descripción:** CMS que permite al equipo de marketing de Santos gestionar todo el contenido de la Web pública sin ayuda técnica: crear y editar páginas, publicar novedades, gestionar el catálogo de productos y subir imágenes y documentos.
- **Incluye:**

  - Páginas corporativas (marca, empresa, contacto, etc.).
  - Colecciones de productos con fichas individuales.
  - Catálogo con filtros por categoría, acabado, estilo y otros atributos definibles desde el gestor (activables más adelante).
  - Blog/noticias.
  - Páginas de campaña (landings) mediante un sistema sencillo que permita crearlas.

- **Criterios de aceptación:**

  - Interfaz de administración intuitiva para usuarios no técnicos.
  - Editor visual (WYSIWYG o similar).
  - Gestión de medios (imágenes, vídeos, PDFs) con archivos organizados en carpetas.
  - Trabajo con borradores antes de publicar.
  - Programación de publicaciones.
  - Consulta de versiones anteriores de un contenido.

- **Prioridad:** alta

#### RFWEB002: Soporte multiidioma

- **Descripción:** Gestión y publicación de contenido en 5 idiomas simultáneamente: español, inglés, francés, holandés y portugués.
- **Criterios de aceptación:**

  - Interfaz de administración multiidioma.
  - Traducción de cada pieza de contenido de forma independiente por idioma desde el CMS.
  - URLs localizadas por idioma: `/es/`, `/en/`, `/fr/`, `/nl/`, `/pt/`.
  - Detección automática del idioma del navegador del usuario.
  - Cambio manual de idioma.

- **Prioridad:** alta

#### RFWEB003: Migración de contenido existente

- **Descripción:** Migración gradual del contenido existente sin pérdida de datos y sin interrumpir el servicio actual. El sistema antiguo sigue funcionando mientras el nuevo se construye y valida.
- **Criterios de aceptación:**

  - Herramientas o procesos para migración.
  - Migración página por página o por lotes.
  - Validación de integridad de datos migrados.
  - Mapeo de relaciones entre contenido (categorías, tags, etc.).
  - Preservación de metadatos y SEO.

- **Prioridad:** alta

#### RFWEB004: Gestión de medios y assets

- **Descripción:** Gestión de archivos multimedia
- **Criterios de aceptación:**

  - Biblioteca de medios con búsqueda y filtros
  - Optimización automática de imágenes
  - Soporte para múltiples formatos (imágenes, videos, PDFs)
  - Generación de thumbnails y variantes de tamaño
  - CDN o almacenamiento optimizado para assets

- **Prioridad:** alta

### 2.2 Frontend y experiencia de usuario

#### RFWEB005: Frontend con renderizado optimizado

- **Descripción:** Estrategias de renderizado que optimicen rendimiento y SEO
- **Criterios de aceptación:**

  - Renderizado del lado del servidor (SSR) para contenido dinámico
  - Generación estática (SSG) para páginas que no cambian frecuentemente
  - Regeneración incremental para contenido que cambia periódicamente
  - Pre-renderizado de páginas críticas
  - Hidratación eficiente en el cliente

- **Prioridad:** alta

#### RFWEB006: Diseño responsive y optimización móvil

- **Descripción:** Optimización completa para dispositivos móviles. Más del 65 % del tráfico es móvil, por lo que el diseño tiene que funcionar bien en teléfono primero. La carga completa en móvil con conexión 4G debe ser inferior a 3 segundos.
- **Criterios de aceptación:**

  - Diseño responsive que se adapte a todos los tamaños de pantalla.
  - Optimización específica para móviles (> 65 % del tráfico).
  - Interfaz adecuada para interacción táctil (botones y elementos interactivos).
  - Imágenes adaptativas según dispositivo.
  - Navegación móvil intuitiva.
  - Carga completa en móvil 4G < 3 s.

- **Prioridad:** alta

#### RFWEB007: Personalización de contenido por segmento

- **Descripción:** Contenido personalizado según segmento de usuario
- **Criterios de aceptación:**

  - Definición de segmentos (geografía, comportamiento, origen, etc.)
  - Reglas de personalización configurables desde CMS
  - Personalización de contenido, CTAs y ofertas
  - Tracking de comportamiento para segmentación
  - Fallback a contenido por defecto

- **Prioridad:** media

#### RFWEB008: A/B testing y optimización

- **Descripción:** Pruebas A/B para optimizar conversión
- **Criterios de aceptación:**

  - Configuración de variantes desde CMS o panel de control
  - Distribución de tráfico entre variantes
  - Tracking de métricas de conversión por variante
  - Análisis estadístico de resultados
  - Activación automática de variante ganadora

- **Prioridad:** media

#### RFWEB009: Búsqueda y navegación

- **Descripción:** Búsqueda y navegación eficiente
- **Criterios de aceptación:**

  - Búsqueda en tiempo real con autocompletado
  - Filtros avanzados para catálogo/colecciones
  - Navegación por categorías y taxonomías
  - Breadcrumbs
  - Sitemap XML para SEO

- **Prioridad:** alta

### 2.3 API y arquitectura

#### RFWEB010: Separación de responsabilidades

- **Descripción:** Arquitectura flexible que separe gestión de contenido, presentación y lógica de negocio
- **Criterios de aceptación:**

  - Separación entre gestión de contenido y presentación
  - Escalabilidad independiente de componentes
  - Facilidad para integrar con sistemas externos
  - Flexibilidad para futuras expansiones
  - El proveedor propone la arquitectura más adecuada

- **Prioridad:** alta
- **Nota:** El proveedor justifica su elección arquitectónica (monolítica, desacoplada, híbrida, etc.)

#### RFWEB011: API o interfaz de integración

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

### 2.4 Integraciones

#### RFWEB012: Integración con HubSpot

- **Descripción:** Integración con HubSpot como CRM central para gestión de leads y marketing. El patrón obligatorio es **formulario propio en la web + capa lógica intermedia + llamada a la API de HubSpot**: no se usan formularios embebidos de HubSpot (decisión reunión 16/12/2025).
- **Criterios de aceptación:**

  - Formularios de contacto y solicitud de información desarrollados por el proveedor (no embebidos de HubSpot).
  - Capa lógica intermedia que valida los datos recogidos y los traslada a HubSpot vía API.
  - Manejo de errores de la integración: si la API falla, el registro no se pierde y el error es detectable y reintenta en segundo plano. Un fallo de sincronización no bloquea al usuario.
  - Sincronización de datos de formularios con HubSpot.
  - Tracking de eventos y conversiones.
  - Sincronización bidireccional de contactos: HubSpot puede enviar eventos de vuelta a la plataforma.
  - Integración con la API de HubSpot (versión vigente).

- **Prioridad:** alta

#### RFWEB013: Integración con herramientas de analítica

- **Descripción:** Integración de herramientas de analítica web respetando el consentimiento de cookies según la normativa europea.
- **Criterios de aceptación:**

  - Google Analytics 4 (GA4).
  - Microsoft Clarity.
  - Gestor de cookies conforme a la normativa europea.
  - Tracking de eventos personalizados.
  - Configuración desde panel de control.

- **Prioridad:** alta

### 2.5 SEO y visibilidad

#### RFWEB014: Optimización SEO avanzada

- **Descripción:** Optimizaciones SEO. URLs limpias y configurables, metadatos editables por página, catálogo indexable y sitemap automático.
- **Criterios de aceptación:**

  - URLs limpias y configurables por página.
  - Metadatos por página editables desde el CMS: título, descripción e imagen para redes (Open Graph / tarjetas sociales).
  - Catálogo de productos indexable por los buscadores.
  - Sitemap XML generado automáticamente.
  - Optimización de Core Web Vitals.
  - Robots.txt configurable.
  - Schema markup (JSON-LD) para datos estructurados.
  - URLs canónicas.
  - Optimización de imágenes (texto alternativo, lazy loading).

- **Prioridad:** alta

#### RFWEB015: Redirecciones y mantenimiento de URLs

- **Descripción:** La migración de URLs es responsabilidad del proveedor. Todas las URLs del sitio actual tienen que mapearse a sus equivalentes en el nuevo, con **redirecciones 301** implementadas **antes del lanzamiento**. Objetivo: que el tráfico orgánico no se vea afectado por el cambio de plataforma. Santos cuenta con el asesoramiento de una empresa externa especializada en SEO.
- **Criterios de aceptación:**

  - Inventario y mapeo completo de todas las URLs del sitio actual a las del nuevo.
  - Redirecciones 301 configurables desde CMS y desplegadas antes del lanzamiento.
  - Entrega de un documento con el mapa de redirecciones completo, verificando que no queda ninguna URL relevante sin cubrir.
  - Coordinación con la empresa SEO externa de Santos.
  - Gestión de URLs canónicas.
  - Prevención de contenido duplicado.

- **Prioridad:** alta

### 2.6 Infraestructura y devops

#### RFWEB016: Entornos separados

- **Descripción:** Tres entornos separados: desarrollo, preproducción y producción. Cada uno con su propia base de datos.
- **Criterios de aceptación:**

  - Entorno de desarrollo.
  - Entorno de preproducción idéntico a producción.
  - Entorno de producción.
  - Configuración independiente por entorno.
  - Base de datos separada por entorno.
  - Los cambios en la rama principal se despliegan automáticamente a preproducción. El pase a producción requiere aprobación manual.

- **Prioridad:** alta

#### RFWEB017: Control de versiones

- **Descripción:** Código bajo control de versiones en Git desde el primer día. Santos es propietario del repositorio y tiene acceso completo en todo momento.
- **Criterios de aceptación:**

  - Repositorio Git propiedad de Santos.
  - Historial de cambios.
  - Estrategia de ramas definida.
  - Proceso de revisión de código.
  - Documentación de versiones.

- **Prioridad:** alta

#### RFWEB018: CI/CD automatizado

- **Descripción:** CI/CD para despliegues automatizados
- **Criterios de aceptación:**

  - Pipeline de integración continua
  - Tests automatizados (unitarios, integración, E2E)
  - Despliegue automático a staging
  - Despliegue a producción con aprobación
  - Rollback automático en caso de fallo
  - Notificaciones de estado de despliegue

- **Prioridad:** alta

#### RFWEB019: CDN y estrategia de caché

- **Descripción:** CDN y estrategia de caché multicapa
- **Criterios de aceptación:**

  - CDN para assets estáticos (imágenes, CSS, JS)
  - Caché en edge/CDN
  - Caché en la aplicación
  - Caché de sesiones
  - Invalidación de caché cuando se actualiza contenido
  - Estrategia de caché para contenido estático y dinámico

- **Prioridad:** alta

#### RFWEB020: Observabilidad y monitoreo

- **Descripción:** Observabilidad completa
- **Criterios de aceptación:**

  - Logs centralizados y estructurados
  - Sistema de alertas configurable
  - Monitoreo de rendimiento (APM)
  - Monitoreo de uptime
  - Dashboards de métricas
  - Alertas proactivas ante problemas

- **Prioridad:** media

### 2.7 Seguridad

#### RFWEB021: Hardening de seguridad

- **Descripción:** Medidas de seguridad robustas
- **Criterios de aceptación:**

  - Desactivación de modo debug en producción
  - Gestión segura de credenciales (variables de entorno, secretos)
  - Protección DDoS
  - HTTPS obligatorio
  - Headers de seguridad (CSP, HSTS, etc.)
  - Validación y sanitización de inputs
  - Protección CSRF
  - Rate limiting
  - Auditoría de seguridad

- **Prioridad:** alta

#### RFWEB022: Backup y recuperación

- **Descripción:** Estrategia de backup y recuperación. Copias de seguridad automáticas diarias con un mínimo de 30 días de retención. El procedimiento de restauración tiene que estar documentado y probado.
- **Criterios de aceptación:**

  - Backups automáticos diarios.
  - Backups de base de datos y archivos.
  - Retención mínima de 30 días.
  - Proceso de restauración documentado y probado.
  - Backup antes de despliegues importantes.

- **Prioridad:** alta

### 2.8 Secciones funcionales del sitio web

#### RFWEB023: Página de inicio (home)

- **Descripción:** Página de inicio optimizada como punto de entrada principal
- **Objetivos de negocio:**

  - Reducir tasa de rebote desde la home
  - Aumentar páginas por sesión
  - Generar leads mediante CTAs estratégicos
  - Mostrar valor diferencial de Santos

- **Criterios de aceptación:**

  - Hero section con mensaje principal y CTA
  - Secciones destacadas: cocinas, accesorios y living
  - Enlaces a catálogos descargables
  - Alta en newsletter mediante formulario propio conectado a HubSpot vía API (patrón RFWEB012).
  - Enlaces a tiendas cercanas
  - Contenido dinámico y actualizable desde CMS
  - Optimización SEO para keywords principales
  - Diseño responsive y mobile-first

- **Prioridad:** alta

#### RFWEB024: Catálogo de cocinas

- **Descripción:** Navegación y exploración del catálogo de cocinas.
- **Objetivos de negocio:**

  - Mostrar gama completa de productos.
  - Facilitar descubrimiento de productos.
  - Generar interés y leads cualificados.
  - Aumentar tiempo en sitio.

- **Criterios de aceptación:**

  - Listado de cocinas con imágenes y descripciones.
  - Filtros por categoría, acabado, estilo y otros atributos que se puedan definir desde el gestor (activables más adelante).
  - Búsqueda por texto libre.
  - Vista de detalle de cocina con:

    - Galería de imágenes.
    - Características técnicas.
    - Accesorios relacionados.
    - CTA para solicitar información o visitar tienda.

  - Comparación de cocinas (opcional).
  - Compartir en redes sociales.
  - URLs orientadas a SEO por cocina.
  - Catálogo indexable por buscadores.

- **Prioridad:** alta

#### RFWEB025: Sección de accesorios

- **Descripción:** Accesorios y equipamiento de cocina
- **Objetivos de negocio:**

  - Destacar diferenciadores de Santos
  - Aumentar valor percibido
  - Generar interés en accesorios premium

- **Criterios de aceptación:**

  - Catálogo de accesorios organizado por categorías
  - Filtros por tipo de accesorio
  - Detalles de cada accesorio con imágenes
  - Descripción de funcionalidades y beneficios
  - Relación con cocinas compatibles
  - CTA para más información

- **Prioridad:** alta

#### RFWEB026: Sección living

- **Descripción:** Mobiliario de living y otras áreas del hogar
- **Objetivos de negocio:**

  - Expandir oferta más allá de cocinas
  - Aumentar ticket promedio
  - Mostrar versatilidad de Santos

- **Criterios de aceptación:**

  - Catálogo de mobiliario Living
  - Categorización por tipo de mobiliario
  - Filtros y búsqueda
  - Detalles de productos
  - Relación con cocinas (si aplica)

- **Prioridad:** alta

#### RFWEB027: Descarga de catálogos

- **Descripción:** Descarga de catálogos en formato PDF, **directamente desde la web** tras introducir los datos del formulario (no por envío de correo electrónico).
- **Objetivos de negocio:**

  - Capturar leads cualificados
  - Proporcionar información detallada offline
  - Facilitar proceso de decisión
  - Reducir fricción: el usuario obtiene el catálogo al instante en la propia página (propuesta de Esther, 16/12/2025)

- **Criterios de aceptación:**

  - Listado de catálogos disponibles
  - Formulario de descarga propio conectado a HubSpot vía API (patrón RFWEB012).
  - **Descarga directa e inmediata del PDF en el navegador tras validar el formulario** (sin necesidad de ir al correo a buscarlo). El lead se registra en HubSpot en paralelo.
  - Catálogos en múltiples idiomas
  - Tracking de descargas en analítica
  - Gestión de catálogos desde CMS

- **Prioridad:** alta

#### RFWEB028: Localizador de tiendas

- **Descripción:** Búsqueda de tiendas Santos cercanas
- **Objetivos de negocio:**

  - Conectar usuarios con puntos de venta
  - Aumentar visitas a tiendas físicas
  - Mejorar experiencia omnicanal

- **Criterios de aceptación:**

  - Búsqueda por ubicación (código postal, ciudad, geolocalización)
  - Mapa interactivo con tiendas
  - Listado de tiendas con:

    - Dirección completa
    - Teléfono y email
    - Horarios
    - Fotos (opcional)

  - Filtros por servicios disponibles
  - Direcciones para GPS
  - Integración con Google Maps
  - Responsive y optimizado para móvil

- **Prioridad:** alta

#### RFWEB029: Sección "por qué Santos"

- **Descripción:** Información corporativa y valores diferenciales
- **Objetivos de negocio:**

  - Construir confianza y credibilidad
  - Diferenciarse de competencia
  - Aumentar conversión

- **Criterios de aceptación:**

  - Contenido sobre historia y valores
  - Ventajas competitivas
  - Certificaciones y premios
  - Testimonios (opcional)
  - Contenido editable desde CMS
  - SEO optimizado

- **Prioridad:** media

#### RFWEB030: Acceso al formulario de registro de mobiliario desde la web

- **Descripción:** acceso al Formulario de registro de mobiliario desde la Web pública. El formulario es accesible de forma directa desde cualquier punto del sitio (menú, página de producto, email de compra, QR del producto) y no requiere cuenta previa.
- **Criterios de aceptación:**
  - Acceso directo desde el menú principal de la web pública.
  - Llamadas a la acción en páginas de producto y en el pie de página.
  - Soporte para enlaces profundos desde emails de compra y campañas.
  - Soporte para acceso por QR con código precargado.
  - Sin cuenta previa para iniciar el registro.
- **Detalle del módulo:** el flujo, la validación, el guardado, los recordatorios, la integración con HubSpot, la trazabilidad y el panel administrativo se describen en el documento específico `FASE2_REGISTRO_MOBILIARIO_FUNCIONAL.md`.
- **Prioridad:** alta

#### RFWEB031: Blog y contenido editorial

- **Descripción:** Sección de blog con múltiples categorías
- **Objetivos de negocio:**

  - Aumentar tráfico orgánico
  - Mejorar SEO
  - Aumentar engagement y tiempo en sitio
  - Posicionar a Santos como experto

- **Criterios de aceptación:**

  - Gestión de artículos desde CMS
  - Categorías: noticias, proyectos, Santos en los medios, profesionales y recetas
  - Sistema de tags/etiquetas
  - Búsqueda y filtros
  - Paginación o scroll infinito
  - Compartir en redes sociales
  - Comentarios (opcional)
  - RSS feed
  - URLs SEO-friendly
  - Schema markup para artículos
  - Relacionados/sugerencias

- **Prioridad:** media

#### RFWEB032: Buscador global

- **Descripción:** Buscador para encontrar cualquier contenido
- **Objetivos de negocio:**

  - Mejorar experiencia de usuario
  - Reducir tasa de rebote
  - Facilitar descubrimiento de contenido

- **Criterios de aceptación:**

  - Búsqueda en tiempo real con autocompletado
  - Búsqueda en: productos, páginas, blog, catálogos
  - Resultados categorizados
  - Sugerencias de búsqueda
  - Historial de búsquedas (opcional)
  - Búsqueda por voz (opcional)
  - Resultados destacados
  - Tracking de búsquedas en analítica

- **Prioridad:** alta

#### RFWEB033: Book de fotos Santos

- **Descripción:** Galería de fotos de proyectos Santos
- **Objetivos de negocio:**

  - Mostrar calidad y versatilidad
  - Generar inspiración
  - Aumentar engagement

- **Criterios de aceptación:**

  - Galería de imágenes organizadas
  - Filtros por tipo de proyecto, estilo, etc.
  - Vista de detalle con información del proyecto
  - Lightbox para visualización
  - Compartir en redes sociales
  - Lazy loading de imágenes
  - Optimización de imágenes

- **Prioridad:** media

#### RFWEB034: Acceso al Área profesional desde la web

- **Descripción:** La Web pública incluye una sección propia del Área profesional con información sobre el Programa de fidelización y un acceso diferenciado para registro y login de profesionales. El detalle funcional del Área profesional y del Programa de fidelización se describe en el documento específico del módulo.
- **Objetivos de negocio:**

  - Captar profesionales (arquitectos, interioristas, diseñadores).
  - Dar visibilidad al Programa de fidelización.
  - Generar leads profesionales.

- **Criterios de aceptación:**

  - Sección dedicada en la navegación de la Web pública.
  - Información sobre el Programa de fidelización, niveles y beneficios.
  - Acceso diferenciado para registro y para login de profesionales.
  - Integración coherente con el diseño general del sitio.

- **Prioridad:** alta

#### RFWEB035: Acceso al Área distribuidor desde la web

- **Descripción:** La Web pública ofrece el punto de entrada al Área distribuidor, accesible mediante login. El detalle funcional del Área distribuidor se describe en el documento específico del módulo.
- **Objetivos de negocio:**

  - Facilitar el acceso al Área distribuidor.
  - Coherencia de navegación y diseño entre la web y el área privada.

- **Criterios de aceptación:**

  - Enlace o sección de acceso visible en la Web pública.
  - Login con usuario y contraseña (enlace único de recuperación por email, válido una vez).
  - Integración coherente con el diseño general del sitio.

- **Prioridad:** alta

#### RFWEB036: Página de contacto

- **Descripción:** Página de contacto con formularios.
- **Objetivos de negocio:**

  - Capturar leads.
  - Facilitar comunicación con clientes.
  - Mejorar servicio al cliente.

- **Criterios de aceptación:**

  - Formulario de contacto propio conectado a HubSpot vía API (patrón RFWEB012: formulario propio + capa lógica + API HubSpot).
  - Información de contacto (teléfono, email, dirección).
  - Mapa de ubicación (opcional).
  - Múltiples formularios según tipo de consulta.
  - Validación de campos.
  - Confirmación de envío.
  - Tracking de conversiones.

- **Prioridad:** alta

#### RFWEB037: Sección "conoce Santos"

- **Descripción:** Información corporativa sobre Santos
- **Objetivos de negocio:**

  - Construir confianza
  - Transmitir valores de marca
  - Mejorar posicionamiento

- **Criterios de aceptación:**

  - Historia de la empresa
  - Valores y misión
  - Equipo directivo (opcional)
  - Certificaciones
  - Responsabilidad social
  - Contenido editable desde CMS

- **Prioridad:** media

#### RFWEB038: Newsletter y suscripciones

- **Descripción:** Suscripción a newsletter.
- **Objetivos de negocio:**

  - Construir base de datos de leads.
  - Mantener interés de los contactos.
  - Nutrición de leads.

- **Criterios de aceptación:**

  - Formulario de suscripción propio conectado a HubSpot vía API (patrón RFWEB012).
  - Múltiples puntos de suscripción en el sitio.
  - Confirmación de suscripción por email.
  - Gestión de preferencias (opcional).
  - Cumplimiento RGPD.
  - Tracking de suscripciones.

- **Prioridad:** alta

#### RFWEB039: Gestión de formularios conectados a HubSpot

- **Descripción:** Todos los formularios del sitio (contacto, solicitud de información, descarga de catálogos, newsletter, etc.) siguen el patrón **formulario propio + capa lógica intermedia + API de HubSpot**. No se embeben formularios de HubSpot (decisión 16/12/2025).
- **Objetivos de negocio:**

  - Capturar leads de forma centralizada.
  - Sincronizar datos con CRM.
  - Mejorar seguimiento de conversiones.

- **Criterios de aceptación:**

  - Formularios propios desarrollados en la plataforma (no embebidos de HubSpot).
  - Capa lógica intermedia que valida, transforma y traslada los datos a HubSpot vía API.
  - Múltiples formularios según contexto.
  - Validación y respuesta al usuario en la propia web.
  - Tracking de eventos de conversión.
  - Sincronización automática con HubSpot.
  - Manejo de errores: si la API falla, el dato no se pierde y el error es visible en el panel. El fallo de sincronización nunca bloquea al usuario.

- **Prioridad:** alta

## 3. Reglas de negocio

### 3.1 Reglas de rendimiento

#### RNWEB001: Tiempo de carga

- **Regla:** Carga completa en móvil con conexión 4G inferior a 3 segundos (requisito del briefing). Validación del código de mobiliario en menos de 0,5 segundos.
- **Medición:** Tiempo hasta carga completa (FCP, LCP) en condiciones móviles 4G. Tiempo de respuesta de la validación de referencia + ID.
- **Prioridad:** alta

#### RNWEB002: Core web vitals

- **Regla:** Cumplimiento de Core Web Vitals de Google:

  - LCP (Largest Contentful Paint): < 2,5 segundos
  - FID (First Input Delay): < 100 milisegundos
  - CLS (Cumulative Layout Shift): < 0,1

- **Medición:** Google PageSpeed Insights, Search Console
- **Prioridad:** alta

#### RNWEB003: Lighthouse score

- **Regla:** Lighthouse Score mayor a 90 en todas las categorías (Performance, Accessibility, Best Practices, SEO)
- **Medición:** Google Lighthouse
- **Prioridad:** alta

#### RNWEB004: Disponibilidad

- **Regla:** Disponibilidad ≥ 99,9 % (menos de 45 minutos de caída al mes). Las actualizaciones tienen que poderse desplegar sin interrumpir el servicio.
- **Medición:** Monitorización continua.
- **Prioridad:** alta

### 3.2 Reglas de experiencia de usuario

#### RNWEB005: Páginas por sesión

- **Regla:** Promedio de páginas por sesión mayor a 3,0 (objetivo: 3,5+)
- **Estado actual:** 1,98 páginas/sesión
- **Mejora esperada:** +76 % (de 1,98 a 3,5+)
- **Medición:** Google Analytics 4
- **Prioridad:** alta

#### RNWEB006: Tasa de rebote

- **Regla:** Tasa de rebote menor al 10 %
- **Estado actual:** 16,8 % *pendiente de validación con datos internos del cliente (~42 % según Esther, rev. 16/12/2025). La meta de reducción se recalculará tras el contraste de datos.*
- **Reducción esperada:** -40 % (de 16,8 % a < 10 %) — *provisional hasta validar estado actual*
- **Medición:** Google Analytics 4 (con política de filtrado de bots definida y documentada)
- **Prioridad:** alta

#### RNWEB007: Retención de usuarios

- **Regla:** Porcentaje de usuarios recurrentes mayor al 30 %
- **Estado actual:** 19,9 % usuarios recurrentes
- **Mejora esperada:** +51 % (de 19,9 % a 30 %+)
- **Medición:** Google Analytics 4
- **Prioridad:** alta

#### RNWEB008: Conversión de formularios

- **Regla:** Tasa de conversión de formularios mejora en al menos 20 % respecto al estado actual
- **Medición:** HubSpot + Google Analytics
- **Prioridad:** media

### 3.2.1 Reglas específicas del formulario de registro de mobiliario

> **Nota:** el detalle funcional y operativo del formulario de registro se describe en `FASE2_REGISTRO_MOBILIARIO_FUNCIONAL.md`. Aquí solo se recogen las reglas vinculadas al acceso desde la web pública y a la ingestión de datos que soportan el formulario.

#### RNWEB009: Mejora medible en la finalización del registro

- **Regla:** el rediseño del formulario debe mejorar de forma sustantiva la tasa de finalización y reducir el abandono respecto al estado actual. Se espera una propuesta del proveedor con umbrales cuantitativos concretos para las dos métricas principales (tasa de conversión y tasa de abandono) y para el tiempo medio de registro, soportados por un dato base validado con GA4.
- **Objetivo cualitativo:** aumentar la tasa de finalización, reducir el abandono por paso y acortar el tiempo medio de registro.
- **Medición:** GA4 + métricas propias del formulario (ver panel admin descrito en `FASE2_REGISTRO_MOBILIARIO_FUNCIONAL.md`).
- **Qué se pide al proveedor:** umbrales a 3 y 6 meses post-lanzamiento basados en un dato base validado, con plan de medición y criterios de aceptación.
- **Prioridad:** alta

#### RNWEB010: Ingestión de la base de datos de referencias de fábrica

- **Regla:** el catálogo de referencias e IDs sobre el que valida el formulario se sincroniza con la base de datos de referencias de fábrica (CSV de fábrica) al menos una vez al día (briefing §9).
- **Requisitos:**
  - Proceso automático de ingestión.
  - Validación del formato del fichero y registro de filas procesadas y fallidas.
  - Alertas automáticas ante errores o cambios de formato.
  - Logging de cada sincronización.
- **Prioridad:** alta

#### RNWEB011: Prevención de duplicados en el registro

- **Regla:** no se admiten registros duplicados para la misma combinación Referencia + ID.
- **Requisitos:**
  - Validación antes de permitir iniciar el registro.
  - Mensaje claro al usuario cuando la combinación ya figura como "used".
  - Prevención de registros simultáneos (idempotencia).
- **Prioridad:** alta

### 3.3 Reglas operativas

#### RNWEB012: Tiempo de despliegue

- **Regla:** Tiempo de despliegue desde commit hasta producción menor a 15 minutos
- **Incluye:** Build, tests, despliegue
- **Prioridad:** media

#### RNWEB013: Tiempo de recuperación (MTTR)

- **Regla:** Tiempo medio de recuperación (MTTR) ante un incidente menor a 1 hora
- **Incluye:** Detección, diagnóstico, resolución
- **Prioridad:** media

#### RNWEB014: Incidentes críticos

- **Regla:** Número de incidentes críticos menor a 2 por año
- **Definición:** Incidente crítico = downtime > 15 min o pérdida de datos
- **Prioridad:** media

### 3.4 Reglas de migración

#### RNWEB015: Migración sin pérdida de SEO

- **Regla:** Migración sin pérdida de posicionamiento SEO. Objetivo: el tráfico orgánico no cae en los 3 meses posteriores al lanzamiento. La migración de URLs es responsabilidad del proveedor, con asesoramiento de la empresa SEO externa de Santos.
- **Requisitos:**

  - Redirecciones 301 para todas las URLs existentes, desplegadas antes del lanzamiento.
  - Documento con el mapa completo de redirecciones entregado por el proveedor.
  - Mantenimiento de estructura de URLs existente cuando sea posible.
  - Implementación de schema markup.
  - Preservación de metadatos y contenido SEO.
  - Sitemap actualizado.

- **Prioridad:** alta

#### RNWEB016: Migración sin downtime

- **Regla:** Migración sin downtime significativo para usuarios
- **Requisitos:**

  - Migración gradual (Strangler Pattern o similar)
  - Plan de rollback disponible y probado
  - Ventanas de mantenimiento mínimas (< 1 hora si es necesario)
  - Comunicación proactiva a usuarios si hay mantenimiento

- **Prioridad:** alta

#### RNWEB017: Feature parity

- **Regla:** El nuevo sistema mantiene todas las funcionalidades del sistema actual
- **Requisitos:**

  - Inventario completo de funcionalidades actuales
  - Testing exhaustivo de feature parity
  - Documentación de diferencias (si las hay)
  - Plan de migración de funcionalidades faltantes

- **Prioridad:** alta

#### RNWEB018: Migración de contenido sin pérdida de datos

- **Regla:** Migración de contenido completa y sin pérdida de datos
- **Requisitos:**

  - Validación de integridad de datos migrados
  - Preservación de relaciones entre contenido
  - Preservación de metadatos
  - Reporte de migración con estadísticas

- **Prioridad:** alta

### 3.5 Reglas de arquitectura

#### RNWEB019: Separación frontend/backend

- **Regla:** Separación completa entre frontend y backend
- **Requisitos:**

  - Frontend y backend como sistemas independientes
  - Comunicación mediante API
  - Escalabilidad independiente
  - Despliegues independientes

- **Prioridad:** alta

#### RNWEB020: Arquitectura api-first

- **Regla:** Arquitectura API-first
- **Requisitos:**

  - API pública bien documentada
  - API como interfaz principal de acceso a datos
  - Facilidad para integraciones futuras
  - Versionado de API

- **Prioridad:** alta

### 3.6 Reglas de seguridad

#### RNWEB021: Debug desactivado en producción

- **Regla:** Modo debug y herramientas de desarrollo desactivadas en producción
- **Prioridad:** alta

#### RNWEB022: Protección de credenciales

- **Regla:** Claves, credenciales y secretos no expuestos en código, configuración o logs
- **Requisitos:**

  - Uso de variables de entorno o gestores de secretos
  - Rotación de credenciales
  - Acceso restringido a credenciales

- **Prioridad:** alta

#### RNWEB023: Cumplimiento de estándares de seguridad

- **Regla:** Cumplimiento de estándares de seguridad web (OWASP Top 10)
- **Prioridad:** alta

### 3.7 Reglas de contenido

#### RNWEB024: Soporte multiidioma

- **Regla:** Soporte para 5 idiomas simultáneamente.
- **Idiomas requeridos:** español, inglés, francés, holandés y portugués. URLs `/es/`, `/en/`, `/fr/`, `/nl/`, `/pt/`.
- **Prioridad:** alta

#### RNWEB025: Gestión de contenido por usuarios no técnicos

- **Regla:** CMS utilizable por usuarios sin conocimientos técnicos
- **Requisitos:**

  - Interfaz intuitiva
  - Editor visual (WYSIWYG)
  - Documentación y formación
  - Soporte técnico disponible

- **Prioridad:** alta

### 3.8 Reglas de integración

#### RNWEB026: Integración con HubSpot

- **Regla:** HubSpot es el CRM central. Todos los formularios del sitio se conectan a HubSpot mediante el patrón formulario propio + capa lógica + API (no embebidos). Sincronización bidireccional: HubSpot también puede enviar eventos de vuelta a la plataforma.
- **Requisitos:**

  - Formularios propios operativos con envío a HubSpot vía API.
  - Tracking de conversiones.
  - Sincronización bidireccional habilitada.
  - Fallos de sincronización visibles en el panel y con reintentos automáticos. Nunca bloquean al usuario.

- **Prioridad:** alta

#### RNWEB027: Compatibilidad con analítica existente

- **Regla:** Mantener integración con Google Analytics 4 y Microsoft Clarity sin interrupciones
- **Requisitos:**

  - Continuidad de tracking
  - Sin pérdida de datos históricos
  - Configuración correcta de eventos

- **Prioridad:** alta

### 3.9 Reglas de formación y documentación

#### RNWEB028: Formación del equipo

- **Regla:** El proveedor proporciona formación al equipo de Santos
- **Requisitos:**

  - Formación en uso del CMS
  - Formación en gestión de contenido
  - Documentación técnica y de usuario
  - Sesiones de formación presenciales o virtuales
  - Material de referencia

- **Prioridad:** media

#### RNWEB029: Documentación técnica

- **Regla:** Documentación técnica completa
- **Requisitos:**

  - Documentación de arquitectura
  - Documentación de API
  - Guías de despliegue
  - Runbooks operativos
  - Diagramas de arquitectura

- **Prioridad:** media

## 4. Priorización

### Prioridad alta (crítico - debe cumplirse)

**Requisitos funcionales:**

- RFWEB001 a RFWEB006, RFWEB009 a RFWEB015, RFWEB016 a RFWEB019, RFWEB021, RFWEB022
- RFWEB023 (Home), RFWEB024 (Catálogo cocinas), RFWEB025 (Accesorios), RFWEB026 (Living)
- RFWEB027 (Catálogos), RFWEB028 (Tiendas), RFWEB030 (Formulario de registro de mobiliario)
- RFWEB032 (Buscador), RFWEB034 (Área profesional), RFWEB035 (Área distribuidor)
- RFWEB036 (Contacto), RFWEB038 (Newsletter), RFWEB039 (Formularios conectados a HubSpot)

**Reglas de negocio:**

- RNWEB001 a RNWEB007, RNWEB015 a RNWEB023, RNWEB024 a RNWEB027
- RNWEB009 (mejora medible de la finalización del registro), RNWEB010 (ingestión CSV de fábrica), RNWEB011 (prevención de duplicados)

### Prioridad media (importante - recomendado)

**Requisitos funcionales:**

- RFWEB007, RFWEB008, RFWEB020
- RFWEB029 (Por qué Santos), RFWEB031 (Blog), RFWEB033 (Book fotos)
- RFWEB037 (Conoce Santos)

**Reglas de negocio:**

- RNWEB008 a RNWEB014, RNWEB028, RNWEB029

## 5. Dependencias

### Dependencias técnicas

- **RFWEB005** (Frontend optimizado) requiere una arquitectura que lo soporte
- **RFWEB011** (API/interfaz de integración) requiere una arquitectura que lo permita
- **RFWEB016, RFWEB017, RFWEB018** (Infraestructura) son prerrequisitos para **RFWEB003** (Migración)

### Dependencias de negocio

- **RNWEB005, RNWEB006, RNWEB007** (UX) dependen de **RNWEB001, RNWEB002** (Rendimiento)
- **RNWEB015** (Migración sin pérdida de SEO) depende de **RFWEB015** (Mapeo de URLs y redirecciones)
- **RNWEB016** (Sin downtime) depende de **RFWEB003** (Migración gradual)

## 6. Objetivos de negocio por sección

### 6.1 Página de inicio

- **Objetivo principal:** Reducir tasa de rebote y aumentar páginas por sesión
- **Métricas objetivo:**

  - Tasa de rebote desde home: < 15 %
  - Páginas por sesión desde home: > 3,0
  - Tiempo en página: > 1 minuto
  - Conversión a otras secciones: > 60 %

### 6.2 Catálogo de cocinas

- **Objetivo principal:** Generar interés y leads cualificados
- **Métricas objetivo:**

  - Tasa de clic en productos: > 25 %
  - Tiempo en sección: > 2 minutos
  - Solicitudes de información: +30 %
  - Visitas a tiendas desde catálogo: +20 %

### 6.3 Registro de mobiliario

- **Objetivo principal:** aumentar la tasa de finalización del registro, reducir el abandono por paso y acortar el tiempo medio de registro respecto al estado actual.
- **Estado de partida:** el dato base de conversión está pendiente de validación con GA4 (ver rev. 16/12/2025); hasta cierre, los umbrales cuantitativos se gestionan internamente.
- **Umbrales cuantitativos:** se pide al proveedor que proponga metas a 3 y 6 meses post-lanzamiento para tasa de finalización, abandono por paso y tiempo medio, soportadas por un dato base validado.
- **Detalle funcional del módulo:** `FASE2_REGISTRO_MOBILIARIO_FUNCIONAL.md`.
- **Acceso desde la web pública:** RFWEB030 y reglas RNWEB009-RNWEB011.

### 6.4 Descarga de catálogos

- **Objetivo principal:** Capturar leads cualificados
- **Métricas objetivo:**

  - Tasa de conversión de formulario: > 40 %
  - Descargas mensuales: +50 %
  - Calidad de leads: > 60 % cualificados

### 6.5 Localizador de tiendas

- **Objetivo principal:** Conectar usuarios con puntos de venta
- **Métricas objetivo:**

  - Uso del localizador: > 15 % de sesiones
  - Clics en "Cómo llegar": > 30 % de búsquedas
  - Visitas a tiendas desde web: +25 %

### 6.6 Blog y contenido editorial

- **Objetivo principal:** Aumentar tráfico orgánico y engagement
- **Métricas objetivo:**

  - Tráfico orgánico desde blog: +40 %
  - Tiempo en artículo: > 2 minutos
  - Compartidos en redes: +30 %
  - Páginas por sesión desde blog: > 4,0

### 6.7 Newsletter

- **Objetivo principal:** Construir base de datos y mantener engagement
- **Métricas objetivo:**

  - Suscripciones mensuales: +50 %
  - Tasa de apertura: > 25 %
  - Tasa de clic: > 5 %
  - Conversión desde newsletter: > 10 %

### 6.8 Formularios de contacto

- **Objetivo principal:** Capturar leads y mejorar servicio
- **Métricas objetivo:**

  - Tasa de conversión: +20 %
  - Tiempo de respuesta: < 24 horas
  - Satisfacción del usuario: > 4.5/5

## 7. Métricas de éxito

### KPIs técnicos (obligatorios)

- Carga móvil 4G < 3 s (briefing).
- Validación del código de mobiliario < 0,5 s (briefing).
- Core Web Vitals: LCP < 2,5 s, FID < 100 ms, CLS < 0,1.
- Disponibilidad ≥ 99,9 %.
- Lighthouse Score > 90.

### KPIs de negocio (objetivos)

- Páginas/sesión: 1,98 → 3,5+ (+76 %).
- Tasa de rebote: 16,8 % → < 10 % (-40 %) — *objetivo provisional: la tasa actual (16,8 %) está pendiente de validación con el dato interno del cliente (≈ 42 %)*.
- Usuarios recurrentes: 19,9 % → 30 %+ (+51 %).
- Conversión formularios: +20 %.

**KPIs específicos de registro de mobiliario:**

El detalle de KPIs y objetivos del formulario de registro se describe en `FASE2_REGISTRO_MOBILIARIO_FUNCIONAL.md`. Las metas cuantitativas (tasa de finalización, abandono por paso, tiempo medio) las propone el proveedor en su oferta con un dato base validado con GA4, según RNWEB009 y RNREG013.

### KPIs operativos (recomendados)

- Tiempo de despliegue: < 15 min
- MTTR: < 1h
- Incidentes críticos: < 2/año

## 8. Información para dimensionamiento

### Volumen de contenido actual

- **Páginas:** A inventariar
- **Productos/Colecciones:** A inventariar
- **Idiomas:** 5
- **Base de datos:** ~2,0 GB
- **Tráfico mensual:** ~8.788 sesiones/mes (105.461 anuales)

### Funcionalidades a migrar

**Secciones principales:**

1. **Página de inicio (Home)** - Hero, secciones destacadas, CTAs
2. **Catálogo de cocinas** - Listado, filtros, detalles de productos
3. **Sección Accesorios** - Catálogo de accesorios y equipamiento
4. **Sección Living** - Mobiliario de living y otras áreas
5. **Descarga de catálogos** - Formularios y PDFs descargables
6. **Localizador de tiendas** - Búsqueda y mapa de tiendas
7. **Por qué Santos** - Contenido corporativo y valores
8. **Registro de mobiliario** - Módulo completo de registro (integrado en RFWEB030)
9. **Blog y contenido editorial** - Noticias, proyectos, recetas, etc.
10. **Buscador global** - Búsqueda en todo el contenido
11. **Book de fotos Santos** - Galería de proyectos
12. **Área profesional** - acceso desde la Web pública con información del Programa de fidelización y login/registro diferenciado.
13. **Área distribuidor** - acceso desde la Web pública mediante login.
14. **Página de contacto** - Formularios y información de contacto
15. **Conoce Santos** - Información corporativa
16. **Newsletter** - Suscripciones y gestión de leads

**Funcionalidades transversales:**

- Sistema multiidioma (5 idiomas: es, en, fr, nl, pt).
- Formularios propios conectados a HubSpot vía API (capa lógica intermedia).
- Tracking analítico (GA4 + Microsoft Clarity) con gestor de cookies conforme a la normativa europea.
- SEO y metadatos editables por página desde el CMS.
- Navegación y menús.

### Integraciones requeridas

- HubSpot (obligatoria)
- Google Analytics 4 (obligatoria)
- Microsoft Clarity (obligatoria)

### Equipo de Santos

- Usuarios del CMS: a definir (usuarios no técnicos)
- Equipo técnico: a definir
- Necesidad de formación: sí

## 9. Notas importantes

1. **Agnóstico a tecnologías:** No se especifican tecnologías concretas. El proveedor propone el stack tecnológico.
2. **Migración gradual:** Migración de forma gradual para minimizar riesgos.
3. **Preservación de SEO:** Es crítico mantener el posicionamiento SEO actual.
4. **Feature parity:** El nuevo sistema mantiene todas las funcionalidades actuales.
5. **Presupuesto, plazo y coste de infraestructura:** los propone el proveedor en su oferta con tres escenarios (lanzamiento, doble de carga, 2-3 años), según briefing DEF §13. No se fijan desde este documento.
6. **Formación:** El proveedor incluye formación del equipo en su propuesta.
7. **Documentación:** Se requiere documentación técnica y de usuario completa.

## 10. Preguntas para el proveedor

El proveedor debe responder en su propuesta:

1. ¿Qué stack tecnológico propone y por qué?
2. ¿Cómo garantiza el cumplimiento de las métricas de rendimiento?
3. ¿Cuál es su estrategia de migración?
4. ¿Cómo asegura la preservación de SEO?
5. ¿Qué incluye su propuesta de formación?
6. ¿Cuál es su plan de rollback en caso de problemas?
7. ¿Cómo gestiona la continuidad durante la migración?
8. ¿Qué garantías ofrece sobre uptime y rendimiento?
9. ¿Cuál es su modelo de soporte post-implementación?
10. ¿Cómo dimensiona la infraestructura para el volumen actual y futuro?
