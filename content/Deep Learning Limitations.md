# Deep Learning Limitations

## Summary
- This source is a compact statement of François Chollet's long-running critique that contemporary deep learning remains a powerful form of cognitive automation without reaching the kind of flexible abstraction and novelty-handling that characterizes intelligence.
- The article's main point is that scaling parametric models improves memorization and interpolation, but does not solve three deeper problems: adaptation to novelty, robustness to presentation changes, and acquisition of truly generalizable programs.
- In this vault, it matters because it provides a clear conceptual frame linking ARC, test-time adaptation, and the difference between local generalization and broader fluid intelligence.

## Central Argument
- Deep learning is described as a static fitted database: powerful at retrieving and recombining familiar patterns, but weak at handling substantially novel cases that were not represented during training.
- This limitation shows up in several ways. Models are brittle under small prompt or framing changes, weak at exact algorithmic reasoning, and unable to synthesize genuinely new procedures on the fly.
- The article argues that benchmark gains from scale are often misread because many benchmarks are effectively memorization tests. Scaling improves stored coverage without fixing the core limitations of a static parametric curve.
- Chollet's alternative framing is that intelligence should be measured by how efficiently a system converts limited prior information into successful behavior on new tasks the system and its creators could not have anticipated.
- That motivates ARC-AGI as a benchmark aimed at fluid abstraction and reasoning under novelty, and it motivates the recent shift toward test-time adaptation, where models search or learn during the task instead of relying only on frozen weights.

## Key Distinctions
- Automation versus intelligence: solving a fixed task is not the same as building a system that can adapt to unknown unknowns.
- Local versus extreme generalization: deep learning interpolates within known manifolds, while intelligence requires broader recombination under novelty.
- Training-time abstraction versus test-time recombination: static deep models may compress useful abstractions, but they lack sufficient on-the-fly recomposition.
- Scale versus paradigm change: larger models can improve benchmark performance without addressing the underlying representational and adaptation limits.

## Why This Source Matters
- It offers one of the clearest formulations in this vault of why static pretraining alone is unlikely to yield human-like generalization.
- It provides a bridge between theoretical critique and a concrete benchmark program through ARC-AGI and ARC Prize.
- It reframes current progress in reasoning models as evidence for test-time adaptation rather than as a simple continuation of scaling.
- It helps separate two questions that are often conflated: whether current systems are useful and whether they instantiate intelligence in the stronger sense.

## Tensions And Caveats
- The critique is directionally strong, but some claims are framed at a high level and leave open which hybrid architectures could escape the limitations described.
- ARC is useful as a stress test for novelty and recombination, but it does not by itself define the whole space of intelligence.
- The article is partly polemical by design, so it emphasizes the limits of deep learning more than the practical value of current systems.

## Connected Concepts
- [[Concept - Extreme Generalization]]
- [[Concept - ARC Challenge]]
- [[Concept - Cognitive Architecture]]

## Connected People
- [[Person - François Chollet]]

## Related Sources
- [[Clippings/Deep Learning limitations]]
- [[Clippings/Introduction — Program synthesis and the ARC challenge]]
- [[Clippings/Ilya Sutskever - We’re moving from the age of scaling to the age of research]]

## Sources
- [[Clippings/Deep Learning limitations]]
