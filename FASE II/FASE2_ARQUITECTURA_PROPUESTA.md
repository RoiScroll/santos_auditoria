# Propuesta de arquitectura

**Proyecto:** Auditoría tecnológica Santos — Fase 2  
**Documento:** Propuesta de arquitectura  
**Versión:** v1.2 (alineada con briefing proveedor DEF)  
**Fecha:** 24 abr 2026

## Historial de revisiones

- **v1.0** (22 oct 2025): propuesta inicial entregada al cliente.
- **v1.1** (23 abr 2026): incorporación del feedback de la reunión 16/12/2025. Cambios principales:
  - **Plataforma unificada bajo un único dominio con acceso por roles** (distribuidor / profesional / prescriptor / usuario final) — se explicita como principio de diseño preferido por el cliente (referencia: Vibia).
  - **Matiz de SEO**: subdominio puede ser útil para captación profesional si beneficia el posicionamiento.
  - **Patrón HubSpot unificado**: todos los formularios del sistema siguen el flujo *formulario propio → capa lógica de normalización y manejo de errores → API de HubSpot*, con reintentos y trazabilidad. Se elimina el patrón actual "algunos formularios sí, otros no".
  - **Métricas de monitoreo como requisito formal al proveedor** (capacidad, rendimiento, errores), añadidas como exigencia explícita.
  - **Futurible de integración con fábrica** para exponer a los distribuidores información de sus pedidos — la arquitectura elegida debe dejar la puerta abierta a esta extensión.
  - **Pasarela TPV Redsys**: eliminada del Área distribuidor (descartada por cliente).
- **v1.2** (24 abr 2026): alineación con el briefing oficial DEF del cliente (DDM_SANTOS_BRIEFING_PROVEEDOR_DEF). El briefing prevalece sobre las notas AAP previas cuando hay conflicto. Cambios principales:
  - **Modelo de permisos**: se formaliza el paso de 3 permisos (v1.0) a **7 roles** con principio de **usuario global + permisos granulares** por punto de la aplicación. Decisión validada por Santos el 24/04/2026. Los 7 roles son los definidos en el briefing §4: Administrador Santos, Empleado Santos, Empleado Santos con permisos, Distribuidor, Profesional, Prescriptor, Usuario final (consumidor).
  - **Nomenclatura canónica de los 4 módulos**: Web pública, Formulario de registro de mobiliario, Área profesional (con Programa de fidelización y Área de prescriptores dentro), Área distribuidor.
  - **Idiomas**: 5 idiomas (español, inglés, francés, holandés, portugués). Se restaura el holandés respecto a la nota AAP.
  - **Referencias a "ERP"**: retiradas. Se usa "base de datos de referencias de fábrica (CSV sobre FTP)" para lo actual y "integración con fábrica para consulta de pedidos" para el futurible, sin presuponer tecnología.
  - **SLA del briefing**: 99,9 % uptime, carga < 3 s en móvil 4G, validación de código < 0,5 s.
  - **Operaciones**: tres entornos separados (desarrollo, preproducción y producción), backups diarios con retención ≥ 30 días, repositorio propiedad de Santos desde el día 1.
  - **Carácter del documento**: se explicita que la propuesta es tentativa y orientativa, no mandatoria; el proveedor es libre de proponer otra arquitectura o stack según briefing DEF §13.

## Introducción

Propuesta de arquitectura para el sistema integrado de Santos. Integra los 4 módulos definidos en el briefing:

- **Web pública**: sitio corporativo con catálogo, contenido editorial y acceso al Área profesional y al Área distribuidor.
- **Formulario de registro de mobiliario**: flujo por el que un usuario final registra su mobiliario tras la compra; vive dentro de la web pública.
- **Área profesional**: espacio privado para arquitectos, interioristas y diseñadores. Incluye el **Programa de fidelización** por niveles y recompensas. El **Área de prescriptores** es el nivel al que acceden los profesionales que ya han registrado una referencia prescrita.
- **Área distribuidor**: área privada para distribuidores con documentación, referencias registradas, ampliaciones de garantía y referencias registradas por sus prescriptores.

Los cuatro módulos comparten autenticación, gestión de usuarios e integraciones con sistemas externos (HubSpot, base de datos de referencias de fábrica). Junto a ellos, este documento aborda requisitos transversales (CMS, integraciones e infraestructura).

Este documento define la estructura arquitectónica, flujos de datos y principios de diseño.

> **Carácter de este documento:** propuesta **tentativa y orientativa**. Se presenta como punto de partida para la conversación con el proveedor tecnológico, no como arquitectura mandatoria. Según el briefing DEF §13, el proveedor es libre de proponer la arquitectura, los patrones y el stack tecnológico que considere más adecuados, justificándolo frente a los requisitos de escalabilidad, rendimiento y mantenimiento. Las referencias concretas a patrones, servicios, mecanismos o productos que aparezcan en el documento son **sugerencias**, no requisitos.

