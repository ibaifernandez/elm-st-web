# ROADMAP - elm-st-web

## Estado a 6 abril 2026
- Estrategia: `visual/copy freeze` activo.
- Estado global: proyecto cerrado para migracion/hardening/portfolio; evolucion futura queda como mantenimiento no bloqueante.
- Quality gate: `quality:ci` con hardening anti-flake (Lighthouse `numberOfRuns=3` + budgets por ruta); ejecucion programada del 6 abril 2026 en verde.
- Bilingue ES/EN: rutas EN publicadas en modo operativo y cubiertas por quality gate.
- Selector de idioma: migrado a patron flotante (`pelotita` inferior izquierda) con fallback en navegacion legacy.
- Formulario: Turnstile invisible activo y envio operativo via `/.netlify/functions/submit-contact` + Resend.
- Dossier tecnico: publicado en ES/EN, trazado en sitemap y reforzado con visor modal de documentacion fuente.
- Indexacion externa: cerrada como `verde tecnico / ambar externo aceptado`; Google acepta sitemap y conoce 11 URLs, Bing acepta sitemap e indexa la home, sin bloqueo tecnico accionable.
- Gobernanza de ramas: `main` definida como rama productiva protegida; cambios futuros via ramas cortas + PR.
- Avance por fases de excelencia:
  - Fase 1 ("robusto por dentro"): `100%` (captcha, observabilidad, uptime, envio transaccional y quality gate semanal).
  - Fase 2 ("pruebas de ingenieria visibles"): `100%` (budgets por ruta + reporte tecnico versionado + CI semanal).
  - Fase 3 ("portfolio vibe coder"): `100%` (dossier ES/EN publicado, QA automatizada en verde e indexacion externa cerrada por decision operativa).

## Horizonte
Plan de 10 semanas (marzo a mayo de 2026), con entregas incrementales.

## Plan operativo accionable (12 marzo 2026 -> 11 abril 2026)
### Bloque 1 - Cerrar antispam y seguridad de formulario
Periodo: 10 marzo 2026 - 12 marzo 2026
- Estado: `HECHO`.
- Implementacion (Codex):
  - Verificado en produccion el flujo `runtime-config` + `verify-turnstile`.
  - Turnstile serverless activo en ES/EN.
  - Desacoplado el submit de Netlify Forms por bloqueo de plataforma (`POST /` 404) y migrado a `/.netlify/functions/submit-contact`.
  - Persistencia de mensajes habilitada en logs de funcion y entrega por Resend activada en produccion.
- Necesito de ti:
  - Ningun bloqueo tecnico abierto en este bloque.
- Entregable:
  - Formulario operativo con captcha invisible activo y sin regresion visual/copy.

### Bloque 2 - Observabilidad y uptime
Periodo: 13 marzo 2026 - 17 marzo 2026
- Estado: `HECHO`.
- Implementacion (Codex):
  - Integrada captura de errores frontend con Sentry JS por runtime config.
  - Monitor HTTP externo creado en UptimeRobot para `elmst.ibaifernandez.com`.
  - Publicado runbook de alertas/incidentes `ALERTING.md` con matriz P1/P2/P3.
- Necesito de ti:
  - Ningun bloqueo tecnico abierto en este bloque.
- Entregable:
  - Deteccion automatica de caidas y errores JS criticos.

### Bloque 3 - Automatizacion de consistencia
Periodo: 18 marzo 2026 - 21 marzo 2026
- Estado: `PARCIAL`.
- Implementacion (Codex):
  - Workflow semanal `Quality Gate` activo (`schedule`: lunes 13:00 UTC, checkout sobre rama por defecto del repo).
  - QA manual estructurada con CSV (`docs/qa/qa-desktop.csv`, `docs/qa/qa-mobile.csv`); falta formalizar issue mensual automático.
  - Definir policy de merge: sin `quality:ci` verde no entra nada.
- Necesito de ti:
  - Formalizar rutina mensual de QA manual (owner + fecha fija).
- Entregable:
  - Operacion recurrente automatizada + control manual mensual trazable.

### Bloque 4 - Pruebas de ingenieria visibles
Periodo: 24 marzo 2026 - 28 marzo 2026
- Estado: `HECHO`.
- Implementacion (Codex):
  - Budgets por ruta implementados en `performance-budgets.json` + `test:budgets`.
  - Script de reporte tecnico por release implementado: `npm run report:release`.
  - Consolidar dashboard tecnico minimo en documentacion.
- Necesito de ti:
  - Validar formato final de reporte para futuras entregas mensuales.
- Entregable:
  - Evidencia objetiva de calidad tecnica por release.

