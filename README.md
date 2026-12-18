# LLMs in economic simulation and scientific discovery

**Alexey Osipov** · Research proposals

[Read the illustrated proposal (PDF)](proposals/research-proposal.pdf) · [Responsive HTML source](proposals/research-proposal.html) · [Vector figures](figures/)

In chess, we know who won. When we write code, a failed test tells us something went wrong. What would count as feedback for an AI agent trying to discover how a society works?

I want to build a simulated economy and use it twice. First, I would ask whether it can predict the effects of real reforms. Then I would hide the rules of the economy from an LLM and see what it can discover by running experiments.

## Part one · Simulating an economy

### 1. Can one simulation predict the effects of different reforms?

Households decide how much to work, spend and save. Firms invest and hire. A bank sets lending terms. The government collects taxes and makes transfers.

![The flow of policy decisions, payments, wages, savings and credit between the government, households, firms and a bank](figures/01-policy-validation.svg)

Suppose a country introduces subsidized mortgages for families. I would give the simulator the conditions before the reform and the new policy, then compare its forecasts with what happened next. The stronger test is whether the same environment works across countries and reforms that were held out during development.

### 2. Why are some countries rich and others poor?

Start two economies with the same population, resources, technology and GDP. Change only the risk of losing an asset. How does that change what firms invest in, and how do those decisions accumulate over decades?

![Two simulated countries differ only in the protection of property rights. The GDP paths illustrate a hypothesis.](figures/02-institutions-and-growth.svg)

The curves illustrate a hypothesis. I would compare LLM agents with agents following explicit rules to find out what the language model contributes to the explanation of growth.

## Part two · Modeling how scientific knowledge grows

### 3. Can an agent learn how its world works?

Now the simulator becomes a laboratory. I would give an agent papers that describe only some of the relationships in this world. The agent can run experiments. An independent evaluator knows the rules.

![A research agent chooses an experiment, compares the outcome with a prediction and revises its explanation](figures/03-research-feedback-loop.svg)

For example, the agent could expand access to credit while holding property rights fixed. Which firms will start investing? It must record its prediction before seeing the outcome. After the experiment it can revise its explanation and leave a finding for the next researcher to check.

### 4A. Where does synthesis end and discovery begin?

One paper describes how firms invest. Another describes how countries grow. Can the agent recover the missing link between them? Then can it predict the outcome of an intervention that none of the papers considered?

![A green line links existing findings. A second line marks a proposed discovery beyond the available evidence.](figures/04-scientific-frontier.svg)

Imagine that two countries have the same average access to credit and the same average protection of property rights. In one, the same firms enjoy both advantages. In the other, the advantages go to different firms. Can the agent explain why a reform might have different effects in the two countries and design a test of its explanation?

### 4B. How does an LLM choose a method from another field?

The [work on Erdős problem 1196](https://arxiv.org/html/2605.00301v1) suggests a question about method selection. Before a model mentions a method, could we predict its choice from the distance between internal representations of the problem and the available methods?

![A hypothetical representation space showing probability closer to Erdős problem 1196 than mathematical analysis](figures/05-method-representations.svg)

The distances are hypothetical. I would compare successful and unsuccessful attempts on the same problems, without suggesting a method to the model.

[Method selection research note](https://github.com/IzyGolstein/llm-method-selection/blob/main/erdos-method-selection-en.pdf) · [Project repository](https://github.com/IzyGolstein/llm-method-selection)

## Two smaller experiments

- [When does a simulation get the right answer for the wrong people?](proposals/behavioral-simulation.pdf) A test of overall and subgroup effects against randomized trials.
- [Can AI discover a rule missing from the literature?](proposals/ai-discovery.pdf) An experiment with two worlds that produce the same observations for different reasons.

## Related projects

- [Causal inference and policy evaluation](https://github.com/IzyGolstein/uplift-for-brave) — estimating treatment effects and comparing decisions under a fixed budget.
- [Personal AI memory](https://github.com/IzyGolstein/life-os-second-brain-starter) — selecting context for an agent and keeping track of its sources.
- [Synthetic time series](https://github.com/IzyGolstein/genrisk_lesha) — a team project on testing forecasting models under distribution shift. I worked on decomposition and evaluation metrics.
