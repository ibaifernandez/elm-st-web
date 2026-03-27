# INDEXATION RUNBOOK - elm-st-web

## 1) Objetivo
Operar la indexación del dominio productivo `elmst.ibaifernandez.com` de forma explícita, trazable y sostenible, usando Google Search Console y Bing Webmaster Tools como capa de validación externa del SEO técnico ya implementado en el sitio.

## 2) Estado actual
Fecha de referencia: 27 marzo 2026.

- Propiedad activa en Google Search Console para `https://elmst.ibaifernandez.com/`.
- Propiedad activa en Bing Webmaster Tools para `https://elmst.ibaifernandez.com/`.
- Sitemap productivo enviado a ambas plataformas:
  - `https://elmst.ibaifernandez.com/sitemap.xml`
- Fecha de envío del sitemap en Google y Bing: 23 marzo 2026.
- Estado observado el 27 marzo 2026:
  - Google Search Console acepta el sitemap, muestra 11 URLs descubiertas y todavía 0 páginas indexadas.
  - Bing Webmaster Tools acepta el sitemap, muestra 11 URLs descubiertas y ya devuelve al menos una URL indexada (`/en/technical-dossier.html`).
  - Bing sigue mostrando URLs clave en estado `Discovered but not crawled`, por lo que todavía estamos en una fase temprana de rastreo.
- Próxima ventana recomendada de revisión manual:
  - Entre el 3 y el 7 de abril de 2026, salvo que aparezca antes una alerta o una exclusión anómala.

## 3) Qué vigilamos
- Aceptación del sitemap sin errores.
- Cobertura de páginas indexadas vs. excluidas.
- Detección de bloqueos por `robots`, `noindex`, canonicals incorrectos o redirecciones no deseadas.
- Coherencia ES/EN (`hreflang`, canonical, rutas espejo).
- Estado de URLs críticas tras cambios relevantes.

## 4) Cuándo revisar
- Después de publicar una nueva URL pública.
- Después de cambios en `robots.txt`, `sitemap.xml`, canonical, `hreflang` o redirects.
- Después de cambios de dominio, routing o despliegues con impacto SEO.
- Como revisión manual periódica dentro de la rutina de mantenimiento.
- En esta iteración concreta, volver a revisar Google Search Console y Bing Webmaster Tools entre el 3 y el 7 de abril de 2026.

## 5) URLs críticas para inspección manual
- `https://elmst.ibaifernandez.com/`
- `https://elmst.ibaifernandez.com/contacto.html`
- `https://elmst.ibaifernandez.com/dossier-tecnico.html`
- `https://elmst.ibaifernandez.com/en/`
- `https://elmst.ibaifernandez.com/en/contact.html`
- `https://elmst.ibaifernandez.com/en/technical-dossier.html`

## 6) Checklist operativo
1. Confirmar que `robots.txt` y `sitemap.xml` responden `200` en producción.
2. Verificar que el sitemap incluye las URLs públicas vigentes y actualiza `lastmod` para las páginas cambiadas.
3. Revisar en Google Search Console y Bing Webmaster Tools que el sitemap no tenga errores.
4. Inspeccionar manualmente las URLs críticas cuando haya cambios de SEO, routing o contenido técnico visible.
5. Revisar exclusiones o anomalías en los informes de páginas/indexación antes de tocar código.
6. Si aparece una incidencia real, registrar la acción en `docs/BACKLOG.md`, `docs/ROADMAP.md` y `docs/CHANGELOG.md` según corresponda.

## 7) Criterio público para el dossier técnico
- Sí comunicar:
  - Que Google Search Console y Bing Webmaster Tools forman parte de la operación del sitio.
  - Que el sitemap productivo fue enviado a ambas plataformas.
  - Que existe una revisión periódica de indexación.
- No comunicar:
  - Capturas de paneles con métricas volátiles.
  - Conteos temporales de URLs indexadas o datos aún en procesamiento.
  - Información sensible de cuentas o configuración interna.
