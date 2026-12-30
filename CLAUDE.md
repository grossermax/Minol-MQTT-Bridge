# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Home Assistant add-on (slug `minol_mqtt`) that logs into the Minol customer portal, fetches heating / hot water / cold water consumption, and publishes it to MQTT using Home Assistant auto-discovery. All add-on code lives in `minol_mqtt_bridge/`; the repo root holds release tooling and the HA add-on repository manifest (`repository.yaml`).

## Commands

```bash
pip install -r minol_mqtt_bridge/requirements-dev.txt   # runtime deps + black + python-dotenv
cp .env-template .env                                   # fill in credentials for local runs
python minol_mqtt_bridge/main.py                        # runs the sync loop (first sync immediately, then sleeps)
black .                                                 # formatter; line-length 120 (pyproject.toml)
docker build -t minol-mqtt minol_mqtt_bridge            # build the add-on image
```

There is no test suite and no linter beyond `black`.

## Architecture

Two modules, copied flat into `/app` by the Dockerfile (so `main.py` imports `minol_connector` as a top-level module):

- **`minol_connector.py` – `MinolConnector`**: talks to the Minol portal.
  - `login()` does a browser-less Azure AD B2C SAML sign-in with plain `requests`: load the portal, trigger SAML SSO, scrape the B2C `SETTINGS` object (csrf/transId/policy), POST credentials to `SelfAsserted`, then follow the auto-posting SAML forms (parsed by `_B2CAutoPostFormParser`) to obtain session cookies (e.g. `MYSAPSSO2`). On failure it writes debug HTML pages (`current_page.html`, `user_tenants_error_response.html`, …) via `_dump_debug`; these are gitignored/dockerignored artifacts.
  - `get_user_tenants()` → `userNum`, then `fetch_em_data()` calls the `EMData` REST endpoints per consumption type (`HEIZUNG`, `WARMWASSER`, `KALTWASSER`; only configured types are requested).
  - `get_consumption_data()` always queries from **January 1st of the current year** (heat cost allocators reset annually; `months_back` is ignored), except **in January, when it still queries the previous year** (`_billing_period`): Minol only delivers a month's values after it has ended, so December arrives in January. `main.py` derives `billing_year` from the fetched period, never from today's date. It caches results for 1 hour. `_augment_with_monthly_breakdown` queries each month individually because the API only returns an aggregate timeline, producing per-room `monthly` lists.
  - Output is a dict keyed `heating` / `hot_water` / `cold_water`, each with `by_room`, `timeline`, `total_consumption`.
- **`main.py`**: config + MQTT + the sync loop, all at module level (config is loaded, logging configured and the MQTT client created on import).
  - `load_config()` reads `/data/options.json` when running as an add-on, otherwise `.env`/environment variables (`python-dotenv` is dev-only and imported optionally). Add-on options and their schema are defined in `minol_mqtt_bridge/config.yaml`; a new option must be added there, in `load_config()`'s env fallback, in `.env-template`, and in the README/DOCS.
  - `run_sync()` authenticates, fetches, then publishes discovery configs (`homeassistant/sensor/minol/<uid>/config`), states (`minol/<uid>/state`) and JSON attributes (`minol/<uid>/attributes`), all retained. Nested helpers handle totals, per-room sensors (`process_rooms_extended`) and DIN comparison sensors.
  - **Previous year** (`get_previous_year_data`): fetched via `get_all_consumption_data()` at most once per day, cached in memory at module level (a new `MinolConnector` is created per sync), and published only as `*_previous_year` attributes, relative to `billing_year`. `monthly_history` itself must stay limited to the current billing year, since users sum it up in templates.
  - **Availability**: all sensors share `minol/bridge/availability` (with an MQTT Last Will). On any failure the bridge publishes `offline` rather than a 0 value, since 0 would look like a counter reset to HA's `total_increasing` statistics.
  - **Reset protection** (`apply_reset_protection`): heating values are persisted in `minol_state.json` (`/data/` in the add-on, next to `main.py` locally). Within the same billing year a decreasing value is held at the previous value and `correction_detected` is flagged; a new billing year allows the reset.
  - Heating sensor state is the **evaluated** (factor-weighted) consumption; raw values go into attributes. Heating per-room entity IDs use `<room>_heizkostenverteiler_<device_id>` (no `minol` prefix); water uses `minol_<type>_<room>_<device_id>`.
  - Personal customer data (name, address, customer number) is deliberately **not** published — keep it that way.

Runtime dependencies (`requirements.txt`) are kept minimal and pure-Python because the image is `python:3.14-alpine` with no compiler; dev-only tools belong in `requirements-dev.txt`.

## Commits and releases

- Conventional Commits are **required** (`feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, …): release-please derives versions and changelogs from them. `feat:` → minor, every other type → patch, `!`/`BREAKING CHANGE:` → major.
- Never bump versions or edit changelogs by hand. release-please updates `minol_mqtt_bridge/config.yaml` (the `# x-release-please-version` line), `.release-please-manifest.json` and the root `CHANGELOG.md` in a release PR. The workflow (`.github/workflows/release-please.yml`) also localizes the release date to Europe/Berlin and copies only the newest version block into `minol_mqtt_bridge/CHANGELOG.md` (what HA displays).
- `main` is protected; changes go through PRs.