## Principio estratégico: plataforma unificada

Tras la revisión del 16/12/2025, el cliente prefiere una **plataforma unificada bajo un único dominio** con **acceso único por roles** (SSO o equivalente), desde la que cada perfil accede a su área privada:

- **Distribuidor** → Área distribuidor
- **Profesional / Prescriptor** → Área profesional (con Programa de fidelización y Área de prescriptores)
- **Usuario final (consumidor)** → Formulario de registro de mobiliario y, si procede, área personal de consulta

El modelo de permisos es **un usuario global con permisos granulares** por punto de la aplicación (web, Área distribuidor, Área profesional, administración, etc.). Un mismo individuo puede acumular capacidades según su relación con Santos: los perfiles Administrador Santos, Empleado Santos, Empleado Santos con permisos, Distribuidor, Profesional, Prescriptor y Usuario final son combinaciones de permisos sobre una identidad única, no cuentas distintas.

> **Trazabilidad de la decisión:** en la v1.0 este documento describía un modelo de 3 permisos (distribuidor, prescriptor, cliente final) heredado de una revisión previa. El modelo vigente de 7 roles con usuario global + permisos granulares se formaliza en la v1.2, alineándose con el briefing DEF §4 y con la decisión validada por Santos el 24/04/2026. El proveedor debe considerar este modelo en su propuesta de autenticación, autorización y modelado de datos.

**Ventajas buscadas:** coherencia de marca y diseño, dominio único, gestión homogénea de usuarios, experiencia consistente. Referencia que el cliente considera adecuada: el área profesional de Vibia.  
**Matiz SEO:** si el proveedor identifica que un subdominio dedicado mejora el posicionamiento de la captación profesional, se podrá considerar esa excepción (justificándola en la propuesta).  
**Implicación para el proveedor:** aunque los módulos puedan estar separados en código o en servicios (ver §4), la experiencia de usuario debe presentarse como una plataforma única. El proveedor justifica cómo resuelve autenticación, autorización y navegación unificada.

## 1. Principios arquitectónicos

### 1.1 Separación de responsabilidades

- **Base de datos centralizada**: almacena referencias, identificadores y catálogos. Todos los servicios consultan esta base de datos para validar la combinación referencia + identificador.
- **Servicios independientes**: cada módulo funciona de forma independiente. Un fallo en un módulo no afecta a los demás.
- **Comunicación mediante interfaces**: los módulos se comunican mediante APIs o interfaces definidas, no hay dependencias directas entre módulos.
- **Escalado independiente**: cada componente puede escalarse según su carga específica sin afectar a otros.

### 1.2 Consolidación de referencias desde fábrica

- **Origen único**: todas las referencias e identificadores provienen de la **base de datos de referencias de fábrica**, entregada mediante CSV de fábrica vía FTP. No hay otras fuentes.
- **Base de datos centralizada**: las referencias se almacenan en una base de datos centralizada independiente de las tecnologías usadas por los servicios que la consumen.
- **Consumo unificado**: los servicios (web pública, Área distribuidor, Área profesional) consultan la misma base de datos centralizada para validar referencias e identificadores.
- **Sincronización automática**: proceso programado que descarga los CSV de fábrica, valida y procesa los datos, y los inserta o actualiza en la base de datos centralizada.

### 1.3 Agnóstico a tecnologías

- El proveedor propone el stack tecnológico (lenguajes, frameworks, bases de datos, etc.)
- La arquitectura descrita es independiente de tecnologías específicas
- Las decisiones técnicas del proveedor se justifican según requisitos funcionales, no según preferencias técnicas

## 2. Arquitectura general

### 2.1 Visión de alto nivel

```
┌─────────────────────────────────────────────────────────────┐
│ FÁBRICA SANTOS │
│ (Base de datos de referencias de fábrica) │
└──────────────────────┬──────────────────────────────────────┘
│ CSV vía FTP
▼
┌─────────────────────────────────────────────────────────────┐
│ PROCESO DE INGESTA Y CONSOLIDACIÓN │
│ (Sincronización automática FTP → Base de Datos) │
└──────────────────────┬──────────────────────────────────────┘
│
▼
┌─────────────────────────────────────────────────────────────┐
│ BASE DE DATOS AGNÓSTICA CENTRALIZADA │
│ (Referencias, identificadores, catálogos, datos maestros) │
└──────┬──────────────┬──────────────┬──────────────┬─────────┘
│ │ │ │
▼ ▼ ▼ ▼
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│ Web │ │ Área │ │ Área │ │ Otros │
│ pública │ │distribuid│ │profesion.│ │servicios │
└──────────┘ └──────────┘ └──────────┘ └──────────┘
```

### 2.2 Componentes principales

