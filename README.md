# elm-st-web

![Netlify Status](https://api.netlify.com/api/v1/badges/77eb85e4-28e2-400a-8776-c7856367203d/deploy-status)
![GitHub Actions Quality Gate](https://github.com/ibaifernandez/elm-st-web/actions/workflows/quality-gate.yml/badge.svg)
![Sentry Connected](https://img.shields.io/badge/Observability-Sentry-6C5B7B?logo=sentry)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

Web corporativa de Elm St. (productora audiovisual), ya estabilizada en Netlify y mantenida con foco en calidad técnica.

## Estado del proyecto
- Estado: estabilizado en Netlify; mantenimiento posterior solo por iteraciones puntuales.
- Hosting activo: Netlify.
- Dominio objetivo de operación: `elmst.ibaifernandez.com`.
- Decisión de negocio: no mantener `elmst.net` a largo plazo.
- Modo actual: freeze de diseño/copy, mejoras solo técnicas.
- Git flow activo: `main` protegida + ramas cortas `codex/*` con PR y merge manual.
- Indexación externa: Google Search Console y Bing Webmaster Tools activos; sitemap productivo enviado el `2026-03-23`.

## Documentación base
- [PRD](./docs/PRD.md)
- [Reglas IA](./docs/IA-RULES.md)
- [Arquitectura](./docs/ARCHITECTURE.md)
- [Roadmap](./docs/ROADMAP.md)
- [Backlog](./docs/BACKLOG.md)
- [Guía de agentes](./AGENTS.md)
- [Estrategia i18n](./docs/I18N-STRATEGY.md)
- [Changelog](./docs/CHANGELOG.md)
- [Runbook de alertas](./docs/ALERTING.md)
- [Runbook de indexación](./docs/INDEXATION-RUNBOOK.md)
- [QA Desktop CSV](./docs/qa/qa-desktop.csv)
- [QA Mobile CSV](./docs/qa/qa-mobile.csv)

## Estructura actual
- Páginas ES: `index.html`, `nosotros.html`, `portafolio.html`, `contacto.html`, `dossier-tecnico.html`, `404.html`.
- Rutas EN: `en/index.html`, `en/about.html`, `en/portfolio.html`, `en/contact.html`.
- Dossier técnico: `dossier-tecnico.html`, `en/technical-dossier.html`.
- Navegación principal: incluye CTA visible a "Dossier" (ES/EN) con estilo diferenciado.
- Estilos: `css/`
- Scripts: `js/`, `rs-plugin/`
- Activos: `images/`, `fonts/`, `dist/`
- Formulario: Netlify Function `/.netlify/functions/submit-contact` (persistencia en logs de función, sin backend PHP)
- Selector de idioma: boton flotante inferior izquierdo (ES/EN), con fallback en navegacion legacy.
- Documentación operativa: `docs/`

## Infra de migración ya preparada
- `netlify.toml`
- `_redirects`
- `_headers`
- `index.html` (entrada principal)
- `404.html` (fallback de Netlify)
- `netlify/functions/runtime-config.js`, `netlify/functions/verify-turnstile.js` y `netlify/functions/submit-contact.js` (runtime config + captcha + submit serverless)
- `performance-budgets.json` + scripts de budgets/reporte técnico por release

## Hallazgos clave de auditoría inicial
- Dependencias frontend antiguas (jQuery 1.x, Bootstrap 3.x).
- Dominio antiguo referenciado en sitemap/robots y otros archivos.
- Recursos `http://` que pueden provocar mixed content.
- Accesibilidad mejorable (muchas imágenes sin `alt` útil).
- Endpoint PHP incompatible con Netlify tal como está.

## Objetivo inmediato
Completar una migración segura a Netlify sin regresiones funcionales, dejando una base sólida para iterar SEO, accesibilidad, rendimiento y seguridad.

## Estado de quality gate
- `quality:ci`: en verde.
- Checks en verde: lint (HTML/JS/CSS), netlify config, links/mixed-content, E2E, a11y (axe), visual regression (ES), Lighthouse (ES+EN).
- Umbrales Lighthouse activos: Performance >= 90, Accessibility >= 95, SEO >= 95, Best Practices >= 95.
- Budgets por ruta: activos y validados por `npm run test:budgets`.
- Reporte técnico versionado más reciente: `docs/reports/releases/2026-03-12.md`.

## LLM discovery (`llms.txt`)
- Archivo canónico: `llms.txt` en la raíz del proyecto.
- Compatibilidad: `LLM.txt` se mantiene y redirige a `llms.txt` en Netlify.

## Desarrollo local
El proyecto actual es estático y puede servirse localmente con un servidor HTTP simple.

Ejemplo:

```bash
python3 -m http.server 8080
```

Luego abre [http://localhost:8080](http://localhost:8080).

## Calidad y tests (npm)
Instalación:

```bash
nvm use
npm install
```

Requisito de runtime:
- Node `20` (ver `.nvmrc`; CI tambien usa Node 20).

Comandos principales:

```bash
npm run test:lint
npm run test:netlify
npm run test:links
npm run test:e2e
npm run test:a11y
npm run test:visual
npm run test:lighthouse
npm run test:budgets
npm run report:release
npm run quality:ci
```

Notas:
- `test:visual` requiere snapshots base; para generarlos: `npm run test:visual:update`.
- El workflow de CI está en `.github/workflows/quality-gate.yml`, bloquea con fallo en cualquier check y admite disparo manual (`workflow_dispatch`).
- Además corre semanalmente por `schedule` (lunes 13:00 UTC) sobre la rama por defecto del repositorio (`main`).
- Ejecución manual por CLI: `gh workflow run "Quality Gate" --ref <rama>`.
- `LHCI_GITHUB_APP_TOKEN` es opcional; si existe en GitHub Secrets, Lighthouse puede publicar anotaciones más completas en PRs.
- El check de enlaces externos usa `scripts/external-link-ignore.json` para URLs legacy o dominios aún no publicados.
- La suite axe en `test:a11y` ya no excluye `color-contrast`; los contrastes críticos se corrigen en CSS manteniendo freeze visual/copy.
- La QA manual de marca/tono y de experiencia en desktop/mobile se registra en `docs/qa/qa-desktop.csv` y `docs/qa/qa-mobile.csv`.

## Captcha opcional (Turnstile)
El formulario funciona con endpoint serverless propio + honeypot. Si activas captcha invisible:

1. Define en Netlify:
   - `TURNSTILE_SITE_KEY`
   - `TURNSTILE_SECRET_KEY`
2. Redeploy del sitio.

Con ambas variables presentes:
- El frontend solicita el site key vía `/.netlify/functions/runtime-config`.
- `js/main.js` ejecuta Turnstile invisible.
- `/.netlify/functions/submit-contact` valida token en servidor antes de aceptar el mensaje.

Persistencia/envío:
- Guarda el mensaje en logs de la Netlify Function (sin exponer secretos en frontend).
- Opcional: envío de email con Resend si defines `RESEND_API_KEY` y `CONTACT_TO_EMAIL` (`CONTACT_FROM_EMAIL` opcional).

## Observabilidad (Sentry + Uptime)
Frontend error monitoring está integrado de forma opcional y sin cambio visual/copy.

1. Define en Netlify:
   - `SENTRY_DSN`
   - `SENTRY_ENVIRONMENT` (ejemplo: `production`)
   - `SENTRY_RELEASE` (opcional)
2. Redeploy del sitio.

Con variables presentes:
- El frontend solicita `sentryDsn`, `sentryEnvironment`, `sentryRelease` vía `/.netlify/functions/runtime-config`.
- `js/main.js` carga SDK de Sentry en runtime (`js.sentry-cdn.com`) y reporta errores JS.
- `SENTRY_ENVIRONMENT` se normaliza automáticamente a minúsculas en runtime para mantener filtros consistentes (`production`).
- CSP en `_headers` permite dominios de carga/ingesta de Sentry.

Uptime externo:
- Monitor HTTP activo en UptimeRobot sobre `https://elmst.ibaifernandez.com`.

## Próximos pasos
Seguir el orden de prioridades definido en `docs/BACKLOG.md`, manteniendo `main` limpia y usando ramas cortas con PR para cualquier cambio futuro.
