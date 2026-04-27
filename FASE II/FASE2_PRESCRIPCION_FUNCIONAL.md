# Requisitos funcionales y reglas de negocio

## Área profesional — Programa de fidelización y registro de prescripciones

**Proyecto:** Auditoría tecnológica Santos — Fase 2
**Módulo:** Área profesional (incluye Programa de fidelización de prescriptores)
**Versión:** v2.2 (alineado con briefing DEF del cliente)
**Fecha:** 24 abr 2026

## Historial de revisiones

- **v2.0** (22 oct 2025): versión inicial entregada al cliente.
- **v2.1** (23 abr 2026): ajustes de coherencia tras la reunión 16/12/2025:
  - Alineación con el principio de plataforma unificada bajo un único dominio con acceso único por roles.
  - Integración con HubSpot alineada con el patrón unificado de formularios (formulario propio → capa lógica → API, con manejo de errores y reintentos).
- **v2.2** (24 abr 2026): alineación con el briefing oficial DEF:
  - Renombrado del módulo a **Área profesional** (el Programa de fidelización vive dentro).
  - Distinción entre rol `Profesional` (abierta) y rol `Prescriptor` (privada, activa tras primera referencia prescrita). Sin doble registro.
  - 5 idiomas canónicos (es, en, fr, nl, pt).
  - Umbrales y reglas del Programa de fidelización ajustados al briefing (umbrales por zona, 500 puntos bienvenida, media 4.800 por cocina, solo Diamante canjea).
  - Nombre de la entidad de datos: base de datos de referencias de fábrica.

## Introducción

Requisitos funcionales y reglas de negocio del **Área profesional** de Santos: espacio privado para arquitectos, interioristas y diseñadores. Dentro del Área profesional vive el **Programa de fidelización** por niveles y recompensas, que se activa cuando el profesional registra su primera referencia prescrita.

**Distinción conceptual (briefing §7):**

- **Área profesional (abierta):** cualquier profesional puede registrarse con sus datos (nombre, empresa, CIF/NIF, sector, país, ciudad, con qué distribuidor Santos trabaja). No requiere haber prescrito ninguna referencia. Al registrarse tiene acceso a ciertos contenidos y beneficios básicos. Rol: `Profesional`.
- **Área de prescriptores (privada):** se activa cuando el profesional registra su primera referencia prescrita. A partir de ese momento entra en el Programa de fidelización con nivel Bronce y tiene acceso a todas las funcionalidades del área. Rol: `Prescriptor`.
- **No hay doble registro:** un único usuario pasa de `Profesional` a `Prescriptor` al validar su primera referencia.

**Aclaración de módulos:** este documento se refiere al **Área profesional**. Módulo independiente de los otros tres que componen la plataforma:

- **Web pública**: sitio corporativo y acceso a las áreas privadas.
- **Área distribuidor**: gestión de distribuidores, garantías y archivos.
- **Formulario de registro de mobiliario**: registro por parte del consumidor final.

Los cuatro módulos comparten autenticación, gestión de usuarios e integraciones (HubSpot, base de datos de referencias de fábrica) bajo una plataforma unificada bajo un único dominio con acceso único por roles.

Documento agnóstico a tecnologías. Se enfoca en QUÉ debe hacer el sistema, no en CÓMO.

## 1. Contexto y estado actual

### 1.1 Contexto y objetivos

**Objetivos del sistema:**

- Habilitar el Área profesional (abierta) dentro del dominio de Santos para arquitectos, interioristas y diseñadores.
- Activar el Programa de fidelización (Área de prescriptores) cuando el profesional registra su primera referencia prescrita.
- Implementar el registro de mobiliario prescrito con validación contra la base de datos de referencias de fábrica.
- Implementar programa de fidelización por niveles (Bronce, Plata, Oro, Diamante) con recompensas diferenciadas.
- Integrar con HubSpot para gestión de contactos y seguimiento, sin bloquear al usuario ante fallos de sincronización.

**Objetivos del Programa de fidelización:**

- Que Santos sepa quiénes son los profesionales que prescriben su producto (hoy no lo sabe).
- Incentivar la prescripción continuada mediante niveles y recompensas.
- Reforzar el vínculo entre prescriptor y marca.
- Crear comunidad de prescriptores.

## 2. Requisitos funcionales

### 2.1 Autenticación y acceso

#### RFPRESC001: Acceso al Área profesional

