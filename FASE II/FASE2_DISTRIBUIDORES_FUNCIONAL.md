# Requisitos funcionales y reglas de negocio

## Área distribuidor

**Proyecto:** Auditoría tecnológica Santos — Fase 2  
**Módulo:** Área distribuidor  
**Versión:** v2.2 (Agnóstico, alineado con briefing DEF)  
**Fecha:** 24 abr 2026  
**Fuente:** Análisis código fuente del portal actual (Laravel) + briefing oficial Santos (DDM_SANTOS_BRIEFING_PROVEEDOR_DEF) + revisión cliente

## Historial de revisiones

- **v2.0** (22 oct 2025): versión inicial entregada al cliente.
- **v2.1** (23 abr 2026): incorporación de correcciones del cliente sobre v2.0 (reunión 16/12/2025 y notas internas AAP sobre el PDF).
- **v2.2** (24 abr 2026): alineación con el briefing oficial del cliente (versión DEF). El briefing prevalece sobre las notas AAP cuando hay conflicto. Cambios principales respecto a v2.1:
  - Nomenclatura alineada con el briefing: **Área distribuidor** (no "Intranet" / "Portal"), **Registro de mobiliario**, **Base de datos de referencias de fábrica**.
  - **5 idiomas** (se restaura holandés): español, inglés, francés, holandés, portugués.
  - Modelo de roles ampliado: se distingue **Empleado Santos** (sin permisos de gestión) y **Empleado Santos con permisos** (con acceso a ficha, actividad —garantías, puntos, canjes— y archivos de sus distribuidores asignados). Principio de **usuario global con permisos granulares**: un mismo user_id puede combinar capacidades de distribuidor, prescriptor, empleado, etc.
  - Biblioteca de archivos alineada con briefing: descarga individual o en ZIP, previsualización de PDF e imágenes, metadatos traducibles a los 5 idiomas, aceptación registrada de condiciones de uso para fotografías y vídeos restringidos.
  - **Cambio de contraseña periódico obligatorio** (cada 6 meses como mínimo).
  - **Emails automáticos**: bienvenida y activación, recordatorio de cambio de contraseña, confirmación de garantía registrada, confirmación de canje de puntos, aviso a admin de canjes pendientes.
  - **Sistema de puntos del distribuidor** por prescripciones de sus prescriptores: saldo e historial de movimientos. Recompensa anual (probable) según puntos acumulados.
  - **Sección de prescriptores dentro del Área distribuidor**: explicación del programa, buscador de referencias con prescriptor asociado, materiales de apoyo, consulta de registros de prescripción de su red.
  - **Panel de administración**: vista general (registros recientes, garantías, errores de sincronización con HubSpot pendientes). Gestión de usuarios, archivos, recompensas y canjes.
  - Integración central con **HubSpot CRM** y con la **Base de datos de referencias de fábrica (CSV de fábrica)** en lugar de sincronización WordPress. El sistema actual (WordPress + Laravel) se reemplaza.
  - Pasarela de pago Redsys: se mantiene fuera de alcance.
  - Presupuesto, plazo y coste de infraestructura: los propone el proveedor según briefing DEF §13, no se fijan desde este documento.

## Introducción

Requisitos funcionales y reglas de negocio para el módulo **Área distribuidor** de la nueva plataforma Santos. Área privada donde los distribuidores acceden a documentación, a sus referencias registradas y con ampliación de garantía, a las referencias registradas por sus prescriptores y al sistema de puntos asociado.

**Aclaración de módulos:** este documento se refiere al **Área distribuidor**, que forma parte de la plataforma junto con:

- **Web pública** (sitio corporativo).
- **Formulario de registro de mobiliario** (flujo de registro de consumidor final tras la compra).
- **Área profesional** con el **Programa de fidelización** para prescriptores.

Los cuatro módulos comparten autenticación, gestión de usuarios e integraciones con HubSpot y la Base de datos de referencias de fábrica. El modelo de permisos es **un usuario global con permisos granulares** por punto de la aplicación: un mismo individuo puede acumular capacidades (distribuidor, prescriptor, empleado, etc.) según su relación con Santos.

Documento agnóstico a tecnologías. Se enfoca en qué debe hacer el sistema, no en cómo.

## 1. Contexto y estado actual

### 1.1 Contexto y objetivos

**Objetivos del sistema:**

- Centralizar la gestión de la red de distribuidores desde un único punto.
- Proporcionar acceso controlado a la biblioteca de archivos, documentación técnica y recursos comerciales según el perfil del usuario y sus permisos.
- Gestionar y consultar garantías de mobiliario registrado, permitiendo seguimiento por distribuidor.
- Dar visibilidad al distribuidor sobre las referencias registradas por sus prescriptores y sobre el saldo e historial de puntos acumulados por esas prescripciones.
- Facilitar la distribución de recursos comerciales (catálogos, fichas técnicas, imágenes, vídeos, presentaciones, ZIPs).
- Integrar con HubSpot CRM y con la Base de datos de referencias de fábrica para mantener consistencia de datos entre sistemas.
- Optimizar el acceso a información para los distribuidores, reduciendo tiempo de búsqueda y mejorando eficiencia operativa.

**Necesidades identificadas:**

- Los distribuidores necesitan acceso rápido a documentación actualizada (fichas técnicas, catálogos, imágenes de productos, vídeos, condiciones de uso).
- Los administradores requieren herramientas para gestionar usuarios, archivos, garantías, recompensas y canjes de forma eficiente, con una vista general del sistema.
- La información de mobiliario y garantías debe quedar vinculada a la Base de datos de referencias de fábrica (CSV de fábrica) para evitar inconsistencias.
- El sistema debe soportar los 5 idiomas del briefing para atender a la red internacional.
- Los empleados internos de Santos deben poder acceder a los contenidos del Área distribuidor; algunos, con permisos específicos, deben poder consultar la actividad (garantías, puntos, canjes) y archivos de los distribuidores asignados.

**Roles y permisos:**

Se sigue el modelo de **usuario global con permisos granulares**: un mismo user_id puede acumular capacidades según su relación con Santos. Los roles definidos en el briefing relevantes para este módulo son:

