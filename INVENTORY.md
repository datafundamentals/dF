# dF Monorepo Inventory (pre-Cloudflare migration)

Generated 2026-12-01 from the working tree on branch `261201cleanup`. Read-only survey: nothing was changed, committed, or deleted.
"Firebase files" = tracked files mentioning `firebase|firestore` (a rough coupling signal, not a precise one).

## Decisions so far (your notes, 2026-12-01)

| Topic | Decision | Consequence |
|---|---|---|
| Safety net | Branch `DEC1beforeMajorCleanup` is the permanent undo. | Verified: it exists, points at `91b45a6` (same as the current HEAD), and holds all 887 tracked files. **It is local only.** It is not on `origin`, so a disk loss takes it too. Pushing it is your call. It does **not** cover gitignored files (see "Not protected by the branch"). |
| Elasticsearch | Never again. | Retire: `tools/elastic-loader/`, `elastic.store.ts`, `elastic.types.ts`, `extensions/shared/src/elastic.ts`, elastic bits of `node-utils/env-utils.ts` and the yaml-tools search widget, and 3 tickets in `.z_/future/`. README's provider list also needs the edit. |
| Fagnani async work | Replaceable from upstream. | Don't spend effort preserving internal copies. Keep only the `signal-utils`/`signal-polyfill` pointer and the standard's prose. |
| VS Code tooling | Leave behind; rebuild if needed. | All of `extensions/` (61 tracked files, 7 workspaces) plus `packages/node-utils` (only `df-dashboard` and `df-yaml-tools` depend on it, so it goes with them) and the extension guides (`EXTENSION_*`, `VSCODE_EXTENSION_PATTERNS`, `MARKDOWN_FEATURE_PATTERNS`). Tracked `.vsix` binaries are in `extensions/` too. `df-yaml-nav` in `ui-lit` is used only by `df-yaml-tools-ui`, and `df-markdown-codemirror` appears only in its story, so both are extension-only and can go with the extensions. |
| `.z_/` | Leave behind, with the gitignored part copied out first. | See "Not protected by the branch". |
| Meeting downloader | Stays for now. | `tools/zoom_meeting_downloader/` (5 tracked files). A Python script using a Zoom OAuth app (it has its own `venv/` and a hardcoded absolute path in the README, both local-only). `tools/meeting-summary/` is a separate crude script that summarises the downloaded `.transcript` files, so the two are a pair. Both are Firebase-free. Keep both together until you've studied them. |
| Goldilocks | Not remembered. | It is a "pick 2 of 3" Venn-diagram decision tool (Fast/Cheap/Good style). It was built as a ticket exercise: the third clone of the app starter template, to test the cloning process. Retire with the teaching apps. (`df-goldilocks-host`, `df-goldilocks-visualizer`, 3 `goldilocks-*` stores, its types, stories.) |
| Teaching | No longer valuable. | See Doubtful below. |
| npm versions in docs | Assume stale. | Any doc line that states a version or install command should be dropped, not corrected. |
| MD3 | High priority, as design discipline. | Keep the principle and the compliance tooling. |
| RBAC | Firebase mechanism goes. Cloudflare may still need some RBAC. | See the RBAC section. |
| Guides | Valuable nuggets, but rewrite from scratch. How-to-for-humans guides are of little use. Pattern and abstraction guides are worth mining. | See the abstraction synthesis below. |

### Not protected by the branch (gitignored, only on this disk)

- `.z_/WIP/` (1.3G; `approach/` alone is 1.3G, and it holds a nested `.env`, `.firebaserc`, `CLAUDE.md`) and `.z_/historical/` (532K).
- Per-app `.env.*` files and the root `.env.deploy`, `apps/*/emulator-data/`, `packages/firebase-emulator/emulator-data/`, and 3 nested `firebase-export-*` dirs in the teaching app.
- Built artifacts that are cheap to regenerate (`dist/`, `storybook-static/`, `.turbo/`) and untracked `.vsix` builds. Not worth saving.
- `.idea/`, `.vscode/launch.json` etc. Personal editor config.

Suggestion: copy `.z_/WIP` and `.z_/historical` out, and copy the `.env*` files into a password manager or an encrypted location rather than a plain folder. You'll still need the Firebase project IDs and the Firestore/Auth export to migrate data. I haven't copied anything, because the destination is your choice.

---

## Synthesis: which abstractions in the guides are worth keeping

