# usagiteks.com

Sitio corporativo de **usagiteks**, consultora IT especializada en DevOps, arquitectura cloud multi-proveedor (AWS, Azure, GCP, OCI) y desarrollo de software. Sitio estático trilingüe (español, inglés, portugués) con tema claro/oscuro.

Producción: <https://usagiteks.com> · `/en/` · `/pt/` (GitHub Pages, dominio propio).

## Stack

| Capa | Tecnología |
|---|---|
| Framework | [Astro](https://astro.build) 7, salida estática, i18n routing nativo |
| Estilos | CSS puro con design tokens en `src/styles/global.css` (`:root` oscuro, `[data-theme=light]` claro). Fuentes autoalojadas (`@fontsource-variable`), sin pedidos a Google |
| Scripts | TypeScript vanilla (`src/scripts/`), sin framework de UI |
| i18n | Un diccionario por sección en `src/i18n/sections/*.ts`, mismas claves en `es`/`en`/`pt` (verificado por test) |
| SEO | Una URL por idioma con `hreflang`, canonical, Open Graph, sitemap (`@astrojs/sitemap`) y página 404 propia |
| Seguridad | CSP por `<meta>` (Pages no permite headers), scripts inline por hash, `referrer` estricto, variables de entorno tipadas con `astro:env` |
| Tests | [Vitest](https://vitest.dev) 4 + jsdom |
| Anti-spam | Campo honeypot + `blockHeadless` del SDK de EmailJS. Cloudflare Turnstile solo se carga en el modo API de respaldo |
| Formulario | [EmailJS](https://www.emailjs.com) (`@emailjs/browser`) desde el navegador, sin backend propio. Ver [Formulario de contacto](#formulario-de-contacto) |
| Paquetes | pnpm con lockfile congelado, scripts de instalación bloqueados y cuarentena de 24 h para versiones nuevas |
| CI/CD | GitHub Actions → GitHub Pages, actions pineadas por SHA, Dependabot semanal |

## Arquitectura

Diagrama interactivo en [`docs/arquitectura.html`](docs/arquitectura.html) (fuente: `docs/arquitectura.archify.json`, generado con Archify): entrega continua, sitio estático y camino del formulario de contacto por EmailJS.

## Desarrollo

Requiere Node.js 22 o superior (`.nvmrc` fija 24) y **pnpm** en la versión fijada en `package.json`: `corepack enable` la instala automáticamente; si tu Node no trae Corepack, `npm install -g pnpm@12.4.1`.

```bash
pnpm install       # dependencias (respeta pnpm-lock.yaml)
pnpm dev           # http://localhost:4321
pnpm test -- --run # tests (sin --run queda en modo watch)
pnpm build         # genera dist/
pnpm preview       # sirve dist/
```

Por qué pnpm: `node_modules` estricto (sin dependencias fantasma), ningún paquete ejecuta scripts de instalación salvo que esté en `onlyBuiltDependencies`, y `minimumReleaseAge` evita instalar versiones publicadas hace menos de 24 h.

## Estructura

```
astro.config.ts             site, i18n (es por defecto sin prefijo; /en/, /pt/), sitemap
src/pages/                  index.astro, en/index.astro, pt/index.astro → <Landing lang=... />
src/components/Landing.astro  Orden de secciones
src/layouts/Base.astro      <head> (meta por idioma, hreflang, OG, fuentes), bootstrap del tema, CSP, header y footer
src/components/             Header, Hero, StackStrip, Services, Process, About, Contact, Footer
src/i18n/                   config.ts (locales), utils.ts (rutas), sections/*.ts (textos)
src/data/                   site.ts (contacto, stack), founders.ts (perfiles)
src/scripts/                theme.ts, nav.ts, contact-form.ts
src/styles/global.css       Tokens y estilos base
src/__tests__/              i18n (claves completas), validación del formulario
public/                     logo, favicon, og.png, CNAME
```

## Cómo agregar o cambiar textos

Cada sección tiene su diccionario en `src/i18n/sections/`. Agregá la clave en los tres idiomas; el test `i18n.test.ts` falla si falta alguna. Los perfiles de los fundadores (nombre, skills, LinkedIn) están en `src/data/founders.ts`; el link a LinkedIn aparece solo si la URL no está vacía.

## Flujo de trabajo

1. Rama desde `main`, cambios, PR.
2. `CI` corre tests y build sobre la PR. `main` está protegida por un ruleset: solo se mergea con el check `build` en verde.
3. Al mergear, `Deploy` vuelve a testear, construye y publica a GitHub Pages.

## Formulario de contacto

En producción el formulario envía por **EmailJS** (`@emailjs/browser`) directamente desde el navegador: no hay backend propio. El código conserva un segundo proveedor de respaldo y elige en build según las variables de entorno (ver `.env.example`):

| Proveedor | Cuándo | Cómo |
|---|---|---|
| **EmailJS** (en uso) | Si `PUBLIC_EMAILJS_PUBLIC_KEY`, `PUBLIC_EMAILJS_SERVICE_ID` y `PUBLIC_EMAILJS_TEMPLATE_ID` están seteadas | El navegador envía por EmailJS; sin backend. Anti-spam: honeypot + `blockHeadless` del SDK. En Actions salen de las *repository variables* `EMAILJS_*` |
| **API** (respaldo, fuera de servicio) | Si falta alguna | `POST` a `PUBLIC_CONTACT_API` con token de Turnstile verificado en el servidor. El endpoint original (`api.usagiteks.com`, repo privado `usagitechs/contact-api`, Go + AWS Lambda) ya no está desplegado: este modo no envía nada hasta que exista un backend nuevo |

La plantilla de EmailJS recibe `name`, `email`, `company`, `service`, `message`, `lang`, `page` y `time`.

Validación en el navegador: nombre 2–100, email válido hasta 254, mensaje 10–2000, empresa hasta 100, servicio hasta 50. El token de Turnstile solo se exige en el modo API. Si el envío falla, el sitio muestra el email de contacto como alternativa.