- **Descripción:** acceso al Área profesional de Santos. El usuario entra como `Profesional` tras registrarse; pasa a rol `Prescriptor` automáticamente al validar su primera referencia prescrita (sin doble registro).
- **Criterios de aceptación:**

  - Autenticación (email/contraseña).
  - Registro de nuevos profesionales con los datos del briefing (nombre, empresa, CIF/NIF, sector, país, ciudad, con qué distribuidor Santos trabaja).
  - Recuperación de contraseña.
  - Gestión de perfil.
  - Multiidioma (5 idiomas: español, inglés, francés, holandés, portugués).

- **Prioridad:** alta.

#### RFPRESC002: Gestión de perfil

- **Descripción:** gestión del perfil del usuario (profesional o prescriptor) dentro del Área profesional.
- **Objetivos de negocio:**

  - Permitir al usuario mantener sus datos actualizados sin intervención administrativa.
  - Respetar la trazabilidad de consentimientos y preferencias.

- **Criterios de aceptación:**

  - Edición de datos personales (nombre, empresa, CIF/NIF, sector, país, ciudad, distribuidor Santos con el que trabaja).
  - Actualización de datos de contacto (email, teléfono).
  - Gestión de preferencias (idioma de la interfaz, idioma de comunicaciones, suscripciones).
  - Cambio de contraseña.
  - Visualización de los datos de la cuenta y del histórico de consentimientos aceptados.

- **Prioridad:** alta.

### 2.2 Dashboard de resumen

#### RFPRESC003: Dashboard principal

- **Descripción:** dashboard de resumen con información clave del prescriptor.
- **Objetivos de negocio:**

  - Mostrar información relevante de un vistazo.
  - Motivar el registro de referencias prescritas.
  - Mostrar progreso hacia el siguiente nivel.

- **Criterios de aceptación:**

  - Tarjetas informativas:

    - Total de registros realizados.
    - Puntos totales acumulados.
    - Nivel actual (Bronce, Plata, Oro, Diamante).
    - Puntos que faltan para el siguiente nivel.
    - Último registro validado (fecha de registro, referencia, identificador, distribuidor).
    - Recompensa más próxima que puede desbloquear.

  - Diseño responsive y accesible.
  - Actualización en tiempo real.
  - Gráficos de progreso (opcional).

- **Prioridad:** alta.

### 2.3 Registro de mobiliario prescrito

#### RFPRESC004: Formulario de registro de referencia prescrita

- **Descripción:** registro de mobiliario prescrito por el prescriptor. Antes de mostrar el formulario completo, el sistema valida que la combinación **referencia + identificador** existe en la base de datos de referencias de fábrica y no ha sido registrada previamente. La referencia lleva el prefijo `P-` (la P se coloca por programación, distingue la referencia de prescriptor de la de consumidor: `P-22-4/25` vs `22-4/25`).
- **Objetivos de negocio:**

  - Capturar información de proyectos prescritos.
  - Asignar puntos por registro.
  - Validar referencias contra la base de datos de referencias de fábrica.

- **Criterios de aceptación:**

  - Validación previa: si la combinación referencia + identificador no existe, o ya ha sido registrada, mostrar aviso claro y no mostrar el formulario.
  - Campos:

    - Referencia de mobiliario (prefijo `P-` antepuesto por programación).
    - Identificador.
    - Distribuidor Santos.
    - Código de distribuidor.
    - Tipología (desde la base de datos de referencias de fábrica).
    - Fecha de compra.
    - Datos personales del prescriptor.
    - Datos de contacto.
    - País / provincia / ciudad.
    - Cómo conoció la marca Santos.
    - Redes sociales / revistas (si aplica).

  - Al completar el registro ocurren **tres efectos automáticos**:

    - Los puntos se suman al saldo del prescriptor y se recalcula su nivel si corresponde.
    - El estado de la referencia en la base de datos de referencias de fábrica se actualiza a "prescrita".
    - Los puntos se suman al saldo del distribuidor (visibles en el Área distribuidor).

  - Confirmación de registro exitoso.
  - Soporte multiidioma (5 idiomas).

- **Prioridad:** alta.

#### RFPRESC005: Validación de referencias prescritas

