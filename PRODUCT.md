# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

One cook per install: a self-hoster running YummyBox on their own Linux server or container. They plan at a desktop or laptop and cook from a phone browser in the kitchen. They read German or English and are comfortable with Docker, data directories, and configuring an AI provider. Their job is to keep a recipe collection, decide and cook the week's meals, and turn the plan into a shopping list without an account-based service.

## Product Purpose

YummyBox keeps a personal recipe collection, plans a week from it, and merges the plan into an ingredient list that can be sent to Bring!. It exists so a weekly cooking routine stays in one local place with data the user can copy, export, and keep. Success is a user who adds recipes once, plans the week quickly, and shops from the resulting list without leaving their own infrastructure.

## Positioning

YummyBox delivers the recipe, planner, and shopping loop of an account-based meal app as one local binary with one SQLite file: no sign-up, no cloud, and no data leaving the machine. Its DACH workflow is the part a generic meal app does not copy: recipe page and Cookidoo intake, Mealie backup and YummyBox ZIP import, Bring! output, and German as a first-class interface.

## Operating Context

- Self-hosted on a LAN; default port `11341`, data in `YUMMYBOX_DATA_DIR` (default `./data`), one `yummybox.db`.
- Docker or TrueNAS SCALE for most installs; a static Linux x86_64 or arm64 binary for the rest.
- Recipes enter by manual entry, recipe page URLs (JSON-LD; Cookidoo through its mobile API), Mealie backup, YummyBox ZIP, or an AI draft from a hint and up to five photos.
- The planner prefers meals that were not planned recently, merges ingredients, and sends individual items to the first Bring! list.
- AI is optional and configured on the settings page or through environment variables: OpenAI, Anthropic, Gemini, Groq, DeepSeek, xAI, Ollama, or a custom OpenAI-compatible endpoint.
- The interface follows the system theme and offers English and German, both persisted in the browser.
- Collections move between machines by copying the data directory or exporting and importing the ZIP.

## Capabilities and Constraints

- Single user. No accounts, sharing, or device sync.
- Linux x86_64 and arm64 binaries plus a multi-arch container image.
- Manual entry, planner, cooking, export/import, and Bring! work without AI. AI import, generation, and instruction polish require a configured provider; photo input requires a vision-capable model.
- Import limits: 50 URLs per bulk import, five photos per AI request, 20 MB per photo; stored images are JPEG downscaled to a 3840 px long edge.
- Ingredient quantities are stored as written; numeric totals merge, and a unit is shown only when every line for that ingredient uses the same one.
- Settings stored on the page take precedence over environment variables; stored keys and Bring! passwords are never returned to the browser.
- Open: the AI provider policy is not binding. User-supplied keys or a local/OpenAI-compatible endpoint are current behavior, not a confirmed commitment.

## Brand Commitments

- Name: YummyBox, with the existing banner (`.github/readme/banner.svg`) and soup mark (`web/src/lib/assets/soup.svg`).
- Bilingual by default: every user-facing string exists in English and German; German is a first-class interface, not a fallback.
- Voice observed across README and UI: direct, factual, second person; describe behavior and limits without marketing claims.
- Distribution identity: one static Linux binary or the container image.

## Evidence on Hand

- `.github/readme/screenshot-light.png` and `.github/readme/screenshot-dark.png`: the current Meals screen with real recipes in both themes.
- `README.md` and `docs/USAGE.md`: user-facing product and workflow documentation.
- A working application with Rust, frontend, and Playwright suites as functional evidence.

Absences future work must not fill in: no testimonials, customer logos, press mentions, usage metrics, benchmarks, pricing, or third-party endorsements exist.

## Product Principles

1. **The file is the product.** Every feature works with the user's local data; no workflow may require a YummyBox-hosted service or an account.
2. **One install, one cook.** Optimize for a single person's weekly routine; reject sharing, permissions, and sync complexity.
3. **Meet recipes and shopping where they already happen.** URL, Cookidoo, Mealie, and ZIP intake plus Bring! output stay first-class; retyping is the fallback, not the path.
4. **AI accelerates; the kitchen keeps working without it.** Manual entry, planning, cooking, export, and Bring! stay complete with no provider configured, and AI failures are explained inline.
5. **Ship small and bilingual.** One binary, one data file, Linux artifacts; every new surface lands in English and German.

## Accessibility & Inclusion

Best effort, with no formal conformance target confirmed. Current implementation, not a commitment: visible keyboard focus, labeled controls, WCAG AA-oriented color tokens in both themes, reduced-motion and reduced-transparency handling, a higher-contrast media query, and complete English and German interfaces.
