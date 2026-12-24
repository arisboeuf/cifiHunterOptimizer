# Hunter Sim

Browser app to **simulate** and **optimize** CIFI hunter builds — **Borge**, **Ozzy**, and **Knox**.

Combat evaluation uses the same public WASM engine as [cifi-tools](https://cifi-tools.com/). Everything else (UI, optimizer, packaging) lives in this repo.

---

## Credits & attribution

This project is **not** a from-scratch combat simulator. The fight math and balance data come from the online sim / community tools. **Thank you to the cifi-tools authors and maintainers** — without their WASM engine and hunter definitions, this app would not exist.

### Reused / derived (not our combat engine)

| Item | Source |
| --- | --- |
| `release.wasm` combat evaluation | [cifi-toolkit](https://www.cifi-toolkit.com/) / [cifi-tools](https://cifi-tools.com/) (`EVALBORGE_WASM`, `EVALOZZY_WASM`, `EVALKNOX_WASM`; toolkit build includes Worst/Best boss HP getters) |
| Eval parameter order & WASM result getters | Same online sim / JS bundle |
| Talent, attribute, inscryption costs, caps, labels | Online sim hunter definitions |
| Attribute tree (dependencies, min path points) | Online sim `ATTRIBUTE_DEPENDENCIES` / `MIN_VALUE` |
| Relic / gem keys wired into WASM | Online sim mappings |
| Knox enemy formulas (CSV docs) | Online sim EnemyStatsDebug |
| Borge / Ozzy enemy formulas (CSV docs) | Earlier [hunter-sim](https://github.com/bhnn/hunter-sim) / community formulas |

If a run stages, dies, and loots correctly, that is **their** engine. We only call it from the browser.

See **[docs/mechanics.md](docs/mechanics.md)** for Crit / Multistrike / Charge, **[docs/wasm-combat.md](docs/wasm-combat.md)** for WASM provenance, bridge limits, and why optimizer compares are raw numbers (no significance test) while this WASM engine is in use, **[docs/boss-screen.md](docs/boss-screen.md)** for the First Bosskill Finder and for the stage, loot, and bosses/day funnel, **[docs/cifi-toolkit-optimiser.md](docs/cifi-toolkit-optimiser.md)** for how [cifi-toolkit](https://www.cifi-toolkit.com/borge) Generate / Optimise (Boss Kill · Loot) differs from those pushers, and **[docs/cells-gen-multipliers.md](docs/cells-gen-multipliers.md)** for Cells vs generator vs All-Gens multiplier math and cost break-evens.

### Built in this project

| Item | What it does |
| --- | --- |
| **Talent / attribute optimizer** | Screen funnel for Borge, Ozzy, and Knox: **Push Average Stage**, **Push Material/XP** (loot/min), or **Maximize Boss/day** (first checked boss among 100/200/300). Call Me Lucky Loot and Timeless Mastery are free factors. Confirm/Apply only when the 4,000-sim gain beats simulation noise. Bosses/day screens with no clears rank on boss HP until clears appear. **First Bosskill Finder** ranks remaining boss HP, then confirms at 500 sims with a clear-rate noise gate. Prioritize Timeless Mastery and Iterations are not used |
| **Next-Best-Opti** | Marginal +1 sweep over combat stats (auto after talent apply), or on-demand for inscryptions / relics+gems; Δ Ø-stage labels next to each row |
| Web UI | Hunter tabs (Borge → Ozzy → Knox), per-hunter themes, build editor, charts (stage distribution / odds / revives), budget bar, import/export, hide-maxed filter |
| Hunter modules | `web/js/hunters/{borge,ozzy,knox}/` plus shared WASM helpers |
| Persistence | Separate `localStorage` builds per hunter |
| Monster CSV docs | `docs/monster_stats/` + `scripts/export_monster_stats.py` |
| Deploy | GitHub Actions → GitHub Pages (static `web/` folder) |

The optimizer is the main added value beyond “run the same sim once”: it searches and compares builds against that shared WASM evaluation.

---

## Features

- Simulate Borge, Ozzy, Knox with the cifi-tools WASM combat engine
- Edit stats, inscryptions, relics/gems, talents, and attributes (tree rules enforced)
- Run N Monte-Carlo sims; see loot score, stage range, time, boss kill %, charts
- Optimize talent/attribute spend for Borge, Ozzy, and Knox: **Push Average Stage**, **Push Material/XP** (loot/min), or **Maximize Boss/day** (first checked boss; HP cold-start when no clears; only one optimize at a time). Confirm/Apply is noise-gated. **First Bosskill Finder** ranks remaining boss HP; apply needs a clear-rate gain above noise
- **Next-Best-Opti**: for the current build, show Δ Ø-stage of investing +1 in each combat stat (also runs after applying a talent/attribute optimize). Separate on-demand buttons on Inscryptions and Relics/Gems tabs (never auto-chained).
- Builds saved per hunter in the browser

---

## Quick start

Easiest in Cursor: run **`launch.py`** (▶ Run) or double-click **`launch.cmd`**.

```text
python launch.py
```

Opens **http://127.0.0.1:8080** (next free port if 8080 is taken). Stop with Ctrl+C.

Manual alternatives:

```text
python -m http.server 8080 --directory web
```

Or: `npx --yes serve web -p 8080`

HTTP required — ES modules + WASM do not work via `file://`.

---

## Deploy (GitHub Pages)

1. Repo **Settings → Pages → Source: GitHub Actions**
2. Push to `main` / `master`, or run workflow **Deploy Hunter Sim** manually
3. The workflow publishes `web/`. If `wasm/release.wasm` is missing in the repo, it downloads from cifi-toolkit.com (fallback: cifi-tools.com)

---

## Repository layout

| Path | Purpose |
| --- | --- |
| `launch.py` / `launch.cmd` | One-click local server for `web/` |
| `web/` | Static app (HTML / CSS / JS + WASM) |
| `web/js/hunters/` | Per-hunter modules (costs, attr rules, WASM bridge) |
| `web/js/optimize.js` | Talent / attribute optimizer (our code) |
| `web/js/app.js` | UI, tabs, sim / optimize wiring |
| `.github/workflows/` | Pages deploy |
| `docs/mechanics.md` | Crit / Multistrike / Charge (per hunter) |
| `docs/wasm-combat.md` | WASM provenance, bridge vs engine, mechanics Q&A limits |
| `docs/offline-python-sim.md` | Offline Python Hunt port vs WASM |
| `docs/obeliskfarm-mc.md` | External note: ObeliskFarm TS Monte Carlo + Web Workers |
| `docs/boss-screen.md` | First Bosskill Finder screens, factorial limits, Boss HP %, stage/loot funnel notes |
| `docs/cifi-toolkit-optimiser.md` | cifi-toolkit Generate / Optimise (Boss Kill · Loot) vs our pushers |
| `docs/monster_stats/` | Enemy / boss CSV documentation |
| `scripts/export_monster_stats.py` | Regenerate those CSVs |
| `TODO.md` | Open work / ideas |

Regenerate monster CSVs:

```text
python scripts/export_monster_stats.py
```

---

## Roadmap (see `TODO.md`)

- Separate **Boss Maximizer** refinements (named boss labels, WASM boss-kill rate blend)
- Ultima talent (level 70) in the UI
- More overrides / gadgets / CM fields (closer to cifi-tools)

---

## License

Still TBD.

- Combat WASM and balance data derived from it belong to the respective online-sim / community authors.
- Our UI and optimizer code can take a separate license once one is chosen.