- **Descripción:** validación de la combinación referencia + identificador contra la base de datos de referencias de fábrica antes de mostrar el formulario de registro.
- **Criterios de aceptación:**

  - Fuente: base de datos de referencias de fábrica (CSV de fábrica).
  - Prefijo `P-` antepuesto por programación para distinguir la referencia de prescriptor (`P-22-4/25`) de la de consumidor (`22-4/25`).
  - Validación en tiempo real mientras el usuario escribe.
  - Verificación de que la combinación referencia + identificador existe y no ha sido registrada previamente.
  - Verificación antes de mostrar el formulario completo.
  - Mensajes de error específicos y útiles (no un genérico "código incorrecto"):

    - "Referencia no encontrada".
    - "Referencia ya registrada".
    - "Formato incorrecto".

  - Ingestión automática del CSV de fábrica al menos una vez al día, con validación de formato y alerta ante fallos.
  - Caché de referencias válidas para respuesta rápida (< 0,5 s).

- **Prioridad:** alta.

#### RFPRESC006: Historial de registros

- **Descripción:** historial de registros realizados por el prescriptor.
- **Criterios de aceptación:**

  - Tabla con columnas:

    - Fecha de registro.
    - Distribuidor.
    - Referencia.
    - Identificador.
    - Estado de validación (validado, error, pendiente).
    - Puntos asociados.

  - Filtros por:

    - Fecha.
    - Distribuidor.
    - Estado.
    - Referencia.

  - Buscador por texto libre.
  - Ordenación por columnas.
  - Paginación.
  - Exportación a PDF y Excel.
  - Vista responsive.

- **Prioridad:** alta.

### 2.4 Sistema de puntos y niveles

#### RFPRESC007: Sistema de puntos

- **Descripción:** sistema de puntos basado en los registros de referencias prescritas. Los puntos asociados a cada referencia se obtienen de la base de datos de referencias de fábrica (media de 4.800 puntos por cocina; dato de referencia, no fijo).
- **Objetivos de negocio:**

  - Motivar el registro de referencias prescritas.
  - Recompensar la actividad.
  - Clasificar a los prescriptores en niveles.

- **Criterios de aceptación:**

  - **Asignación de puntos:**

    - Al registrar la primera referencia: 500 puntos extra de bienvenida.
    - Cada referencia registrada suma los puntos asociados a esa referencia en la base de datos de referencias de fábrica (media de 4.800 puntos por cocina).

  - Cálculo automático de puntos totales.
  - Actualización en tiempo real.
  - Historial de puntos (cuándo y por qué se ganaron).
  - Visualización clara de puntos acumulados.

- **Prioridad:** alta.

#### RFPRESC008: Sistema de niveles

- **Descripción:** clasificación de los prescriptores en **cuatro niveles** (Bronce, Plata, Oro, Diamante) según los puntos acumulados. Los umbrales son distintos según la zona geográfica.
- **Objetivos de negocio:**

  - Crear niveles de fidelización.
  - Ofrecer beneficios diferenciados por nivel.
  - Motivar el progreso hacia niveles superiores.

- **Criterios de aceptación:**

  - **Niveles y umbrales:**

    | Nivel | España y Portugal | Resto de mercados |
    |---|---|---|
    | Bronce | 0 – 20.000 | 0 – 30.000 |
    | Plata | 20.001 – 40.000 | 30.001 – 60.000 |
    | Oro | 40.001 – 60.000 | 60.001 – 90.000 |
    | Diamante | ≥ 60.001 | ≥ 90.001 |

  - Bronce se alcanza al registrar la primera referencia prescrita.
  - Solo el nivel Diamante funciona con canje de puntos por recompensas específicas. Bronce, Plata y Oro son beneficios automáticos por nivel.
  - Asignación automática de nivel según puntos.
  - Visualización del nivel actual.
  - Indicador de progreso hacia el siguiente nivel.
  - Pérdida de nivel por inactividad > 1 año sin registrar ninguna referencia: baja un nivel. Si estaba en Bronce, sale del programa.

- **Prioridad:** alta.

#### RFPRESC009: Gestión de inactividad

- **Descripción:** gestión de la inactividad de los prescriptores.
- **Criterios de aceptación:**

  - Detección de inactividad > 1 año sin registrar ninguna referencia.
  - Degradación automática a un nivel inferior.
  - Prescriptores en Bronce con inactividad > 1 año salen del programa.
  - Notificación antes de la degradación (opcional).
  - Registro de cambios de nivel.

- **Prioridad:** media.

### 2.5 Beneficios por nivel

Los beneficios se acumulan: cada nivel incluye los del anterior. Bronce, Plata y Oro son **beneficios automáticos por nivel**. Solo **Diamante** funciona adicionalmente con canje de puntos por recompensas específicas.

#### RFPRESC010: Beneficios nivel Bronce

