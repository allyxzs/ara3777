# Deadlines & Countdowns Clock & Angle Calculator · ARA 3777

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Works clock math for countdown spans: decimal hour, hour- and minute-hand angles and the UTC hour from your own offset (no live clock).** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Works clock math for countdown spans: decimal hour, hour- and minute-hand angles and the UTC hour from your own offset (no live clock). The demo is offline and deterministic: same input, same output, every time.

- The hour hand moves 30 degrees per hour and half a degree per minute.
- UTC hour = local hour minus your offset; Sao Paulo is UTC-3 year-round since 2019.
- Some zones use half-hour offsets: that is what offset minutes are for.
- No live clock here: type the hour you mean, the tool only does the math.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:37770> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Hour (0-23, fixed demo: 9)** = `9.0`
- **Minutes (0-59)** = `30.0`
- **UTC offset (hours, east +)** = `-3.0`
- **Offset minutes** = `0.0`

Outputs:

- **Decimal hour**: `9.5`
- **Hour-hand angle (deg)**: `285.0`
- **Minute-hand angle (deg)**: `180.0`
- **UTC decimal hour**: `12.5`

```console
$ ./bin/ara3777 demo
Deadlines & Countdowns Clock & Angle Calculator
{"agent": "ara3777", "name": "Deadlines & Countdowns Clock & Angle Calculator", "inputs": [9.0, 30.0, -3.0, 0.0], "result": [9.5, 285.0, 180.0, 12.5]}
$ ./bin/ara3777 calculate 9.0 30.0 -3.0 0.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3777","port":37770}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

Planning aid, not a live clock: this agent has no calendar sync, no time-zone database and no live data - every span, cycle, offset and hour is a number you type, and the demo uses fixed dates (start day-of-year 15, hour 9) so results are deterministic offline. Date math is proleptic Gregorian-style counting for the stated model; real holidays, DST rules, historical calendars and astronomy need official sources.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (37xx · Time, Calendars & Cycles).
