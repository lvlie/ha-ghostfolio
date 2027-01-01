# Changelog

All notable changes to this project will be documented in this file.

## [0.3.1] - 2027-01-01

### Changed
- Maintenance only — the integration itself is unchanged from 0.3.0, so there is nothing to gain from updating beyond keeping HACS in step with the repository.
- The unit tests now install Home Assistant's own pinned dependency set (`homeassistant/package_constraints.txt`) instead of letting pip resolve core's transitive dependencies to their newest release. A `habluetooth` release on 2026-12-21 renamed a function that Home Assistant 2026.10.4's test fixtures patch, which made every test error during setup even though no code here had changed.
- Bumped the ruff pre-commit hook to v0.17.8.

## [0.3.0] - 2026-10-26

### Added
- Reconfigure flow: an existing entry can be pointed at a new URL (for example after moving Ghostfolio from a plain-HTTP IP address to an HTTPS host name), with a new SSL verification setting and optionally a new access token, from *Settings → Devices & Services → Ghostfolio → Reconfigure*. The entry, its entities and their history are kept; changing to a host that another entry already uses is refused.

### Fixed
- Position sensors stopped updating on Ghostfolio 3.7.0 and newer, which moved a holding's `symbol`, `name`, `currency`, `dataSource` and `assetClass` into a nested `assetProfile`. Both shapes are now read, checked against the Ghostfolio 3.93.0 API. Existing sensors keep their unique IDs.
- Position sensors reported their value, which Ghostfolio sends in the base currency, with the asset's own currency as the unit (e.g. a USD-listed ETF in a EUR portfolio showed EUR values labelled `USD`). The unit is now the base currency; the asset's currency is still available in the `currency` attribute. Home Assistant may ask once how to handle the unit change in the long-term statistics of affected sensors.

## [0.2.0] - 2026-09-17

### Added
- Reauthentication flow: when Ghostfolio rejects the stored security token, Home Assistant now prompts for a new one instead of leaving the integration in a permanently failing state.
- Unit tests that run against the real Home Assistant test harness (`pytest-homeassistant-custom-component`), covering the config, reauth and options flows, entry setup/unload, the API client and the sensor platform.
- `.pre-commit-config.yaml` (ruff lint + format, JSON/YAML/TOML checks, codespell) and a guard that keeps `manifest.json`'s version in sync with this changelog.
- Dependabot configuration for GitHub Actions and Python dependencies.
- A `lint` job and a real `pytest` job in CI, plus a separate `validate` workflow that runs hassfest and HACS validation on every push, pull request and weekly on a schedule.
- Regression tests for the integration job's log checker, pinned to a real Home Assistant log sample, so a marker that matches nothing fails in seconds during unit tests instead of silently timing out in CI.
- Home Assistant version coverage: the integration job now runs against the official Home Assistant container and tests `stable` on every push and pull request, plus `beta` and `dev` on a monthly schedule (1st of the month, 06:00 UTC) and on manual dispatch. This mirrors the setup in [`lvlie/heatit_wifi6`](https://github.com/lvlie/heatit_wifi6), which the Dependabot cadence is now also aligned with.

### Changed
- The integration now stores its coordinator in `ConfigEntry.runtime_data` and passes the config entry to the `DataUpdateCoordinator`, following current Home Assistant practice. This raises the minimum supported Home Assistant version to **2025.2.0**.
- Sensors declare `PARALLEL_UPDATES = 0` (all data comes from one coordinator refresh) and a suggested display precision of 2 decimals.
- The API client now translates aiohttp connection errors and timeouts into `GhostfolioApiError`, and treats `HTTP 403` on a data call as an authentication failure. Expired JWTs are still refreshed once per request.
- The integration test runs Home Assistant from its official container image instead of a pip install, which removes the `ffmpeg`/`libturbojpeg` and `josepy`/`aiodns` workarounds needed to install an old core release, and makes the tested core version a single tag.
- `tests/stack/check_logs.py` now waits for the integration to finish loading and requires positive evidence that it was set up, that its sensor platform was forwarded, and that the coordinator fetched portfolio data successfully — not just the absence of errors. `tests/stack/run_ha.py` is gone; the container supersedes it.

### Fixed
- An authentication failure during a scheduled update raised `UpdateFailed` and retried forever; it now raises `ConfigEntryAuthFailed`, which starts the reauth flow.

## [0.1.1] - 2026-05-06

### Fixed
- Config flow failed to load with `500 Internal Server Error` on Home Assistant 2024.12 and newer because the options flow assigned to `OptionsFlow.config_entry`, which is now a read-only property. The entry is now stored under a private attribute.
- Replaced `SelectOptionDict(...)` constructor calls with plain dicts so the selector schema also builds on older HA releases that don't expose the typed-dict helper.

## [0.1.0] - 2026-05-06

### Added
- Configurable polling interval (5, 15, or 60 minutes) selectable during setup and editable afterwards via the integration's *Configure* options flow.

### Changed
- Default polling interval is now **5 minutes** (previously 15).
- Positions whose current value is 0 are no longer registered as sensors when first seen, avoiding clutter from sold-out or empty holdings. Sensors that already exist are kept — they simply report 0 — so history and statistics are preserved.

## [0.0.2] - 2026-05-06

### Fixed
- Total portfolio value sensor reported `USD` regardless of the user's actual base currency. The integration now reads the base currency from `/api/v1/user` (`settings.baseCurrency`) so the unit matches what Ghostfolio shows in its UI.

## [0.0.1] - 2026-05-05

### Added
- Initial release of the Ghostfolio integration for Home Assistant.
- Authenticates against a Ghostfolio instance using an access token.
- `sensor.ghostfolio_total_portfolio_value` – total portfolio value in the configured base currency, updated every 15 minutes.
- One sensor per `(account, position)` pair with market value as state and quantity, market price, and asset class as attributes.
- Config flow for setup via the Home Assistant UI (URL, access token, optional SSL verification toggle).
- HACS-compatible packaging.
- GitHub Actions CI: HACS validation, `hassfest`, unit tests, and a full integration test that boots a real Ghostfolio instance alongside Home Assistant.