- **Descripción:** beneficios automáticos del nivel Bronce.
- **Criterios de aceptación:**

  - **Beneficios incluidos:**

    - Difusión de proyectos en redes sociales y revistas de la marca.
    - Acceso preferente a novedades.
    - Entradas a eventos en los que participa la marca.
    - Acceso a documentación técnica y newsletters.
    - Asistencia a eventos del distribuidor (showcookings, exposiciones).

  - Visualización clara de los beneficios disponibles.
  - Acceso automático sin canje de puntos.

- **Prioridad:** alta.

#### RFPRESC011: Beneficios nivel Plata

- **Descripción:** beneficios automáticos del nivel Plata (incluye los de Bronce).
- **Criterios de aceptación:**

  - **Beneficios incluidos:**

    - Todos los beneficios de Bronce.
    - Formaciones en grupo organizadas por la marca:

      - Sostenibilidad.
      - Ergonomía.
      - Iluminación.
      - Materiales.

    - Mesas redondas con expertos.
    - Kit básico de muestras.

  - Visualización clara de los beneficios disponibles.
  - Gestión de inscripciones a formaciones.

- **Prioridad:** alta.

#### RFPRESC012: Beneficios nivel Oro

- **Descripción:** beneficios automáticos del nivel Oro (incluye los de Plata y Bronce).
- **Criterios de aceptación:**

  - **Beneficios incluidos:**

    - Todos los beneficios de Plata y Bronce.
    - Participación en eventos como ponente o en nombre de su estudio.
    - Visitas a fábrica.
    - Reportajes fotográficos con difusión en prensa, redes y web Santos.
    - Caja de muestras.

  - Visualización y gestión de beneficios.

- **Prioridad:** alta.

#### RFPRESC013: Beneficios nivel Diamante

- **Descripción:** beneficios del nivel Diamante (incluye los de Oro, Plata y Bronce) más sistema de canje de puntos.
- **Criterios de aceptación:**

  - **Beneficios incluidos:**

    - Todos los beneficios de Oro, Plata y Bronce con trato más exclusivo.
    - Posibilidad de impartir formaciones.
    - Participación en la organización de eventos exclusivos.
    - Programa de viajes (visitas a fábrica, ferias como Casa Decor, eventos tipo "Carácter Atlántico").
    - Caja de muestras personalizada con nombre grabado.
    - Carro de muestras Santos para el estudio.
    - Reportaje fotográfico y vídeo profesional con difusión en la web del distribuidor.

  - **Sistema de canje (exclusivo de Diamante):**

    - Los beneficios específicos se canjean con puntos.
    - Visualización del coste en puntos de cada recompensa.
    - Canje en un clic con modal de confirmación.

  - Visualización clara de beneficios y costes.

- **Prioridad:** alta.

### 2.6 Canje de recompensas (nivel Diamante)

#### RFPRESC014: Visualización de recompensas

- **Descripción:** recompensas disponibles para canje por puntos, exclusivo del nivel Diamante.
- **Criterios de aceptación:**

  - Panel con visualización clara de recompensas.
  - Tabla o tarjetas con:

    - Nombre de la recompensa.
    - Puntos requeridos.
    - Estado de disponibilidad según saldo actual.
    - Acción "Canjear" o "Canjeado".

  - Diseño responsive (escritorio y móvil).
  - Imágenes de las recompensas.
  - Tipografía clara e iconos.
  - Estados visuales:

    - Disponible → acción activa.
    - No disponible → acción deshabilitada.
    - Ya canjeado → acción deshabilitada con texto "Canjeado".

  - El diseño deja claro qué puede canjear ya y qué le falta para lo siguiente.

- **Prioridad:** alta.

#### RFPRESC015: Proceso de canje

- **Descripción:** canje en un clic, exclusivo del nivel Diamante.
- **Criterios de aceptación:**

  - Botón "Canjear" en cada recompensa disponible.
  - Al pulsar: modal de confirmación con "¿Deseas canjear X puntos por esta recompensa?".
  - Al confirmar:

    - Descuento automático de puntos del saldo total.
    - Registro del canje en la base de datos.
    - Actualización en HubSpot: nivel (`p_nivel`), recompensa canjeada (`p_beneficio_canjeado`) y puntos totales (`p_total_puntos`).
    - El botón pasa a "Canjeado" y se desactiva.
    - Mensaje de éxito o error.

  - Proceso rápido, claro y sin pasos intermedios.
  - Usabilidad alta en móvil y escritorio.

