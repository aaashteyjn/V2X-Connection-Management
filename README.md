# V2X Connection Management Using Reinforcement Learning

Bachelor's thesis research · RUDN University · 2026

**Alina Dobershtein** | Supervisor: Vyacheslav O. Begishev

## Research overview

Adaptive selection of signal propagation paths in vehicular communication networks, motivated by 5G NR Sidelink and terahertz communication. The Python simulation uses tabular Q-learning to balance modeled throughput, latency, outages and path switching.

![V2X communication overview](figures/v2x_architecture.jpg)

## Model

The state consists of discretized distance, relative speed, traffic density, LoS blockage and road scenario (162 possible combinations). Four actions select direct LoS, side reflection, rear reflection or under-vehicle propagation. The reward is `throughput - 0.7 * delay - 15 * outage - handover`.

## Final thesis experiments

The main notebook trains for 5,000 episodes per scenario (60 steps each), evaluates for 1,500 episodes per policy, and uses learning rate 0.15, discount factor 0.95 and epsilon decreasing from 1.0 toward 0.05. The function default of 4,000 episodes is overridden by the experiment driver.

### Archived notebook results

| Scenario | Q-learning reward | Always LoS reward | Rule-based reward | Q-learning outage | Always LoS outage | Rule-based outage |
|---|---:|---:|---:|---:|---:|---:|
| Highway | 83.06 | -406.56 | 75.19 | 20.47% | 47.11% | 21.64% |
| Urban | 78.57 | -756.32 | 106.04 | 18.68% | 67.97% | 16.40% |
| Suburban | 109.23 | -238.61 | 104.19 | 19.39% | 36.68% | 20.21% |

Q-learning improves both metrics relative to Always LoS in all scenarios, and relative to the rule-based baseline in highway and suburban scenarios. The rule-based baseline performs better in urban conditions. These are archived results, not a new independent replication. [CSV](results/archived_metrics.csv).

## Publication

A. S. Dobershtein and V. O. Begishev, **A Model of Adaptive Connection Management in V2X Communication Systems Based on 5G NR Sidelink**, ITTMM 2026, Moscow, April 13–18, pp. 109–114. ISBN 978-5-209-12948-6. First and corresponding author: A. S. Dobershtein (methodology and original draft).

The conference paper describes an earlier two-scenario study, reporting 10,000 total training episodes and different learning parameters. Its plots are not the final thesis evaluation.

![Conference highway learning curve](figures/conference_q_highway.jpg)
![Conference urban learning curve](figures/conference_q_urban.jpg)

- [Official proceedings](https://events.rudn.su/event/306/attachments/1167/2729/ittmm-2026.pdf)
- [Published article (Russian)](publication/paper_ru.pdf) · [Unofficial English translation](publication/paper_en.pdf)
- [Poster (Russian)](publication/poster_ru.pdf) · [Unofficial English translation](publication/poster_en.pdf)
- [Publication portfolio](publication/research_publication_portfolio.pdf)

## Run the simulation

```bash
pip install -r requirements.txt
jupyter notebook
```

Open `notebooks/thesis.ipynb` and execute cells sequentially. Full training may take several minutes. The original notebook seeds the environment but not Python's exploration RNG, so exact numerical replication is not guaranteed. The evaluation uses a shared sequential environment RNG across policies rather than paired identical trajectories.

## Repository contents

- `notebooks/`: final thesis simulation
- `experiments/`: historical exploratory notebook; incomplete, not required for the main model
- `figures/`: diagrams and conference learning curves
- `results/`: archived evaluation metrics
- `docs/`: [thesis](docs/thesis_ru.pdf), [defense slides](docs/defense_slides_ru.pdf), [English glossary](docs/glossary_en.docx), [English defense script](docs/defense_script_en.docx)
- `publication/`: paper, poster and translations

## Limitations

This is a simplified stochastic simulation, not a standards-compliant 5G protocol stack or measured radio-channel model. Throughput and latency are modeled quantities. The reward includes switching cost while previous action is not part of the tabular state; thus the state representation is approximate. No claim of universal superiority or formal convergence is made.

## Contact

[ResearchGate](https://www.researchgate.net/profile/Alina-Dobershtein) · [Email](mailto:adobershteyjn@gmail.com)

The article is CC BY 4.0 as indicated in the supplied publication. No blanket code or document license is asserted.
