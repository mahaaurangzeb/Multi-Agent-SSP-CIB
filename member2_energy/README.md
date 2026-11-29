# Member 2: Energy & Climate Agent (Agent 2)

This folder contains the energy part of the project *Exploring Artificial Intelligence as a Driver of Change in the Shared Socioeconomic Pathways (SSPs)*. Agent 2 is an LLM "expert" (Energy & Climate Analyst) that scores how AI adoption, productivity, employment, inequality and education directly affect **energy demand** in each SSP scenario. Its scores form the energy part of the Cross-Impact Balance (CIB) matrix.

## Folder contents

| File | Made by | What it is |
|---|---|---|
| `member2_energy.ipynb` | n/a | Colab notebook: data, scenario cells, Agent 2, run, checks and analysis |
| `energy_summary.csv` | cell 3 | World energy figures for the 18 scenario cells |
| `scenario_cells.csv` | cell 5 | The 18 scenario descriptions (column `description`), shared with Members 1 and 3 |
| `agent2_all_scores.csv` | cell 9 | All 7,290 scores (162 answers × 5 sections × 9 scores) |

`agent2_all_scores.csv` columns: `panel`, `cell`, `rep`, `section`, `source_state`, `energy_state`, `score`.

The raw SSP download (`ssp_data.csv`) and the raw answers (`energy__ALL.json` files) are not included here; see *How to reproduce*.

## Method

### 1. Data
Source: **SSP Database v2.0 (IIASA)**, IAM Quantification page, **marker scenarios** (Riahi et al. 2017):
https://ssp.apps.ece.iiasa.ac.at/iam-quantification-2018

Variables: `Final Energy`, `Primary Energy`, `Primary Energy|Coal`, `Primary Energy|Oil`, `Primary Energy|Gas`, `Price|Carbon`. Regions: `World` plus the 5 R5 regions. The notebook uses `World` only.

`energy_summary.csv` columns: `Model`, `Final energy 2050 (EJ)`, `Final energy 2100 (EJ)`, `Fossil share 2050 (%)` (coal + oil + gas as a share of primary energy), `Carbon price 2050 ($/tCO2)`.

### 2. Scenario cells
Scenario names are mapped with `TARGET_MAP = {"Baseline": "Baseline", "60": "6.0", "45": "4.5", "26": "2.6"}`, so the 3.4 and 1.9 scenarios are dropped. Cell IDs look like `SSP2_4.5`. This gives **18 cells**:

`SSP1_2.6`, `SSP1_4.5`, `SSP1_Baseline`, `SSP2_2.6`, `SSP2_4.5`, `SSP2_6.0`, `SSP2_Baseline`, `SSP3_4.5`, `SSP3_6.0`, `SSP3_Baseline`, `SSP4_2.6`, `SSP4_4.5`, `SSP4_6.0`, `SSP4_Baseline`, `SSP5_2.6`, `SSP5_4.5`, `SSP5_6.0`, `SSP5_Baseline`

SSP1_6.0 is not in the database, and SSP3_2.6 is infeasible.

Each cell description is built as:

```
{SSP_TEXT}
Climate target: {TARGET_TEXT}
Policy: {SPA_TEXT, or "No climate policy." for Baseline}
Key numbers: {KEY_NUMBERS}
```

`SPA_TEXT` follows the Shared Policy Assumptions in Riahi et al. (2017), Table 3. `KEY_NUMBERS` comes from `energy_summary.csv`.

### 3. Factors and states (`FACTORS`, `TIME_HORIZON = 2050`)

| Factor | Low | Medium | High |
|---|---|---|---|
| `AI`: AI adoption and diffusion | AI stays limited to a few sectors and mostly high-income countries; slow diffusion. | Steady AI adoption across most sectors in high-income countries, partial elsewhere. | Pervasive integration of generative and autonomous AI across nearly all sectors worldwide. |
| `PROD`: Economic productivity growth | Stagnant GDP per capita growth and little convergence. | Growth roughly following historical trends, slow convergence. | Rapid GDP per capita growth and fast convergence of developing economies. |
| `EMP`: Employment and labour markets | Large-scale job displacement not offset; high unemployment. | Substantial job churn; displacement roughly offset by new jobs. | Strong labour demand; new jobs clearly exceed those displaced. |
| `INEQ`: Income inequality | Falling inequality within and between countries. | Inequality broadly at today's levels. | Widening inequality; gains concentrated among capital owners and high-skill groups. |
| `EDU`: Education and skills | Stalled educational attainment and large skill gaps. | Gradual expansion of education following historical trends. | Rapid expansion of secondary/tertiary education and widespread digital skills. |
| `ENERGY`: Energy demand | Global final energy demand below about 560 EJ/yr in 2050 (efficiency, decoupling from growth). | Global final energy demand of about 560-640 EJ/yr in 2050 (roughly historical trends). | Global final energy demand above about 640 EJ/yr in 2050 (electrification, data centres, rapid growth). |

The `ENERGY` thresholds (560 and 640 EJ/yr) split the 18 cells' 2050 final energy into three equal groups of 6.