- **Prioridad:** alta.

#### RFPRESC016: Historial de canjes

- **Descripción:** historial de canjes consultable por el prescriptor.
- **Criterios de aceptación:**

  - Tabla con columnas:

    - Fecha.
    - Recompensa.
    - Puntos usados.
    - Estado (realizado, pendiente, cancelado).

  - Filtros por fecha y estado.
  - Buscador.
  - Exportación a PDF y Excel (opcional).

- **Prioridad:** media.

### 2.7 Preguntas frecuentes

#### RFPRESC017: Preguntas frecuentes

- **Descripción:** sección de FAQs editables desde el CMS.
- **Criterios de aceptación:**

  - Preguntas frecuentes sobre:

    - ¿Cómo consigo puntos?
    - ¿Cuánto tarda en validarse un registro?
    - ¿Dónde puedo ver mis beneficios disponibles?
    - ¿Los puntos caducan?
    - ¿Puedo transferir mis puntos?
    - ¿Cómo cambio de nivel?
    - ¿Qué pasa si estoy inactivo más de un año?

  - Respuestas editables desde el CMS sin intervención técnica.
  - Diseño accesible y fácil de navegar.
  - Buscador en las FAQs.
  - Soporte multiidioma (5 idiomas).

- **Prioridad:** media.

### 2.8 Integración con HubSpot

> **Nota de arquitectura:** la integración con HubSpot sigue el patrón unificado definido en la Propuesta de Arquitectura: formulario propio → capa lógica intermedia → API de HubSpot, con reintentos, trazabilidad y manejo de errores explícito. **No se usan formularios nativos de HubSpot embebidos.** Un fallo en la sincronización nunca impide que el usuario complete un registro (briefing §9).

#### RFPRESC018: Sincronización con HubSpot

- **Descripción:** cada registro de prescripción crea o actualiza un contacto en HubSpot con las propiedades del programa. Los puntos totales y el nivel actual en HubSpot se actualizan en cada registro o canje.
- **Criterios de aceptación:**

  - Integración mediante la API de HubSpot desde una capa lógica del backend (no envío directo desde el navegador ni formularios nativos de HubSpot).
  - Normalización y validación de datos en la capa lógica antes del envío.
  - **Propiedades del programa sincronizadas (briefing §8):**

    - Referencia (`p_referencia`).
    - Identificador (`p_identificador`).
    - Distribuidor (`p_distribuidor_santos`).
    - Código de distribuidor (`p_codigo_distribuidor`).
    - Puntos del registro (`p_puntos`, `p_valor_puntos`).
    - Tipología de producto (`p_tipologia`, `p_grupo_santos_registro_mobiliario`).
    - Fecha de compra (`p_fecha_ano_compra`).
    - Fecha de registro (`p_fecha_registro_mobiliario`).
    - Puntos totales acumulados (`p_total_puntos`).

  - **Propiedades visibles en formulario:**

    - `firstname`, `lastname`, `address`, `phone`.
    - `pais_region_lista` (ES) / `pais_en_lista_registro_producto` (otros).
    - `provincia`, `city`.
    - Campos de "cómo conociste la marca".

  - **Propiedades adicionales:**

    - `p_total_puntos`: actualización automática en cada registro o canje.
    - `p_beneficio_canjeado`: al realizar un canje.
    - `p_nivel`: nivel actual (Bronce, Plata, Oro, Diamante), actualizado en cada registro o canje.

  - Sincronización automática al registrar referencia prescrita.
  - Sincronización automática al canjear puntos.
  - Actualización de `p_total_puntos` y `p_nivel` en cada evento.
  - Reintentos automáticos en caso de error.
  - Logging de sincronizaciones y visibilidad de errores en el panel de administración.
  - HubSpot puede enviar eventos de vuelta a la plataforma para desencadenar acciones (sincronización bidireccional).

- **Prioridad:** alta.

#### RFPRESC019: Formularios propios del área

- **Descripción:** formularios propios del Área profesional. No se usan formularios nativos de HubSpot embebidos. Los datos se envían a la capa lógica interna, que a su vez los propaga a HubSpot vía API.
- **Criterios de aceptación:**

  - Formularios propios en 5 idiomas:

    - Español (es).
    - Inglés (en).
    - Francés (fr).
    - Holandés (nl).
    - Portugués (pt).

  - Mapeo claro de campos del formulario a propiedades de HubSpot (ver RFPRESC018).
  - Validación antes del envío (cliente + capa lógica).
  - Manejo de errores visible para el usuario: si la sincronización con HubSpot falla, el sistema lo indica y reintenta sin perder datos.
  - El usuario puede completar el registro aunque la sincronización con HubSpot falle.
  - Confirmación de envío exitoso.

