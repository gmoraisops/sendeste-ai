# SENDESTE 2.0 — AI assistant for rainfall-triggered landslide risk

> **Status: work in progress (December 2026).** Built in public as part of
> an AI automation portfolio. This is not an official alert system.

## The problem

On 18–19 February 2023, 626 mm of rain fell on São Sebastião (SP) in 24
hours, according to Cemaden. The storm triggered 571 landslides and killed
64 people in the city. Cemaden had warned authorities about heavy rain two
days earlier.

SENDESTE focuses on one part of the problem: turning hourly rainfall data,
spread across several agencies, into a clear, sector-by-sector risk picture
that a Civil Defense team can act on quickly.

## What SENDESTE 2.0 will do

An assistant for Civil Defense teams, not a public alert system:

1. Collect public hourly rainfall data (INMET and Cemaden) for the risk
   sectors mapped by the Geological Survey of Brazil (SGB).
2. Compute 24h and 72h accumulated rainfall and classify each sector
   against thresholds from published sources, cited in `docs/`.
3. Write a daily briefing with an LLM (Claude API), validated against a
   JSON schema, and deliver it on Telegram.
4. Draft alert messages that a person must approve. Every decision is
   logged with who approved it and when.

First city: São Sebastião (SP). Petrópolis (RJ) and Governador Valadares
(MG) come next, with the same code.

## Design rules

- People decide. The system drafts; the Civil Defense team approves.
- Every threshold has a cited source.
- The backtest's success criterion is written down before the backtest runs.
- Every LLM call is logged with model, tokens, cost and latency.
- No secrets in the repository.

## Honest limitations

Without soil sensors, SENDESTE estimates risk from accumulated rainfall and
terrain mapping. It does **not** measure soil saturation, and it does not
replace official monitoring or alerts from Cemaden or Civil Defense.

## Current state

The first building block is a toy Python exercise that classifies made-up
rainfall values for Petrópolis neighborhoods into alert levels. The values
and cut-offs are illustrative, not real thresholds.

```bash
python exercicio_01_bairros.py   # on Windows: py exercicio_01_bairros.py
```

Output:

```text
Quitandinha: 96 mm -> ALERTA VERMELHO
Alto da Serra: 88 mm -> ALERTA VERMELHO
Centro: 77 mm -> ALERTA AMARELO
Corrêas: 65 mm -> ALERTA AMARELO
Itaipava: 54 mm -> ALERTA AMARELO
```

## Roadmap

- [ ] Project structure and data model (PostgreSQL)
- [ ] SGB risk sectors and rain gauges for São Sebastião
- [ ] Hourly rainfall for the 2022–23 rainy season, with gaps flagged
- [ ] Cited thresholds, 24h/72h accumulation and risk level per sector
- [ ] Backtest, December 2022 to March 2023: hits and false alarms
- [ ] LLM daily briefing (validated JSON) delivered on Telegram
- [ ] Human approval of draft alerts, logged
- [ ] Petrópolis and Governador Valadares

## How it is built

I design the system, review every plan and change, and test the results.
Much of the code is written with Claude Code under that review. The core
logic (rainfall accumulation, risk classification and backtest metrics) I
write by hand.

## Origin

SENDESTE ("Sensores para Prever Possíveis Deslizamentos de Terra Causados
pela Chuva") was a sensor-based student project at IFMS, Três Lagoas, which
I co-authored during my technical course (2012–2015). At FECITEL it won best
project, best oral presentation and best multidisciplinary project. At
FEBRACE it placed 4th in the popular vote and 3rd in Human Sciences, and it
received a recognition from the São Paulo State Civil Defense and a
sustainability award from University of Phoenix.

Version 2.0 replaces the sensors with public data and AI, and keeps the
original purpose: earlier, clearer risk information for the people who
protect hillside communities.

Original co-author: Samuel Sarmento Mendonça.

## Sources

- Rainfall in 24 hours (Cemaden figures): https://disasterphilanthropy.org/disasters/2023-sao-paulo-brazil-floods/
- 571 landslides and 64 deaths in São Sebastião: https://www.uni-potsdam.de/fileadmin/projects/natriskchange/Qualification_programme/Task_Force_Brazil/XXV-SBRH0287-1-0-20230720-065028.pdf
- Cemaden warning two days earlier: https://sbtnews.sbt.com.br/noticia/brasil/tragedia-de-sao-sebastiao-completa-1-ano-e-ainda-esta-presente-na-vida-dos-moradores

## Author

Guilherme Morais — AI automation and implementation, building in public.