#### 2.2.1 Proceso de ingesta y consolidación

**Funcionalidades:**

- Conexión FTP con servidor de fábrica usando credenciales seguras
- Descarga periódica de CSV de fábrica nuevos o actualizados con referencias e identificadores
- Validación de formato y estructura de archivos antes de procesar
- Limpieza de datos: eliminar espacios, caracteres inválidos y corregir formatos
- Transformación de datos al formato normalizado requerido por la base de datos
- Inserción de nuevos registros o actualización de existentes en la base de datos centralizada
- Registro de todas las operaciones en logs para trazabilidad
- Manejo de errores: reintentos automáticos, notificaciones y registro de fallos

**Requisitos:**

- Proceso programado que se ejecuta automáticamente (cron, scheduler, etc.), con frecuencia mínima de 1 vez al día
- Validación de integridad: verificar que los datos descargados son correctos y completos
- Prevención de duplicados: verificar si una referencia ya existe antes de insertar
- Notificaciones de errores: alertar cuando falla la sincronización o hay datos inválidos
- Historial de sincronizaciones: registrar fecha, hora, archivos procesados y registros insertados o actualizados

#### 2.2.2 Base de datos centralizada

**Datos almacenados:**

- Referencias e identificadores para el registro de usuario final (formato: WW-REF/YY)
- Referencias para el registro por prescriptor (mismo formato, con prefijo `P-` aplicado por programación: `P-WW-REF/YY`)
- Catálogos de productos (cocinas, mobiliario, accesorios, información técnica)
- Datos maestros compartidos (distribuidores, tipologías, etc.)
- Metadatos de sincronización (fechas de última actualización, versiones, estados de las referencias: "used" / "no used" / "prescrita")

**Estructura de datos:**

- **Referencias de usuario final**: referencias e identificadores para registro por el consumidor (formato: WW-REF/YY).
- **Referencias de prescriptor**: las mismas referencias con **prefijo `P-`** cuando entran por la vía del prescriptor. La `P-` se aplica por programación.
- **Catálogo de productos**: información de productos, cocinas, accesorios con características técnicas.
- **Distribuidores**: datos de distribuidores y códigos de fábrica asociados.
- **Metadatos**: fechas de sincronización, versiones de datos y estados de referencia ("used", "no used", "prescrita").

**Características técnicas:**

- Independiente de tecnologías: los servicios pueden usar cualquier tecnología y acceder mediante API.
- Interfaz de acceso estándar: API REST, GraphQL u otra interfaz definida.
- Consultas rápidas: la validación de referencia + identificador debe completarse en < 0,5 s (requisito del briefing). Consultas internas de catálogo: < 200-300 ms en percentil 95.
- Caché de referencias activas para reducir carga en base de datos.
- Historial de cambios: registro de modificaciones (opcional, según necesidades).

#### 2.2.3 Servicios consumidores

**Web pública (incluye formulario de registro de mobiliario):**

- Consumo de referencias e identificadores para validación en el registro de mobiliario.
- Consulta del catálogo de productos.
- Información de distribuidores para el localizador de tiendas.

**Área distribuidor:**

- Consulta de referencias asociadas al código de fábrica del distribuidor.
- Sincronización de registros de mobiliario y garantías.
- Datos de distribuidores.

**Área profesional (incluye Área de prescriptores):**

- Validación de referencias de prescriptor (prefijo `P-`).
- Consulta del catálogo.
- Asignación de puntos según la referencia prescrita.

## 3. Flujos de datos principales

### 3.1 Flujo de sincronización desde fábrica

1. Proceso programado ejecuta conexión FTP
2. Descarga archivos nuevos o actualizados
3. Validación de formato y estructura
4. Limpieza y normalización de datos
5. Comparación con datos existentes en BD
6. Inserción de nuevos registros
7. Actualización de registros existentes
8. Registro de cambios en log
9. Notificación de errores si aplica
10. Actualización de caché si aplica

**Frecuencia:**

- Diaria (mínimo)
- Según disponibilidad de datos desde fábrica
- Configurable según necesidades

**Formato de archivos:**

- CSV, Excel, o formato acordado con fábrica
- Estructura definida y documentada
- Validación de esquema antes de procesar

### 3.2 Flujo de consumo por servicios

1. Servicio (Web pública / Área distribuidor / Área profesional) requiere validación de referencia + identificador.
2. Consulta a la base de datos centralizada mediante API o interfaz.
3. Validación de formato antes de consulta (optimización).
4. Búsqueda en base de datos.
5. Verificación de estado ("used", "no used", "prescrita", activa, expirada).
6. Retorno de resultado al servicio.
7. Servicio procesa respuesta y muestra al usuario.

**Mejoras de rendimiento:**

