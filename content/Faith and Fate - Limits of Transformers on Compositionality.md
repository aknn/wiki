# Faith and Fate - Limits of Transformers on Compositionality

> Dziri et al., NeurIPS 2023 · arXiv:2305.18654 · models: GPT-3, GPT-3.5, GPT-4 (prompted) and fine-tuned GPT-3
> Notes status: my own read, cross-checked against a ChatGPT analysis ([[Clippings/Faith and Fate - ChatGPT analysis]]). Lines marked *(Inference)* are my interpretation, not the paper's claims.

## Summary
- Question: when an LLM solves a multi-step problem, has it learned the **procedure**, or a large stock of **pattern fragments** that usually produce the right answer?
- Method: turn each task into a **computation graph** and measure accuracy as the graph grows in depth/width.
- Finding: accuracy collapses once the graph is bigger or shaped differently than anything in training, even with scratchpads and heavy fine-tuning. Correct answers mostly come from cases whose sub-computations appeared in training.
- Authors' reading: transformers solve compositional tasks by **"linearized subgraph matching"**, not by learning the general algorithm. Theory says error compounding makes long computations fail anyway.
- My one-line take: the **behavioural** result holds up well. The **mechanistic** claim and the "inherent limits of transformers" framing don't. Work from 2023–24 on length generalization shows the failure depends heavily on data format and position encoding.

## Setup

### Three tasks
| Task | What composes | Why chosen |
|---|---|---|
| Multi-digit multiplication (k × m digits) | one-digit products → carries → partial-sum additions | a familiar algorithm that is easy to scale |
| Einstein's puzzle (logic grid) | applying constraints → eliminating options | a multi-hop logical deduction |
| Dynamic programming (max-sum subsequence with no two adjacent elements) | a recurrence over prefixes | a classic iterated-function computation |

### Computation graph G = (V, E)
- Nodes = intermediate values or primitive operations. Edges = data dependencies.
- **Reasoning depth** = longest path, i.e. how many steps have to happen in sequence.
- **Reasoning width** = how many nodes sit at the same depth, i.e. how much state is held at once.
- **Average parallelism** = |V| / depth.
- This lets them diagnose step by step: they check *which node* first goes wrong, not just whether the final answer is right.

### Training/prompting regimes
- Zero-shot, few-shot, few-shot with a scratchpad (chain of thought), and fine-tuning on Q→A pairs and on Q→full-scratchpad pairs.
- Main fine-tuning result: GPT-3 fine-tuned on about **1.8M** multiplication examples does very well **in distribution** (problem sizes it trained on) and **fails on larger sizes**. The scratchpad version helps in distribution but doesn't rescue the larger sizes.

## Key Empirical Findings
1. **Accuracy falls sharply, not gradually, with graph complexity.** The drop happens across all three tasks and all regimes, GPT-4 included.
2. **Out-of-distribution failure even with full supervision of the procedure.** Training on step-by-step solutions doesn't produce length generalization. This is the most important result. *(Inference)* Teaching the steps is not the same as learning the loop.
3. **Information-gain analysis.** Some output positions can be predicted from small input slices. For example, the last digit of a product depends only on the last digits of the inputs, and the leading digits depend roughly on the leading digits. Models get those positions right and the **middle digits wrong**. That is what you'd expect from a system using local correlations instead of carries.
4. **Error taxonomy on the graph:**
   - *Local error*: one wrong node even though its inputs were right.
   - *Propagation error*: a wrong node caused by a wrong input upstream.
   - *Restoration error*: a correct final answer despite wrong intermediate steps. This points to shortcuts or memorization, because a real procedure can't recover from a corrupted intermediate state by chance.
5. **Correct answers track training coverage.** Fully correct computations happen far more often when the relevant subgraphs appeared in the training data. That is the basis of the "subgraph matching" claim.

## The Theory (§4): Compounding Errors
- **Simple model:** n independent steps, each failing with probability ε, and no recovery:
  - P(correct) = (1 − ε)ⁿ ≈ e^(−εn)
  - ε = 0.01, n = 100 gives about **0.366**. ε = 0.01, n = 1000 gives about 4×10⁻⁵.
  - To get 99% end-to-end over n steps you need ε ≲ 0.01/n. For 1000 steps that is ε ≈ 10⁻⁵ per step.
