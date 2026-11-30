# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.6.10] - 2026-11-30

### Changed

- The release workflow builds with read-only permissions and publishes from a separate job.

### Fixed

- **`make_node Cache_Cozy_Tick <name> 0` is refused, naming the value.** A 0-second interval was accepted, and then every warm job was dropped as stale, so the warmer never ran.
- Four comments now match the code: the `INTERVAL_SECONDS` docblock, `handle_job()`'s docblock, the drop-in's list of the state it keeps, and `uninstall.php`'s header, which named the wrong plugin.

## [0.6.9] - 2026-11-12

### Changed

- **AGENTS.md names every substrate API the floor check holds.** Documentation only; nothing the plugin ships changes.

## [0.6.8] - 2026-11-06

### Changed

- `tests/run-coverage.sh` runs under PCOV, through `scripts/lib/coverage-php.sh`. No runtime change.

### Fixed

- The release zip no longer carries `build-release.sh`, which a site served over HTTP.

## [0.6.7] - 2026-11-05

### Changed

- Every test suite fails a risky test and gives each test a 10-second budget, with no flags. No runtime change.

## [0.6.6] - 2026-11-03

### Changed

- **The plugin description says its negative outright**, in the plugin file and the drop-in alike.

## [0.6.5] - 2026-11-03

### Changed

- The hooks now run the shared private-data gate, `scripts/lint-private-data.py`, because `scripts/pre-push.local` sets `PRIVATE_DATA_GATE=1`: `pre-commit` holds the staged diff's added lines and new paths, `commit-msg` the message, and `pre-push` each pushed commit's message, added lines and new paths, each ref's names and each annotated tag's message to the private pattern list.

## [0.6.4] - 2026-10-19

### Changed
- **Plain English throughout**, and the version bump moves the drop-in's header through the shared `DROP_IN` setting in place of its own `bump_extra`.
- **`scripts/pre-push` is newspack-nodes' shared hook**, vendored by `sync-shared-scripts.sh`. This plugin's `scripts/pre-push.local` holds only its container constants. `lint:shell` and lint-staged check it too.
- **`pre-push` checks this plugin's substrate floor.** The shared hook runs `scripts/check-substrate-floor.sh` on every push, after `lint-docs.sh`, so a `version_at_least()` floor below an API the plugin calls fails the push. The vendored `test-*.sh` copies are gone; those self-tests run in newspack-nodes alone.

## [0.6.3] - 2026-09-26

### Fixed

- **Clearing the loopback credential no longer lets a stale cache hide the next one.** `Cache_Cozy::store_auth( '' )` deleted the `newspack_cache_cozy_auth` row, and an absent row lands in WordPress's `notoptions`; a long-running worker holding that list writes it back to a shared object cache on its next miss, hiding a credential stored after the clear until the entry expires. Clearing now stores `''`, non-autoloaded as the credential itself is, which `auth_header()` reads as no credential. `bin/unschedule-cache-cozy.sh` clears that row and the loopback secret's the same way instead of deleting them, and an empty secret is re-minted on the next warm; uninstall still deletes both.
- **A newly stored or rotated loopback credential, and a replaced secret, reach the next warm without a worker restart.** The job worker kept its cached copy of `newspack_cache_cozy_auth` and `newspack_cache_cozy_secret`, including a cached absence, until it recycled. `run_tick()` now drops the worker's cached copy of every option once, before it reads the lock, the credential or the secret. With an external object cache that flushes only the runtime copy through `wp_cache_flush_runtime()` and evicts nothing shared; a drop-in that does not support `flush_runtime` gets core's `_doing_it_wrong` notice and no refresh. Without one it flushes the `options` group alone. `warm_url()` and `auth_header()` read through the cache, so a caller outside the tick pays no flush, and the `?cache_cozy_warm=` request path costs no cache churn.

## [0.6.2] - 2026-09-14

### Removed

- **The autosaves trim is gone.** `trim_autosave_fields()`, its `rest_request_before_callbacks` hook and `AUTOSAVE_FIELDS` asked the block editor's autosaves preload for raw content so `WP_REST_Revisions_Controller` rendered none of it — a block-editor fix that touched WordPress core and had nothing to do with warming a cache, which is why the README had to warn readers they might meet it in a stack trace. The code and its reasoning are kept in dndocker's `docs/notes/autosaves-trim.md` for a home whose subject is the editor. No shim: a site that relied on it pays the editor's own preload render again.