- **Prioridad:** alta.

### 2.9 Actualización de estado y saldo del distribuidor

#### RFPRESC020: Actualización de referencias prescritas y saldo del distribuidor

- **Descripción:** al registrarse una referencia prescrita, el estado en la base de datos de referencias de fábrica se actualiza a "prescrita" y los puntos correspondientes se suman al saldo del distribuidor asociado (visible en el Área distribuidor).
- **Criterios de aceptación:**

  - Al completar el registro del prescriptor, la referencia pasa a estado "prescrita" en la base de datos de referencias de fábrica.
  - Los puntos se suman al saldo del distribuidor y quedan visibles en su Área distribuidor (saldo actual + historial de movimientos).
  - Sincronización automática.
  - Logging de actualizaciones.

- **Prioridad:** media.

### 2.10 Gestión de profesionales existentes

#### RFPRESC021: Migración e invitación de profesionales existentes

- **Descripción:** en el momento del lanzamiento hay profesionales ya registrados. El sistema tiene que dar soporte a tres situaciones (briefing §8).
- **Criterios de aceptación:**

  - **Caso a) Profesionales ya identificados como prescriptores en la base de datos de Santos:** email con invitación para completar su perfil y registrar una referencia, accediendo así al Programa de fidelización.
  - **Caso b) Profesionales registrados sin identificar como prescriptores:** invitación por email para completar su perfil.
  - **Caso c) Profesionales en HubSpot no registrados en el área:** campaña de captación diferenciada.
  - Trazabilidad del estado de cada invitación (enviada, aceptada, rechazada, sin respuesta).

- **Prioridad:** alta.

### 2.11 Panel de administración del Programa de fidelización

#### RFPRESC022: Panel de administración

- **Descripción:** al igual que el Área distribuidor, el Programa de fidelización cuenta con una vista general del estado del sistema para consulta interna por parte del equipo Santos.
- **Criterios de aceptación:**

  - Vista general: registros recientes, errores de sincronización con HubSpot pendientes.
  - Gestión de usuarios (profesionales y prescriptores).
  - Gestión del catálogo de recompensas.
  - Gestión de canjes (incluida la aprobación cuando aplique).
  - Acceso restringido a los roles `Administrador Santos` y, con vista acotada, `Empleado Santos con permisos` (solo sus distribuidores asignados y la actividad asociada: garantías, puntos, canjes).
  - Exportación de listados.

- **Prioridad:** alta.

### 2.12 Frontend y experiencia de usuario

#### RFPRESC023: Diseño responsive y accesible

- **Descripción:** diseño responsive y accesible.
- **Criterios de aceptación:**

  - Diseño responsive (escritorio, tablet, móvil).
  - Accesibilidad WCAG 2.1 AA.
  - Navegación intuitiva.
  - Carga rápida de páginas.
  - Experiencia de usuario optimizada.

- **Prioridad:** alta.

#### RFPRESC024: Soporte multiidioma

- **Descripción:** soporte para 5 idiomas.
- **Criterios de aceptación:**

  - Español (es).
  - Inglés (en).
  - Francés (fr).
  - Holandés (nl).
  - Portugués (pt).
  - Cambio de idioma desde la interfaz.
  - Contenido traducido completo.
  - Formularios en cada idioma.

- **Prioridad:** alta.

## 3. Reglas de negocio

### 3.1 Reglas del sistema de puntos

#### RNPRESC001: Puntos de bienvenida

- **Regla:** al registrar la primera referencia, el prescriptor recibe 500 puntos extra de bienvenida, además de los puntos asociados a esa referencia.
- **Prioridad:** alta.

#### RNPRESC002: Asignación de puntos por referencia

- **Regla:** cada referencia registrada suma al saldo del prescriptor los puntos asociados a esa referencia en la base de datos de referencias de fábrica. La media de referencia es 4.800 puntos por cocina (no es un valor fijo).
- **Prioridad:** alta.

#### RNPRESC003: Asignación automática de nivel

