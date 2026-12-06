# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Hybrid Rails 8.1 template combining a standard Rails app (controllers/views) with a Grape-based JSON API mounted at `/api/v1`. PostgreSQL 16, Redis 7 (Sidekiq, ActionCable and production `Rails.cache`), Tailwind CSS v4, Turbo/Stimulus, Kamal. Authentication is Devise with JWT for the API surface (`devise-jwt`, JTI revocation strategy on `User`). Ruby 3.4.13 via rvm (3.4.0–3.4.12 have CVE-2026-132825), gemset in `.ruby-gemset`; in a non-interactive shell run `source ~/.rvm/scripts/rvm` first.

## Where conventions live

- **Nested `CLAUDE.md`** (auto-load when you read a file in that directory; read one explicitly when your work affects that layer without opening a file there): `app/views/` (partials, nav, buttons, forms, tables, page widths, dialogs), `spec/` (RSpec style, jobs, system specs, Bullet), `db/` (migrations).
- **Skills:** `rails-idioms` (Ruby / Rails / Grape idioms) and `js-idioms` (Stimulus conventions, base-controller helpers, SweetAlert2, toasts, vendored JS / CSS). A new base-controller helper is documented in `js-idioms`, not here.
- **Commands** (read-only audits, findings only): `/audit-rails8`, `/audit-js`, `/audit-consistency`, each taking no argument (branch diff), a path, or `full`. They share `.claude/audit-common.md`; declined findings go in `.claude/audit-ignore.md`.
- **Agents:** `rails-explorer` (read-only codebase research) and `rspec-runner` (runs specs, reports only failures).

## Common Commands

**Development**
- `bin/setup` — install gems, prepare DB, start dev server (Procfile.dev runs `rails server`, `tailwindcss:watch` and a Sidekiq worker)
- `bin/setup --skip-server` — same as above without launching the server
- `bin/dev` — start the dev server (wraps `rails server`)
- `bin/rails setup:rename_app` — rename the app module/DB/cable prefixes everywhere (file list: `RENAME_APP_FILES` in `lib/tasks/setup/rename_app.rake`)
- `bin/rails setup:copy_env` — copy `.env.*.template` → `.env.*` (run by `bin/setup`; deliberately has no `:environment` dependency, because booting requires `DEVISE_JWT_SECRET_KEY` from the file it creates)

**Tests (RSpec — no fixtures, FactoryBot only)**
- `bundle exec rspec` — full suite
- `bundle exec rspec spec/path/to/file_spec.rb` — single file
- `bundle exec rspec spec/path/to/file_spec.rb:42` — single example by line
- `bundle exec rspec --only-failures` — rerun failures (status in `spec/examples.txt`; order is random, reproduce with `--seed`)
- `app/assets/builds/` is not committed. The layout needs the compiled stylesheet, so on a fresh clone run `bin/rails test:prepare` (or `tailwindcss:build`, or keep `bin/dev` running) before specs — otherwise they fail with `Propshaft::MissingAssetError`, or layout specs run against stale CSS.

**Lint / security / CI**
- `bin/ci` — full CI pipeline locally (setup → rubocop → bundler-audit → importmap audit → brakeman → rspec → seeds replant). Definition in `config/ci.rb`.
- `bin/rubocop` — linter (uses `rubocop-rails-suite`; cache at `tmp/rubocop`)
- `bin/brakeman --no-pager` — static security analysis
- `bin/bundler-audit` — gem CVE scan
- `bin/importmap audit` — JS dependency audit

**Scaffolding API endpoints**
- `rails generate grape_resource <Name> field:type ...` — generates resource, entity, spec; auto-mounts into `app/api/v1/api.rb` and registers entity in `app/api/api_root.rb` Swagger models. Optionally also runs `rails g model`.

## Architecture

**Dual app surface**
- Web (Rails): `app/controllers/`, `app/views/`, root `home#index`. `ApplicationController` requires auth for everything via `before_action :authenticate_user!`; the Devise sanitizer permits `first_name`/`last_name` (sign-up and account update) and `time_zone` (account update).
- API (Grape): mounted at `/` via `mount ApiRoot => "/"` in `config/routes.rb`. `ApiRoot` (`app/api/api_root.rb`) mounts `V1::Api` (which sets `version "v1", using: :path`, `format :json`, `prefix :api`, so endpoints live under `/api/v1/...`) and configures Swagger docs at `/swagger_doc`. Swagger UI is mounted at `/swagger` in development only.