## [0.6.1] - 2026-08-31

### Fixed

- **The drop-in's own header moves with the plugin.** `01-newspack-cache-cozy.php` ships as its own release asset and a site can hold a copy that came from anywhere, so a header frozen at `0.1.0` while the plugin reached `0.6.0` left nobody able to tell which one they had. `scripts/bump-version.sh` rewrites it through the shared flow's `bump_extra` hook and prints it back, and a test fails if the two ever disagree — a hand-edit that goes around the script is exactly how it drifted the first time.

## [0.6.0] - 2026-08-31

### Added

- **The autosaves endpoint is asked for raw content, so it renders none.** `WP_REST_Revisions_Controller::prepare_item_for_response()` applies `the_content` per item, gated on `content.rendered` being among the requested fields — and the block editor reads `content.raw`. On a post with eleven autosaves that render cost 2.3s apiece INSIDE the page response, because `edit-form-blocks.php` preloads `{type}/{id}/autosaves?context=edit` through `rest_do_request()`: **25.8s of a 41s editor load**, spent building markup nothing reads. `Cache_Cozy::trim_autosave_fields()` names the fields the editor actually consumes on the REQUEST rather than on the preload PATH — the path is the key `@wordpress/api-fetch`'s preloading middleware matches on, so `_fields` there would miss the cache and re-fetch over HTTP, moving the cost off the page instead of removing it. An explicit `_fields` still wins.

### Fixed

- **`CacheCozyTest` is marked medium.** 84 tests in 0.35s even beside two other suites, so nothing in it is slow: what exceeded the 1s small-test limit was the first test paying the process's warm-up while the pre-push gate ran a coverage pass beside it, which reports as a risky test whose assertion never ran.

## [0.5.0] - 2026-08-10

### Changed

- **`handle_job()` takes `( string $id, array $parameters )`**, matching the
  substrate's flipped contract, and `Cache_Cozy_Tick_Node::fire()` names each
  warm job after the path it warms. Without an id every warm logged as a bare
  `/jobs/cache_cozy` and the jobstats key collapsed across paths.

## [0.4.8] - 2026-08-10

### Added

- **The dead-code phpstan layer**, which four of the six plugins already ran.
  It needs the substrate really loaded rather than merely scanned, so
  `.phpstan/load-substrate.php` mirrors the event-logger-nodes bootstrap. Every
  finding was a dynamically dispatched entry point — the Node contract, the
  WordPress object-cache drop-in, and `Cache_Cozy::store_auth`, which
  `bin/schedule-cache-cozy.sh` invokes via `wp eval` and which is now tagged
  `@api`.

### Changed

- **Dependencies updated within range** — phpstan 2.2.8, vipwpcs 3.1.0, wpcs
  3.4.1, phpunit 10.5.64, php_codesniffer 3.13.6.
- Plugin header now carries the same fields, in the same order, as its siblings.

## [0.4.7] - 2026-08-09

### Changed

- Generic types in docblocks carry no space after the comma, matching the other
  plugins. cache-cozy was not in the original sweep, so syncing the rule
  surfaced real spaced types here; the mu-plugin also takes the canonical method
  order the gate wanted once it was staged.

- Shared tooling synced from newspack-nodes: `collapse_generics` no longer
  rewrites prose whose angle brackets balance, nor lets an unbalanced `<` hide a
  real generic from the gate.

- **Blank-line runs are collapsed on commit.** `scripts/fix-blank-lines.php`
  joins the shared tooling and runs in `lint-staged` after the comment gate. It
  is token-aware: heredoc and string bodies keep their blank lines.

## [0.4.6] - 2026-08-06

### Changed

- **The shared comment gate is now `scripts/lint-comments.{php,mjs}`** (was
  `lint-comment-length`), because the PHP half no longer checks only length: at
  class-body level the only comment allowed is a docblock immediately preceding
  its declaration. Section headers, `//` notes where a docblock belongs, and
  docblocks whose method was deleted are all rejected. Comments inside a
  class-level initializer annotate their entry and stay exempt. Existing
  violations in this plugin are cleaned up here; no behavior changes.

## [0.4.5] - 2026-08-04

### Changed

- The newspaper-order method gate (`reorder-node-methods --check`) runs in
  lint-staged, matching the substrate. Tooling only; no runtime change.

### Fixed

