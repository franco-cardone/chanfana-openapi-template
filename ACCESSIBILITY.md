# Accesibilidad

Este repositorio es una copia de trabajo del template OpenAPI de Cloudflare (chanfana + Hono sobre Workers), usada como base para APIs con esquema OpenAPI generado desde el código. Es un proyecto de backend: no tiene interfaz de usuario propia más allá de la documentación OpenAPI que genera chanfana.

## Prioridades de accesibilidad

- El esquema OpenAPI (`openapi.json`) es texto JSON, legible y procesable con cualquier tecnología de apoyo.
- La documentación del repositorio es texto y Markdown, navegable con lector de pantalla.
- Las pruebas y el desarrollo se hacen por consola, sin interfaces gráficas obligatorias.

## Entornos de prueba

- Consola de texto en Linux y Windows.
- Documentación revisada con lector de pantalla (NVDA).

## Barreras conocidas

- La interfaz web de documentación que muestra el esquema la provee chanfana, un proyecto de terceros; su accesibilidad no depende de este repositorio.
- La documentación original del template está en inglés.

## Mantenimiento

Esta copia de trabajo la mantiene [Franco Cardone](https://github.com/franco-cardone), que es ciego y usa lector de pantalla a diario. El template original es de Cloudflare.

## Cómo informar un problema de accesibilidad

Abrí un issue en [la sección Issues de este repositorio](https://github.com/franco-cardone/chanfana-openapi-template/issues) con la palabra "accesibilidad" en el título. Incluí qué estabas haciendo, qué esperabas que pasara, qué pasó en cambio, y qué lector de pantalla o tecnología de apoyo usás con su versión. Los informes de accesibilidad tienen prioridad.
