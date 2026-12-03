# CLAUDE.md, Bureau DNK Website

Statische site (vanilla HTML/CSS/JS) voor bureaudnk.nl, gehost op Cloudflare (Worker `bureaudnk-website`, repo `stevenkoopmans-dnk/bureaudnk-website`). Map `DNK-website/` (voorheen `bureaudnk/`). Push naar `main` triggert deploy. Contactformulier post naar `/api/contact`, een aparte Worker (`worker/`, apart deployen) die mailt naar `steven@bureaudnk.nl`. Inkomende mail loopt via Google Workspace, daarom geen Cloudflare Email Routing op bureaudnk.nl; de Worker verstuurt via administratiekantoordnk.nl.

Deze repo bevat alleen publiek deploybare websitebestanden. BV-, DGA- en arbeidsrelatiegegevens staan in `../DNK-Legal/bedrijfsgegevens.md`.

## Documentatie

| Doc | Waarover | Wanneer lezen |
|---|---|---|
| [docs/vision.md](docs/vision.md) | wat dit project is en niet is | nieuwe pagina of koerswijziging |
| [docs/business-rules.md](docs/business-rules.md) | conversiedoel, tone, content-regels | elke copywijziging |
| [docs/architecture.md](docs/architecture.md) | structuur, hosting, deploy, mailflow, git-workflow | deploy, formulier, nieuwe bestanden |
| [docs/conventions.md](docs/conventions.md) | HTML/CSS/JS-stijl, lokaal testen (`serve.py`), naming | elke codewijziging |
| [docs/design-system.md](docs/design-system.md) | kleuren, type, spacing, nav-gedrag, logo, page-scoped overrides | elke stijlwijziging |
| [docs/brand-handover.md](docs/brand-handover.md) | huisstijl oud vs nieuw na de rehaul, brand-assets | eerste sessie na de rehaul |
| [docs/api-rules.md](docs/api-rules.md) | formulier-endpoint, GTM, consent, externe diensten | formulier, tracking |

Templates voor terugkerend werk staan in [prompts/](prompts/) (`session-kickoff`, `new-feature`, `bug-fix`, `copy-update`, `new-service-page`, `deploy-check`).

Conflicteren docs en code: code wint, docs moeten mee. Wijzigingen aan business-rules, design-system of vision alleen na overleg met Steve, niet via een feature-branch.

## Harde regels

- **Afwijking van de globale git-workflow: geen staging.** Push naar `main` is direct deploy. Werkwijze: feature-branch, lokaal testen, `--no-ff` mergen naar main, dan wachten op Steves expliciete akkoord voor `git push`. Stappen in [architecture.md](docs/architecture.md)
- **Hoofdnav heeft altijd `id="nav"`** en styling gaat via `nav#nav`, nooit generiek `nav { ... }`. Anders breken main.js, de scoped CSS en de footer-nav
- Testen op mobiel én desktop, in beide nav-states (top en na scroll)

## Gotchas

- **Email Routing op bureaudnk.nl is al eens geprobeerd en kan niet** (Google Workspace-MX). Daarom mailt de Worker via administratiekantoordnk.nl. Niet opnieuw proberen
- **`functions/contact.js` is bewust verwijderd.** Het formulier gebruikt de Worker in `worker/` (Formspree is er sinds november 2026 uit). Niet terugzetten zonder Steve
- **De mail-Worker deployt niet mee met de site.** Na een wijziging in `worker/`: `cd worker && npx wrangler deploy`
- **Cache bij lokaal testen.** Bust de cache met `?cb=Date.now()` op de stylesheet-href, anders zie je verouderde CSS
- **Contact.html heeft een eigen donkere nav-balk.** Override via `body.contact nav#nav` in style.css (`var(--dark)`), niet teal en niet page-scoped inline

## Project-defaults

- Huisstijl (na rehaul juni 2026): paper `#f5f2ea`, ink `#15120d`, accent terracotta `#c75434` (`--flash`). Display/logo-font Bodoni Moda, leesserif Newsreader, body Instrument Sans. Logo is een tekst-wordmark "Bureau DNK." (terracotta punt); brand-assets in [brand/](brand/). Oude teal-stijl en `logo_zwart.png` zijn vervallen. Details: [docs/design-system.md](docs/design-system.md)
- Tagline: "Commerciële groei. Zonder ruis." Nooit wijzigen zonder Steve
- Primaire CTA-tekst: "Plan gesprek" (nav), "Koffie en kennismaken" (hero)
- Lead-endpoint: `steven@bureaudnk.nl` via de Worker `bureaudnk-contact` op `/api/contact`
- Title-format (wijkt af van globaal): `[Onderwerp] — Bureau DNK`. De em-dash is hier toegestaan, technische SEO-conventie
- Breakpoint (wijkt af van globaal): 960px is de mobile/desktop-switch

## Browser en Cloudflare

Browserprocedure en bekende Chrome-profielen: `../_browserkeuze.md`. Cloudflare-account en wrangler-login: globale CLAUDE.md, Cloudflare.