### 4. Agent 2
- **`PERSONA`:** "You are an energy-systems and climate-mitigation analyst experienced with integrated assessment models, energy demand projections and the SSP/RCP scenario framework."
- **`CONTEXT`:** 5 background points from the SSP data (see notebook cell 6).
- **`TARGET = "ENERGY"`. Sections:** `AI -> ENERGY`, `PROD -> ENERGY`, `EMP -> ENERGY`, `INEQ -> ENERGY`, `EDU -> ENERGY`.
- **`SCALE`:** +3 strongly promotes this target state, +2 moderately promotes, +1 weakly promotes, 0 no direct influence, -1 weakly restricts, -2 moderately restricts, -3 strongly restricts this target state.
- **Task:** judge how each source state DIRECTLY promotes or restricts each state of the target factor, ignoring indirect effects. Reply as JSON with integer scores from -3 to 3 and a one-sentence `reason` per section.
- **`REGIONS`:**
  - `Global`: "Judge the world as a whole, averaging across regions."
  - `North`: "Judge from the perspective of high-income countries in the Global North."
  - `South`: "Judge from the perspective of low- and middle-income countries in the Global South, taking into account infrastructure, electricity access, finance, informal labour and institutional capacity."

### 5. Run settings
- **`GEMINI_MODEL = "gemini-3.5-flash-lite"`** (Google Gemini API, free tier), `temperature=0.7`, `response_mime_type="application/json"`. The API's returned `model_version` is saved with every answer.
- **`PANELS`:** `gemini_global` (Global), `gemini_north` (North), `gemini_south` (South).
- **`N_REPEATS = 3`, `WORKERS = 2`.**
- **Total:** 18 cells × 3 panels × 3 repeats = **162 answers**. All are `ok = True` with model version `gemini-3.5-flash-lite`.
- **Saved as:** `ai_ssp_cib/live/raw/<panel>/<cell>/r<rep>/energy__ALL.json`.

**Note on the model choice:** `gemini-3.8-flash` was tried first but was repeatedly unavailable (HTTP 503). `gemini-3.5-flash` allowed only 20 free requests per day, so Flash Lite was used. During the run, 23 answers were repeated so that every final answer has a recorded model version.

## Main findings
In the notebook's analysis, "push" for `AI -> ENERGY` with AI = High is the median score for ENERGY High minus the median score for ENERGY Low, on a −6 to +6 scale.

1. **AI is seen as raising energy demand almost everywhere.** The push is positive in 52 of 54 panel–cell combinations. Averages over the 18 cells are `global` 2.44, `north` 2.17 and `south` 2.22; the strongest is SSP5_Baseline (+5 in all three panels).
2. **Exception, SSP1_2.6:** `north` and `south` are −4 (AI lowers demand through efficiency). The `global` panel is +2, because its 3 repeats were split.
3. **No real regional difference.** The average South − North difference is 0.06. The South panel's reasons do not mention infrastructure, electricity access or finance, even though its prompt asked for them. This suggests a possible regional blind spot.
4. **Very stable answers.** The average spread across repeats is 0.02–0.32; `PROD->ENERGY` (0.28–0.32) and `INEQ->ENERGY` (0.21–0.28) are the least stable.

## Limitations
- Only one model (`gemini-3.5-flash-lite`) is used; other models may score differently.
- Answers may follow a template: "Medium" rows are often `[-1, 2, -1]`, and repeats barely vary.
- **Anchoring:** the agent often repeats the energy numbers given in `KEY_NUMBERS`.
- `ENERGY` states are defined as *global* demand, which may reduce differences between the North and South panels.
- The SSP data and models (IMAGE, MESSAGE-GLOBIOM, AIM/CGE, GCAM4, REMIND-MAGPIE) come from Global North institutions, and the agent was given world-level numbers only.

## How to reproduce
1. Download the data from the SSP Database link above:
   - **Scenarios:** filter by meta indicator "Marker" (26 scenarios)
   - **Variables:** as listed in *Data*
   - **Regions:** all 6
   - Download the CSV from the Data Table tab.
2. Save it to Google Drive as `member2_energy/ssp_data.csv`.
3. Add a free Gemini API key (from aistudio.google.com) to Colab Secrets as `GEMINI_API_KEY`.
4. Run the notebook cells in order. Answers are saved to `MyDrive/ai_ssp_cib/live/raw/<panel>/<cell>/r<rep>/energy__ALL.json`, and finished answers are skipped on reruns.

## References
- Riahi, K., et al. (2017). The Shared Socioeconomic Pathways and their energy, land use, and greenhouse gas emissions implications: An overview. *Global Environmental Change*, 42, 153–168. https://doi.org/10.1016/j.gloenvcha.2016.05.009
- Kriegler, E., et al. (2014). A new scenario framework for climate change research: the concept of shared climate policy assumptions. *Climatic Change*, 122, 401–414.
- O'Neill, B. C., et al. (2017). The roads ahead: Narratives for shared socioeconomic pathways describing world futures in the 21st century. *Global Environmental Change*, 42, 169–180.
- SSP Database (Shared Socioeconomic Pathways), Version 2.0. IIASA. https://ssp.apps.ece.iiasa.ac.at/iam-quantification-2018
- Weimer-Jehle, W. (2006). Cross-impact balances: A system-theoretical approach to cross-impact analysis. *Technological Forecasting and Social Change*, 73(4), 334–361.