I read `STANDARDS_STYLES`, `WC_SHARED_DEFAULTS` (first 120 lines), `CANONICAL_TYPE_DEFINITIONS` (first 90), the openings of `WHEN_TO_USE_FUNCTIONS_VS`, `ROLE_BASED_ACCESS_CONTROL_GUIDE`, `WC_NEW_V_EXISTING`, `TESTING_*`, `GLOSSARY`, `DF_MPA_DEV_SEQUENCE`, `HOW_TO_REFACTOR_FOR_MULTI_AGENT`, and the heading structure of the rest. I did not read all 58 in full. The 2,568-line OpenClaw playbook and the extension guides were not read for content.

### First principles (your statement, 2026-12-01)

The guiding test is: simple, dumb, not clever, standards-based, good enough. The stack that follows from it, in your order:

1. Plain HTML/CSS/JS is always an acceptable choice for very simple apps, especially on Cloudflare Workers and Durable Objects.
2. MPA over SPA, generally.
3. Static site generation as the dumbest good way to build a site, or a site with apps.
4. 11ty as the SSG: the simplest, most evolved and best supported you found.
5. Lit web components for app-like behaviour anywhere on a site, or as a whole site when needed.
6. Authentication as a separate widget that wraps any component. Still evolving, and meant to stay separable.
7. Authorization and RBAC: wanted, but **missing**, especially after the move to Cloudflare.

Antipatterns: anything JSX/React-shaped or derived from it, and anything too clever that serves developer experience over performance, speed or other first principles.

What this changes in the synthesis below:
- Item 13 stays. MPA, SSG and 11ty are deliberate, and the guides that say so (`STANDARDS_STYLES` "Application Architecture", `WC_APP_DEPLOYMENT`, `BUNDLE_DEPLOYMENT`) are rewrite material, not deletions. The rot there is in the Firebase hosting and deploy mechanics, not the architecture.
- The "no SPAs, 11ty only" line I listed as rot in D is partly wrong. What's stale is that it presents a rule as universal. It needs the plain-HTML alternative added.
- `df-lit-starter` is described as keeping the upstream lit-starter-ts 11ty demo, so it is the only app in the repo that demonstrates 11ty. It's still teaching material by your rule, but note that **no non-teaching app here shows the 11ty side**. The 11ty sites themselves live outside this repo (`SITES.yaml` points at `../content/*`), so the repo holds the widgets, not the sites.
- The auth wrapper is a first-principles piece (item 6), so "auth guards belong in wrappers, never in presentation components" (abstraction 10) is one of your core rules, not a detail.
- Authorization is the one place with no current answer. That makes the RBAC question a design task, not a port. Cloudflare's own primitives (Access policies and groups for who may reach an app, a Worker or Durable Object for per-record checks) are the likely building blocks, but that belongs in a design discussion, not this inventory.
- Rollup bundles and iframe embedding in the guides fit these principles, since they keep a component portable. They should stay.
- The React-derived antipattern gives you a simple compliance rule you could add to the existing scanner: no JSX, no React-family dependencies. I checked: there are no `.jsx`/`.tsx` files in the tracked tree. The hits for "react" are in `eslint.config.js`, `tools/compliance/src/check-forbidden-patterns.mjs`, one Playwright spec, and the lockfile of `fetch-mcp-server`; I didn't open them, so I can't say they aren't real React imports. The scanner already has a "forbidden patterns" file, which is the natural home for the rule.

### A. Abstractions that are platform-neutral and worth carrying into a rewrite