- **Administrador Santos**: acceso total a la plataforma. Gestiona usuarios de todos los tipos, archivos, configuración, catálogo de recompensas, canjes, y tiene visibilidad sobre todos los datos y eventos del sistema.
- **Empleado Santos**: perfil operativo interno con acceso a la visualización y descarga de contenidos del Área distribuidor. Sin permisos de gestión.
- **Empleado Santos con permisos**: perfil operativo interno con vista restringida. Accede a la visualización y descarga de contenidos del Área distribuidor y, además, ve los distribuidores que tiene asignados: ficha, actividad (garantías, puntos, canjes) y archivos. No gestiona usuarios ni configuración y no tiene visibilidad sobre distribuidores asignados a otros compañeros.
- **Distribuidor**: accede a su propio espacio en el Área distribuidor. Solo ve sus referencias, sus referencias con ampliación de garantía, sus archivos autorizados y las referencias registradas por sus prescriptores. No tiene visibilidad sobre otros distribuidores.

Los roles de Profesional, Prescriptor y Usuario final (consumidor) se definen en los módulos correspondientes (Área profesional y Formulario de registro de mobiliario), pero pueden coexistir con las capacidades anteriores sobre el mismo user_id gracias al modelo de permisos granulares.

## 2. Requisitos funcionales

### 2.1 Autenticación y acceso

#### RFDIST001: Autenticación de usuarios

- **Descripción:** sistema de autenticación seguro que identifica al usuario y le da acceso a las secciones del Área distribuidor autorizadas por sus permisos.
- **Objetivos de negocio:**

  - Garantizar acceso seguro al sistema.
  - Facilitar recuperación de acceso sin intervención administrativa.
  - Permitir al administrador dar de alta a nuevos usuarios mediante enlace de invitación sin tener que crear contraseñas manualmente.

- **Criterios de aceptación:**

  - Login con usuario/email y contraseña.
  - Validación de credenciales con mensajes de error claros.
  - Recuperación de contraseña por email con enlace seguro y temporal válido una sola vez.
  - **Enlace de invitación** generado por el administrador para dar de alta distribuidores nuevos sin crear la contraseña manualmente.
  - Gestión de sesiones con cierre automático tras un periodo de inactividad configurable.
  - Acceso único a la plataforma: el usuario accede con las mismas credenciales y ve únicamente las secciones para las que tiene permisos (modelo de usuario global con permisos granulares).
  - Soporte multiidioma en formularios de login (5 idiomas: español, inglés, francés, holandés, portugués).
  - Protección contra ataques de fuerza bruta (rate limiting).
  - Recordar sesión (opcional).

- **Prioridad:** alta.

#### RFDIST002: Gestión de perfil

- **Descripción:** permite al usuario consultar su información personal y gestionar sus preferencias de sesión (idioma, contraseña). Los datos maestros del distribuidor están bajo control del administrador.
- **Objetivos de negocio:**

  - Mantener el control administrativo sobre los datos maestros del distribuidor.
  - Permitir al usuario gestionar lo que no afecta a sus datos maestros (contraseña, idioma).

- **Criterios de aceptación:**

  - El distribuidor no puede editar sus datos maestros ni los de su empresa. Cualquier cambio debe solicitarse al administrador.
  - Cambio de contraseña con validación de la contraseña actual.
  - Actualización de preferencias de idioma con efecto inmediato en la interfaz.
  - Visualización de información de cuenta en modo consulta (nombre, email, empresa, fecha de registro, último acceso, permisos activos).
  - Confirmación visual de cambios guardados.
  - Administradores y empleados Santos pueden tener un nivel de autogestión distinto según defina Santos.

- **Prioridad:** alta.

### 2.2 Dashboard y navegación

#### RFDIST003: Panel de administración

- **Descripción:** panel de control principal para administradores Santos. Ofrece una vista general del estado del sistema y acceso directo a todas las funcionalidades administrativas.
- **Objetivos de negocio:**

  - Centralizar el acceso a todas las herramientas de gestión.
  - Dar al administrador una vista general inmediata del estado del sistema.
  - Reducir el tiempo de navegación entre secciones.

- **Criterios de aceptación:**

  - Vista general con: registros recientes de garantías, errores de sincronización con HubSpot pendientes de resolver, resumen de canjes de puntos pendientes de aprobación.
  - Acceso directo a todas las secciones administrativas desde un único punto:

    - Inicio (vista general del sistema).
    - Archivos (gestión de la biblioteca).
    - Categorías (organización de archivos).
    - Distribuidores (gestión de la red de distribución).
    - Empleados Santos (gestión de empleados internos y de sus permisos).
    - Administradores (gestión de usuarios administradores).
    - Garantías (consulta del mobiliario registrado).
    - Recompensas y canjes (gestión del sistema de puntos).

  - Vista responsive en desktop, tablet y móvil.
  - Indicadores visuales de secciones con actividad reciente.

- **Prioridad:** alta.

#### RFDIST004: Dashboard del distribuidor

- **Descripción:** panel principal del distribuidor en el Área distribuidor. Muestra de forma inmediata la información y accesos más relevantes para su operativa diaria.
- **Objetivos de negocio:**

  - Facilitar el acceso rápido a los recursos asignados.
  - Reducir el tiempo de búsqueda de documentación.
  - Dar visibilidad sobre las garantías del mobiliario vendido y los puntos acumulados por las prescripciones de sus prescriptores.

- **Criterios de aceptación:**

  - Acceso directo a los archivos asignados al distribuidor.
  - Navegación por categorías y subcategorías de la biblioteca de archivos.
  - Acceso al listado de referencias asociadas al código de fábrica del distribuidor y a sus garantías (filtrado automático).
  - Saldo actual de puntos acumulados por las prescripciones de sus prescriptores, con acceso al historial de movimientos.
  - Acceso a la sección de prescriptores del Área distribuidor.
  - Vista responsive optimizada para distintos dispositivos.
  - Resumen visual de archivos recientes o destacados.

- **Prioridad:** alta.

#### RFDIST005: Dashboard del empleado Santos

- **Descripción:** panel principal para empleados Santos. La vista depende de si el usuario tiene permisos asociados a una cartera de distribuidores.
- **Criterios de aceptación:**

  - **Empleado Santos** (sin permisos de gestión): acceso a la biblioteca de archivos del Área distribuidor (visualización y descarga) según restricciones por rol o por distribuidores definidas a nivel de archivo.
  - **Empleado Santos con permisos**: adicionalmente, acceso a los distribuidores que tiene asignados, incluyendo ficha, actividad (garantías, puntos, canjes) y archivos. No gestiona usuarios ni configuración y no ve distribuidores de otros compañeros.
  - Vista responsive.

