# Concept - Softmax

## Summary
- Softmax is the standard way to convert unconstrained class scores into a categorical probability distribution over mutually exclusive outcomes. In this vault, its importance is not just computational convenience but the probabilistic interpretation it gives to the output layer of a classifier.
- Historically, Bridle matters because he helped make explicit the modern neural-network classification head: logits mapped through a normalized exponential and trained with probability scoring or cross-entropy rather than squared error.

## Core Claims
- Softmax is the natural output map when a model should represent $P(C_i \mid x)$ over mutually exclusive classes.
- The exponential form is principled because it yields normalized Gibbs-style probabilities and turns logit differences into odds ratios.
- Softmax plus cross-entropy gives the unusually simple gradient $\partial L / \partial z_i = p_i - y_i$.
- The pairing between softmax outputs and negative log-likelihood links neural-network classification to multiclass logistic regression and categorical probabilistic modeling.
- Bridle's contribution is best understood as importing this probabilistic framing directly into feedforward neural networks.

## Key Distinctions
- Softmax versus independent sigmoids.
  - Softmax is for mutually exclusive classes.
  - Independent sigmoids are for multi-label settings where several labels can be true at once.
- Probability-shaped versus calibrated.
  - Softmax guarantees non-negativity and normalization.
  - It does not guarantee that confidence scores are well calibrated under shift or misspecification.
- Hard argmax versus soft argmax.
  - Argmax picks only the top class and is not differentiable.
  - Softmax preserves differentiability and exposes the full class distribution.
- Squared error versus cross-entropy.
  - Squared error can train a classifier, but it is not the natural likelihood-based loss for categorical targets.
  - Cross-entropy is the negative log-likelihood under a categorical model.

## Related People
- John Bridle
- Christopher Bishop

## Related Concepts
- [[Concept - Energy-Based Learning]]
- [[Concept - The Two-Phase Shape of ML Programs]]
- [[Concept - Value Functions]]

## Open Questions
- How much of softmax's dominance is due to mathematical naturalness versus the contingent historical success of likelihood-based classification pipelines?
- What are the best alternatives when labels are structured, hierarchical, open-set, or poorly calibrated under shift?
- Which modern uncertainty methods genuinely improve on softmax confidence rather than only post-process it?

## Contradictions
- Softmax is principled for closed-set categorical classification, but it is often treated too casually as if it also solved uncertainty estimation.
- The maximum-entropy derivation is real, but it should not be overstated as the only conceptual origin of softmax.
- Bridle deserves major historical credit, but the broader statistical lineage also matters.

## Sources
- [[Clippings/Softmax, Bridle, and Probabilistic Classification]]