1. **Three layers, strictly separated: types → state → UI.** Shared shapes live in `@df/types`; stores and side effects live in `@df/state`; Lit components only render. Build order is `types → state → ui-lit → apps`. This is the core of the monorepo.
2. **Presentation-only components.** A component has no business logic, owns no data, and doesn't know which app it's in. It reads signals and dispatches events. Your own example fits: store code inside a Lit component is always wrong. (`WC_SHARED_DEFAULTS` §1–2, `STANDARDS_STYLES` "Visual Only".)
3. **Signals as the one reactive primitive.** Exported writable signals are internal, exported computed values are the public surface (`somethingState`), components extend `SignalWatcher(LitElement)` and read in `render()`, no manual subscriptions, async side effects stay inside store functions.
4. **Single canonical definition of every shared type**, extended rather than copied. This one is a genuine hard-won lesson, with an incident behind it (four copies of one interface, `as unknown as` casts spreading). `CANONICAL_TYPE_DEFINITIONS` is the best-written guide I read.
5. **Granular components: when in doubt, make a new component** instead of growing an existing one. Soft size cap of about 200 lines per component, split by 300.
6. **MD3 as a simplicity rule.** Use `@material/web` elements, MD3 tokens (`--md-sys-color-*`), no native `<button>/<input>/<select>`, spec-only gaps (e.g. segmented buttons) built manually and logged as exemptions. Plus the single central registration file (`material-design-init.ts`) so nothing double-registers. Why it holds up: it removes styling decisions.
7. **Naming and consistency conventions that an LLM can follow mechanically.** Custom-element and file naming, `df-[component]-[action]` event names, `declare` + constructor initialisation for `@property` (avoids shadowing, a real Lit pitfall), CSS custom properties with concrete fallbacks.
8. **Where code lives.** `apps` = browser only; `packages` = shared libraries; `services` = deployed servers; `tools` = repo meta-scripts; every tool a workspace. The platform changes (Functions to Workers) but the "apps are browser code only" line survives.
9. **"Does this need a trusted server?"** (`WHEN_TO_USE_FUNCTIONS_VS`). The core question translates directly to Workers vs a direct client call. The Firestore-rules specifics don't.
10. **Boundary rules for auth:** auth guards belong in host shells or wrappers, never in presentation components; one signal is the source of truth for auth state. Your Cloudflare wrapper and `cf-auth.store` already follow this.
11. **Agent working agreements:** no commits by the agent, humans review the working tree, no commented-out code, no stray `console.log`, docs updated when scripts change, and "verify every command in docs against `package.json`" (itself a stale-docs defence).
12. **Test shape:** every workspace exposes `build`, `start:test` and `test`; Playwright drives integration with one registered port per project; network is mocked at the boundary (bucket-locator mocks Cloudflare Access). Counted as an abstraction because it makes all apps run the same way.
13. **Delivery model: multi-page apps, bundles consumed by an external static site**, with iframe as the default embed and Rollup bundles. **Updated after your explanation: this is a first-principles choice, not a Firebase leftover, so it stays.** See "First principles (your statement)" below. Only the hosting and deploy mechanics need revisiting for Cloudflare. (`WC_APP_DEPLOYMENT`, `BUNDLE_DEPLOYMENT` and `DF_MPA_DEV_SEQUENCE`, which is mostly an empty outline.)
14. **Agent-provider adapter idea** (`HOW_TO_REFACTOR_FOR_MULTI_AGENT`): an OpenAI-compatible endpoint behind a provider config. Small, but a design you may want to reuse for the agent gateway.
15. **RBAC model:** users ↔ roles ↔ permissions, many-to-many, permissions named `resource:action`, optional role hierarchy (NIST/ANSI 359). The model is platform-neutral. What's Firebase-only is the delivery.

### B. Content that is Firebase-bound, or human-teaching how-to, and can go

Everything in `guides/firebase-teaching/`, `FIREBASE_*`, `FIRESTORE_RULES_MANAGEMENT`, `firebase-emulator-workflow`, `RBAC_SETUP` (custom-claims steps), `FUNCTIONS_PLACEMENT` (Cloud Functions ESM/deploy instructions, except the placement principle), the AsyncComputed-for-Firebase prose, "Firebase Patterns", "No Authentication Emulator", emulator and environment-detection rules, all npm version and install lines, `PERFORMANCE_PATTERNS` (the lazy/eager numbers quoted in `WHY`), `ANIMATION_GUIDE`, `MANUAL_TESTING`.

### C. Procedural and ticket-process material (human-DX)

`TICKET_SESSION_CHECKLIST` (248 lines), `TICKET_COMPLETION_CHECKLIST`, `0_/1_/2_` ticket guides, `AGENTS_HUMAN_GH_ISSUE`, `AGENT_WORKFLOW_PATTERNS`, `MULTI_AGENT_REVIEW`, `GLOSSARY` (2 terms), the tier system in `README`. These govern *how a session runs*. Probably a short rewritten `AGENTS.md`/`CLAUDE.md` replaces nearly all of them, keeping only the no-commit rule and the load-this-first context.

### D. Observed rot in what I read (examples; there will be more)