- Caché local en cada servicio de referencias consultadas frecuentemente (opcional, según necesidades).
- Validación de formato en el servicio antes de consultar la base de datos (evita consultas innecesarias).
- Tiempo de respuesta: **< 0,5 s** para la validación usuario final / prescriptor (requisito del briefing). Consultas internas: < 200-300 ms en percentil 95.

### 3.3 Flujo de registro de mobiliario (usuario final)

1. Usuario final introduce referencia e identificador en el formulario web (o accede vía QR a la landing de registro).
2. Validación de formato local (WW-REF/YY).
3. Consulta a la BD centralizada: ¿existe la combinación referencia + identificador?
4. Verificación: ¿ya está registrada ("used")?
5. Si válida y no registrada:

- Crear registro en BD del servicio.
- Marcar la referencia como "used" en la BD centralizada.
- Sincronizar con HubSpot (en segundo plano, sin bloquear al usuario).
- Confirmar al usuario.

6. Si inválida o duplicada:

- Mostrar mensaje específico.
- Permitir corrección.

### 3.4 Flujo de registro de mobiliario (prescriptor)

1. Prescriptor introduce referencia e identificador desde el Área profesional. Por programación se aplica el prefijo `P-` a la referencia.
2. Validación de formato local.
3. Consulta a la BD centralizada: ¿existe la combinación referencia + identificador?
4. Verificación: ¿ya está registrada como "prescrita"?
5. Si válida y no registrada:

- Crear registro en BD del servicio.
- Marcar la referencia como "prescrita".
- Asignar puntos (500 de bienvenida si es su primera referencia; media de 4.800 por cocina).
- Recalcular nivel del prescriptor si procede (Bronce, Plata, Oro, Diamante).
- Sincronizar con HubSpot.
- Confirmar al prescriptor.

6. Si inválida o duplicada:

- Mostrar mensaje específico.
- Permitir corrección.

## 4. Integración entre módulos

### 4.1 Comunicación entre servicios

**Principios de integración:**

- Cada módulo funciona de forma independiente: no hay dependencias directas entre módulos
- Comunicación mediante APIs o interfaces definidas: cada módulo expone o consume interfaces estándar
- Sin acoplamiento directo: los módulos no se comunican directamente entre sí
- Base de datos centralizada como punto común: todos los módulos consultan la misma base de datos para códigos y referencias

**Casos de integración:**

**Área distribuidor y base de datos centralizada:**

- El Área distribuidor consulta referencias e identificadores desde la base de datos centralizada.
- Se sincroniza con el CMS (WordPress durante la convivencia y el CMS sucesor después) para consistencia de datos de distribuidores y contenido.
- El Área distribuidor refleja el estado del mobiliario cuando un prescriptor registra una referencia en su red.

**Área profesional y base de datos centralizada:**

- El Área profesional valida referencias consultando la base de datos centralizada.
- Consulta el catálogo de productos desde la base de datos centralizada.
- Cuando un prescriptor registra una referencia, se actualiza el estado en la base de datos centralizada y se marca como "prescrita".

**Web pública y base de datos centralizada:**

- La web pública valida referencias e identificadores consultando la base de datos centralizada durante el registro de mobiliario por parte del usuario final.
- Consulta el catálogo de productos desde la base de datos centralizada.
- Obtiene información de distribuidores desde la base de datos centralizada para el localizador de tiendas.

**Área profesional y Área distribuidor:**

- Cuando un prescriptor registra mobiliario, el Área distribuidor asociada ve reflejada la prescripción (buscador de referencias con prescriptor asociado, puntos y recompensa anual a distribuidores por prescripciones de su red).
- La comunicación se realiza a través de la base de datos centralizada, no directamente entre módulos.

### 4.2 Integraciones externas

**HubSpot (patrón unificado de formularios):**

HubSpot es el CRM central de Santos. Todos los contactos (usuarios finales vía registro de mobiliario, profesionales, prescriptores, formularios de contacto) se sincronizan con HubSpot. La sincronización es bidireccional: HubSpot puede disparar eventos hacia la plataforma. **Un fallo en la sincronización nunca bloquea al usuario.**

Revisión cliente 16/12/2025: hoy algunos formularios envían directamente a HubSpot y otros no; se detecta falta de trazabilidad y errores silenciosos. **Todos los formularios del sistema deben seguir el mismo patrón:**

1. **Formulario propio** en el módulo (web pública, Área distribuidor, Área profesional) con validaciones de front y captura completa de datos del usuario.
2. **Capa lógica intermedia** (servicio/función del backend) que recibe los datos, los normaliza y enriquece, y los envía a HubSpot vía API.
3. **API de HubSpot** como destino final.

**Requisitos del patrón:**