- **Regla:** el nivel se asigna automáticamente según los puntos acumulados, con umbrales diferenciados por zona geográfica (España y Portugal vs. resto de mercados).
- **Requisitos:**

  - Bronce: 0–20.000 (ES/PT) | 0–30.000 (resto). Se alcanza al registrar la primera referencia.
  - Plata: 20.001–40.000 (ES/PT) | 30.001–60.000 (resto).
  - Oro: 40.001–60.000 (ES/PT) | 60.001–90.000 (resto).
  - Diamante: ≥ 60.001 (ES/PT) | ≥ 90.001 (resto).

- **Prioridad:** alta.

#### RNPRESC004: Pérdida de nivel por inactividad

- **Regla:** más de 1 año sin registrar ninguna referencia implica bajada de un nivel. Si el prescriptor estaba en Bronce, sale del programa.
- **Requisitos:**

  - Degradación automática a un nivel inferior.
  - Salida del programa si el prescriptor estaba en Bronce.

- **Prioridad:** media.

### 3.2 Reglas de canje (nivel Diamante)

#### RNPRESC005: Canje exclusivo del nivel Diamante

- **Regla:** solo el nivel Diamante puede canjear puntos por recompensas. Bronce, Plata y Oro son beneficios automáticos por nivel, no canjeables.
- **Requisitos:**

  - Validación de puntos suficientes.
  - Descuento automático del saldo.
  - Actualización en HubSpot (`p_total_puntos`, `p_beneficio_canjeado`, `p_nivel`).

- **Prioridad:** alta.

#### RNPRESC006: Prevención de duplicados en canjes

- **Regla:** una recompensa ya canjeada queda desactivada ("Canjeado") y no puede canjearse de nuevo cuando aplique esa condición.
- **Prioridad:** media.

### 3.3 Reglas de validación

#### RNPRESC007: Prevención de duplicados en registros

- **Regla:** cada combinación referencia + identificador solo puede registrarse una vez.
- **Requisitos:**

  - Validación antes de mostrar el formulario de registro.
  - Mensaje claro si la combinación ya está registrada.

- **Prioridad:** alta.

#### RNPRESC008: Validación de combinación contra la base de datos de referencias de fábrica

- **Regla:** antes de mostrar el formulario de registro, el sistema valida que la combinación referencia + identificador existe en la base de datos de referencias de fábrica. La referencia lleva el prefijo `P-` antepuesto por programación para distinguir la prescripción (`P-22-4/25`) de la del consumidor (`22-4/25`).
- **Requisitos:**

  - Consulta a la base de datos de referencias de fábrica.
  - Mensajes de error específicos ("Referencia no encontrada", "Referencia ya registrada", "Formato incorrecto").

- **Prioridad:** alta.

### 3.4 Reglas de integración

#### RNPRESC009: Sincronización con HubSpot

- **Regla:** la sincronización con HubSpot tiene que ser robusta y no bloqueante. Un fallo nunca impide que el usuario complete un registro.
- **Requisitos:**

  - Reintentos automáticos.
  - Logging de fallos.
  - Alertas de errores en el panel de administración.
  - Tasa de éxito objetivo > 99 %.

- **Prioridad:** alta.

#### RNPRESC010: Actualización de puntos totales y nivel

- **Regla:** `p_total_puntos` y `p_nivel` se actualizan en HubSpot en cada registro o canje.
- **Requisitos:**

  - Actualización automática.
  - Consistencia entre la plataforma y HubSpot.

- **Prioridad:** alta.

### 3.5 Reglas de rendimiento y disponibilidad

#### RNPRESC011: Tiempo de validación de referencia

- **Regla:** la validación de la combinación referencia + identificador debe responder en menos de 0,5 segundos (briefing §10).
- **Prioridad:** alta.

#### RNPRESC012: Uptime del servicio

- **Regla:** 99,9 % de disponibilidad (menos de 45 minutos de caída al mes).
- **Prioridad:** alta.

## 4. Priorización

### Prioridad alta (crítico — debe cumplirse)

**Requisitos funcionales:**

- RFPRESC001 a RFPRESC008, RFPRESC010 a RFPRESC015, RFPRESC018, RFPRESC019, RFPRESC021, RFPRESC022, RFPRESC023, RFPRESC024.

**Reglas de negocio:**

- RNPRESC001 a RNPRESC003, RNPRESC005, RNPRESC007 a RNPRESC012.

### Prioridad media (importante — recomendado)

**Requisitos funcionales:**

- RFPRESC009, RFPRESC016, RFPRESC017, RFPRESC020.

**Reglas de negocio:**

- RNPRESC004, RNPRESC006.

## 5. Dependencias