- `STANDARDS_STYLES` says no SPAs and 11ty only (see "First principles": the architecture is intentional, but the rule needs the plain-HTML alternative), and that the Firebase Auth Emulator is forbidden except for one teaching app, which is out of date.
- It refers to `.z_/WIP/FIREBASE_TEACHING_APP_ROADMAP.md` Ticket 14 for MD3 enforcement. That file is gitignored, so the guide points at something the branch doesn't hold.
- It says "all async Firebase operations should use AsyncComputed", which no code does; `STANDARDS_STYLES` also names `src/stores/exampleAsync.ts` as a reference implementation, which doesn't exist in the tracked tree. `npmish.html` does exist, at `apps/df-npm-info-app/dev/npmish.html`, so that app's `dev/` folder may hold the original Fagnani demo code. Check it before you rely on external sources for the replacement.
- `WC_SHARED_DEFAULTS` names `df-teaching-app` and `df-practice-widget` as "golden" references. Both are in the teaching set you are dropping, so the references need new targets (candidates: `df-bucket-locator`, and a component from the non-Firebase set).
- `TESTING_INTEGRATION.md` is the one guide updated recently (2026-10-07) and already lists `df-bucket-locator`.
- Docs contradict each other on what counts as the reference app (`df-npm-info-app` vs. `df-teaching-app` vs. `df-lit-starter`).

### E. Proposed way forward (for discussion)

Write one short, new set of standards documents, from scratch, in the repo's current voice, and keep the old guides only on the safety branch:

1. `ARCHITECTURE.md`: layers (items 1–3, 8), the trusted-server question (9), and the Cloudflare building blocks used (Workers, D1, R2, Access), with bucket-locator as the worked example.
2. `COMPONENT_STANDARDS.md`: items 2, 5, 6, 7.
3. `TYPES.md`: item 4, taken almost verbatim (best guide).
4. `AUTH_AND_ACCESS.md`: item 10 plus the RBAC model (15), once you've decided what the Cloudflare authorization model is.
5. `AGENT_RULES.md` (or `CLAUDE.md`): item 11, plus items 12 and 14 if you still want them.

I'd mine each from the existing text rather than from scratch where the existing text is good (`CANONICAL_TYPE_DEFINITIONS`, `WC_SHARED_DEFAULTS` §1–2, `MATERIAL_DESIGN_INITIALIZATION`'s first 110 lines).

---

## 0. Your value tiers, mapped to actual files (added 2026-12-01)

### High value

**Cloudflare auth, as consumed by bucket-locator**
- `services/workers/df-standard-pioneer-auth/`: the worker (Cloudflare Access session, `whoami`, `login`).
- `packages/ui-lit/src/df-standard-pioneer-auth-wrapper.ts` and its test in `src/__tests__/`.
- `packages/state/src/stores/cf-auth.store.ts` (196 lines, 0 Firebase imports) and `__tests__/cf-auth.store.test.ts`.
- `packages/types/src/cf-auth.types.ts`.
- `packages/state/src/utils/auth-guard.ts` (176 lines, 0 Firebase imports; worth confirming which auth path it serves).
- Design notes: `.z_/future/CLOUDFLARE_AUTH_WRAPPER_IMPLEMENTATION.md`, `.z_/1007a_TICKET_AUTH_IDENTITY_BOUNDARY.md`, `.z_/future/AUTHENTICATION_WRAPPER_ADDENDUM.md`, `.z_/future/DF_AUTH_REVISIONS.md`.

**Bucket locator app**
- `apps/df-bucket-locator/` (app, 16 files, with an integration spec).
- `services/workers/df-bucket-locator/` (worker, D1 migration, `deployment/production.json`, test).
- `packages/state/src/stores/bucket-locator.store.ts` (360 lines, 0 Firebase) and `utils/bucket-locator-backend-url.ts`.
- `packages/types/src/bucket-locator.types.ts`.
- `tools/deploy-scripts/` (the Cloudflare deploy scripts and tests). Root `package.json` scripts `validate:bucket-locator-profile` and `deploy:bucket-locator-workers`.
- `.z_/261005a_TICKET_APP_BUCKET.md`.
- Storybook story `df-bucket-locator.stories.ts`.