- Cada módulo mapea sus datos a propiedades específicas de HubSpot.
- **Manejo explícito de errores en la capa intermedia**: si HubSpot responde con error, el sistema lo registra, permite al usuario corregir y reenvía. **No se pierden datos de formulario**.
- Garantía de entrega: reintentos automáticos con backoff, cola persistente (outbox pattern o equivalente) y reconciliación.
- Logs y alertas de fallos de sincronización (ver §8 Monitoreo).
- Este patrón aplica a todos los formularios sin excepción: contacto, descarga de catálogo, registro de mobiliario, prescripción, etc.

**CMS (WordPress durante la convivencia):**

- El Área distribuidor mantiene sincronización con el CMS actual (WordPress) durante la fase de convivencia con la nueva plataforma.
- Conexión mediante base de datos compartida o API, según la implementación del proveedor.
- Una vez completada la migración, WordPress queda reemplazado por el nuevo CMS.

**Fábrica:**

- La base de datos centralizada se nutre de la base de datos de referencias de fábrica (CSV de fábrica) mediante ingestión programada: descarga del fichero, validación, transformación e inserción en la base de datos centralizada. Hoy el mecanismo es un CSV depositado por fábrica en un FTP.
- **Futurible (rev. 16/12/2025):** integración con fábrica para que los distribuidores puedan consultar información de sus pedidos desde el Área distribuidor. La arquitectura elegida debe dejar la puerta abierta a esta extensión sin rediseños mayores (adaptador dedicado, separación clara de responsabilidades). El mecanismo concreto (otro CSV, API, o lo que la fábrica pueda ofrecer en ese momento) se definirá cuando esta extensión se aborde.

**Analítica en web pública:**

- Google Analytics 4 y Microsoft Clarity integrados, respetando el consentimiento de cookies según la normativa europea.

## 5. Arquitectura por módulo

### 5.1 Web pública (incluye formulario de registro de mobiliario)

**Componentes:**

- Frontend público con renderizado del lado del servidor o generación estática según necesidades.
- CMS para gestión de contenido por usuarios no técnicos.
- API o backend para funcionalidades dinámicas (registro de mobiliario, búsquedas, etc.).
- Integración con base de datos centralizada para validar referencias e identificadores en el registro de mobiliario.
- Integración con HubSpot para formularios y sincronización de registros.

**Datos propios:**

- Contenido del sitio (páginas, productos, blog).
- Registros de mobiliario de usuarios finales.
- Sesiones de usuarios.
- Preferencias de idioma (5 idiomas: es, en, fr, nl, pt).

**Datos compartidos (desde BD centralizada):**

- Referencias e identificadores para validación en el registro por parte del usuario final.
- Catálogo de productos para mostrar en la web.
- Información de distribuidores para el localizador de tiendas.

### 5.2 Área distribuidor

**Componentes:**

- Aplicación web para distribuidores, empleados Santos y administradores Santos.
- Gestión de archivos y documentación (biblioteca por categorías, descarga individual o en ZIP, previsualización de PDF e imágenes).
- Gestión de usuarios y permisos granulares.
- Integración con base de datos centralizada.
- Integración con el CMS (WordPress durante la convivencia).
- ~~Integración con TPV Redsys (opcional)~~ *(descartada por cliente, rev. 16/12/2025)*.

**Datos propios:**

- Usuarios y permisos granulares (Administrador Santos, Empleado Santos, Empleado Santos con permisos, Distribuidor).
- Archivos y categorías con traducciones a los 5 idiomas.
- Asignaciones de archivos a usuarios.
- Sesiones, autenticación y registro de aceptaciones de condiciones de uso de ciertos archivos.

**Datos compartidos (desde BD centralizada):**

- Referencias e identificadores para consulta de garantías.
- Catálogo de productos para referencia.
- Datos de distribuidores (sincronizados con el CMS durante la convivencia).

### 5.3 Área profesional (incluye Área de prescriptores y Programa de fidelización)

**Componentes:**

- Aplicación web para profesionales y prescriptores.
- Sistema de puntos y niveles (Bronce, Plata, Oro, Diamante).
- Sistema de canje **únicamente en nivel Diamante** (Bronce, Plata y Oro reciben beneficios automáticos por nivel, sin canje).
- Integración con base de datos centralizada (referencias).
- Integración con HubSpot.

**Datos propios:**

- Perfiles de profesionales y prescriptores.
- Registros de mobiliario prescrito.
- Puntos acumulados y nivel vigente.
- Historial de canjes (solo Diamante).
- Estado del prescriptor (entrada en Programa de fidelización al registrar su primera referencia; baja de nivel si pasa más de 1 año sin registrar; salida del programa si estaba en Bronce).

**Datos compartidos (desde BD centralizada):**

- Referencias de prescriptor (con prefijo `P-` aplicado por programación).
- Catálogo de productos.
- Información de distribuidores.

## 6. Seguridad y acceso

### 6.1 Control de acceso a base de datos centralizada

**Control de acceso:**

