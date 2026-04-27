# **Resumen de conclusiones — Auditoría tecnológica Santos (Fase 1)**

**Proyecto:** Auditoría tecnológica Santos  
**Versión:** v1.1  
**Fecha:** 22 oct 2025  
**Responsable:** ROI Scroll (consultoría técnica)  
**Validación:** Santos — Dirección / Marketing / TI

## 1. Propósito

Este documento reúne las conclusiones principales de la Fase 1 de la Auditoría Tecnológica de Santos, sintetizando los resultados obtenidos en los entregables E1–E8.

Su finalidad es ofrecer una visión clara del estado actual del ecosistema digital de Santos, los problemas estructurales identificados y las prioridades a corto y medio plazo.

## 2. Diagnóstico general

El entorno digital de Santos funciona, pero presenta una estructura frágil y dependiente. WordPress, Laravel/Vue y HubSpot están conectados entre sí de forma directa, sin una capa de integración intermedia. Las tareas críticas (como validación de registros o ingestión del CSV de fábrica) se realizan mediante scripts manuales y sin trazabilidad. Esto genera fallos difíciles de detectar, registros perdidos y una dependencia excesiva de proveedores externos.

**Principales debilidades observadas:**

- No hay separación de entornos (todo se ejecuta en producción).
- Los despliegues se hacen por FTP, sin control de versiones ni rollback.
- El código y las integraciones carecen de documentación.
- No hay logs ni alertas automáticas.
- Las credenciales se almacenan en texto plano dentro del código.
- HubSpot no está configurado de forma coherente con los procesos del negocio.
- El reporting se realiza de forma manual y con datos incompletos.

El sistema actual cumple sus funciones básicas, pero no es escalable ni auditable.

## 3. Conclusiones técnicas

### 3.1 Infraestructura y arquitectura (E1, E6)

WordPress y Laravel comparten el mismo servidor y la misma base de datos. Esto impide aislar incidencias y aumenta los riesgos de caída del sistema. No existe control de versiones ni entorno de pruebas. Las copias de seguridad son automáticas, pero no se han probado restauraciones. El modo *debug* está activo en producción y las claves API están visibles en el código.

La infraestructura es inestable y no cumple estándares básicos de seguridad. Es necesario separar entornos (producción, preproducción y desarrollo), implementar control de versiones (Git) y crear un proceso de despliegue controlado (CI/CD). La arquitectura debe evolucionar hacia un modelo de servicios independientes, conectados por API.

### 3.2 Integraciones y flujos de datos (E3)

Los flujos entre WordPress, HubSpot y la base de datos de referencias de fábrica dependen de scripts manuales (subir_cocinas.php, subir_distribuidorxs.php). Los fallos en la transmisión de datos no se registran, lo que impide detectar errores o hacer seguimiento de los registros perdidos. Laravel obtiene información directamente de las tablas de WordPress, sin autenticación ni validación.

El sistema actual carece de trazabilidad. Se necesita una capa intermedia (middleware o API) que gestione las integraciones y registre todos los eventos y errores. Esto permitirá auditar cada envío, reducir la carga manual y tener control sobre los procesos críticos.

### 3.3 Aplicaciones y código (E2, E4)

WordPress actúa como CMS y punto de entrada de datos, pero asume funciones que no le corresponden (validaciones, llamadas a API, carga de ficheros). Laravel/Vue está embebido dentro de WordPress, lo que provoca duplicidades de código y dependencias difíciles de mantener. No hay comentarios ni documentación técnica que permita comprender el flujo del sistema.

Es imprescindible separar las aplicaciones. WordPress debe limitarse al contenido público y Laravel o futuras aplicaciones deben alojarse en subdominios o rutas independientes, con control de versiones y entornos propios.

### 3.4 HubSpot (E5)

HubSpot centraliza los contactos, pero la estructura interna es inconsistente. Hay propiedades duplicadas, campos sin uso y nomenclaturas distintas entre equipos. Las automatizaciones no cubren los procesos de validación o fidelización. El reporting depende de hojas de cálculo y exportaciones manuales.

Se debe revisar toda la configuración de HubSpot. Es necesario crear una estructura ordenada de objetos, propiedades y workflows, eliminando duplicidades. HubSpot debe ser la fuente única de datos de consumidores y prescriptores.

### 3.5 Gobernanza y documentación (E7)

La documentación técnica y funcional está dispersa en diferentes carpetas de Drive y correos electrónicos. No hay control de versiones ni responsables asignados para cada documento. Las decisiones técnicas se comunican por correo y no quedan registradas formalmente.

Debe implantarse un sistema documental unificado (Confluence, Notion o Drive estructurado) con roles definidos (quién crea, valida y actualiza cada documento). Esto garantizará continuidad cuando cambien equipos o proveedores.

### 3.6 Seguridad y cumplimiento (E4, E6)

Las credenciales de acceso (API keys, contraseñas, tokens) están visibles en los ficheros del servidor. No hay auditoría de accesos ni control de permisos. El cumplimiento RGPD es parcial: se recogen consentimientos, pero no hay registro centralizado ni control de retención.

Deben gestionarse los secretos de forma segura, desactivar el modo debug y cifrar los datos sensibles. Además, se debe elaborar un DPIA (evaluación de impacto de protección de datos) y establecer políticas de conservación y borrado de información.

## 4. Conclusiones de negocio y estrategia (E8)

Los objetivos estratégicos de Santos —integrar los datos, mejorar la fidelización y automatizar procesos— son correctos, pero la infraestructura actual impide alcanzarlos. Antes de abordar nuevas funcionalidades, es necesario estabilizar los cimientos técnicos y organizativos.

Las prioridades deben centrarse en:

1. Asegurar los sistemas (entornos, backups, accesos).
2. Controlar el código y los despliegues.
3. Trazar y documentar los flujos de datos.
4. Normalizar la gestión de información en HubSpot.
5. Crear una estructura de gobierno clara entre marketing, TI y proveedores.

## 5. Próximos pasos recomendados

1. Separar entornos de trabajo (producción, preproducción, desarrollo).
2. Crear repositorios Git para WordPress y Laravel.
3. Implantar un proceso de despliegue controlado (CI/CD).
4. Establecer un middleware que centralice integraciones y logs.
5. Redefinir las propiedades de HubSpot y limpiar duplicados.
6. Documentar toda la arquitectura y los flujos de datos.
7. Formalizar un comité técnico de revisión trimestral.
8. Iniciar el desarrollo del área profesional y del Programa de fidelización como primer paso del ecosistema modular.

## 6. Síntesis final

El sistema actual permite operar, pero no garantiza control ni crecimiento. El principal riesgo no es técnico, sino organizativo: la falta de trazabilidad, documentación y estructura.

La modernización debe comenzar por la base: infraestructura segura, procesos auditables y gobierno de datos sólido. Una vez consolidados estos elementos, Santos podrá avanzar con seguridad hacia la integración total del ecosistema digital.