**Error handling (two handlers, one per surface)**
- API: `ApiErrorHandler` (`app/api/api_error_handler.rb`) is `include`d into `ApiRoot` and uses Grape's `rescue_from` to map `ActiveRecord::RecordNotFound/RecordInvalid`, `Grape::Exceptions::ValidationErrors`, JWT errors, and a catch-all to JSON error bodies. All new Grape resources inherit this automatically through the mount hierarchy — don't re-implement rescue logic per resource.
- Web: `ErrorHandler` (`app/controllers/concerns/error_handler.rb`, included in `ApplicationController`) turns `RecordNotFound` / `RecordInvalid` / `ParameterMissing` into an error toast (Turbo Stream), a redirect back with an alert (HTML, so an unknown id redirects instead of 404ing) or JSON; `ErrorMessages.not_found` names the model instead of showing the SQL.

**API auth**
- `ApiAuthHelpers` (`app/helpers/api_auth_helpers.rb`) is registered via `helpers ApiAuthHelpers` in `V1::Api`. `current_user` decodes the `Authorization: Bearer <jwt>` header using `Warden::JWTAuth::UserDecoder`; `authenticate_user!` calls `error!("401 Unauthorized", 401)` when missing. Login/register in `V1::Resources::Auth` uses `env["warden"].set_user(user, store: false)` then reads `request.env["warden-jwt_auth.token"]` — this is the pattern for issuing JWTs without creating a session.
- `User` includes `Devise::JWT::RevocationStrategies::JTIMatcher` (self-referential — the `jti` column on the users table tracks revocation).

**Pagination**
- `ApiAuthHelpers#paginated_response(collection, entity)` wraps Pagy. Returns `{ <plural model name> => [...], pagy: {...} }`. Use this in every index action rather than rolling your own. Web controllers get `Pagy::Method` from `ApplicationController` and render `shared/partials/_pagy_nav`.

**Admin-gated mounts**
- `/sidekiq` and `/pghero` are wrapped in `authenticate :user, ->(user) { user.admin? }`. `User#role` is an enum `{ user: 0, admin: 1 }` with `validate: true`.

**Profile, themes, time zone**
- **Profile** (`devise/registrations/edit`): name, email, password, theme and time zone. `User#time_zone` (default UTC, validated against `ActiveSupport::TimeZone`) wraps every signed-in web request in `Time.use_zone` (`ApplicationController#use_user_time_zone`), so use `Time.current`, never `Time.now`.
- **Themes:** `User#theme` (`light`, or the dark palettes `slate`/`zinc`/`neutral`/`stone`) goes on `<html data-theme>`, picked on the Profile page (`base--theme`, `PATCH /users/theme`); `application.js` carries it over Turbo page swaps. A dark palette swaps the `--bg-*` tokens and remaps `--color-gray-*` to its scale, and `dark:` applies under any non-light palette, so every colour class needs its `dark:` pair; prefer the tokens (`bg-(--bg-surface)`, `border-(--ui-border)`) over `bg-white`. The accent is slate on every palette; only the logo is indigo.

**Frontend**
- Tailwind CSS v4 (`app/assets/tailwind/application.css` imports the component files: `theme.css`, `inputs.css`, `buttons.css`, `tables.css`, `icons.css`, `pagy.css`, `sweetalert.css`, `fonts.css`): a base-layer rule restores the v3 `gray-200` default border colour (`gray-700` on dark palettes), so a bare `border` is light grey.
- Icons are rails_icons (Lucide, SVGs in `app/assets/svg/icons/lucide/`); the font is Geist (vendored in `app/assets/fonts/`).
- **Header:** sticky (`z-30`), menus are `<details name="nav-menu">` closed by `base--nav-dropdown`; links come from `nav_link` / `nav_menus` / `admin_tool_links` (`ApplicationHelper`). Custom flash types `:success, :error, :warning, :info` (plus `:notice` / `:alert`) render as **toasts** in the layout's `#toasts` (`fixed top-16 z-20`, under the header and its menus). Don't add per-menu z-indexes.
- **Generic Stimulus controllers** in `controllers/base/`, not yet used by a page: `list-filter`, `auto-submit`, `disable-on-submit` / `clear-on-submit` / `submit-on-enter`, `poll`, `job-event`. Keep them. `confirm` (SweetAlert2 confirm before a form submits) is used by the Profile's Delete Account.
- Third-party JS is vendored in `vendor/javascript/` (SweetAlert2), nothing loads from a CDN.

