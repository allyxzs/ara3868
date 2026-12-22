# Work Wins Diary · ARA 3868

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Work Wins Diary logo">

**Local diary of barriers and wins in inclusive work with a timeline.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Local diary of barriers and wins in inclusive work with a timeline. The demo is offline and deterministic: same input, same output, every time.

- A barrier recorded with date and place is evidence a team can act on.
- Wins matter in the diary too: they show which adaptations actually worked.
- Your diary stays on this machine: export only what you choose to share.
- Look for repeating barriers: patterns point to the highest-value fix.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:38680> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Diary entries** = `33.0`
- **Barriers recorded** = `10.0`
- **Wins recorded** = `13.0`
- **Days covered** = `30.0`

Outputs:

- **Barrier share of entries (%)**: `30.3`
- **Win share of entries (%)**: `39.39`
- **Entries per day**: `1.1`
- **Net wins minus barriers**: `3.0`

```console
$ ./bin/ara3868 demo
Work Wins Diary
{"agent": "ara3868", "name": "Work Wins Diary", "inputs": [33.0, 10.0, 13.0, 30.0], "result": [30.3, 39.39, 1.1, 3.0]}
$ ./bin/ara3868 calculate 33.0 10.0 13.0 30.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3868","port":38680}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

Planning and practice aid, not a professional accessibility audit and not health advice: every number is one you type, the demo is deterministic offline, and no assistive technology, screen reader, captioning or sign-language service runs inside this agent. Real accessibility is verified with disabled people using their own technology; legal duties (for example WCAG conformance claims or local accessibility law) need qualified professionals and official sources.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (38xx · Accessibility, Inclusion & Independent Living).