### Dependencias técnicas

- **RFPRESC004** (formulario de registro) depende de **RFPRESC005** (validación de referencias).
- **RFPRESC007** (sistema de puntos) depende de **RFPRESC004** (registro de referencia prescrita).
- **RFPRESC008** (sistema de niveles) depende de **RFPRESC007** (sistema de puntos).
- **RFPRESC015** (canje) depende de **RFPRESC008** (nivel Diamante).
- **RFPRESC018** (HubSpot) depende de **RFPRESC004** y **RFPRESC015** (registros y canjes).

### Dependencias de negocio

- **RNPRESC001** y **RNPRESC002** (puntos) son críticos para **RNPRESC003** (asignación de nivel).
- **RNPRESC009** (sincronización HubSpot) es crítica para la integridad de datos.

## 6. Métricas de éxito

### KPIs principales (orientativos)

Indicadores de seguimiento del programa de fidelización. Los umbrales concretos los propone el proveedor en su oferta sobre un dato base validado con GA4 e HubSpot; las cifras de abajo son orientativas para calibrar expectativas internas.

- Registros de mobiliario prescrito mensuales (orientativo: > 100).
- Prescriptores activos (orientativo: > 200).
- Tasa de finalización del registro de prescripción: el proveedor propone umbral con dato base validado.
- Engagement en el programa (orientativo: > 60 % de prescriptores activos).

### KPIs técnicos (obligatorios)

- Validación de referencia + identificador: < 0,5 s.
- Disponibilidad: > 99,9 %.
- Sincronización HubSpot: > 99 % de éxito.

### KPIs de negocio (objetivos)

- Prescriptores en nivel Oro o Diamante: > 20 %.
- Canjes realizados (Diamante): > 10 mensuales.
- Satisfacción de los prescriptores: > 4,5 / 5.

## 7. Información para dimensionamiento

### Volumen esperado

- **Prescriptores:** ~200-500 (estimación inicial).
- **Registros mensuales:** ~100-200 (objetivo).
- **Referencias en catálogo:** a inventariar a partir del CSV de fábrica.

### Integraciones requeridas

- HubSpot API (obligatoria).
- Base de datos de referencias de fábrica (CSV de fábrica, ingestión ≥ 1 vez/día).
- Datos del Área distribuidor (para actualización de estado "prescrita" y saldo del distribuidor).

### Equipo de Santos

- Usuarios del sistema: profesionales y prescriptores (arquitectos, interioristas, diseñadores).
- Equipo técnico: a definir.
- Necesidad de formación: sí (uso del sistema y del panel de administración).

## 8. Notas importantes

1. **Agnóstico a tecnologías:** no se especifican tecnologías concretas. El proveedor propone el stack.
2. **Relación con otros módulos:** este módulo (Área profesional) es independiente del Área distribuidor y del Formulario de registro de mobiliario, pero comparte autenticación, gestión de usuarios e integraciones.
3. **Plataforma unificada:** preferencia del cliente por una plataforma unificada bajo un único dominio con acceso único por roles y permisos granulares.
4. **Integración HubSpot:** patrón formulario propio → capa lógica → API de HubSpot, con reintentos. Un fallo nunca bloquea al usuario.
5. **Formación:** el proveedor debe incluir formación del equipo Santos.
6. **Documentación:** se requiere documentación técnica y manual de usuario.

## 9. Preguntas para el proveedor

El proveedor debe responder en su propuesta:

1. ¿Qué stack tecnológico propone y por qué?
2. ¿Cómo resuelve el acceso único por roles para Área profesional, Área distribuidor y Formulario de registro de mobiliario?
3. ¿Cómo garantiza la validación de referencias y la prevención de duplicados en < 0,5 s?
4. ¿Cuál es su estrategia de sincronización con HubSpot? ¿Cómo garantiza que un fallo nunca bloquee al usuario?
5. ¿Cómo gestiona la ingestión diaria del CSV de fábrica?
6. ¿Qué incluye su propuesta para el sistema de puntos, niveles y umbrales por zona geográfica?
7. ¿Cómo implementa el sistema de canje para el nivel Diamante?
8. ¿Cómo asegura el cumplimiento del RGPD (consentimientos con fecha, IP y versión; derecho al olvido; exportación de datos)?
9. ¿Qué garantías ofrece sobre rendimiento (< 0,5 s validación) y disponibilidad (99,9 %)?
10. ¿Cómo dimensiona la infraestructura para el volumen esperado?
