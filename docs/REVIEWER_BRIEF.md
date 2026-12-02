# Reviewer brief

For a platformOS engineer reviewing this repo. Read this before `CLAUDE.md`.

## What this is

Desks Near Me — a workspace listing marketplace (guest / host / admin). It is being **rebuilt
module-first** on platformOS, on top of the official `pos-modules`, rather than migrated from the
old MarketplaceKit app.

Review the branch **`modular`**, not `main`. GitHub still defaults to `main`, which is the
pre-pivot app as of 2026-10-19 and is 8 commits behind — landing there gives you the wrong
picture entirely.

## State: foundation only

The project has been dormant since **the end of August 2026**, about three months. Git history
hides this, because `git init` only ran at the pivot — the real timeline is:

- **to 2026-08-29** — the original app built and iterated on. None of it is in git history; it
  arrives as a single squashed commit, `4f6bf05`.
- **2026-10-19, 08:21–10:25** — one session: initialize the repo, install the modules, clear the
  old 9,847-line `app/` (`78a8d56`), build role-aware signup, write up a `pos-module-core` bug.
  Deployed at 09:51.
- **2026-10-28** — one commit adding editor and MCP tooling config. No product change.

So what follows is a single morning's module installation, not a partial build left mid-flight.
Measured against the ten-step order at the end of `MODULARIZATION_PLAN.md`, steps 0, 1, 3, 8 and
part of 4 are done; steps 2, 5, 6, 7, 9 and 10 have not started. What exists today:

| Area | Status |
| :--- | :--- |
| Modules installed | `core`, `common-styling`, `user`, `captchas`, `captchas_recaptcha`, `tests` |
| Pages | homepage, `/signup`, `POST /signup` handler |
| Layouts | `application`, `mailer` |
| Module overrides | 2 files (`core` validation translation, `user` role permissions) |
| Migrations | 1 (`setup_user_default_role`) |
| Carried over unchanged | `app/assets` (CSS design system, JS, fonts, images), `app/translations` |
| Not yet rebuilt | listings, photos, geo search, messaging, favorites, profiles, admin |

## Two instances — don't confuse them

| Instance | What it runs | Use it for |
| :--- | :--- | :--- |
| **Legacy** | `main` @ `4f6bf05` — the full pre-module app: 55 pages, 76 GraphQL files, 9 schemas | Clicking through the actual product. This is the working site and the design reference. |
| **Modular** | the `modular` branch — the module foundation | Seeing how far the rebuild has got: homepage scaffold, signup, module auth pages |

Ask JJ for both URLs and a login; neither is in the repo.

The modular instance is **not a demo.** Its homepage is an auth-state debug scaffold, and the
layout was carried over from the old app while the pages it links to were deleted, so 11 of its
15 nav and footer links 404. Working paths are `/`, `/signup`, `/sessions/new`, `/users/new` and
`/passwords/reset`. That is expected at this stage, not a defect to report.

It is also **two commits behind this branch.** The deploy went out at 09:51 on 2026-10-19; the
two captcha commits landed at 10:21 and 10:25, so the captcha wiring you can read on `modular`
has never actually run on an instance — `c0f6916` says as much in its own message.

> **`CLAUDE.md` is stale.** It was last edited on 2026-08-05, before the modular pivot, and
> still describes the old structure (`app/schema/*.yml`, `app/graphql/**`,
> listings/messages/profiles pages). None of that exists on this branch. It is useful only as a
> description of the *product* and of where the rebuild is heading.
> `MODULARIZATION_PLAN.md` is the current source of truth.

## Linting

This code was written before the project had any platformOS tooling wired up. `.mcp.json` — the
supervisor, pos-cli, and the Liquid and GraphQL reference servers — landed on 2026-10-28, nine
days after the build, and nothing has been written here since. So none of it went through
validate-before-write, and `pos-cli check run` was first run against it on 2026-12-02. Expect
convention drift rather than checked code.

It now reports **0 errors across 432 files**, with 21 warnings, all expected:

- **15 × `MissingPage`** — the nav and footer links whose pages the rebuild has not restored.
  Same root cause as the dead links above.
- **6 × `DeprecatedGraphQLField`** — inside the vendored `core`, `user` and `captchas_recaptcha`
  modules, not our code.

The one error it did find is fixed in `9705f4a`: `{% render 'modules/common-styling/init' %}` was
omitting the `reset` argument the partial documents as required. Nil is falsy, so the reset
stylesheet was already being skipped, which is what we want — but the argument now says so.

## What a review is most useful on

In priority order. The first three are the decisions that shape everything still to be built, so
they are worth more scrutiny than the ~6 files of app code.

1. **Custom profile fields: side table vs. overriding the module profile.**
   `MODULARIZATION_PLAN.md` §2 concludes that `PROFILE_MODULE` is a dead extension point in
   `user` 5.3.2 — the `*_proxy` files ship but nothing in the monorepo calls them, so custom
   profile fields cannot be added by configuration. The plan chooses a `near_me_profile` side
   table keyed by `user_id` over a six-file override of the module profile.
   **Is the dead-extension-point reading correct, and is the side table the right call?**

2. **Authorization: keep front-matter policies, rewrite their bodies to `can_do`.**
   §3 keeps POS `authorization_policies` in page front-matter and rewrites the policy files to
   call `modules/user/helpers/can_do`, rather than converting every protected page to in-body
   `can_do_or_redirect` includes. **Any reason this mixes badly with the module's RBAC model?**

3. **Email verification.** The module's verify endpoint is a GET that writes. The old app
   deliberately used a two-step POST. Adopt the module flow as shipped, or keep ours and leave
   `USER_EMAIL_VERIFICATION_ENABLED` off?

4. **Module usage in the code that exists.** Signup is app-owned and role-aware because the
   module's `POST /users` ignores a submitted role and falls back to `USER_DEFAULT_ROLE`. Is the
   wrapper the right shape, or is there a supported way to pass a role?

5. **Slug collisions.** Risk R2 in the plan: unknown whether module registration URLs under
   `users/` will route against our pages. Still unresolved.

6. **Upstream bug.** `docs/upstream/core-too-short-message.md` documents a
   `pos-module-core` validation-message bug found during this work. If it is real, it would be
   good to get it routed internally.

The plan's own open questions are listed at the end of `MODULARIZATION_PLAN.md`.

## Deliberate — please don't file these

- **No bookings, reservations or payments.** Out of scope by product guardrail; `payments` /
  `payments_stripe` declined for that reason.
- **No blog, no programmatic SEO pages.** Dropped from the legacy app on purpose.
- **`chat` module declined this pass.** Messaging will be our own module. Reasoning in §1.6 —
  the module has no `listing_id` on its conversation schema, and no archiving or message
  reporting, both of which we ship.
- **Design is out of scope.** The visual design was taken from Gyongy's design files, so it is
  not up for review — only how it is implemented. `app/assets/styles/app.css` is the product's
  visual identity (brick-red brand, Archivo); it is not the `pos-` system, it coexists with
  `common-styling` by prefix and load order, and the `common-styling` reset is deliberately
  **not** adopted.
- **Price is always visible.** Every listing shows per-period pricing. There is no
  "contact host for price" state, by design.
- **`NestedGraphQLQuery` lint warnings are intentional** where they remain — POS has no bulk
  mutations.

## Running it

- **Read-only:** ask JJ for both instance URLs and a login.
- **To deploy:** please use your own instance rather than staging; `pos-cli sync` from two
  machines against one instance overwrites. Add yourself in the Partner Portal and
  `pos-cli env add` for your own token.
- Constants are **not** in the repo and a fresh instance needs them set in the Partner Portal, or
  signup and maps break: `geoapify_api_key`, `geoapify_map_key`, `recaptcha_site_key`,
  `recaptcha_secret_key`. Note the reCAPTCHA key is **v2 checkbox** — it cannot be rendered
  invisible, and a wrong assumption there looks healthy in the DOM.
- Node is pinned to **node@22** for `pos-cli` compatibility.
