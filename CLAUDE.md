# ILUMINATY

Proyecto web estático: Vue 3.5 + Vite 8.3 + Tailwind 3.4 + TypeScript 5.9 + vite-ssg + Vitest 5.

## Skill del proyecto

Antes de tocar cualquier archivo, invoca la skill del proyecto:

```
/iluminaty
```

La skill cubre: stack, convenciones TypeScript, patrones Vue 3, seguridad, dependencias, CI/PR, configuración Tailwind/Vite, arquitectura de carpetas y checklist de build.

## Memoria — Sesión 2026-12-13 (Dependabot + seguridad + CI)

- **8 PRs de Dependabot mergeadas:** #174 dompurify 3.4.17 → **3.5.0** (2 alertas high/medium cerradas), #173 vue-tsc 3.3.14, #172 @commitlint/config-conventional 21.2.4, #171 @typescript-eslint/parser 8.74.0, #170 @unhead/vue 2.1.19, #169 postcss 8.5.34, #168 codeql-action 4.39.5, #167 gacts/gitleaks 1.4.0.
- **Check `review` de Qodo arreglado (#175):** fallaba en todas las PRs con `no usable API key`. Se agregó un job `preflight` que detecta el secret `OPENAI_KEY`; si no existe, el job `review` se **omite (skipping)** en vez de fallar. Para reactivar reviews automáticos basta configurar el secret.
- **Alerta de CodeQL cerrada (#177):** `actions/missing-workflow-permissions` por el job preflight; se declaró `permissions: contents: read` a nivel de workflow y el job review conserva escritura sobre issues/PRs.
- **Advisorys transitivas cerradas con `npm audit fix` (#176, solo lockfile):** cross-spawn 7.1.1 (critical), minimatch 11.0.10 (low), terser 5.51.3 (moderate), ws 8.22.3 (high). Dependabot no había abierto PRs para estas; el audit local las detectó.
- **Estado de seguridad:** Dependabot **0**, code scanning **0**, `npm audit` **0**.
- **Ramas limpias:** 12 ramas locales y 2 remotas (`typescript-7.0.2`, `unhead/vue-3.4.3`, PRs #155/#156 cerradas) eliminadas; solo queda `main`.
- **Ruleset `Protect main` (id 14393036):** `deletion`, `non_fast_forward`, `pull_request`. **No exige checks ni aprobaciones** → se puede mergear con checks en rojo; la regla operativa sigue siendo mergear solo con `verify` verde.
- **Verificación:** `npm ci`, lint, 93/93 tests, build SSG 17 páginas, `npm audit` 0; CI de `main` verde (`verify`, CodeQL, Gitleaks, deploy Pages).
- **Lección:** el audit local puede ir por delante de Dependabot; cerrar la sesión con `npm audit` + alertas de Dependabot + code scanning en 0, no solo con los PRs mergeados.

## Memoria — Sesión 2026-11-13 (segundo lote)

- **7 PRs adicionales de Dependabot, todas mergeadas:** #159 pr-agent 0.50.0, #160 codeql-action 4.39.3, #161 eslint-plugin-vue 10.12.1, #162 typescript-eslint 8.72.2, #163 @vueuse/core 15.0.0, #164 vue-eslint-parser 10.4.2, #165 vitest 5.1.0.
- **Vitest 5.1.0 + coverage 5.1.0 coordinados:** el peer de vitest exige coverage exacta 5.1.0; Dependabot ya actualizó ambos en el lockfile. `npm run test:coverage` verificado.
- **VueUse 15.0.0:** major seguro para este proyecto. Solo se usan `useStorage` y `usePreferredDark` (APIs sin cambios). Exige Node >=22; el proyecto y CI usan Node 24.
- **Rangos declarados alineados:** `@typescript-eslint/parser ^8.72.2`, `@vitest/coverage-v8 ^5.1.0`.
- **Verificación:** `npm ci`, lint, 93/93 tests, coverage, build SSG y `npm audit` 0. Deploy a Pages OK.

## Memoria — Sesión 2026-11-13 (Dependabot)

- **7 PRs de Dependabot:** 5 mergeadas (#151 pr-agent 0.49.0, #152 eslint 10.13.0, #153 typescript-eslint 8.72.1 coordinado con parser 8.72.2, #154 vue-tsc 3.3.13, #157 codeql-action 4.39.1) y **2 cerradas con justificación**.
- **#155 (TypeScript 7.0.2) cerrada:** `npm ci` falla con ERESOLVE porque `@typescript-eslint/eslint-plugin` exige `typescript >=4.8.4 <6.1.0` incluso en su última versión. TS 7 es el compilador nativo; el toolchain aún no lo soporta.
- **#156 (@unhead/vue 3.4.3) cerrada:** `vite-ssg@28.3.0` depende de `@unhead/vue ^2.1.2`. Probado sin overrides: el build pasa, pero el SSG pierde title/description/canonical/OG por página y deja el HTML estático. Regresión SEO.
- **Política:** `.github/dependabot.yml` ignora majors de `typescript` y `@unhead/vue` hasta que el ecosistema los soporte.
- **Seguridad:** `npm audit` pasó de 13 moderadas (advisories nuevas de `minimatch` y `glob`, dev-only) a **0** con overrides `minimatch ^11.0.1` y `glob ^14.0.6`. Familia `unhead` v2 alineada en 2.1.17 (`@unhead/vue`, `@unhead/dom`, `unhead`).
- **Verificación:** `npm ci`, lint, 93/93 tests, build SSG y `npm audit` 0. CI `verify` verde y deploy a Pages OK.
- **Lección:** un PR verde en GitHub no basta para majors; hay que reproducir `npm ci` y revisar peers/salida SSG en local.

## Memoria — Seguridad (2026-10-28)

- **`npm audit` = 0** y **Dependabot = 0** alertas abiertas tras la remediación de octubre.
- **8 PRs revisadas:** 7 mergeadas, #143 cerrada (coverage-v8 5.0.2 rompía `npm install` por peer `vitest@5`). Reemplazada por bump coordinado `vitest 5.0.5` + `@vitest/coverage-v8 5.0.5`.
- **CI en PRs activo:** `.github/workflows/ci.yml` ejecuta `npm ci` → lint → test → build. Antes solo corrían CodeQL/gitleaks/Qodo en PRs; por eso #143 pasó verde.
- **`v-html` prohibido:** regla `vue/no-v-html: error` en `eslint.config.js`. [C-001] corregido eliminando el sink de `ArtistPopup.vue` (iconos como `ICON_PATHS` tipados).
- **Sensibilidad:** el repo NO permite push directo a `main` (GH013). Todo cambio va por PR + squash merge.
- **Overrides de seguridad activos** en `package.json`: `fast-uri ^3.1.9`, `undici ^7.30.1`, `brace-expansion ^5.0.12`, `js-yaml ^5.4.1`, `source-map-js 1.2.2`, `postcss-selector-parser` (6.1.5 / 7.1.7). No removerlos sin re-ejecutar `npm audit`.
- **Versiones clave:** vue 3.5.44, vite 8.3.5, dompurify 3.4.17, zod 4.6.7, vitest 5.0.5, happy-dom 21.0.4.
- **Tailwind 3→4 pendiente:** PR #122 cerrado con ignore. Migración requiere config CSS-first, plugin `@tailwindcss/vite`, revisar `darkMode` class y tokens custom (`bg-page`, `bg-light`, `accent`).
- **Verificación post-deps:** `npm ci` + `npm run lint` + `npm run test:run` (93 tests) + `npm run build` (SSG, 17 páginas) + `npm audit`.
- **Trampa:** `npm run build` reescribe `public/robots.txt` y `public/sitemap.xml` con `VITE_SITE_URL`; revertirlos si el cambio no es intencional.
- Reporte completo en `security-audit-report.md`; guía operativa en `.opencode/skills/iluminaty-dev/SKILL.md`.

## Memoria — Sesión 2026-10-28

**Objetivo:** revisar las 8 PRs de Dependabot y las 21 alertas de seguridad, remediar y actualizar la skill.

**Qué se hizo:**
- Revisadas #138–#145: 7 mergeadas; **#143 cerrada** porque `@vitest/coverage-v8@5.0.2` exige peer `vitest@5` y rompía `npm install` (ERESOLVE reproducido con `npm install --package-lock-only`).
- **#146 cerrada** por superseded: duplicaba bumps y regresaba overrides de seguridad.
- **PR #147 mergeada** con la remediación: 31 alertas Dependabot → **0**, `npm audit` → **0**.
- **C-001 corregido:** eliminado `v-html` de `ArtistPopup.vue`; iconos como `ICON_PATHS` tipados con `<path v-for>`; `vue/no-v-html: error`; verificado visualmente en navegador.
- **CI en PRs:** nuevo `.github/workflows/ci.yml` (`npm ci` → lint → 93 tests → build SSG). Antes solo corrían CodeQL/gitleaks/Qodo, por eso #143 pasó "CLEAN".
- **Pre-commit arreglado:** los hooks usaban `language: node` sin instalar eslint/commitlint y bloqueaban todos los commits; ahora `language: system` + `npx --no-install`.
- **Dependencias:** vite 8.3.5, vue 3.5.44, zod 4.6.7, dompurify 3.4.17, vitest 5.0.5 + coverage 5.0.5, happy-dom 21.0.4; overrides al día.
- **Docs:** `security-audit-report.md` y `.opencode/skills/iluminaty-dev/SKILL.md` actualizados; `.claude/skills/iluminaty.md` sincronizada.
- **Verificación:** `npm ci`, lint, 93/93 tests, build SSG 17 páginas, `npm audit` 0, deploy a Pages ✅.

**Decisiones:**
- Para los iconos se eliminó el sink en vez de sanear con DOMPurify: el componente se renderiza en SSG (Node) y DOMPurify necesita `window`; además el conjunto de iconos es cerrado y tipado.
- `vitest` y `@vitest/coverage-v8` se actualizan siempre juntos y en la misma versión.
- Los `overrides` de `package.json` son pins de seguridad: no se quitan sin re-ejecutar `npm audit`.

**Pendiente / follow-ups:**
- [M-001] CSP `style-src 'unsafe-inline'` — deuda aceptada (GitHub Pages estático).
- [M-002] Rate limiting en webhooks — responsabilidad del receptor.
- Tailwind 3→4 — tarea separada.
- **Qodo:** el check `review` falla con `dummy_key` / `Missing Anthropic API Key`; faltan secretos en el workflow, no es un fallo de código.
- **Revisar override `unhead`/`@unhead/dom` 2.1.13** mientras `@unhead/vue` está en 2.1.15 (posible desalineación de versión).
