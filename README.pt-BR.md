# Prazos e contagens regressivas · Calculadora de relógio e ângulos · ARA 3777

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Calcula o relógio para períodos de contagem regressiva: hora decimal, ângulos dos ponteiros e hora UTC a partir do seu fuso (sem relógio ao vivo).** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Calcula o relógio para períodos de contagem regressiva: hora decimal, ângulos dos ponteiros e hora UTC a partir do seu fuso (sem relógio ao vivo). A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- O ponteiro das horas anda 30 graus por hora e meio grau por minuto.
- Hora UTC = hora local menos seu fuso; São Paulo é UTC-3 o ano todo desde 2019.
- Alguns fusos usam meia hora: para isso servem os minutos do fuso.
- Sem relógio ao vivo aqui: digite a hora que você quer, a ferramenta só faz a conta.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:37770> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Hora (0-23, demo fixa: 9)** = `9.0`
- **Minutos (0-59)** = `30.0`
- **Fuso UTC (horas, leste +)** = `-3.0`
- **Minutos do fuso** = `0.0`

Saídas:

- **Hora decimal**: `9.5`
- **Ângulo do ponteiro das horas (graus)**: `285.0`
- **Ângulo do ponteiro dos minutos (graus)**: `180.0`
- **Hora UTC decimal**: `12.5`

```console
$ ./bin/ara3777 demo
Deadlines & Countdowns Clock & Angle Calculator
{"agent": "ara3777", "name": "Deadlines & Countdowns Clock & Angle Calculator", "inputs": [9.0, 30.0, -3.0, 0.0], "result": [9.5, 285.0, 180.0, 12.5]}
$ ./bin/ara3777 calculate 9.0 30.0 -3.0 0.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3777","port":37770}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

Auxílio de planejamento, não relógio ao vivo: este agente não tem sincronização de calendário, banco de fusos nem dados ao vivo - cada período, ciclo, fuso e hora é um número que você digita, e a demo usa datas fixas (dia do ano inicial 15, hora 9) para resultados determinísticos offline. A conta de datas é contagem gregoriana proléptica no modelo declarado; feriados reais, horário de verão, calendários históricos e astronomia pedem fontes oficiais.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (37xx · Time, Calendars & Cycles).