**Signals as state management, including the async work (Justin Fagnani)**
- Important finding: **no code in `packages/*/src`, `apps/*/src` or `extensions/*/src` imports `AsyncComputed` today.** The async approach survives as documentation plus one dependency, not as running code. The `npm-info` store now uses plain `computed`/`signal`.
- Where it survives:
  - `guides/STANDARDS_STYLES.md`, lines 90-140. It links Fagnani's article "Reactive State with Signals in Lit" and defines the "AsyncComputed Patterns" (factory functions exported from stores).
  - `guides/WHY.md` line 73, the tribute to Fagnani.
  - `.github/copilot-instructions.md` lines 171-276, with a code example and a list of pitfalls.
  - `guides/WC_SHARED_DEFAULTS.md` and `guides/CREATING_COMPLIANT_UI_COMPONENTS.md`.
  - `apps/df-npm-info-app/package.json`, the only place that declares `signal-polyfill` and `signal-utils`.
  - `.z_/future/refactor-teaching-apps-and-starter-template.md` line 216, which calls `df-npm-info-app` "the AsyncComputed author's reference implementation". That is no longer true of its code.
  - Docs elsewhere (`.z_/0421z_TICKET_WHITE_LIST.md`, `RAG_DOC_STANDARDS.md`) still prescribe AsyncComputed for Firestore.
- Signals in code: `@lit-labs/signals` is used by 18 packages and apps, mainly in `packages/state/src/stores/` (25 store files) and the Lit components.
- Decision for you: either restore a working AsyncComputed reference (a reworked `npm-info` store is the natural place) or accept that the pattern is documentation only. The existing text that says "all async Firebase operations should use AsyncComputed" needs to become "all async API operations" either way.

**Lit visual components and Storybook**
- `packages/ui-lit/src/` has about 29 non-Firebase components. Notable ones: dashboard family (`df-dashboard*`), `df-markdown-codemirror`, `df-yaml-nav`, `df-segmented-button`, `df-position-scale`, `df-routing-selector`, `df-environment-banner`, `df-fork-toggle`, `df-upload-link*`, `df-seed-data`, `df-work-request-preview`, `role-picker`, `user-admin-list`, `df-npm-info-widget`.
- `packages/ui-lit/src/material-design-init.ts` (the central MD3 registry) and `templates/md3-component-template.ts`.
- `apps/df-storybook/` has 37 story files. Stories for Firebase-backed components (`df-firestore-*`, `df-storage-demo`, `df-file-*`, `df-functions-demo`, `df-activity-types`, `df-goldilocks-visualizer`, `df-auth-signin`, `df-auth-wrapper`) go away or get rewritten with their components.
- Tooling that protects these: `tools/compliance/` (MD3 scanner) and `guides/STANDARDS_*`, `MATERIAL_DESIGN_INITIALIZATION`, `WC_*`.

**State/store layer: reusable once the Firebase calls are removed? Mostly yes.**
Of 25 stores plus helpers in `packages/state/src`:

| Class | Files |
|---|---|
| Already Firebase-free (keep as-is) | `bucket-locator`, `cf-auth`, `dashboard`, `elastic`, `fork`, `lit-starter`, `markdown-tokens`, `npm-info`, `position-scale`, `practice-widget`, `segmented-button`, `upload-link` stores; `auth-guard.ts`, `bucket-locator-backend-url.ts`, `gemini.service.ts` |
| Firebase-coupled, with a likely reusable signals shape (port by swapping the data layer) | `firestore-base.store` (237 lines, the generic base to replace with a fetch/D1 equivalent), `activity-log`, `activity-types`, `chat`, `todos`, `user-admin`, `storage` (626 lines), `agentic-chat` (908 lines) |
| Firebase-specific (retire) | `firebase-auth.store` (820 lines), `firebase-init.ts`, `init-firebase.ts`, `functions-demo`, `seed-data`, `goldilocks-*` (3) |

I did not open the Firebase-coupled stores, so how much is reusable is untested.

### May be of high value

**RBAC.** Concepts versus mechanism:
- Concept docs: `guides/ROLE_BASED_ACCESS_CONTROL_GUIDE.md` (141 lines) and `guides/RBAC_SETUP.md` (422 lines). The setup guide is mostly Firebase custom-claims mechanics.
- Firebase mechanism: `services/auth-functions/set-custom-claims.js`, `services/functions/src/callable/updateUserRole.ts` and `getUserList.ts`, plus the role rules in `firestore.rules`.
- Reusable UI and state: `apps/df-user-admin-app/`, `role-picker`, `user-admin-list`, `user-admin.store`.
- Cloudflare equivalent already exists in spirit: the `df-bucket-locator` deployment profile lists approved users, resolved via Cloudflare Access. That is a different model (an allow-list instead of claims), so the decision is which model you want generally.
- Suggested handling: keep both concept guides in a holding area until you decide; retire the Firebase mechanism.

### Doubtful (teaching, now retired)

Apps: `df-firebase-teaching-app` (57 files), `df-teaching-app` (11 files), `df-lit-starter` (46 files; "reference host app", and by your rule probably teaching), `df-goldilocks-host` (20 files) with the `goldilocks-*` stores and components, and `df-auth-trigd-func-tool`.