- **Prioridad:** media.

### 2.3 Biblioteca de archivos

La biblioteca de archivos del Área distribuidor organiza la documentación por categorías y subcategorías. Los archivos pueden ser de cualquier tipo habitual: PDF, imágenes, vídeos, presentaciones y ZIPs. El acceso de cada usuario queda restringido por rol y por distribuidores específicos.

#### RFDIST006: Subida de archivos

- **Descripción:** permite al administrador subir y organizar archivos para distribución a la red de distribuidores.
- **Objetivos de negocio:**

  - Centralizar la gestión de documentación técnica y comercial.
  - Facilitar la distribución de recursos actualizados a toda la red.
  - Reducir el tiempo de administración mediante automatización del proceso.

- **Criterios de aceptación:**

  - Subida de archivos en múltiples formatos (PDF, imágenes, vídeos, presentaciones, documentos ofimáticos, ZIPs).
  - Subida múltiple (varios archivos simultáneos).
  - Asignación obligatoria a categoría y opcional a subcategoría durante la subida.
  - Generación automática de preview y thumbnail para imágenes y vídeos.
  - Nombres únicos automáticos si hay duplicado (evita sobrescritura accidental).
  - Validación de tipo de archivo permitido y tamaño máximo.
  - Soporte multiidioma: nombre, descripción y metadatos traducibles a los 5 idiomas.
  - Marcado opcional del archivo como "requiere aceptación de condiciones de uso" (aplica típicamente a fotografías y vídeos). Cuando está marcado, el distribuidor debe aceptar las condiciones antes de poder descargar.
  - Barra de progreso durante la subida.
  - Confirmación visual de archivos subidos correctamente.

- **Prioridad:** alta.

#### RFDIST007: Gestión del catálogo de archivos

- **Descripción:** herramientas para que el administrador gestione el catálogo completo de la biblioteca.
- **Objetivos de negocio:**

  - Mantener los archivos actualizados y organizados.
  - Facilitar la búsqueda y gestión de grandes volúmenes de archivos.
  - Controlar qué archivos están asignados a qué usuarios.

- **Criterios de aceptación:**

  - Listado completo con filtros por categoría, subcategoría, fecha, tipo.
  - Edición de metadatos (nombre, descripción, categoría) sin necesidad de volver a subir el archivo.
  - Reemplazo de archivo manteniendo metadatos y asignaciones existentes. Al reemplazar un archivo, el sistema actualiza automáticamente su fecha de modificación para que los distribuidores identifiquen el contenido actualizado.
  - Actualización de traducciones por idioma (nombres, descripciones y metadatos en los 5 idiomas).
  - Eliminación lógica (soft delete) para permitir recuperación.
  - Visualización de usuarios y distribuidores asignados a cada archivo.
  - Búsqueda por nombre, descripción o contenido (si aplica).
  - Ordenación por distintos criterios (nombre, fecha, tamaño).
  - Paginación para grandes volúmenes.

- **Prioridad:** alta.

#### RFDIST008: Asignación y restricciones de acceso a archivos

- **Descripción:** control de qué archivos o categorías son visibles para cada rol y para cada distribuidor específico.
- **Objetivos de negocio:**

  - Personalizar el acceso según las necesidades de cada distribuidor.
  - Controlar la distribución de información sensible o específica.
  - Facilitar la asignación masiva para eficiencia operativa.

- **Criterios de aceptación:**

  - Restricción de un archivo o categoría por rol (distribuidor, empleado Santos, empleado Santos con permisos) y/o por distribuidores específicos.
  - Asignación masiva: selección de múltiples archivos y asignación a múltiples usuarios o distribuidores.
  - Visualización clara de archivos asignados por usuario en el panel de gestión.
  - Desasignación individual o masiva.
  - Buscador de usuarios y distribuidores para asignar.
  - Confirmación visual de las asignaciones realizadas.

- **Prioridad:** alta.

#### RFDIST009: Visualización, previsualización y descarga de archivos

- **Descripción:** interfaz para que el distribuidor y el empleado Santos accedan, previsualicen y descarguen los archivos autorizados.
- **Objetivos de negocio:**

  - Reducir el tiempo de búsqueda de documentación.
  - Facilitar el acceso a los recursos comerciales y técnicos.
  - Mejorar la experiencia de usuario con previsualización y organización clara.

- **Criterios de aceptación:**

  - Navegación por categorías y subcategorías, con vista de árbol jerárquica.
  - **Previsualización integrada de PDF e imágenes** sin necesidad de descargar.
  - **Descarga individual** con un clic.
  - **Descarga múltiple en ZIP**: selección de varios archivos o de una categoría completa.
  - Vista en grid (iconos) o lista (detalles), intercambiables según preferencia.
  - Filtros por categoría, subcategoría, tipo de archivo, fecha.
  - Búsqueda por nombre o descripción.
  - Archivos mostrados con nombre, descripción y metadatos traducidos según el idioma del usuario.
  - Indicadores visuales de archivos nuevos o actualizados recientemente.
  - **Aceptación de condiciones de uso**: para los archivos que lo requieran (típicamente fotografías y vídeos), el sistema muestra las condiciones antes de permitir la descarga. La aceptación queda registrada (usuario, archivo, fecha y versión del texto aceptado).

- **Prioridad:** alta.

#### RFDIST010: Gestión de categorías de archivos

- **Descripción:** organización jerárquica de los archivos mediante categorías y subcategorías para facilitar la navegación.
- **Objetivos de negocio:**

  - Organizar grandes volúmenes de archivos de forma lógica.
  - Facilitar la navegación y la búsqueda por parte de los distribuidores.
  - Mantener una estructura organizativa clara y escalable.

- **Criterios de aceptación:**

  - Creación y edición de categorías y subcategorías (relación padre-hijo).
  - Logos por categoría para identificación visual rápida.
  - Traducción de nombres por idioma (5 idiomas).
  - Vista grid o lista configurable.
  - Disclaimers o notas informativas por categoría o subcategoría (avisos legales, instrucciones, condiciones de uso, etc.).
  - Eliminación con validación (no debe quedar ningún archivo activo asignado o mover antes).
  - Contador de archivos por categoría.
  - Reordenación de categorías.

- **Prioridad:** alta.

### 2.4 Gestión de distribuidores

#### RFDIST011: Listado de distribuidores

