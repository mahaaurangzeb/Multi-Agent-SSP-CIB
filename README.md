# Multi-Agent SSP-CIB
 
**Exploring Artificial Intelligence as a Driver of Change in the Shared Socioeconomic Pathways (SSPs)**
 
Hadi Kashif Naim, Maha Aurangzeb, Yusra Ahmed, Zainab

ENGG562 / ENV462, Lahore University of Management Sciences (LUMS), Fall 2026
 
---
 
## Overview
 
The SSPs describe five possible futures for society, but they were written before the recent wave of AI and treat technology as background. This project asks how AI could change those futures, and whether that change looks different from the Global North and the Global South.
 
We built panels of role-based AI agents (Economy & Labour, Energy & Climate, Technology & Social) and asked them to fill Cross-Impact Balance (CIB) matrices for every feasible SSP scenario cell (SSP × climate target). CIB then finds the combinations of factors that are internally consistent. Finally, we compared the agents' judgements with those of human respondents from a short survey.
 
## Method in brief
 
| Step | What we did |
|---|---|
| Factors | 6 factors (AI, Productivity, Employment, Inequality, Education, Energy), each with Low / Medium / High states |
| Scenario cells | 18 feasible SSP × climate target cells (SSP3 cannot reach 2.6; SSP1 has no 6.0) |
| Regional framings | Each cell judged from 3 viewpoints: Global, Global North, Global South (54 matrices in total) |
| Agents | `gemini-3.5-flash-lite`, temperature 0.7, JSON output, free tier; each question asked 3 times and the median kept |
| Scores | Cross-impact scores from −3 (strongly hinders) to +3 (strongly promotes) |
| CIB | Brute-force check of all 729 factor combinations to find consistent scenarios |
| Human comparison | Qualtrics survey with 3 routes (technology, energy, economy) across 4 anchor cells (SSP1-2.6, SSP2-4.5, SSP3-Baseline, SSP5-Baseline); 18 respondents gave ratings |
 
## Key findings
 
- **AI pushes productivity up and employment down in every SSP.** The average AI → Employment push is −3.1 across all 18 cells; it is strongest in fossil-fuelled, high-growth worlds (SSP5).
- **CIB finds a small number of consistent futures**, mainly high-AI growth with either low or high inequality. Sensitivity checks kept 68–75% of the consistent scenarios.
- **The agents barely change their answers between Global North and Global South framings.** 76% of scores are identical (energy 85%, technology 81%, economy 70%), and push values correlate at r = 0.92. South-specific issues such as informal labour, infrastructure, electricity access and remittances are rarely or never mentioned.
- **The agents and the human respondents mostly agree on direction** (7 of 10 links) but the agents give stronger effects.
 
These results come from a small, exploratory study. The agent outputs and the survey sample (n = 18) both need further validation before they can support policy conclusions.
 
## Repository structure
 
Each member's work is in its own folder:
 
| Folder | Contents |
|---|---|
| `member1_economy/` | Agent 1: Economy & Labour |
| `member2_energy/` | Agent 2: Energy & Climate |
| `member3_tech/` | Agent 3: Technology & Social |
| `member4_cib/` | Orchestration, CIB analysis, survey and comparison |
 
## How to run
 
1. Open a notebook in Google Colab.
2. Get a free Gemini API key and add it to **Colab Secrets** (the key icon in the left sidebar). Never paste the key into the code.
3. Run the cells from top to bottom. Each agent notebook saves its scores as CSV files, which the CIB notebook then reads.
 
## Data and privacy
 
- No API keys are stored in this repository.
- The raw survey export is **not** included, as it contains response metadata. Only cleaned, anonymised scores are shared.
- The survey was run by the project team and is not part of any official institutional survey.
 
## Limitations
 
- LLM judgements may reflect the training data's Global North bias and tend to repeat similar answers.
- One model only; results may differ with other models or prompts.
- Small human sample, unevenly spread across routes (the energy route had 2 respondents).
- The survey did not record which scenario cell each respondent saw.
 
## Term paper
 
The full write-up, *Exploring Artificial Intelligence as a Driver of Change in Shared Socioeconomic Pathways*, was submitted on 25 December 2026.
 
## AI use
 
Gemini was used as the expert agents in this study. AI assistants were also used to help comment code and to edit the writing. All results were checked by the team.
 
