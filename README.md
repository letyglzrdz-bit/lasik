# Enlace Visual · Cirugía refractiva láser

Landing de LASIK, FemtoLASIK, PRK y SMILE.

Sitio: https://lasik.enlacevisual.com.mx/

Los archivos estáticos listos para publicar están en `dist/`. No requieren compilación. La publicación usa Cloudflare Workers Static Assets, Worker `enlace-visual-lasik`, con dominio personalizado `lasik.enlacevisual.com.mx`. El despliegue actual se realizó mediante la API de Cloudflare; los cambios posteriores en GitHub requieren un nuevo despliegue.

La sección de reseñas conserva los textos completos; su procedencia está en `reviews-source.json`.

## Medición

La landing utiliza el contenedor compartido `GTM-PXSVGBJC`, que envía las visitas a GA4 `G-54S89GD375` (propiedad `390764515`, flujo web `5632925326`). No se instala una segunda etiqueta gtag directamente.

La versión 12 de GTM incluye `lasik.enlacevisual.com.mx` en el activador existente de `whatsapp_click`. Este evento mide el clic en el enlace, no confirma una conversación ni una cita. Oftalmonet conserva el ID de sitio `refractive` y el filtro del dominio LASIK.