- **Descripción:** vista completa de la red de distribuidores con información relevante para la gestión administrativa.
- **Objetivos de negocio:**

  - Proporcionar visibilidad completa de la red de distribución.
  - Facilitar búsqueda y filtrado para una gestión eficiente.
  - Identificar el estado del distribuidor respecto a la Base de datos de referencias de fábrica (código de fábrica asociado).

- **Criterios de aceptación:**

  - Tabla con información de todos los distribuidores.
  - Columnas: nombre, email, código de fábrica, empresa (SCB/SEI), dirección, ciudad, provincia, país, web, activo, exclusivo, idioma preferido, fecha de creación.
  - Filtros por: empresa, país, provincia, activo/inactivo, exclusivo/no exclusivo.
  - Búsqueda por texto libre (nombre, email, código de fábrica).
  - Indicador de vinculación del distribuidor con la Base de datos de referencias de fábrica (existe código de fábrica y tiene referencias asociadas).
  - Ordenación por columnas.
  - Paginación para grandes volúmenes.
  - Exportación del listado completo.

- **Prioridad:** alta.

#### RFDIST012: Creación y edición de distribuidores

- **Descripción:** formulario completo para crear y editar información de distribuidores.
- **Objetivos de negocio:**

  - Mantener los datos de los distribuidores actualizados.
  - Automatizar el alta del usuario en el Área distribuidor cuando se da de alta un distribuidor.
  - Garantizar la consistencia con la Base de datos de referencias de fábrica.

- **Criterios de aceptación:**

  - Creación de nuevo distribuidor con formulario completo.
  - Edición de datos existentes con validación de cambios.
  - Campos: nombre, email, usuario, código de fábrica, empresa, dirección, código postal, ciudad, provincia, país, teléfono, fax, web, coordenadas GPS, activo, exclusivo, slug.
  - Creación automática del usuario en el Área distribuidor al dar de alta el distribuidor (evita duplicación manual).
  - Envío automático de email con enlace de activación de contraseña al crear el nuevo usuario (configurable).
  - Vinculación con la Base de datos de referencias de fábrica mediante el código de fábrica.
  - Validación de datos: email válido, campos obligatorios, formato de códigos.
  - Confirmación visual de guardado.
  - Manejo de errores con mensajes claros.

- **Prioridad:** alta.

#### RFDIST013: Eliminación de distribuidores

- **Descripción:** baja de un distribuidor de la plataforma.
- **Criterios de aceptación:**

  - Confirmación antes de eliminar.
  - Baja lógica que preserve el historial de garantías, puntos y canjes asociados.
  - Revocación del acceso al Área distribuidor.

- **Prioridad:** media.

#### RFDIST014: Asignación de empleados Santos a distribuidores

- **Descripción:** asignación de empleados Santos (con permisos) a uno o varios distribuidores, para reflejar la responsabilidad comercial u operativa sobre esa cartera.
- **Criterios de aceptación:**

  - Asignación de uno o varios empleados Santos a uno o varios distribuidores (relación muchos a muchos).
  - La asignación solo es operativa para empleados Santos con permisos: al tener un distribuidor asignado, el empleado ve su ficha, actividad (garantías, puntos, canjes) y archivos.
  - Visualización de los empleados asignados a cada distribuidor.
  - Desasignación individual o masiva.
  - Asignación masiva.

- **Prioridad:** alta.

### 2.5 Gestión de empleados Santos

> **Nota:** los empleados Santos son personal interno de la marca. Hay dos perfiles diferenciados por permisos: **Empleado Santos** (acceso de visualización y descarga de la biblioteca del Área distribuidor, sin permisos de gestión) y **Empleado Santos con permisos** (además, acceso a ficha, actividad y archivos de los distribuidores asignados). La plataforma modela estos perfiles como un usuario global con permisos granulares activables por el administrador.

#### RFDIST015: Listado de empleados Santos

- **Descripción:** vista completa de los empleados Santos registrados en la plataforma.
- **Objetivos de negocio:**

  - Dar visibilidad de la plantilla interna con acceso al Área distribuidor.
  - Facilitar la asignación de empleados con permisos a los distribuidores que gestionan.
  - Controlar el acceso y el estado de los empleados.

- **Criterios de aceptación:**

  - Tabla con información de todos los empleados Santos.
  - Columnas: nombre, email, fecha de creación, idioma preferido, departamento, empresa, permisos activos (empleado / empleado con permisos), estado activo/inactivo.
  - Filtros por: empresa, departamento, nivel de permisos, activo/inactivo, distribuidor asignado.
  - Búsqueda por texto libre (nombre, email).
  - Visualización de distribuidores asignados a cada empleado Santos con permisos (relación muchos a muchos).
  - Ordenación por columnas.
  - Paginación para grandes volúmenes.

- **Prioridad:** alta.

#### RFDIST016: Creación y edición de empleados Santos

- **Descripción:** formulario para crear y editar empleados Santos, con activación de permisos y asignación a distribuidores cuando corresponda.
- **Objetivos de negocio:**

  - Gestionar el acceso de la plantilla interna al Área distribuidor.
  - Activar el perfil con permisos y asignar empleados Santos a uno o varios distribuidores.
  - Mantener actualizados los datos de la plantilla.

- **Criterios de aceptación:**

  - Creación de un empleado Santos con formulario completo.
  - Edición de datos existentes.
  - Campos: nombre, email, usuario, contraseña, departamento, empresa, idioma preferido, estado activo/inactivo.
  - Activación del permiso "empleado Santos con permisos" por el administrador.
  - Asignación del empleado con permisos a uno o varios distribuidores (relación muchos a muchos).
  - Visualización de los distribuidores asignados durante la edición.
  - Validación de datos: email válido, usuario único, campos obligatorios.
  - Envío de email con enlace de activación al crear el nuevo empleado Santos.
  - Confirmación visual de guardado.

- **Prioridad:** alta.

#### RFDIST017: Eliminación de empleados Santos

- **Descripción:** baja de empleados Santos.
- **Criterios de aceptación:**

  - Confirmación antes de eliminar.
  - No se permite la auto-eliminación.
  - Revocación de asignaciones a distribuidores al eliminar.

- **Prioridad:** media.

### 2.6 Gestión de administradores

#### RFDIST018: Listado de administradores