- **Iterated-function version:** each step's output feeds the next step, and a wrong state can sometimes land back on a correct one (restoration). Unless the recovery probability is high, success still decays exponentially in n.
- **What it shows:** any *noisy* executor with a fixed error rate per step can't run arbitrarily long computations without error correction.
- **What it doesn't show** *(Inference)*:
  - It isn't specific to transformers. Humans multiplying 20-digit numbers in their head fall under the same bound, and CPUs escape it only because ε is about 10⁻¹⁷ and they use ECC.
  - The more damning empirical point is that **ε isn't constant**. It rises sharply out of distribution, for example at digit positions the model never trained on. The theory assumes a fixed ε. The data show ε depends on how familiar the step is, and that is the real evidence against learning the algorithm.
  - The fix the theory points to is **verification and correction**, which lowers effective ε and raises recovery probability. The model doesn't have to be perfect at each step.

## My Critique

### Strong
- The computation-graph framing is the lasting contribution. It replaces "is the answer right?" with "where does the process break?"
- The middle-digit pattern and the restoration errors give good **behavioural** evidence of shortcut use.
- The fine-tuned-with-scratchpad result rules out the easy excuse that "the model just wasn't shown the steps."

### Weak or overclaimed
1. **Behaviour ≠ mechanism.** "Correct answers correlate with seen subgraphs" fits subgraph matching. It also fits a model that learned the procedure but executes it reliably only where it has practised. No probing or causal intervention backs the mechanistic label.
2. **Learning vs executing are mixed together.** Failure can come from (a) never learning the algorithm, (b) learning it with representations that don't extend to unseen positions, or (c) learning it but executing it noisily one token at a time. These need different fixes, and the paper doesn't tease them apart.
3. **Confounds from 2023 models:**
   - GPT-3's BPE splits numbers inconsistently, so digit alignment is already hard before any reasoning starts.
   - Absolute and learned position embeddings are known to break on longer inputs.
   - Digits are written most-significant first, which is the *reverse* of the order in which carries are computed.
4. **Later work weakens the "inherent limit" framing** (from memory, worth re-checking the details):
   - Lee et al. 2023, *Teaching Arithmetic to Small Transformers*: **reversing the output digits** and using detailed scratchpads change sample efficiency a lot.
   - Zhou et al. 2023, *What Algorithms Can Transformers Learn?* (RASP-L): a transformer length-generalizes when the algorithm has a short RASP-L program. Otherwise it doesn't. That turns "can't compose" into "can compose what fits its native program language."
   - McLeish et al. 2024, *Abacus embeddings*: per-digit positional embeddings let models trained on about 20-digit addition generalize to about 100 digits, with gains on multiplication too.
   - Position coupling and index hints (Cho et al. 2024; Zhou et al. 2024): similar large gains in length generalization from position or format choices alone.
   - Takeaway *(Inference)*: a large share of the "Faith and Fate" failure comes from **representation and format**, not from the architecture as such.
5. **Expressivity framing is missing.**
   - A fixed-depth transformer answering directly with no chain of thought sits roughly in **TC⁰** (Merrill & Sabharwal), so you shouldn't expect it to do unbounded serial computation in one forward pass.
   - With chain of thought, expressivity grows with the number of generated steps (Merrill & Sabharwal 2023; Feng et al. 2023).
   - So the zero-shot, direct-answer results show the expected ceiling. The interesting failures are the **scratchpad** cases, and those are about learnability and length generalization, not expressivity.
6. **Dated scope.** The paper predates RL-trained reasoning models, self-verification, and tool use. Those attack ε and recovery directly. The compounding argument still applies to them, but the size at which accuracy collapses moves out. *(Inference: I expect modern reasoning models to still degrade on large multiplication without tools, just much later.)*

