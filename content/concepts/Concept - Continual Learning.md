# Concept - Continual Learning

## Summary
- Continual learning is treated here as the missing ability for an intelligence to keep learning during deployment from its ongoing interaction with the world, instead of freezing after a pretraining phase and relying only on context-window adaptation.

## Core Claims
- Human and animal intelligence depends on learning during life, not just on a one-time training stage.
- Several sources in this vault treat continual learning as a stronger dividing line between current LLMs and biological intelligence than raw task performance on benchmarks.
- A system that can learn continually needs goals, evaluative signals, and mechanisms for incorporating new experience without catastrophically overwriting older knowledge.
- Continual learning is tied to deployment: the agent improves by doing jobs, encountering consequences, and folding those consequences back into its policy or world model.

## Key Distinctions
- Pretraining plus in-context adaptation versus genuine online learning.
- Static knowledge recall versus learning from consequences.
- Deployment as inference only versus deployment as continued training.

## Related People
- [[Person - Adam Marblestone]]

## Related Concepts
- [[Concept - Cognitive Architecture]]
- [[Concept - Innate Reward Functions]]
- [[Concept - Value Functions]]

## Open Questions
- Can current large-model architectures be extended into robust continual learners, or does this require a more fundamental redesign?
- What learning mechanisms allow continual adaptation without catastrophic forgetting?
- How much of human-like continual learning depends on richer value signals rather than memory alone?

## Contradictions
- Some sources treat continual learning as a missing component that can be added onto existing systems, while others treat its absence as evidence that current systems are built on the wrong foundation.
- It remains unclear whether biology's version of continual learning is best modeled as reinforcement learning, distillation, memory consolidation, or some broader family of processes.

## Sources
- [[Clippings/Ilya Sutskever - We’re moving from the age of scaling to the age of research]]
- [[Clippings/Richard Sutton - Father of RL thinks LLMs are a dead end]]
- [[Clippings/Andrej Karpathy - AGI is still a decade away]]