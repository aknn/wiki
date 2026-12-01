# Concept - Concentration Inequalities

## Summary
- Concentration inequalities are a family of results that bound how far a random quantity can deviate from its typical value, with the strength of the bound improving as we assume more structure such as finite variance, independence, boundedness, martingale structure, limited sensitivity, or product-space geometry.

## Core Claims
- These inequalities are best understood as a hierarchy rather than a disconnected list of theorems.
- Markov's inequality is the most general starting point because it needs only a nonnegative random variable with finite expectation.
- Chebyshev's inequality upgrades Markov by applying it to squared deviation from the mean, giving a variance-controlled bound on fluctuations.
- Hoeffding's inequality shows that independent bounded sums can exhibit exponential concentration rather than only polynomial decay.
- Bernstein's inequality improves on Hoeffding when variance is small relative to the worst-case range, so the bound tracks the actual scale of fluctuation more closely.
- Azuma's inequality shows that martingale structure with bounded increments can substitute for independence in obtaining sharp concentration.
- McDiarmid's inequality extends the same concentration intuition to functions of many independent inputs when no single coordinate can move the output very much.
- Talagrand's inequality demonstrates that the geometry of product-space functions can yield stronger concentration than variance-only or coordinate-wise arguments would suggest.

## Key Distinctions
- Polynomial tails from low-order moment control versus exponential tails from independence or bounded increment structure.
- Distribution-free variance bounds versus sharper results that depend on boundedness, variance proxies, or geometric properties.
- Concentration for sums of random variables versus concentration for general functions of many variables.
- Independence-based arguments versus martingale-based arguments.
- Coordinate-wise sensitivity control versus deeper product-space geometry.

## Related People
- None linked yet.

## Related Concepts
- None linked yet.

## Open Questions
- Which assumptions are actually available in a given modeling problem: only moments, or stronger structural conditions such as boundedness and independence?
- When is a bounded-differences argument too coarse relative to the actual geometry of the function being studied?
- Which modern machine learning generalization and stability arguments are best seen as direct descendants of these concentration results?

## Contradictions
- Greater generality usually produces weaker tails, so the most assumption-light theorem is rarely the sharpest one.
- A variance bound can certify concentration in a formal sense while still being too loose to describe realistic finite-sample behavior.
- Independence is powerful, but Azuma and related results show it is not the only path to strong concentration.

## Sources
- [[Clippings/Concentration Inequalities - Chebyshev Is Only the Beginning]]