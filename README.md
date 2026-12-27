# Street Theatre Chronicler · ARA 4702

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4702/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4702/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Street Theatre Chronicler logo">

**street theatre chronicler with timeline, milestones, notes and retrospective.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

street theatre chronicler with timeline, milestones, notes and retrospective. The demo is offline and deterministic: same input, same output, every time.

- Write the rehearsal log while it is warm: what landed, what fell flat, and the note you will thank yourself for at the premiere.
- Street theatre lives on permission, shade and a circle the audience can read from ten steps away: arrive early, mark the playing area, and leave the square cleaner than you found it.
- Progress is information, not pressure: a slower rehearsal week is data for the plan, and rest and warm-up come before speed to the premiere.
- Everything stays on this device: export a local JSON backup you control; nothing about your productions or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:47020> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Memories to record (street shows)** = `24.0`
- **Already recorded** = `6.0`
- **Recorded per week** = `3.0`
- **Weeks of the retrospective** = `6.0`

Outputs:

- **Still to record**: `18.0`
- **Needed per week**: `3.0`
- **Projected recorded**: `24.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara4702 demo
Street Theatre Chronicler
{"agent": "ara4702", "name": "Street Theatre Chronicler", "inputs": [24.0, 6.0, 3.0, 6.0], "result": [18.0, 3.0, 24.0, 25.0]}
$ ./bin/ara4702 calculate 24.0 6.0 3.0 6.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4702","port":47020}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your stage data never leaves this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. Protected plays and texts appear only as short excerpts with credit; check performance rights before staging any work that is not yours. Street theatre lives on permission, shade and a circle the audience can read from ten steps away: arrive early, mark the playing area, and leave the square cleaner than you found it.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (47xx · Theatre, Stage & Performance).