Docs: all of `guides/firebase-teaching/` (11 files), `apps/df-firebase-teaching-app/guides/` and its root docs (`GOOGLE_SIGNIN_*`, `PRODUCTION_READINESS`, `FIRESTORE_PATTERNS`, `MANUAL_TESTING_KNOWN_ISSUES`), and the 3 `firebase-export-*` dirs inside it. Also `.z_/WIP/FIREBASE_TEACHING_APP_ROADMAP.md`, `.z_/future/teaching-apps-investigation.md` and `refactor-teaching-apps-and-starter-template.md`. Before dropping the last, note that the `AsyncComputed` pointer above lives in it.

Components used only by teaching: `df-practice-widget`, `df-firestore-demo`, `df-storage-demo`, `df-functions-demo`, `df-seed-data` and their stories and stores.

Caution: the app starter template (`df-app-starter-template`) is not teaching, and `.z_/future/refactor-teaching-apps-and-starter-template.md` ties it to the teaching apps. Check that the starter doesn't depend on the teaching app before removing it.

---

## 1. Shape of the repo

887 tracked files. Most of the disk weight is untracked or ignored: `node_modules` 1.4G, `.turbo` 2.6G, `.z_/WIP` 1.3G, `tools/venv` 17M.

| Area | Tracked files | Role |
|---|---|---|
| `apps/` | 307 | 13 front-end apps |
| `packages/` | 226 | 8 shared libraries |
| `services/` | 45 | Firebase functions (2) and Cloudflare workers (2) |
| `extensions/` | 61 | VS Code extensions (markdown, yaml, dashboard) |
| `tools/` | 64 | Python and Node automation scripts |
| `guides/` | 58 | Human and agent documentation |
| `.z_/` | 94 | Ticket notes (`future/` tracked; `WIP/` and `historical/` ignored) |
| `agentic/` | 2 | Design essays on the agentic shift |

## 2. Apps (Firebase coupling = Firebase files / total files)

| App | Last commit | Firebase | Notes |
|---|---|---|---|
| df-firebase-teaching-app | 2026-05 | 51/57 | Teaching app named for Firebase. Has its own `functions/`, `storage.rules`, 3 `firebase-export-*` dirs, and a GitHub deploy workflow. Likely retire or rewrite. |
| df-app-starter-template | 2026-06 | 15/20 | Template for new apps. Fix this one first, or every new app inherits Firebase. |
| df-storybook | 2026-10 | 17/38 | Stories for the shared components, including Firebase ones. |
| df-goldilocks-host | 2026-02 | 14/20 | |
| df-user-admin-app | 2026-02 | 12/18 | Roles and RBAC. |
| df-activity-log | 2026-02 | 11/18 | Used by appwriter.com. |
| df-auth-trigd-func-tool | 2026-05 | 10/16 | Tool for testing auth-triggered functions. Dies with Firebase Auth triggers. |
| df-chat-app | 2026-02 | 9/20 | Used by appwriter.com. |
| df-agent-work-request | 2026-06 | 8/12 | Agent work-request UI, built on the Firebase `onAgenticMessage` trigger. |
| df-npm-info-app | 2025-12 | 2/15 | Nearly Firebase-free. |
| df-teaching-app, df-lit-starter | 2025-12 | 1/11, 1/46 | Nearly Firebase-free. |
| **df-bucket-locator** | 2026-10 | **0/16** | **Already Cloudflare-native (Workers + D1 + R2 + Access). Your reference implementation.** |

## 3. Packages

| Package | Firebase | Notes |
|---|---|---|
| `ui-lit` (69 files) | 33 | Shared Lit components. Mixed: `df-auth-wrapper`, `df-firestore-*`, `df-file-*` are Firebase. `df-standard-pioneer-auth-wrapper` is the Cloudflare equivalent. |
| `state` (49) | 27 | Signals stores. Firestore stores sit alongside `cf-auth.store.ts` (Cloudflare). |
| `types` (25) | 12 | Has both `cf-auth.types.ts` and Firebase types. |
| `firebase` (27) | 24 | Pure Firebase. It has committed build output (`.js`, `.d.ts`, `.map`) in `src/auth/`. |
| `firebase-emulator` (39) | 14 | Emulator seed data and port scripts. |
| `node-utils`, `config`, `guides` | low | Small and mostly neutral. |