- Acceso mediante API o interfaz definida: no hay acceso directo a la base de datos
- Autenticación y autorización: cada servicio debe autenticarse para acceder
- Rate limiting por servicio: límite de consultas por minuto/hora para prevenir abuso
- Logging de accesos: registro de quién consulta qué y cuándo
- Validación de permisos: verificar que el servicio tiene permiso para el tipo de consulta solicitada

**Tipos de acceso:**

- **Lectura**: consulta de códigos y referencias
- **Escritura**: actualización de estado (solo procesos autorizados)
- **Administración**: gestión de sincronizaciones y configuración

### 6.2 Seguridad por módulo

Cada módulo gestiona su propia seguridad, sobre el modelo de usuario global con permisos granulares:

- Autenticación de usuarios: login, sesiones y recuperación de contraseña (enlace válido 1 sola vez). Cambio de contraseña periódico obligatorio (cada 6 meses mínimo) en el Área distribuidor.
- Control de acceso por permisos granulares: Administrador Santos, Empleado Santos, Empleado Santos con permisos, Distribuidor, Profesional, Prescriptor y Usuario final.
- Protección de datos personales: cumplimiento RGPD, cifrado en tránsito (HTTPS en todo el tráfico) y en reposo, derecho al olvido y derecho de exportación de datos.
- Consentimientos con fecha, IP y versión del texto aceptado.
- Ninguna credencial en el código fuente ni en el repositorio.
- Protección contra SQL injection, XSS, CSRF y similares.
- Validación de inputs: sanitización y validación de datos de entrada.
- Rate limiting: límite de peticiones por usuario para prevenir abuso.
- Accesibilidad **WCAG 2.1 nivel AA** en la web pública (navegación por teclado y lectores de pantalla en formularios).

## 7. Rendimiento y escalabilidad

### 7.1 SLAs técnicos (briefing)

- **Disponibilidad**: 99,9 % de uptime (< 45 min de caída al mes). Despliegues sin interrumpir servicio.
- **Web pública**: carga < 3 s en móvil con 4G.
- **Validación de referencia + identificador**: < 0,5 s.

### 7.2 Rendimiento de base de datos centralizada

**Estrategias de rendimiento:**

- Índices en campos consultados frecuentemente (referencia, identificador) para acelerar búsquedas.
- Caché de referencias activas en memoria para reducir consultas a base de datos.
- Particionamiento de tablas si el volumen de datos es muy grande.
- Replicación de base de datos para alta disponibilidad y distribución de carga (opcional).

**Optimización de consultas:**

- Validación de formato en el servicio antes de consultar la base de datos (evita consultas con formato inválido).
- Búsquedas usando índices por referencia o identificador (no búsquedas por texto completo).
- Tiempo de respuesta objetivo: < 0,5 s para la validación usuario final / prescriptor; < 200-300 ms en percentil 95 para consultas internas.

### 7.3 Escalabilidad de servicios

**Principios de escalado:**

- Cada servicio escala de forma independiente: agregar más instancias de un servicio no requiere escalar otros
- Sin estado en servidores: las sesiones y datos se almacenan externamente (base de datos, caché), permitiendo múltiples instancias
- Balanceo de carga: distribuir peticiones entre múltiples instancias del mismo servicio
- Caché en la aplicación: almacenar datos consultados frecuentemente en memoria del servicio para reducir carga en base de datos

## 8. Monitoreo y observabilidad

### 8.1 Monitoreo de sincronización

**Métricas a registrar:**

- Frecuencia de ejecución de sincronizaciones
- Tasa de éxito: porcentaje de sincronizaciones completadas correctamente
- Tiempo de procesamiento: duración de cada sincronización
- Errores y reintentos: número de errores y reintentos realizados
- Volumen de datos procesados: cantidad de registros insertados o actualizados

**Alertas a configurar:**

- Fallos en conexión FTP: cuando no se puede conectar al servidor de fábrica
- Errores en validación de datos: cuando los archivos descargados tienen formato incorrecto
- Sincronizaciones fallidas: cuando una sincronización completa falla
- Retrasos en sincronización: cuando una sincronización tarda más de lo esperado

### 8.2 Monitoreo de servicios

Cada servicio debe implementar monitoreo de:

- Uptime y disponibilidad: porcentaje de tiempo que el servicio está disponible
- Tiempo de respuesta: latencia de peticiones (percentiles 50, 95, 99)
- Errores y excepciones: número y tipo de errores y stack traces
- Uso de recursos: CPU, memoria, disco y red

### 8.3 Métricas de monitoreo como requisito al proveedor

> **Requisito añadido por RoiScroll en la revisión 16/12/2025.**

El proveedor debe entregar, como parte del alcance, un **sistema de monitoreo con métricas accionables** que permita identificar tempranamente problemas de capacidad, rendimiento o fiabilidad. Como mínimo:

