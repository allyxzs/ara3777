# Plazos y cuentas atrás · Calculadora de reloj y ángulos · ARA 3777

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Calcula el reloj para períodos de cuenta atrás: hora decimal, ángulos de las agujas y hora UTC desde tu zona (sin reloj en vivo).** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Calcula el reloj para períodos de cuenta atrás: hora decimal, ángulos de las agujas y hora UTC desde tu zona (sin reloj en vivo). La demo es offline y determinista: misma entrada, misma salida, siempre.

- La aguja horaria avanza 30 grados por hora y medio grado por minuto.
- Hora UTC = hora local menos tu zona; São Paulo es UTC-3 todo el año desde 2019.
- Algunas zonas usan media hora: para eso están los minutos de la zona.
- Sin reloj en vivo aquí: escribe la hora que quieres, la herramienta solo calcula.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:37770> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Hora (0-23, demo fija: 9)** = `9.0`
- **Minutos (0-59)** = `30.0`
- **Zona UTC (horas, este +)** = `-3.0`
- **Minutos de la zona** = `0.0`

Salidas:

- **Hora decimal**: `9.5`
- **Ángulo de la aguja horaria (grados)**: `285.0`
- **Ángulo del minutero (grados)**: `180.0`
- **Hora UTC decimal**: `12.5`

```console
$ ./bin/ara3777 demo
Deadlines & Countdowns Clock & Angle Calculator
{"agent": "ara3777", "name": "Deadlines & Countdowns Clock & Angle Calculator", "inputs": [9.0, 30.0, -3.0, 0.0], "result": [9.5, 285.0, 180.0, 12.5]}
$ ./bin/ara3777 calculate 9.0 30.0 -3.0 0.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3777","port":37770}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Ayuda de planificación, no reloj en vivo: este agente no tiene sincronización de calendario, base de zonas horarias ni datos en vivo: cada período, ciclo, zona y hora es un número que escribes, y la demo usa fechas fijas (día del año inicial 15, hora 9) para resultados deterministas sin conexión. El cálculo de fechas es conteo gregoriano proléptico en el modelo declarado; feriados reales, horario de verano, calendarios históricos y astronomía piden fuentes oficiales.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (37xx · Time, Calendars & Cycles).