- **Descripción:** vista de todos los usuarios con rol de administrador del sistema.
- **Objetivos de negocio:**

  - Controlar el acceso administrativo al sistema.
  - Gestionar permisos y usuarios con privilegios elevados.
  - Mantener el registro de administradores activos.

- **Criterios de aceptación:**

  - Tabla con la información de todos los administradores.
  - Columnas: nombre, email, fecha de creación, idioma preferido, departamento, empresa, estado activo/inactivo.
  - Filtros por empresa, departamento y estado activo/inactivo.
  - Búsqueda por texto libre (nombre, email).
  - Ordenación por columnas.
  - Paginación si es necesario.

- **Prioridad:** alta.

#### RFDIST019: Creación y edición de administradores

- **Descripción:** creación y edición de usuarios con rol de administrador.
- **Objetivos de negocio:**

  - Gestionar usuarios con acceso completo al sistema.
  - Controlar quién tiene privilegios administrativos.
  - Mantener la seguridad mediante una gestión controlada de administradores.

- **Criterios de aceptación:**

  - Creación de nuevo administrador mediante formulario.
  - Edición de datos existentes (solo por otros administradores).
  - Campos: nombre, email, usuario, departamento, empresa, idioma preferido, estado activo/inactivo.
  - Validación de datos: email válido, usuario único, política de contraseña segura.
  - Envío de enlace de activación al crear nuevo administrador; nunca se envían contraseñas por email. El usuario define su contraseña al activar la cuenta.
  - Confirmación visual de guardado.
  - Restricción: solo los administradores pueden crear o editar otros administradores.

- **Prioridad:** alta.

#### RFDIST020: Eliminación de administradores

- **Descripción:** eliminación de usuarios con rol de administrador.
- **Criterios de aceptación:**

  - Eliminación del administrador seleccionado.
  - Confirmación explícita antes de eliminar.
  - No permitir que un administrador se elimine a sí mismo.

- **Prioridad:** media.

### 2.7 Gestión de mobiliario y garantías

#### RFDIST021: Listado de mobiliario y garantías (administrador)

- **Descripción:** vista completa del mobiliario registrado con información de garantías para el administrador.
- **Objetivos de negocio:**

  - Dar visibilidad completa del parque de mobiliario registrado.
  - Facilitar consulta y análisis de garantías.
  - Permitir seguimiento por distribuidor y tipología.

- **Criterios de aceptación:**

  - Tabla con todo el mobiliario registrado.
  - Columnas: código (formato WW-REF/YY), ID del distribuidor, distribuidor, valor en puntos, tipología, estado "used" / "no used", fecha de registro, ampliación de garantía, fecha de compra.
  - Filtros avanzados:

    - Ampliación de garantía (sí/no/todos).
    - Tipología (CE, CP, V, B, CEO, CECP, CO, ACP, RCP, ACO, RCO, ACE, RV, RCE, AV, LV).
    - Distribuidor específico.
    - Rango de fechas (fecha de compra, fecha de registro).
    - Búsqueda por texto libre (código, distribuidor, tipología).

  - Ordenación por: código, fecha de compra, fecha de registro, ampliación de garantía, distribuidor, tipología.
  - Paginación (50 por página) para grandes volúmenes.
  - Fecha límite: solo mobiliario desde 27/01/2020 (filtro automático).
  - Cálculo automático de la fecha de compra desde el código (formato YY;WW;REF).
  - Formato de visualización del código: WW-REF/YY.
  - Exportación del listado filtrado.
  - El administrador puede marcar manualmente una referencia como "used" o "no used".

- **Prioridad:** alta.

#### RFDIST022: Listado de mobiliario y garantías (distribuidor)

- **Descripción:** vista filtrada del mobiliario del distribuidor con información de garantías.
- **Objetivos de negocio:**

  - Dar al distribuidor visibilidad del mobiliario asociado a su código de fábrica.
  - Facilitar la consulta de garantías para atención al cliente.
  - Mantener la privacidad de los datos entre distribuidores.

- **Criterios de aceptación:**

  - Tabla con el mobiliario del distribuidor (filtrado automático por código de fábrica).
  - Para cada elemento: referencia, tipología, fecha de compra, fecha de registro, si tiene ampliación de garantía.
  - Mismas funcionalidades de filtrado y búsqueda que RFDIST021 limitadas al propio distribuidor.
  - El distribuidor no puede acceder a información de otros distribuidores (validación en backend).
  - Exportación de los datos del propio distribuidor.

- **Prioridad:** alta.

#### RFDIST022b: Vista del empleado Santos con permisos sobre garantías

- **Descripción:** el empleado Santos con permisos accede a la actividad de los distribuidores que tiene asignados, incluida la información de garantías.
- **Criterios de aceptación:**

  - Listado de mobiliario y garantías filtrado automáticamente a los distribuidores asignados al empleado.
  - Mismas funcionalidades de filtrado, búsqueda y exportación que en la vista de administrador, limitadas a la cartera del empleado.
  - Sin visibilidad sobre distribuidores de otros empleados Santos.

- **Prioridad:** alta.

### 2.8 Sistema de puntos del distribuidor

#### RFDIST023: Saldo e historial de puntos por prescripciones

- **Descripción:** cuando un prescriptor registra una referencia prescrita, esta lleva asociados unos puntos según su tipología y valor (dato de la Base de datos de referencias de fábrica). Esos puntos se suman al saldo del distribuidor al que pertenece esa referencia. El Área distribuidor muestra el saldo actual y el historial de movimientos.
- **Objetivos de negocio:**

  - Dar al distribuidor visibilidad sobre los puntos acumulados por las prescripciones de sus prescriptores.
  - Soportar el programa interno de recompensas anuales a distribuidores según puntos acumulados.

- **Criterios de aceptación:**

  - Saldo actual de puntos visible en el dashboard del distribuidor.
  - Historial de movimientos con fecha, referencia, prescriptor asociado, tipología y puntos sumados.
  - Filtros por fecha, prescriptor, tipología.
  - Exportación del historial.
  - Vista equivalente para el empleado Santos con permisos, limitada a los distribuidores que tiene asignados.
  - Vista global para el administrador con filtros por distribuidor y rango de fechas.
  - La asignación de puntos ocurre automáticamente al completarse el registro de la referencia prescrita (ver módulo Área profesional — Programa de fidelización).

- **Prioridad:** alta.

### 2.9 Sección de prescriptores dentro del Área distribuidor

#### RFDIST024: Sección de prescriptores