- Dropped the vendored `test-reorder-node-methods.sh`. This plugin has no
  `src/`, so it never received the `reorder-node-methods.js` twin that most of
  that suite shells out to — the tests could only fail, and nothing ran them.
  `sync-shared-scripts.sh` skips the test wherever it already skips the twin.

## [0.4.4] - 2026-07-31

### Changed

- **`lint-docs.sh` is a shared pre-push gate.** The doc-drift lint was
  substrate-only; it now ships to every plugin via `sync-shared-scripts.sh` and
  runs from each `pre-push`. It caught three `make_node` examples in
  event-logger-nodes documenting a retention arg list the shipped topology never
  passes.


## [0.4.3] - 2026-07-31

### Changed

- **The vendored `reorder-node-methods` tooling now passes the comment-length
  gate.** Function-level prose moved into docblocks, inline prose condensed to
  one line; four algorithm notes that genuinely need the length carry
  `@longform`. No behavior change — the tool's own test still passes 38/38.


## [0.4.2] - 2026-07-31

### Added

- **Vendored copies of the substrate's shared tooling** (`scripts/bump-version.sh`
  + `scripts/lib/`, `reorder-node-methods`, the coverage and comment-length
  gates, `pre-commit`, `commit-msg`), so a standalone clone works without a
  sibling checkout. `scripts/sync-shared-scripts.sh` refreshes them from
  `../newspack-nodes/scripts/` on each `pre-commit` when that sibling exists —
  edit shared scripts THERE, not here.
- **`scripts/commit-msg`** — the conventional-commit gate, now a tracked hook.
  It skips cleanly where commitlint isn't installed.

### Changed

- **Git hooks come from `core.hooksPath`, not `.git/hooks`.** `composer install`
  now points git at `scripts/`, so the hooks are version controlled and reviewed
  with the code they gate. A clone that has never run `composer install` has no
  hooks at all.
- `scripts/bump-version.sh` replaces dndocker's `tools/bump-cache-cozy-version.sh`.
  Behavior is unchanged; the shared flow lives in `scripts/lib/bump-version.sh`
  and the wrapper is only the per-plugin knobs.

### Removed

- `brainmaestro/composer-git-hooks` — `core.hooksPath` does the job with no
  dependency, and cghooks-installed `.git/hooks` files are now dead files git
  ignores.


## [0.4.1] - 2026-07-31

### Changed

- The comment-length lint scans the whole tree rather than only staged files,
  so an unstaged violation can no longer reach a commit.

## [0.4.0] - 2026-07-24

### Added
- Substrate version handshake at boot: on a substrate older than 0.54.0 the
  plugin goes dormant with an admin notice (via the substrate's
  `Bootstrap::version_at_least()`) instead of fataling on a missing API.
  A substrate predating the handshake API (nodes < 0.54.0) also parks the
  plugin — the stack deploys as a unit, so a missing API means too old.

## [0.3.1] - 2026-07-16

### Changed

- **`Cache_Cozy_Tick_Node::handle_job()` now requires the full job envelope.** The sole producer (`fire()`) always emits `{queued_at, interval, path, cold_groups}`; the handler dropped its `?? default` acceptance of old/incomplete envelopes and now drops (with a rate-limited notice) any job missing a required field instead of warming with guessed defaults. No live dead-letter segments carry the old shape.

## [0.3.0] - 2026-07-16

### Changed

- **Migrated to the newspack-nodes token-array command contract.** `Cache_Cozy_Tick_Node::arguments()` now takes and returns a token array (`list<string>` argv) instead of a joined string, matching the substrate change (`<interval_seconds> <path> <cold_groups>` arrive as discrete tokens).

## [0.2.4] - 2026-07-13

### Added