- **Dashboard operacional** con los indicadores clave del sistema (uptime, latencias, tasa de error, colas pendientes, sincronizaciones con HubSpot, WordPress y la base de datos de referencias de fábrica).
- **Alertas proactivas** ante degradación (latencia fuera de SLO, tasa de error creciente, fallos de sincronización, colas HubSpot acumulándose).
- **Métricas de capacidad** (CPU, memoria, conexiones a BD, ancho de banda) y **proyecciones de crecimiento** para anticipar redimensionamientos.
- **Trazabilidad end-to-end** de los flujos de formulario hasta HubSpot: cuántos formularios se envían, cuántos llegan a HubSpot, cuántos fallan y por qué.
- **Retención mínima de logs** suficiente para diagnosticar incidencias a posteriori.

## 9. Migración y despliegue

### 9.1 Migración de datos existentes

**Base de datos centralizada:**

- Migración inicial de referencias desde fuentes actuales.
- Validación de integridad.
- Mapeo de formatos antiguos a nuevos.
- Proceso de migración documentado.

**Servicios:**

- Cada módulo migra sus datos según su plan.
- Integración gradual con la base de datos centralizada.
- Validación de funcionalidad tras migración.

**Condición del briefing:** la migración se hace **sin interrumpir el servicio actual**. El sistema viejo sigue funcionando mientras el nuevo se construye y valida. Se migran: contenido web, datos de distribuidores, historial de garantías y registros de mobiliario, y biblioteca de archivos. Se reemplazan: WordPress, portal de distribuidores actual (Laravel/Vue) y scripts manuales de carga.

### 9.2 Entornos y despliegue (requisito del briefing)

- **Tres entornos separados**: desarrollo, preproducción y producción. Cada uno con su propia base de datos.
- La rama principal despliega automáticamente a preproducción; el pase a producción requiere aprobación manual.
- **Backups diarios automáticos**, con retención mínima de 30 días y restauración documentada y probada.
- **Git desde el día 1**. El repositorio es propiedad de Santos.
- Ninguna credencial en el código fuente ni en el repositorio.
- Logging estructurado y alertas automáticas ante caídas o errores críticos.

### 9.3 Estrategia de despliegue

**Fases de despliegue:**

1. Despliegue de la base de datos centralizada y proceso de ingesta desde FTP.
2. Migración de datos iniciales desde fuentes actuales a la base de datos centralizada.
3. Despliegue de servicios uno por uno (web pública, Área distribuidor, Área profesional).
4. Integración gradual de cada servicio con la base de datos centralizada.
5. Validación y pruebas de cada módulo antes de continuar.
6. Go-live de cada módulo tras validación exitosa.

### 9.4 Post-lanzamiento

- **Garantía post-lanzamiento mínimo 3 meses** con SLA de respuesta definido (requisito del briefing).
- **Mantenimiento del WordPress actual** durante la construcción de la nueva plataforma: partida diferenciada. Solo actualizaciones críticas de seguridad, supervisión de disponibilidad e intervención ante incidencias; no incluye nuevas funcionalidades ni corrección de bugs existentes.
- **Rediseño visual** fuera del alcance de esta fase. La arquitectura debe permitir rediseño posterior sin tocar la lógica de negocio ni el modelo de datos.

## 10. Consideraciones técnicas (agnóstico)

### 10.1 Base de datos centralizada

**Requisitos funcionales:**

- Almacenar referencias e identificadores de forma estructurada.
- Responder consultas de validación en < 0,5 s y consultas internas en < 200-300 ms (percentil 95).
- Permitir escalado horizontal agregando más instancias (opcional, según volumen).
- Mantener alta disponibilidad: 99,9 % de uptime.
- Implementar backup diario automático con retención mínima de 30 días y proceso de recuperación documentado.

**El proveedor propone:**

- Tipo de base de datos (relacional, NoSQL, híbrida)
- Estrategia de replicación
- Estrategia de backup
- Estrategia de caché

### 10.2 Proceso de ingesta

**Requisitos funcionales:**

- Conexión FTP segura con servidor de fábrica.
- Procesamiento de CSV de fábrica (y otros formatos acordados).
- Validación de formato y estructura de archivos.
- Limpieza de datos: eliminar errores y normalizar formatos.
- Inserción de nuevos registros o actualización de existentes en la base de datos.
- Frecuencia mínima: **1 ingestión al día** (requisito del briefing). Registro de filas procesadas, descartadas o con error; alerta ante problemas.
- Logging completo de todas las operaciones para trazabilidad.

**El proveedor propone:**

- Tecnología para proceso de ingesta
- Estrategia de programación (cron, scheduler, etc.)
- Manejo de errores y reintentos
- Notificaciones

### 10.3 Interfaz de acceso

**Requisitos funcionales:**