- **Descripción:** el portal incluye una sección dedicada al programa de prescriptores para que los distribuidores puedan participar activamente en su captación y seguimiento.
- **Objetivos de negocio:**

  - Apoyar la captación y activación de prescriptores por parte del distribuidor.
  - Dar visibilidad al distribuidor sobre las prescripciones de su red.

- **Criterios de aceptación:**

  - Explicación del programa y de los beneficios que obtiene el distribuidor por referencias prescritas registradas.
  - Buscador de referencias que muestra el prescriptor asociado (si existe) y si tiene garantía disponible.
  - Materiales de apoyo para captar y activar prescriptores (descargables desde la biblioteca con las restricciones correspondientes).
  - Consulta de registros de prescripción asociados a la red del distribuidor, con filtros por fecha, prescriptor, tipología y búsqueda por referencia.

- **Prioridad:** alta.

### 2.10 Integraciones

#### RFDIST025: Integración con HubSpot CRM

- **Descripción:** HubSpot es el CRM central de Santos. El Área distribuidor participa en el flujo de sincronización cuando hay eventos relevantes asociados a prescriptores o garantías.
- **Objetivos de negocio:**

  - Mantener HubSpot como única fuente de verdad para los contactos de Santos.
  - No bloquear nunca al usuario por un fallo de sincronización.

- **Criterios de aceptación:**

  - Sincronizaciones en segundo plano con reintentos automáticos.
  - Errores de sincronización pendientes visibles en el panel de administración.
  - Un fallo de sincronización con HubSpot nunca debe impedir que el distribuidor o el administrador completen sus operaciones en el Área distribuidor.

- **Prioridad:** alta.

#### RFDIST026: Integración con la Base de datos de referencias de fábrica

- **Descripción:** la Base de datos de referencias de fábrica (alimentada por CSVs de fábrica) es la fuente maestra de referencias, IDs, tipologías, distribuidores y valor en puntos. El Área distribuidor consume estos datos para mostrar el mobiliario asociado a cada distribuidor y el valor en puntos de cada registro.
- **Objetivos de negocio:**

  - Garantizar consistencia de datos entre la fábrica y la plataforma.
  - Automatizar la carga (desaparece el proceso manual actual).

- **Criterios de aceptación:**

  - Ingestión automática al menos una vez al día.
  - Validación del formato del CSV, registro de filas procesadas y fallidas, alerta ante problemas.
  - Referencias e IDs consultables en tiempo real desde el Área distribuidor.
  - Marcado automático de estados ("used", "prescrita") según eventos en los módulos correspondientes; el administrador puede marcar manualmente "used"/"no used" desde el panel.
  - El administrador puede descargar el listado de distribuidores que viene de fábrica.

- **Prioridad:** alta.

### 2.11 Emails automáticos

#### RFDIST027: Emails automáticos del Área distribuidor

- **Descripción:** el sistema envía emails automáticos a distribuidores y administradores ante determinados eventos. Los emails se envían en el idioma configurado por el destinatario.
- **Criterios de aceptación:**

  - **Bienvenida y activación de cuenta** al crear un nuevo usuario.
  - **Recordatorio de cambio de contraseña** (cada 6 meses como mínimo).
  - **Confirmación de garantía registrada** cuando se completa un registro asociado al distribuidor.
  - **Confirmación de canje de puntos aprobado** (asociado al programa de fidelización).
  - **Aviso al administrador** cuando hay canjes solicitados por prescriptores pendientes de aprobar.
  - Plantillas editables desde el panel de administración.
  - Registro de envíos y fallos.

- **Prioridad:** alta.

### 2.12 Multiidioma

#### RFDIST028: Soporte multiidioma

- **Descripción:** sistema completo de soporte multiidioma para atender a la red internacional de distribuidores.
- **Objetivos de negocio:**

  - Atender a distribuidores en distintos países sin barreras de idioma.
  - Facilitar una gestión centralizada del contenido multiidioma.

- **Criterios de aceptación:**

  - **5 idiomas soportados: español, inglés, francés, holandés y portugués**.
  - Interfaz completa traducida (menús, botones, mensajes, formularios).
  - Contenido de archivos traducido (nombres, descripciones y metadatos por idioma).
  - Categorías y subcategorías traducidas.
  - Selección de idioma por usuario (preferencia guardada).
  - Detección automática del idioma del navegador.
  - Cambio de idioma en tiempo real sin recargar la página.
  - Gestión centralizada de traducciones desde el panel de administración.

- **Prioridad:** alta.

### 2.13 Diseño y experiencia de usuario

#### RFDIST029: Diseño responsive y accesible

- **Descripción:** interfaz adaptada a distintos dispositivos y con criterios de accesibilidad.
- **Objetivos de negocio:**

  - Permitir acceso desde cualquier dispositivo (escritorio, tableta, móvil).
  - Cumplir estándares de accesibilidad.

- **Criterios de aceptación:**

  - Diseño responsive (escritorio, tableta, móvil).
  - Navegación por teclado y compatibilidad con lectores de pantalla (criterios WCAG 2.1 AA aplicados donde corresponda; la obligación normativa aplica a la web pública según el briefing).
  - Menús adaptados al tamaño de pantalla.
  - Carga rápida optimizada para conexiones móviles.
  - Elementos interactivos con tamaño adecuado para dispositivos táctiles.
  - Pruebas en distintos navegadores y dispositivos.

- **Prioridad:** alta.

## 3. Reglas de negocio

### 3.1 Reglas de usuarios y permisos

#### RNDIST001: Usuario global con permisos granulares

- **Regla:** la plataforma opera con un modelo de usuario global. Un mismo user_id puede acumular capacidades (distribuidor, prescriptor, empleado Santos, administrador) en función de su relación con Santos. No se crean cuentas separadas por rol.
- **Requisitos:**

  - Cada permiso (visualización de biblioteca, acceso a garantías, gestión de usuarios, gestión de archivos, gestión de recompensas, etc.) se concede de forma granular por punto de la aplicación.
  - El administrador activa o revoca permisos sobre un usuario existente.
  - La interfaz solo muestra las secciones a las que el usuario tiene permiso.

- **Prioridad:** alta.

#### RNDIST002: Roles y visibilidad sobre datos

