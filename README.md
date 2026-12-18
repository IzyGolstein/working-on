# What I’m working on

**Alexey Osipov** · Behavioral simulation, causal inference and AI for scientific discovery

I build tools that let AI agents run experiments. I’m interested in what it would take to trust an agent with the next decision — which experiment to run and what to conclude from it.

These are research proposals. The examples below use hypothetical data and simulated worlds.

## 1. Can a simulation get the average right and still mislead us?

Imagine offering couriers a bonus for working an evening shift. A model predicts a rise in participation of two percentage points. A randomized trial gives exactly the same estimate. Now suppose we can afford to offer the bonus to only half the couriers.

| Change in participation | Occasional couriers | Regular couriers | Overall |
|:---|---:|---:|---:|
| Simulation | +5 pp | −1 pp | **+2 pp** |
| Randomized trial | −1 pp | +5 pp | **+2 pp** |

The groups are equally large. Following the simulation would cost six shifts per hundred offers compared with targeting the other group. I would test how often this happens by freezing predictions before revealing trial outcomes and comparing the resulting decisions under a fixed budget.

[Read the one-page proposal](proposals/behavioral-simulation.pdf) · [Related code for policy evaluation](https://github.com/IzyGolstein/uplift-for-brave)

## 2. Can an agent discover a rule missing from its library?

Give an agent the same papers in two simulated economies. In both, firms with stronger property rights borrow more and invest more. The agent gets five experiments to work out why.

| Hidden mechanism | What happens if every firm gets equal access to credit? |
|:---|:---|
| Firms can keep more of the returns on their investments. | The investment gap persists. |
| Stronger rights help firms borrow by making collateral more secure. This is the only channel. | The gap closes. |

The agent has to design its own test. I would measure whether it can predict unseen interventions and whether a second agent can use its notes to learn faster in a new economy. Changing the underlying rules would test when the second agent knows to question an inherited finding.

[Read the one-page proposal](proposals/ai-discovery.pdf)

## 3. How does a language model choose a method?

Sometimes a problem in one field becomes tractable with a method from another. Can we predict which approach a model will take from its internal representations before it names the method? I would compare successful and unsuccessful attempts on the same problems to separate method selection from success.

[Read the research note on method selection](https://github.com/IzyGolstein/llm-method-selection/blob/main/erdos-method-selection-en.pdf) · [Project repository](https://github.com/IzyGolstein/llm-method-selection)

## Related projects

- [Personal AI memory](https://github.com/IzyGolstein/life-os-second-brain-starter) — a starter kit for giving agents access to selected context and keeping track of its sources.
- [Synthetic time series](https://github.com/IzyGolstein/genrisk_lesha) — a team project on testing forecasting models under distribution shift. I worked on decomposition and evaluation metrics.
