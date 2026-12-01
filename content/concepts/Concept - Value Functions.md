# Concept - Value Functions

## Summary
- Value functions are treated here as internal estimates of how promising a state, direction, or partial trajectory is, allowing an agent to learn from intermediate progress rather than waiting for a final sparse reward.

## Core Claims
- A value function can propagate useful feedback backward through long action sequences and make learning far more sample efficient than pure outcome-only reinforcement.
- Several sources in this vault suggest that human intelligence may rely on richer evaluative machinery than current ML systems typically use.
- In brains, emotions and neuromodulatory systems may be part of how value-like signals are implemented or modulated.
- Better value functions are presented as one candidate route toward more human-like continual learning and better generalization.

## Key Distinctions
- Final reward versus intermediate value estimates.
- Scalar reward signals versus richer evaluative structure.
- Generic reinforcement learning objectives versus biologically grounded motivational systems.

## Related People
- [[Person - Adam Marblestone]]

## Related Concepts
- [[Concept - Continual Learning]]
- [[Concept - Innate Reward Functions]]
- [[Concept - Learning vs Steering Subsystems]]

## Open Questions
- Are current ML value functions missing something qualitative that biological evaluative systems provide?
- How closely are emotions, dopamine, and value functions related in a usable computational picture?
- Can richer value estimation solve part of the generalization and sample-efficiency gap without requiring full brain emulation?

## Contradictions
- Some sources treat value functions as an important missing piece, while others imply that even good value estimates would not by themselves close the broader gap between current ML and human learning.
- The biological analogy is suggestive, but the mapping from dopamine or emotion to a clean ML value function remains incomplete.

## Sources
- [[Clippings/Ilya Sutskever - We’re moving from the age of scaling to the age of research]]
- [[Clippings/Richard Sutton - Father of RL thinks LLMs are a dead end]]
- [[Clippings/What Dopamine Is Doing in the Brain]]