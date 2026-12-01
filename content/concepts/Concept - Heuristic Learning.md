# Concept - Heuristic Learning

## Summary
- Heuristic learning is the idea that a coding agent can improve behavior over time by editing code, tests, state readers, and memory instead of updating neural-network weights.

## Core Claims
- The maintained object is a software system rather than a parametric policy alone.
- Regression tests, logs, replays, and experiment records act as explicit memory that can preserve old capabilities.
- Continual improvement depends on both absorbing new failures and compressing accumulated patches back into simpler structure.
- Coding agents change the maintenance economics of heuristics, making some rule-based systems newly worth owning.

## Key Distinctions
- Heuristic learning versus deep reinforcement learning.
- Rules as isolated hacks versus rules embedded in a maintained system with feedback and tests.
- Remembering in hidden weights versus remembering in explicit artifacts such as tests, traces, and diffs.

## Related People
- Jiayi Weng

## Related Concepts
- [[Concept - Continual Learning]]
- [[Concept - Cognitive Architecture]]

## Open Questions
- How far can heuristic learning scale before coupling complexity overwhelms the coding agent maintaining it?
- Which tasks are best handled by code-level adaptation and which still require learned representations?
- What is the right interface between heuristic systems and periodically updated neural models?

## Contradictions
- The approach is pitched as a learning paradigm, but it remains unclear whether it should be treated as a general route to intelligence or as a powerful engineering regime for a narrower class of environments.

## Sources
- [[Clippings/Learning Beyond Gradients]]