### Bloque 5 - Dossier tecnico "vibe coder"
Periodo: 31 marzo 2026 - 4 abril 2026
- Estado: `CERRADO` por decision operativa del 6 abril 2026.
- Implementacion (Codex):
  - Pagina tecnica publicada: `dossier-tecnico.html` y `en/technical-dossier.html`.
  - Mejoras de UX: CTA de menu en dos lineas, objetivo al inicio, grid estable y modal para documentacion fuente.
  - Mantener look&feel actual, sin romper freeze de homepage principal.
  - Añadir metadata y trazabilidad de cambios.
  - Documentacion operativa consolidada en `docs/` para reducir ruido del repo y centralizar QA/reportes.
  - Runbook de indexacion publicado y narrativa de Search Console/Bing incorporada al dossier.
  - Cierre de indexacion: Google/Bing aceptan sitemap sin errores; Bing indexa la home; Google queda en latencia externa aceptada.
- Necesito de ti:
  - Ningun bloqueo tecnico abierto; tono/copy queda congelado salvo futura decision de negocio.
- Entregable:
  - Activo de portfolio tecnico listo para entrevistas y propuestas.

### Bloque 6 - Riesgo SEO por expiracion de `elmst.net`
Periodo: 7 abril 2026 - 11 abril 2026
- Estado: `CERRADO` por decision de negocio (dominio no se renueva).
- Implementacion (Codex):
  - Riesgo SEO residual documentado y aceptado.
  - Sitio operativo orientado a portfolio tecnico, sin estrategia de retencion de equity en `elmst.net`.
- Necesito de ti:
  - Ninguna accion adicional sobre `elmst.net`.
- Entregable:
  - Riesgo SEO documentado como decision consciente de producto/negocio.

## Fase 0 - Fundacion (completada)
Periodo: 7 marzo 2026
- Auditoria inicial del repositorio y deuda tecnica.
- Documentacion base creada y consolidada en `docs/`: `PRD.md`, `IA-RULES.md`, `ARCHITECTURE.md`, `ROADMAP.md`, `BACKLOG.md`, `CHANGELOG.md`, `I18N-STRATEGY.md`.

Exit criteria:
- Gobierno del proyecto definido y versionado.

## Fase 1 - Migracion segura a Netlify (completada)
Periodo: 7 marzo 2026 - 14 marzo 2026
- Infra de Netlify: `netlify.toml`, `_redirects`, `_headers`, `index.html`, `404.html`.
- Formulario migrado de PHP a Netlify Functions compatible con sitio estatico.
- Pipeline CI bloqueante con tests de calidad.
- Dominio productivo operativo `elmst.ibaifernandez.com`.

Exit criteria:
- Deploy funcional en Netlify.
- Contacto operativo sin backend PHP.
- Rutas publicas resueltas sin 404 criticos.

## Fase 2 - Hardening tecnico (completada)
Periodo: 10 marzo 2026 - 6 abril 2026
- SEO tecnico: canonical, OG/Twitter, metadata unica por pagina.
- Accesibilidad: cierre de gaps serios y eliminacion de excepciones en axe.
- Performance: optimizacion de imagenes y carga de JS/CSS no critico.
- Seguridad: hardening de enlaces, headers, mixed content, secretos.
- Seguridad formulario: verificacion serverless de captcha Turnstile activa con claves productivas.

Exit criteria:
- `quality:ci` en verde. (cumplido en esta iteracion)
- Lighthouse por ruta critica: Performance >= 90, Accessibility >= 95, SEO >= 95, Best Practices >= 95.

## Fase 3 - Bilingue ES/EN y dossier tecnico (completada)
Periodo: 24 marzo 2026 - 6 abril 2026
- Implementar arquitectura i18n para sitio estatico (`/` y `/en/`). (completado)
- Publicar rutas EN equivalentes para todas las paginas publicas. (completado)
- Añadir `hreflang` y sitemap bilingue. (completado)
- Ejecutar QA completo en ES y EN (links, a11y, visual, lighthouse). (completado)
- Dossier tecnico ES/EN publicado y medido por quality gate. (completado)
- Gobernanza inicial de indexacion documentada (`Search Console` + `Bing Webmaster Tools` + sitemap enviado). (completado)
- Revision post-alta de indexacion cerrada el 6 abril 2026 como latencia externa aceptada en Google y confirmacion positiva en Bing.

Exit criteria:
- Paridad funcional y SEO entre ES y EN.
- Sin regresiones visuales respecto al freeze.
- Dossier visible y operable como activo de portfolio tecnico.

## Fase 4 - Lanzamiento y estabilizacion
Periodo: 21 abril 2026 - 4 mayo 2026
- Go-live de `elmst.ibaifernandez.com`.
- Monitoreo post-lanzamiento (errores, formularios, metricas clave).
- Correcciones rapidas de incidencias P1/P2.

Exit criteria:
- 7 dias sin incidentes P1.
- Documentacion operativa y changelog actualizados.

## Fase 5 - Evolucion continua
Periodo: desde 5 mayo 2026
- Iteraciones de conversion y contenidos.
- Instrumentacion de analitica y panel minimo de KPIs.
- Evaluacion de modernizacion profunda de stack solo si mejora ROI.
