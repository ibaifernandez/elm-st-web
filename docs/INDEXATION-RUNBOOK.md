# INDEXATION RUNBOOK - elm-st-web

## 1) Objetivo
Operar la indexación del dominio productivo `elmst.ibaifernandez.com` de forma explícita, trazable y sostenible, usando Google Search Console y Bing Webmaster Tools como capa de validación externa del SEO técnico ya implementado en el sitio.

## 2) Estado actual
Fecha de referencia: 23 marzo 2026.

- Propiedad activa en Google Search Console para `https://elmst.ibaifernandez.com/`.
- Propiedad activa en Bing Webmaster Tools para `https://elmst.ibaifernandez.com/`.
- Sitemap productivo enviado a ambas plataformas:
  - `https://elmst.ibaifernandez.com/sitemap.xml`
- Fecha de envío del sitemap en Google y Bing: 23 marzo 2026.
- Tras el alta o reenvío inicial, los paneles pueden tardar entre 24 y 48 horas en poblar métricas, cobertura e inspección.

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