## Connection to Solomonoff / Simplicity
- In [[Concept - Solomonoff Induction]], the short program for multiplication dominates the mixture M(x) = Σ 2^(−|p|), and that's why it generalizes to any length.
- **SGD on a finite, bounded-length dataset has no strong Occam pressure.** A lookup-plus-local-heuristics solution and the true algorithm fit the training data equally well, so nothing in the objective favours the shorter one. *(Inference)* Seen this way, "Faith and Fate" is evidence that **the learner's implicit prior isn't Solomonoff-like enough**, rather than evidence that transformers can't represent the algorithm.
  - Supporting hint: **grokking** (Power et al. 2022) shows weight decay and long training can push networks from memorization to an algorithmic circuit on modular arithmetic. Stronger regularization toward simplicity changes which solution is found.
- **Three questions to keep separate**, from the ChatGPT notes and a framing I agree with:
  1. **Induction**: did the system find the reusable structure?
  2. **Execution**: can it apply that structure at greater depth with low ε?
  3. **Control**: can it detect and repair a wrong intermediate state, i.e. raise recovery probability?
  - Solomonoff/AIXI only addresses (1), and assumes unlimited compute for (2). The paper's theory is really about (2) and (3).
- Related idea: finding compressible structure (Lempel–Ziv-style chunking) is not the same as being able to **recompose** those chunks into new configurations. A model can compress well and still fail to compose.

## Experiments That Would Settle "Algorithm vs Shortcuts"
- **Length split:** train on sizes ≤ k, test on sizes > k, with the format controlled (reversed digits, per-digit position) so representation isn't the bottleneck.
- **Composition split (systematicity):** test on new *combinations* of primitives seen in training, keeping length fixed. This separates composition failure from length failure (cf. SCAN/COGS lineage, Lake & Baroni 2018).
- **Intermediate-state probing:** linear probes for carries and partial sums at each step. If the carry is decodable and correct OOD, the procedure exists and execution is what breaks.
- **Causal intervention:** patch a carry value and see whether downstream digits change the way the algorithm says they should. Matching changes mean the model really does the computation. No change means it is using a shortcut.
- **Executor ablation:** give the model a calculator or interpreter for the primitives. If accuracy recovers, the decomposition (induction) was learned and only execution was missing.
- **Measure ε(position):** plot error rate per step against depth and against familiarity. A flat ε means noise compounding. An ε that rises OOD means the algorithm wasn't learned.

## Interview Talking Points
- "Compositional generalization means reusing known primitives in new or longer combinations. Interpolation means doing well on inputs that look like the training data. 'Faith and Fate' shows LLMs mostly do the second on multiplication, logic puzzles and DP, even when they're trained on the steps."
- "Their theory is (1−ε)ⁿ. Any noisy step-by-step executor fails on long chains unless it self-corrects. So the fix is verification, tools and lower ε, not just bigger models."
- "My caveat is that later work fixed much of the length failure with digit reversal and per-digit position embeddings. So it's partly a data and representation problem, not purely an architectural one."
- "Behavioural failure doesn't prove subgraph matching mechanistically. You'd want probes and causal patching of intermediate states."

## Open Questions
- Is systematic compositionality limited mainly by **representation** (positional or numeric encoding), the **objective** (no simplicity prior), or **inference-time computation** (one-pass vs iterative with verification)?
- Can a learner be pushed toward the shortest consistent program, Solomonoff-style, cheaply enough to matter? Possible routes: regularization, curricula, program-synthesis hybrids ([[Concept - Program Synthesis]]).
- For reasoning models trained with RL, how does the collapse size scale with test-time compute?

## Connected Concepts
- [[Concept - Compositional Generalization]]
- [[Concept - Solomonoff Induction]]
- [[Concept - Extreme Generalization]]
- [[Concept - Program Synthesis]]
- [[Concept - System 2 Reasoning]]
- [[Concept - Symbolic vs Subsymbolic Methods]]

## Connected People
- [[Person - François Chollet]]: the same interpolation vs generalization critique.

## Related Sources
- [[Deep Learning Limitations]]
- [[Clippings/Deep Learning limitations]]
- [[Clippings/Introduction — Program synthesis and the ARC challenge]]

## Sources
- Dziri et al., *Faith and Fate: Limits of Transformers on Compositionality*, NeurIPS 2023, arXiv:2305.18654. This is an external paper; it isn't in Clippings yet.
- [[Clippings/Faith and Fate - ChatGPT analysis]]
- The follow-up papers in the Critique section are cited from memory. Verify them before quoting.