- API o interfaz estándar para que los servicios realicen consultas
- Autenticación: verificar identidad del servicio que consulta
- Autorización: verificar permisos del servicio para el tipo de consulta
- Rate limiting: límite de consultas por tiempo para prevenir abuso
- Documentación completa de la API: endpoints, parámetros, respuestas y ejemplos

**El proveedor propone:**

- Tipo de interfaz (REST, GraphQL, gRPC, etc.)
- Estrategia de autenticación
- Estrategia de rate limiting
- Documentación de API

## 11. Preguntas para el proveedor

El proveedor debe responder en su propuesta:

1. **Base de datos centralizada:**

    - ¿Qué tipo de base de datos propone y por qué?
    - ¿Cómo garantiza el rendimiento de consultas (< 0,5 s para validaciones; < 200-300 ms para consultas internas)?
    - ¿Qué estrategia de replicación y alta disponibilidad propone?
    - ¿Cómo gestiona el backup y recuperación?

2. **Proceso de ingesta:**

    - ¿Qué tecnología propone para el proceso de ingesta desde FTP?
    - ¿Cómo maneja errores y reintentos?
    - ¿Qué frecuencia de sincronización propone?
    - ¿Cómo valida y limpia los datos recibidos?

3. **Interfaz de acceso:**

    - ¿Qué tipo de API o interfaz propone para acceso a la BD centralizada?
    - ¿Cómo implementa autenticación y autorización?
    - ¿Qué estrategia de rate limiting propone?
    - ¿Cómo documenta la API?

4. **Integración con servicios:**

    - ¿Cómo propone que los servicios consuman de la BD centralizada?
    - ¿Propone caché en cada servicio?
    - ¿Cómo garantiza la consistencia de datos?

5. **Arquitectura general:**

    - El cliente prefiere una **plataforma unificada bajo un único dominio con acceso único por roles**. ¿Cómo implementa el acceso único (SSO/autenticación centralizada) y la experiencia de plataforma única bajo el principio de **usuario global con permisos granulares**?
    - ¿Propone los 4 módulos (Web pública, Formulario de registro de mobiliario, Área profesional y Área distribuidor) en la misma plataforma o separados a nivel de servicio? ¿Cómo lo justifica respecto al objetivo de plataforma unificada?
    - ¿Bajo qué supuesto recomendaría un **subdominio** para captación profesional por motivos SEO?
    - ¿Qué estrategia de escalabilidad propone?
    - ¿Cómo deja la arquitectura preparada para la futura **integración con fábrica para consulta de pedidos** por parte de distribuidores?

6. **Migración:**

    - ¿Cuál es su plan de migración de datos existentes?
    - ¿Cómo valida la integridad de datos migrados?
    - ¿Qué estrategia de rollback propone?

7. **Monitoreo (requisito formal del cliente):**

    - ¿Qué herramientas de monitoreo propone?
    - ¿Cómo monitorea el proceso de sincronización (FTP, WordPress, HubSpot, base de datos de referencias de fábrica)?
    - ¿Qué dashboard operacional entrega y qué métricas expone?
    - ¿Qué alertas configura (umbrales, canales, escalado)?
    - ¿Cómo garantiza trazabilidad end-to-end de los envíos a HubSpot?
    - ¿Qué retención de logs propone?

8. **Seguridad:**

    - ¿Cómo protege el acceso a la BD centralizada?
    - ¿Qué medidas de seguridad implementa?
    - ¿Cómo cumple con RGPD?

## 12. Notas importantes

1. **Agnóstico a tecnologías**: el proveedor propone todas las decisiones técnicas (lenguajes, frameworks, bases de datos). Este documento define la estructura arquitectónica y los flujos, no las tecnologías específicas.
2. **Base de datos centralizada**: componente crítico del sistema. Debe soportar consultas frecuentes con tiempos de respuesta bajos, manejar grandes volúmenes de datos y estar disponible de forma continua.
3. **Proceso de ingesta**: debe ejecutarse automáticamente (mínimo 1 vez al día), registrar todas las operaciones para trazabilidad y manejar errores con reintentos y notificaciones.
4. **Independencia de módulos**: los cuatro módulos (Web pública, Formulario de registro de mobiliario, Área profesional, Área distribuidor) pueden implementarse en la misma plataforma o separados, siempre bajo el principio de plataforma unificada y usuario global con permisos granulares. El proveedor justifica su decisión.
5. **Escalabilidad**: la arquitectura permite escalar cada componente de forma independiente según su carga específica, sin afectar a otros componentes.
6. **Migración gradual y sin cortes**: la migración se realiza de forma gradual (módulo por módulo) y sin interrumpir el servicio actual, para minimizar riesgos y permitir validación continua.
7. **Rediseño visual fuera de alcance**: esta propuesta es de arquitectura. El rediseño visual se abordará en una fase posterior al lanzamiento; la arquitectura debe facilitarlo sin tocar lógica de negocio ni modelo de datos.