The seam to preserve is already visible: `state` and `types` hold both a Firebase and a Cloudflare auth path. The components are meant to be presentation-only, so the swap could be done at the store layer.

## 4. Services (backend)

- `services/functions/`: Firebase Cloud Functions, 24 files.
  - Callables: `createTodoAdvanced`, `getUserList`, `updateUserRole`, `helloWorld`, `deleteAgenticConversation`, `reviewAgenticWorkRequestPreReqs`.
  - Triggers: `onAgenticMessage` (the AI gateway), `onTodoCreated`. Scheduled: `cleanupExpiredTodos`. HTTP: `todosExportAPI`.
  - Shared: `agenticGatewayChat.ts` and `agenticWorkRequestGit.ts`. These hold real business logic and are not Firebase-specific in intent.
- `services/auth-functions/`: auth-triggered functions and `set-custom-claims.js`.
- `services/workers/df-bucket-locator` and `df-standard-pioneer-auth`: **already Cloudflare** (wrangler, D1 migrations, tests).
- `tools/fetch-mcp-server`: another Cloudflare Worker, filed under tools.

## 5. Root-level Firebase config

`firebase.json` (hosting targets for 5 apps, emulator ports), `.firebaserc` (two projects: `melody-r2-d4` and `peg-2035`), `firestore.rules` (14K), `storage.rules` (7K). Also `SITES.yaml`, which maps sites to hosts (netlify, firebase, and others) and apps, so it effectively holds your deployment topology.

## 6. Documentation (the valuable part)

**Always-loaded, per CLAUDE.md:** `GLOSSARY`, `TICKET_SESSION_CHECKLIST`, `STANDARDS_STYLES`, `MATERIAL_DESIGN_INITIALIZATION`. Most of these are untouched since Oct 2025 except `STANDARDS_STYLES` (2026-06).

**Bot and agent documentation (keep and protect):**
- `guides/OPENCLAW-PLAYBOOK.md` (2,568 lines), `OPENCLAW_WORKFLOW.md`, `OPENCLAW_STUDY_EVENT_LOOP.md`. These are the OpenClaw material, recent (2026-05 and 06). The Playbook was written by another agent and is third-party in origin.
- `agentic/AgenticDesignStudy.md` and `_Intro_AGENTIC_SHIFT.md`. Your own thinking. The intro explicitly names "expected churn around systems positioned for future migration", which is this migration.
- Agent process guides: `AGENT_WORKFLOW_PATTERNS`, `MULTI_AGENT_REVIEW`, `HOW_TO_REFACTOR_FOR_MULTI_AGENT`, `AGENTS_HUMAN_GH_ISSUE`, `0_USER_BEFORE_CODING_AGENT`, `1_TICKET_BEFORE_LOADING`, `2_TICKET_AFTER_LOADING`, `CODING_AGENT_TIPS_ADDING_BASH_LAUNCH`.
- Entry points that steer agents: `.claude/CLAUDE.md`, `.github/copilot-instructions.md`, `.z_/README.md`. Both CLAUDE.md and copilot-instructions describe a Firebase-centric architecture.

**Firebase-specific docs (will go stale, but may hold design decisions worth keeping):**
`FIREBASE_ENVIRONMENT_SWITCHING`, `FIREBASE_PATTERNS`, `FIRESTORE_RULES_MANAGEMENT`, `firebase-emulator-workflow`, `FUNCTIONS_PLACEMENT`, `WHEN_TO_USE_FUNCTIONS_VS`, `RBAC_SETUP`, `ROLE_BASED_ACCESS_CONTROL_GUIDE`, the 11 files in `guides/firebase-teaching/`, and `packages/state/GOOGLE_AUTH_SETUP.md`. About 36 guide files mention Firebase. RBAC is conceptual and probably survives in some form.

**Platform-neutral docs (likely survive as-is):** `STANDARDS_*`, `MATERIAL_DESIGN_INITIALIZATION`, `CREATING_COMPLIANT_UI_COMPONENTS`, `WC_*`, `TESTING_*`, `BUNDLE_*`, `CANONICAL_TYPE_DEFINITIONS`, `ANIMATION_GUIDE`, `WHY`, `GLOSSARY`. These are the "standards" layer.

**Ticket archive `.z_/`:**
- `future/` (tracked, 21M): about 60 tickets. Several are Cloudflare-relevant already (`CLOUDFLARE_AUTH_WRAPPER_IMPLEMENTATION`, `1007a_TICKET_AUTH_IDENTITY_BOUNDARY`, `261005a_TICKET_APP_BUCKET`). About 10 are Firebase emulator refactors that become moot.
- `WIP/` and `historical/` are **gitignored**, so they exist only on this disk and are not backed up by git. `WIP` is 1.3G.

