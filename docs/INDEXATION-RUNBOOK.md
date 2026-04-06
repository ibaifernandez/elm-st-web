# INDEXATION RUNBOOK - elm-st-web

## 1) Objetivo
Operar la indexación del dominio productivo `elmst.ibaifernandez.com` de forma explícita, trazable y sostenible, usando Google Search Console y Bing Webmaster Tools como capa de validación externa del SEO técnico ya implementado en el sitio.

## 2) Estado actual
Fecha de referencia: 6 abril 2026.

- Propiedad activa en Google Search Console para `https://elmst.ibaifernandez.com/`.
- Propiedad activa en Bing Webmaster Tools para `https://elmst.ibaifernandez.com/`.
- Sitemap productivo enviado a ambas plataformas:
  - `https://elmst.ibaifernandez.com/sitemap.xml`
- Fecha de envío del sitemap en Google y Bing: 23 marzo 2026.
- Estado observado el 6 abril 2026:
  - Google Search Console acepta el sitemap como `Correcto`, con ultima lectura el 28 marzo 2026 y 11 paginas descubiertas.
  - Google Search Console mantiene 0 paginas indexadas y 11 URLs en `Descubierta: actualmente sin indexar`; no muestra errores de sitemap, `robots`, `noindex`, canonical o 404 que requieran cambios de codigo.
  - Bing Webmaster Tools acepta el sitemap como `Success`, con ultimo rastreo el 4 abril 2026 y 11 URLs descubiertas.
  - Bing URL Inspection confirma la home (`https://elmst.ibaifernandez.com/`) como `Indexed successfully`, sin incidencias SEO/GEO.
- Decision de cierre:
  - `SEO-009` queda cerrado como `verde tecnico / ambar externo aceptado`: el sitio es rastreable, Bing ya indexa la home y Google queda pendiente por latencia/criterio externo del buscador.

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
- Tras el cierre del 6 abril 2026, volver a revisar solo como rutina de mantenimiento o si aparece una alerta/exclusion nueva en Google Search Console o Bing Webmaster Tools.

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
7. No abrir trabajo tecnico por estados genericos de latencia externa (`Descubierta: actualmente sin indexar`, `Discovered but not crawled`) salvo que se acompanen de bloqueo real (`robots`, `noindex`, canonical incorrecta, 404, sitemap error).

## 7) Criterio público para el dossier técnico
- Sí comunicar:
  - Que Google Search Console y Bing Webmaster Tools forman parte de la operación del sitio.
  - Que el sitemap productivo fue enviado a ambas plataformas.
  - Que existe una revisión periódica de indexación.
- No comunicar:
  - Capturas de paneles con métricas volátiles.
  - Conteos temporales de URLs indexadas o datos aún en procesamiento.
  - Información sensible de cuentas o configuración interna.
