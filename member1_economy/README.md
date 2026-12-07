# Member 1: Agent 1 (Economy & Labour)

This folder holds Agent 1 (`AGENT = "economist"`) of the multi-agent SSP–CIB pipeline for the project *Exploring Artificial Intelligence as a Driver of Change in Shared Socioeconomic Pathways (SSPs)*.

Agent 1 scores how each of the other five factors (out of AI, PROD, EMP, INEQ, EDU, ENERGY) **directly** pushes its three target factors:

- **PROD**: economic productivity growth
- **EMP**: employment and labour markets
- **INEQ**: income inequality

That makes 15 sections, which are merged with Member 2's 5 sections and Member 3's 10 to give the full 6×6 Cross-Impact Balance (CIB) matrices.

## Run settings

| Setting | Value |
|---|---|
| Model | `gemini-3.5-flash-lite`, temperature 0.7 |
| Scenario cells | 18 SSP × climate-target cells (from Member 2's `scenario_cells.csv`) |
| Panels | `gemini_global`, `gemini_north`, `gemini_south` |
| Repeats | 3 per cell and panel |
| Total | 18 × 3 × 3 = **162 answers, all valid**, 15 sections each |
| Scale | −3 (strongly restricts) to +3 (strongly promotes); direct effects only |

State definitions (Low / Medium / High) are the shared `FACTORS` dictionary used by all agents. Note that **EMP Low means large-scale job displacement** and EMP High means strong labour demand.

## Folder contents

```
member1_economy/
├── README.md
├── member1-economy.ipynb        Colab notebook: data prep, agent, run, checks, analysis
├── data/
│   ├── ssp_data.csv             SSP database v2: GDP|PPP and Population, 26 marker scenarios
│   ├── economy_summary.csv      GDP per capita 2050 and growth 2020–2050 per cell (from Cell 2a)
│   ├── gini_ssp.csv             Rao et al. (2019) Gini projections, population-weighted
│   └── scenario_cells.csv       Scenario text for the 18 cells (copied from Member 2)
├── results/
│   ├── agent_economist_all_scores.csv   Every score: panel, cell, rep, section, source_state, target_state, score
│   ├── economist_section_summary.csv    Push per section and panel + repeat spread
│   └── push_<SOURCE>_to_<TARGET>.csv     Push tables for the 5 survey sections
├── raw_answers/
│   └── <panel>/<cell>/r<rep>/economist__ALL.json   Full prompt, raw response, parsed scores and reasons
└── docs/
    ├── Agent1_Economy_Labour_Report.pdf          Technical & scientific report
    └── Survey_Route_1_Economy_Labour_Questions.pdf   Human survey questions (Route 1)
```

## How to reproduce

1. Open `member1-economy.ipynb` in Google Colab.
2. Add a Colab secret named `GEMINI_API_KEY` (key icon → Add new secret, with notebook access on). Never paste the key into a cell.
3. Create a Drive folder `member1_economy` and upload `data/scenario_cells.csv` and `data/ssp_data.csv` to it.
4. Run the cells in order:
   - Cells 1–3: setup and data
   - Cells 4–6: prompts and a one-cell test
   - Cell 7: the full 162-call run, about 20–40 minutes
   - Cells 8–10: checks and analysis
   - Cell 11: backup
   - Cell 12: survey questions

Raw answers are saved to `ai_ssp_cib/live/raw/<panel>/<cell>/r<rep>/economist__ALL.json` in Drive. Answers already saved are skipped on re-runs.

## Data sources

- **GDP and population:** Riahi et al. (2017), SSP database v2 (IAM quantification 2018), https://ssp.apps.ece.iiasa.ac.at (marker scenarios).
- **Income inequality (Gini):** Rao, Sauer, Gidden & Riahi (2019), *Income inequality projections for the Shared Socioeconomic Pathways (SSPs)*, Futures 105: 27–39, https://pure.iiasa.ac.at/15422. Data from the IIASA SSP Extensions database, https://ssp-extensions.apps.ece.iiasa.ac.at.
- **Labour baselines (2025):** World Bank WDI, ILO modelled estimates (SL.UEM.TOTL.ZS, SL.AGR.EMPL.ZS, SL.SRV.EMPL.ZS).

## Key results

Push = score(target High) − score(target Low) when the source is High, on a −6 to +6 scale. It uses the median of 3 repeats, averaged over the 18 cells, from the global panel.

| Section | Push | Meaning |
|---|---|---|
| AI → INEQ | +4.7 | High AI strongly widens inequality (the strongest link of the 15) |
| AI → PROD | +4.5 | High AI strongly raises productivity growth |
| AI → EMP | −3.1 | High AI pushes towards job displacement (strongest in SSP3/SSP4) |
| EDU → INEQ | −3.9 | Education strongly reduces inequality |
| PROD → INEQ | −2.0 (SSP1) to +3.0 (SSP5) | The only section whose sign flips with the scenario |

The mean absolute South − North gap is 0.33. See `docs/Agent1_Economy_Labour_Report.pdf` for full results, reliability checks and limitations.
