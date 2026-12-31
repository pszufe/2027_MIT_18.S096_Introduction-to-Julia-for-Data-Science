# Introduction to Julia for Data Science

## Queue simulation: how many agents does a call center need?

Day 3 (Thursday, January 21, 2027, 11:00–12:30 EST)

**Lecturer** Bartek Wiśnicki

### Teaching objectives:
- Student will understand why queues form even when capacity exceeds average demand.
- Student will be able to build a queue simulator in Julia and check it by hand and against theory.
- Student will be able to report simulation results together with their uncertainty.
- Student will be able to use a simulation to choose a team size, by cost or by a service target.
- Student will be able to extend a model step by step (priorities, callers who hang up, failures) and check each step.

### The problem

Calls arrive at random and take a random time to handle. Callers who find every agent busy wait in a queue. More agents mean shorter waits but higher wage costs. How many agents should be on shift?

The same question appears at bank branches, emergency departments, supermarket checkouts, help desks and computer servers.

### Background

With 100 calls per hour and 6 minutes per call, there are 10 agents' worth of work at any moment. Ten agents are therefore not enough, and eleven sounds sufficient. It is not: with 11 agents the average wait is about 4 minutes, with 14 about 16 seconds. Randomness creates queues even when capacity exceeds average demand.

The classical tool is the Erlang C formula, which assumes random (Poisson) arrivals, exponential call lengths, identical agents and callers who never hang up. Simulation can drop such assumptions.

### Agenda
1. The problem, and three ways to answer it: arithmetic, formula, simulation.
2. A queue simulator, checked on five customers that can be followed by hand.
3. Random calls, repeated runs and uncertainty.
4. Validation against the Erlang C formula, and call lengths for which it no longer applies.
5. Choosing the team size by cost, then by a service target (80% of calls answered within 20 seconds).
6. VIP customers: who gains and who pays.
7. A shift plan for a whole day, and one large team against two small ones.
8. Callers who hang up, and recovery after a failure.
9. Using the method with real data, and a case to solve in pairs.

The notebook also has short exercises in most sections and extra ones at the end.

### Main results

| Question | Answer |
|---|---|
| Average wait with 11, 12, 13, 14 agents (theory) | 4.1, 1.3, 0.57, 0.26 minutes |
| Cheapest team (40 USD per agent-hour, 1 USD per minute of waiting) | 13 agents |
| Smallest team that answers 80% of calls within 20 seconds | 14 agents |
| Callers who hang up with 11 agents (patience 5 minutes on average) | about 9% |

The cost and patience figures are illustrative assumptions, not industry data. The notebook generates all its data.

### How to run

Install Julia as described in the [installation instructions](../Day-1a_Quick-introduction-to-Julia/README.md#installation-instructions). Then open a terminal in this folder and start Julia:

```sh
julia --project
```

Install the packages (needed once, takes several minutes) and open Jupyter:

```julia
using Pkg
Pkg.instantiate()

using IJulia
notebook(dir=".")
```

Open `queue_staffing.ipynb` and run the cells in order.

### Limitations

All agents are equally fast, callers who hang up do not call again, and each hour of the shift plan is treated on its own. Callers hang up only in section 13 and in part of the final case.

[Course schedule](../README.md#schedule)