## 7. Extensions and tools

- **Extensions** (VS Code): `df-markdown-tools`, `df-yaml-tools`, `df-dashboard` and their UI packages. Essentially Firebase-free. They ship a committed built bundle (`media/ui/assets/index.js`). Keep or defer.
- **Tools**: `compliance` (MD3 scanner, wired to husky and CI), `deploy-scripts` (bucket-locator Cloudflare deploy), `fetch-mcp-server` (Worker), `elastic-loader`, `daily-pub`, `meeting-summary`, `zoom_meeting_downloader` (your most recent commit), `manage-content-links.mjs`. Mostly independent of Firebase.

## 8. Cruft candidates (low risk to discard, none touched yet)

- Root: `firebase-debug.log` (1.7M), `firestore-debug.log` (580K), `debug-storybook.log`, `ui-debug.log`, `download_log.txt`, `history.txt`, `COMPLIANCE_REPORT.md`, 3 `firebase-export-*` dirs, `test-results/`, `.pnpm-store/`.
- `tools/venv/` and `tools/zoom_meeting_downloader/venv/`: committed or local Python venvs. `tools/__pycache__/`.
- `tools/fetch-mcp-server/.wrangler/`: tracked wrangler temp output, including a `.sqlite-wal` file. Should be untracked.
- `packages/firebase/src/**/*.js|.d.ts|.map`: build output committed into `src/`.
- Per-app `firestore-debug.log`, `emulator-data/`, `dist/`, `.turbo/`, `tsconfig.tsbuildinfo` (all ignored, only taking disk).
- `.z_/future/*` file named `0614a_TICKET_WORK_REQUEST_VIEWER copy.md` (a stray duplicate).
- `.claude/worktrees/` and `.idea/`: tooling state.

## 9. Things to look at before any deletion

1. **Secrets on disk.** Ignored but present: `.env.deploy` (root and `apps/df-app-starter-template/`), per-app `.env.development` and `.env.production`. The `AIza...`-style pattern appears in the tracked file `apps/df-chat-app/src/config/firebase.config.ts`. Firebase web keys are public by design, but check it. Also review `history.txt` (a shell history dump) and `GOOGLE_SIGNIN_*` docs for pasted values before the repo is shared.
2. **Live production dependency.** `SITES.yaml` shows appwriter.com (listed as "primary revenue builder") uses `df-chat-app`, `df-activity-log`, `df-app-starter-template`, and `df-user-admin-app`. Those are the apps with real Firebase coupling. The migration order should follow revenue, not tidiness.
3. **Data, not just code.** Firestore collections, Storage objects, and Auth users (with custom claims) in `melody-r2-d4` and `peg-2035` need an export plan. The rules files are the only checked-in record of the access model, so port the intent from `firestore.rules` and `storage.rules` before retiring them.
4. **The AI gateway.** `onAgenticMessage` and its shared helpers are the heart of agent-work-request and Chatty Cathy. A Firestore trigger has no direct Workers equivalent, so it needs a design (Durable Objects or Queues).
5. **Untracked `.z_/WIP` (1.3G)** has no git history. Copy it somewhere before any cleanup session.

## 10. Suggested triage buckets

| Bucket | Contents |
|---|---|
| **Keep as-is** | `agentic/`, OpenClaw guides, agent process guides, standards and MD3 guides, `ui-lit` presentational components, extensions, `df-bucket-locator` and the two workers |
| **Port** | `state` and `types` (Firestore stores become API-client stores), `df-auth-wrapper` toward the pioneer-auth wrapper, `services/functions` logic, RBAC concepts, starter template, the 4 appwriter apps |
| **Rewrite docs** | `CLAUDE.md`, `copilot-instructions.md`, README, `FUNCTIONS_PLACEMENT`, `WHEN_TO_USE_FUNCTIONS_VS`, and the rest of the Firebase doc set |
| **Retire after migration** | `packages/firebase`, `packages/firebase-emulator`, `services/auth-functions`, `df-firebase-teaching-app`, `df-auth-trigd-func-tool`, `firebase.json`, `.firebaserc`, `*.rules`, the Firebase workflow, the `firebase-*` future tickets |
| **Delete now** | Section 8 cruft, after checking section 9 |
