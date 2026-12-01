# Concept - Energy-Based Learning

## Summary
- Energy-based learning is treated here as a general learning framework in which a model assigns low energy to compatible states and high energy to incompatible ones, offering a broader alternative to one-step supervised prediction objectives such as next-token prediction.

## Core Claims
- Energy-based formulations are attractive when the target is not just forward prediction but richer inference over compatible world states, actions, and representations.
- The framework matters in this vault because it points toward objectives that can score whole configurations rather than only emit locally correct outputs.
- Compared with narrow autoregressive training, energy-based learning suggests a more flexible route to joint modeling, constraint satisfaction, and omnidirectional prediction.
- In brain-inspired AI discussions, energy-based approaches are often relevant because they look closer to a system that settles into coherent states than to a model trained only to continue text.

## Key Distinctions
- Joint compatibility scoring versus one-direction next-step prediction.
- Inference over whole states versus emitting only the next output token.
- General objective families versus a specific large-language-model training recipe.

## Related People
- [[Person - Adam Marblestone]]

## Related Concepts
- [[Concept - Cognitive Architecture]]
- [[Concept - Continual Learning]]
- [[Concept - Innate Reward Functions]]

## Open Questions
- Can energy-based approaches scale competitively with current generative model training regimes?
- Do these objectives better capture the kinds of inference biological systems perform?
- Is energy-based learning mainly a conceptual correction, or does it point to practical training strategies for future frontier systems?

## Contradictions
- Energy-based learning is often appealing at the level of theory, but this does not by itself show that it is the missing ingredient behind biological sample efficiency.
- In this source cluster, it functions more as a promising objective family than as a settled answer to the limits of current LLMs.

## Sources
- [[Clippings/A Tutorial on Energy-Based Learning]]
- [[Clippings/Adam Marblestone — AI is missing something fundamental about the brain]]