- **`Cache_Cozy_Tick` node_schema arguments now carry descriptions** — `interval_seconds`, `path`, `cold_groups` — so the topology console shows a tooltip for each (consuming the substrate's `CtorField` tooltip wiring). A `NodeSchemaArgumentDescriptionsTest` gate fails if any argument lacks one.

## [0.2.3] - 2026-07-10

**Requires newspack-nodes ≥ 0.34.0** (the release carrying the `Core` coercion-helper family).

### Changed

- **`Cache_Cozy_Tick_Node`'s three read coercions fold onto the substrate's new `\Newspack_Nodes\Core` helpers** — the handler filter-map read onto `arr()`, the cold-groups read onto `str()`, and the stale-job interval read onto `num_int( …, self::INTERVAL_SECONDS )` — same semantics, defined once in the substrate this plugin already depends on.

## [0.2.2] - 2026-07-07

### Security

- **Direct-access guard on the first-party PHP files that lacked it.** Added `\defined( 'ABSPATH' ) || exit;` so no plugin PHP file runs on a direct web hit. (`uninstall.php` keeps its stricter `WP_UNINSTALL_PLUGIN` guard.)

## [0.2.1] - 2026-07-02

### Added

- **Uninstall cleanup.** Deleting the plugin now removes every `newspack_cache_cozy_` option row (the mu-plugin drop-in's `newspack_cache_cozy_secret` / `newspack_cache_cozy_auth`) and their transient variants, via a prefix-based `uninstall.php`. It runs only on delete (`WP_UNINSTALL_PLUGIN`), never on deactivate; previously these options were orphaned in the database on uninstall. Prefix-based so it stays complete as options come and go and catches `autoload=off` rows a hardcoded list would miss.

## [0.2.0] - 2026-06-12

### Added

- **`Cache_Cozy_Tick` warms an arbitrary path with an optional per-tick cold-group override.** The node now takes positional `make_node` args via the `Schema_Reflection` trait — `<interval_seconds> <path> <cold_groups>` (e.g. `make_node Cache_Cozy_Tick cache-cozy:tick 60 /category/news newspack_blocks,transient`). `path` and `cold_groups` thread through the enqueued `cache_cozy` job into the loopback: the warmer hits `home_url($path)` and, when groups are supplied, passes them as a secret-gated `cache_cozy_groups` query param that overrides the global `cold_groups()` for that render. Args are positional (interval first); omit them all for the previous default (60s, homepage, configured groups).

### Changed

- `Cache_Cozy_Tick_Node::arguments()` now parses via `parse_schema_args()` (the schema is the single source of truth for the arg list) instead of bespoke numeric-only validation; a non-numeric first token is coerced per the declared `int` type rather than throwing.

## [0.1.1] - 2026-06-12

### Fixed

- **`Cache_Cozy_Tick_Node` enqueues its `cache_cozy` job keyed by `k`, not `type`.** The substrate `Job_Worker_Node` now dispatches on the entry-level `k` field (the canonical jobs.log job-kind discriminator); the tick node hand-built its job entry with `type`, so its warm jobs would be dropped before reaching the handler. Now writes `'k' => 'job'`. Requires `newspack-nodes` with the `k`-reading `Job_Worker_Node`.

## [0.1.0] - 2026-06-11

### Added

- **Initial release — extracted from `newspack-event-logger-nodes`.** A focused, standalone refresh-ahead cache warmer for the `newspack-nodes` substrate:
  - **`Cache_Cozy_Tick_Node`** (`includes/`) — a `Timer_Node` that hitchhikes the substrate's `_router` heartbeat and enqueues a `cache_cozy` job every `INTERVAL_SECONDS` (default 60s, overridable via a numeric `make_node` arg). It registers the handler on the substrate's `newspack_nodes/job_handlers` filter; the handler drops jobs older than one interval and fires the warmer's single-flight loopback. Add it to any topology with a single line: `make_node Cache_Cozy_Tick cache-cozy:tick`.
  - **`01-newspack-cache-cozy.php`** (mu-plugin drop-in) — the self-contained warmer: on its own secret-gated loopback hit it swaps in a `Cold_Read_Object_Cache` decorator so reads on allowlisted "cold" groups (block cache, transients) miss and rebuild straight into live cache, while every write passes through. Carries its own 60s cron recurrence, an encrypted-at-rest basic-auth credential for edge-cache bypass, a single-flight lock, and stats-exclusion tagging. No dependency on any plugin.
- Requires the `newspack-nodes` substrate (`Requires Plugins: newspack-nodes`) and PHP 8.2. Runtime wiring is deferred to `plugins_loaded` priority 11 (alphabetical load order) and gated on a `class_exists` substrate-presence check.
- **Operator scripts `bin/schedule-cache-cozy.sh` and `bin/unschedule-cache-cozy.sh`** (`bin/` is excluded from the release zip). The schedule script provisions the encrypted at-rest loopback credential via `\Newspack_Cache_Cozy\Cache_Cozy::store_auth()` (reading the plaintext off stdin so it never lands in `ps`); the unschedule script removes the cron event plus the secret/auth options and the lock transient.
- Cold cache groups are configurable via the `NEWSPACK_CACHE_COZY_COLD_GROUPS` wp-config constant (defaults cover the Newspack block cache and transients).