- **Regla:** el sistema de permisos garantiza que cada usuario solo ve y hace lo que le corresponde.
- **Requisitos:**

  - **Administrador Santos**: acceso total.
  - **Empleado Santos**: visualización y descarga de contenidos del Área distribuidor. Sin permisos de gestión.
  - **Empleado Santos con permisos**: además, ve los distribuidores asignados (ficha, actividad —garantías, puntos, canjes— y archivos). No gestiona usuarios ni configuración y no ve distribuidores de otros compañeros.
  - **Distribuidor**: solo ve sus referencias, sus referencias con ampliación de garantía, sus archivos autorizados y las referencias registradas por sus prescriptores.
  - Validación en backend para evitar el acceso no autorizado por manipulación de parámetros.

- **Prioridad:** alta.

#### RNDIST003: Gestión de contraseñas

- **Regla:** las contraseñas son actualizables y deben renovarse periódicamente.
- **Requisitos:**

  - **Cambio de contraseña periódico obligatorio: cada 6 meses como mínimo**.
  - Registro de la última actualización.
  - Envío de enlace de activación para nuevos usuarios.
  - Recuperación por email con enlace válido una sola vez.
  - Sesión con cierre automático tras un periodo de inactividad configurable.

- **Prioridad:** alta.

#### RNDIST004: Prevención de auto-eliminación

- **Regla:** un usuario no puede eliminarse a sí mismo.
- **Prioridad:** alta.

### 3.2 Reglas de archivos

#### RNDIST005: Organización de archivos

- **Regla:** los archivos se organizan jerárquicamente mediante categorías y subcategorías.
- **Contexto:** con el volumen esperado (1000-2000 archivos), la organización es crítica para que el distribuidor encuentre información rápidamente.
- **Requisitos:**

  - Cada archivo debe tener una categoría obligatoria.
  - La subcategoría es opcional.
  - Un archivo pertenece a una única categoría y, como máximo, a una subcategoría.
  - Los archivos sin subcategoría se muestran en la categoría padre.

- **Prioridad:** alta.

#### RNDIST006: Nombres únicos de archivos

- **Regla:** el sistema garantiza la unicidad del nombre.
- **Requisitos:**

  - Si hay duplicado, el sistema añade un sufijo numérico automáticamente.
  - Se preserva la extensión original.

- **Prioridad:** alta.

#### RNDIST007: Eliminación lógica de archivos

- **Regla:** los archivos se eliminan de forma lógica (soft delete).
- **Requisitos:**

  - No se eliminan físicamente.
  - Se registra la fecha de eliminación.
  - No aparecen en los listados para los usuarios.
  - El administrador puede restaurar.

- **Prioridad:** alta.

#### RNDIST008: Aceptación de condiciones de uso

- **Regla:** los archivos marcados como "requiere aceptación de condiciones" (típicamente fotografías y vídeos con condiciones de uso) requieren aceptación previa antes de la descarga.
- **Requisitos:**

  - Antes de permitir la descarga, el sistema muestra las condiciones.
  - La aceptación queda registrada con usuario, archivo, fecha y versión del texto aceptado.
  - El administrador puede consultar el registro de aceptaciones.

- **Prioridad:** alta.

### 3.3 Reglas de mobiliario y garantías

#### RNDIST009: Filtrado por distribuidor

- **Regla:** el distribuidor solo puede ver e interactuar con información de su propio mobiliario y garantías.
- **Contexto:** crítico para privacidad y seguridad entre distribuidores.
- **Requisitos:**

  - Filtrado automático por código de fábrica en todas las consultas de mobiliario y garantías del distribuidor.
  - El administrador ve todo el mobiliario.
  - El empleado Santos con permisos ve el mobiliario de los distribuidores asignados; el empleado Santos sin permisos no ve mobiliario ni garantías.
  - El filtrado se aplica automáticamente en backend y no puede desactivarse desde el cliente.

- **Prioridad:** alta.

#### RNDIST010: Formato de código de mobiliario

- **Regla:** el código de mobiliario tiene el formato YY;WW;REF.
- **Requisitos:**

  - YY: año (0-99, se suma 2000).
  - WW: semana (1-52).
  - REF: referencia.
  - Visualización: WW-REF/YY.
  - Cálculo automático de la fecha de compra desde el código.
  - Las referencias de prescriptor llevan el prefijo **P-** (por ejemplo, P-22-4/25 vs 22-4/25 del consumidor). La P se coloca por programación.

- **Prioridad:** alta.

#### RNDIST011: Fecha límite de mobiliario

- **Regla:** solo se muestra mobiliario registrado desde el 27/01/2020.
- **Prioridad:** alta.

#### RNDIST012: Estado de la referencia

- **Regla:** la referencia cambia de estado automáticamente al completarse el registro correspondiente.
- **Requisitos:**

  - Estado "used" al completarse el registro del consumidor final.
  - Estado "prescrita" al completarse el registro de un prescriptor.
  - El administrador puede marcar manualmente "used" o "no used".

- **Prioridad:** alta.

### 3.4 Reglas de sistema de puntos

#### RNDIST013: Puntos del distribuidor

- **Regla:** los puntos del distribuidor se acumulan cuando un prescriptor registra una referencia asociada a ese distribuidor.
- **Requisitos:**

  - El valor en puntos de cada referencia viene de la Base de datos de referencias de fábrica.
  - El saldo e historial son visibles en el Área distribuidor.
  - Los puntos no caducan salvo que Santos lo decida explícitamente en una política posterior.
  - Los puntos del distribuidor son informativos; el canje de recompensas del distribuidor se resuelve internamente por Santos (probable recompensa anual), sin flujo de canje dentro del Área distribuidor en esta fase.

- **Prioridad:** alta.

### 3.5 Reglas de integración

#### RNDIST014: Base de datos de referencias de fábrica

- **Regla:** la Base de datos de referencias de fábrica es la fuente maestra de referencias, IDs, tipologías, distribuidores y puntos.
- **Requisitos:**

  - Ingestión automática al menos una vez al día.
  - Validación del formato del CSV, registro de filas procesadas y fallidas, alerta ante problemas.
  - Consulta en tiempo real desde el Área distribuidor.

- **Prioridad:** alta.

#### RNDIST015: HubSpot como CRM central

- **Regla:** HubSpot es el CRM central. El Área distribuidor no bloquea al usuario por fallos de sincronización.
- **Requisitos:**

  - Sincronizaciones en segundo plano con reintentos automáticos.
  - Errores pendientes visibles en el panel de administración.
  - Un fallo en la sincronización con HubSpot nunca impide que el usuario complete una operación.

