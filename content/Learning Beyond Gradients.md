# Learning Beyond Gradients

## Summary
- This source argues that coding agents make a neglected class of programmatic heuristics newly viable as learning systems, because rules, tests, logs, and replays can now be maintained and improved continuously instead of by hand.
- The central proposal is [[Concept - Heuristic Learning]]: a process in which a coding agent updates code rather than network weights, turning a policy into a maintained software artifact with explicit memory, evaluation traces, and regression machinery.
- In this vault, the article matters because it reframes continual learning as a software-maintenance problem as much as a parameter-update problem, and because it offers a concrete counterpoint to the assumption that progress must come only from larger neural models.

## Central Argument
- The article starts from an empirical anomaly: coding agents can iteratively improve rule-based control systems in environments like Breakout, Ant, and HalfCheetah without retraining neural networks.
- What improves over time is not just a policy function but a whole software stack: detectors, tests, video review, logs, experiment records, memory, and update pathways.
- That motivates a distinction between a one-off heuristic and a maintained Heuristic System. A single rule is brittle, but a rule set connected to failure records, regression checks, and a coding agent can keep absorbing feedback.
- This makes heuristic methods newly interesting because coding agents change the historical bottleneck. The problem with expert systems was not only representational weakness; it was also the maintenance burden of manually extending and debugging them.
- The strongest claim is not that programmatic heuristics replace neural networks everywhere. It is that they may become an important route for online learning, local adaptation, and continual improvement in domains where behavior can be iterated on, tested, replayed, and decomposed.

## Key Distinctions
- Deep RL versus Heuristic Learning: the former updates neural-network parameters, while the latter updates code, tests, memory, and explicit decision procedures.
- Policy versus system: a policy file alone is not a Heuristic System unless it is tied to readable state, feedback channels, stored failures, and an update loop.
- Forgetting in weights versus forgetting in engineering: HL can still fail, but its failures appear as broken interfaces, missing tests, overfit rules, or accumulated complexity rather than silent representational drift alone.
- Growth versus compression: continual accumulation of patches is not enough; the system also needs periodic simplification to remain maintainable.

## Why This Source Matters
- It gives a concrete, current argument for why agentic coding could alter the design space of learning systems rather than merely accelerate software production.
- It turns continual learning into a more explicit and inspectable problem: the memory of the system can live in tests, traces, rule sets, and diffs, not only in hidden weights.
- It connects naturally to this vault's recurring interest in continual learning, tool use, modularity, and the limits of static pretrained systems.
- It also sharpens a useful engineering question: how much intelligence can be externalized into tools, logs, tests, and modular code structure before a model update is required?

## Tensions And Caveats
- The examples are striking but selective. It remains unclear how often HL can match or exceed learned policies once perceptual difficulty, long horizons, or partial observability rise sharply.
- The proposal can sound broader than the evidence warrants. Strong environment-specific heuristics do not by themselves establish a general theory of intelligence.
- The account risks underplaying how much neural perception, representation learning, or search still does in hard domains.
- HL inherits classical software risks: complexity creep, brittle interfaces, loophole exploitation, and local overfitting to tests or seeds.

## Connected Concepts
- [[Concept - Heuristic Learning]]
- [[Concept - Continual Learning]]
- [[Concept - Cognitive Architecture]]

## Related Sources
- [[Clippings/Learning Beyond Gradients]]
- [[Clippings/Ilya Sutskever - We’re moving from the age of scaling to the age of research]]
- [[Clippings/Richard Sutton - Father of RL thinks LLMs are a dead end]]

## Sources
- [[Clippings/Learning Beyond Gradients]]
