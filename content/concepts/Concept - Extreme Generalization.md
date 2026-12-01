# Concept - Extreme Generalization

## Summary
- Extreme generalization is François Chollet's term for the ability to handle genuinely novel situations by recombining compact abstractions, rather than by interpolating within the neighborhood of familiar training examples.

## Core Claims
- Intelligence is better measured by efficient adaptation to unknown situations than by skill on fixed tasks.
- Static deep learning systems mainly achieve local generalization and remain brittle outside dense regions of prior experience.
- Novel problem solving requires on-the-fly recombination, search, or adaptation at test time.
- Benchmarks that reward memorization can hide the difference between fixed-task competence and real novelty handling.

## Key Distinctions
- Local generalization versus extreme generalization.
- Task skill versus intelligence.
- Training-time storage versus test-time recombination.

## Related People
- [[Person - François Chollet]]

## Related Concepts
- [[Concept - ARC Challenge]]
- [[Concept - Cognitive Architecture]]

## Open Questions
- Which architectural mechanisms best support recombination under novelty: search, explicit programs, memory systems, or test-time training?
- How much of human-like generalization depends on innate priors versus learned abstractions?
- Which existing benchmarks actually discriminate between memorization and fluid adaptation?

## Contradictions
- The concept is useful for separating intelligence from interpolation, but in practice the boundary between local and extreme generalization may be graded rather than sharp.

## Sources
- [[Clippings/Deep Learning limitations]]