- **Prioridad:** alta.

### 3.6 Reglas de rendimiento y disponibilidad

#### RNDIST016: Rendimiento

- **Regla:** el Área distribuidor debe responder con fluidez con el volumen actual de datos. La validación de códigos (referencia + ID) responde en menos de 0,5 s.
- **Prioridad:** alta.

#### RNDIST017: Disponibilidad

- **Regla:** disponibilidad del 99,9 % (menos de 45 minutos de caída al mes), alineada con el briefing.
- **Prioridad:** alta.

## 4. Priorización

### Prioridad alta (crítico, debe cumplirse)

**Requisitos funcionales:**

- RFDIST001 a RFDIST014, RFDIST018, RFDIST019, RFDIST021, RFDIST022, RFDIST022b, RFDIST023, RFDIST024, RFDIST025, RFDIST026, RFDIST027, RFDIST028, RFDIST029.

**Reglas de negocio:**

- RNDIST001 a RNDIST017.

### Prioridad media (importante, recomendado)

**Requisitos funcionales:**

- RFDIST005, RFDIST013, RFDIST017, RFDIST020.

### Fuera de alcance

- **Pasarela de pago TPV Redsys**: descartada por el cliente y sin equivalente en el briefing DEF. La descripción funcional del TPV actual queda documentada en `FASE I/AUDITORIA_SANTOS_E3_FLUJO_DE_DATOS.md` (flujo d), para trazabilidad en caso de reincorporación futura.

## 5. Dependencias

### Dependencias técnicas

- **RFDIST006** (subida de archivos) depende de **RFDIST010** (gestión de categorías).
- **RFDIST009** (visualización y descarga) depende de **RFDIST008** (asignación y restricciones).
- **RFDIST021, RFDIST022, RFDIST022b** (mobiliario y garantías) dependen de **RFDIST026** (Base de datos de referencias de fábrica).
- **RFDIST023** (sistema de puntos del distribuidor) depende del módulo Área profesional — Programa de fidelización y de **RFDIST026**.
- **RFDIST024** (sección de prescriptores en el Área distribuidor) depende del módulo Área profesional — Programa de fidelización.

### Dependencias de negocio

- **RNDIST009** (filtrado por distribuidor) es crítica para la seguridad de los datos.
- **RNDIST014, RNDIST015** (integraciones con CSV de fábrica y HubSpot) son críticas para la integridad de los datos.

## 6. Métricas de éxito

### KPIs técnicos (obligatorios)

- Validación de código (referencia + ID) < 0,5 s.
- Disponibilidad > 99,9 %.
- Sincronización con HubSpot > 99 % de éxito (sin bloqueo al usuario ante fallo).

### KPIs de negocio (objetivos)

- Distribuidores activos: > 200.
- Archivos gestionados: > 1.000.
- Uso de archivos: > 70 % de los distribuidores acceden mensualmente.
- Satisfacción: > 4,0 / 5.

## 7. Información para dimensionamiento

### Volumen esperado

- Distribuidores: ~200-300.
- Empleados Santos: ~500-800.
- Administradores: ~5-10.
- Archivos: ~1.000-2.000.
- Mobiliario registrado: ~10.000+ (desde 2020).

### Integraciones requeridas

- HubSpot CRM (obligatoria).
- Base de datos de referencias de fábrica (CSV de fábrica) (obligatoria).

### Equipo de Santos

- Usuarios: administradores, distribuidores y empleados Santos (con y sin permisos).
- Equipo técnico: a definir.
- Necesidad de formación: sí.

## 8. Notas importantes

1. **Agnóstico a tecnologías:** no se especifica un stack concreto; lo propone el proveedor.
2. **Módulos de la plataforma:** este documento describe el **Área distribuidor**, una de las cuatro partes de la plataforma (junto con Web pública, Formulario de registro de mobiliario y Área profesional con Programa de fidelización).
3. **Usuario global con permisos granulares:** principio transversal de la plataforma. No existen cuentas separadas por rol.
4. **Integraciones:** HubSpot CRM central y Base de datos de referencias de fábrica. El sistema actual (WordPress + Laravel) se reemplaza; no hay sincronización continuada con WordPress en la nueva plataforma.
5. **Seguridad:** control de acceso estricto por permisos. Los distribuidores solo acceden a sus datos. Los empleados Santos con permisos acceden únicamente a los distribuidores asignados.
6. **Contraseñas:** cambio obligatorio cada 6 meses como mínimo.
7. **Multiidioma:** 5 idiomas (español, inglés, francés, holandés, portugués).
8. **Biblioteca de archivos:** descarga individual y en ZIP, previsualización de PDF e imágenes, metadatos traducibles a los 5 idiomas, aceptación registrada de condiciones de uso cuando aplique.
9. **Sistema de puntos:** visibilidad de saldo e historial para el distribuidor. Recompensa anual probable a cargo de Santos.
10. **Formación:** el proveedor incluye formación al equipo.
11. **Documentación:** técnica y de usuario.
12. **Presupuesto, plazo y coste de infraestructura:** los propone el proveedor en su oferta con tres escenarios (lanzamiento, doble de carga, 2-3 años), según briefing DEF §13. No se fijan desde este documento.

## 9. Preguntas para el proveedor

En la propuesta, el proveedor responde:

1. ¿Qué stack tecnológico propone y por qué?
2. ¿Propone implementar los cuatro módulos (Web pública, Registro de mobiliario, Área profesional con Programa de fidelización, Área distribuidor) en la misma plataforma o en plataformas diferentes? Justifique.
3. ¿Cómo implementa el modelo de usuario global con permisos granulares?
4. ¿Cómo resuelve la ingestión automática del CSV de fábrica y la sincronización con HubSpot?
5. ¿Cómo gestiona la seguridad y el control de acceso por permisos?
6. ¿Cómo implementa el sistema multiidioma (5 idiomas)?
7. ¿Cómo asegura el rendimiento y la disponibilidad con el volumen esperado?
8. ¿Qué incluye su propuesta de migración desde el portal Laravel actual sin interrumpir el servicio?
9. ¿Cómo gestiona la eliminación lógica de archivos y el registro de aceptaciones de condiciones de uso?
10. ¿Qué garantías ofrece sobre uptime y rendimiento?
11. ¿Cómo dimensiona la infraestructura para el volumen esperado?