**Background jobs**
- Sidekiq with queues `%w[critical default mailers maintenance]`, concurrency via `SIDEKIQ_CONCURRENCY` (default 5). Redis URL from `REDIS_SIDEKIQ_URL` (default `redis://localhost:6379/1`).
- `sidekiq-scheduler` config in `config/scheduler/<env>.yml`. Scheduled jobs live in `app/sidekiq/` (e.g. `pg/capture_query_stats_job.rb` for PgHero).
- Active Job is routed to Sidekiq (`config.active_job.queue_adapter = :sidekiq` in `config/application.rb`), overridden to `:test` in `config/environments/test.rb`; `deliver_later` mail goes to the `mailers` queue. Queues for `app/sidekiq/` jobs come from their `sidekiq_options`, not the scheduler YAML.
- **No Solid gems** (solid_queue/cache/cable, `bin/jobs` and their extra production databases were removed on purpose); don't add them back. Production `Rails.cache` (db 0) and ActionCable (db 2, dev too; test uses `:test`) run on the same Redis as Sidekiq (db 1); Kamal sets the URLs in `config/deploy.yml` and runs Sidekiq as the `job` role with a `redis` accessory.
- **Jobs talking to open pages:** `JobNotifier` (`app/lib/`): `toast(user, …)` appends `shared/_toast` to `#toasts` (the layout subscribes to `[current_user, :jobs]`), `event(user, name:)` fires a document `job:event`, `replace(user, target:, partial:, locals:)` swaps one element, and `refresh(user, scope:)` reloads pages that `turbo_stream_from current_user, :<scope>`. A job enqueued with `set(silent: true)` runs with its toasts muted (`SilentJobMiddleware`, `config/initializers/sidekiq.rb`). A web action that starts a job answers with `ApplicationController#enqueued_response` so the page keeps its subscription. After changing `cable.yml`, restart `bin/dev` and Sidekiq.
- Development mail is delivered to Letter Opener Web at `/letter_opener`.

**Content Security Policy**
- Enforced in `config/initializers/content_security_policy.rb` (`script-src 'self'` + nonce). The nonce is stored in the session so it is present on a visitor's first request and stable across sign-in. The Grape API never persists the session: `ApiRoot::SkipSession` (added with `use`, so it runs before Grape's formatter/versioner) sets the Rack session `skip` option, so no API response carries a session cookie. Third-party scripts need their host added to `script-src`.

**Test setup**
- `spec/rails_helper.rb` auto-requires everything in `spec/support/**/*.rb`. That directory wires up FactoryBot, Shoulda Matchers, Bullet, SimpleCov, Capybara, and `Sidekiq::Job.clear_all` before each example. Don't redeclare these per-spec.
- Request specs get both helper sets: Devise's `sign_in user` (session, for web routes) and `HelpersConfig` (`spec/support/helpers_config.rb`) for the API: `api_sign_in(user)` returns a JWT, `authenticate_request(user)` returns the `Authorization` header, plus `response_body`.
- System specs run on `rack_test`; tag one `:js` to run it in headless Chrome (`spec/support/capybara.rb`, helpers in `SystemSpecHelpers`), and `:js` + `:mobile` at 390×844. `spec/support/capybara_chrome_reset_fix.rb` works around Capybara 3.40.0's per-example reset, which Chrome 158 rejects (teamcapybara/capybara#2865); it stops applying past 3.40.0, so delete it once `Gemfile.lock` moves on (`spec/system/capybara_reset_spec.rb` guards it). See `spec/CLAUDE.md`.
- Spec tree mirrors source: `spec/api/v1/...`, `spec/requests/`, `spec/system/`, `spec/sidekiq/pg/...`, `spec/models/`, `spec/helpers/`, `spec/lib/`, `spec/views/`.

## Conventions

- `.rubocop.yml` inherits from `rubocop-rails-suite` and targets Ruby 3.4 (line length 133, no hash value shorthand — write `{ foo: foo }`). Use hash enums (`{ user: 0, admin: 1 }`) so reordering values can't change stored integers.
- Frozen string literals at the top of every `.rb` file (see existing files).
- When adding a new API endpoint, prefer the `grape_resource` generator over hand-writing files — it keeps the mount list and Swagger models registry consistent.
- New Grape entities go in `app/api/v1/entities/` and must be added to `ApiRoot`'s `models:` array to appear in Swagger (the generator does this automatically).
