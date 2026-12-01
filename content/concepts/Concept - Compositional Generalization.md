# Concept - Compositional Generalization

## Summary
- Compositional generalization means correctly handling new **combinations** or **longer chains** of primitives seen in training. It is contrasted with interpolation, which means doing well on inputs that resemble the training distribution.
- The main empirical reference in this vault is [[Faith and Fate - Limits of Transformers on Compositionality]]. Its finding is that LLM accuracy collapses as computation graphs grow past what was seen in training.

## Core Claims
- Transformers fine-tuned on multiplication, logic-grid puzzles and DP problems do well in distribution and fail on larger or differently shaped computation graphs, even with scratchpad supervision.
- Correct outputs correlate with training-seen subgraphs. The authors call this "linearized subgraph matching."
- With a fixed per-step error ε and no recovery, end-to-end success is (1−ε)ⁿ, so long computations need error correction.
- *(Inference)* Later work on digit reversal, per-digit position embeddings and RASP-L suggests much of the failure comes from format and representation, not an architectural impossibility.

## Key Distinctions
- Interpolation vs systematic composition.
- Length generalization (more steps) vs composition generalization (new combinations at the same length).
- Behavioural failure vs mechanistic claim (what the model actually computes internally).
- Learning the algorithm (induction) vs executing it reliably vs detecting and repairing errors (control).
- Expressivity (can the architecture represent it?) vs learnability (does training find it?).

## Related People
- [[Person - François Chollet]]

## Related Concepts
- [[Concept - Extreme Generalization]]
- [[Concept - Solomonoff Induction]]
- [[Concept - Program Synthesis]]
- [[Concept - System 2 Reasoning]]
- [[Concept - Symbolic vs Subsymbolic Methods]]

## Open Questions
- Which matters most: the representation, the training objective (no simplicity prior), or inference-time computation?
- Can intermediate-state probes and causal patching tell a learned-but-noisy algorithm apart from a set of shortcuts?

## Contradictions
- Faith and Fate frames the limits as inherent to transformers. The length-generalization literature (cited from memory) shows large gains from format and position-encoding changes alone. *(Inference: unresolved tension.)*

## Sources
- [[Clippings/Faith and Fate - ChatGPT analysis]]
- Dziri et al., NeurIPS 2023, arXiv:2305.18654 (external)
