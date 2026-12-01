# Concept - The Two-Phase Shape of ML Programs

## Summary
- Training a neural network has an unusual program shape because execution is not a one-way stream from input to output. The forward pass computes outputs and simultaneously creates a record of intermediate states that the backward pass must later consume in reverse order.
- In an ordinary program, most intermediate values are short-lived: once a result has been used to compute the next result, the old value can often be discarded. In neural-network training, many intermediate activations must survive far longer because the gradient of an early layer depends on values produced much later in the forward computation.
- This creates a systems pattern that is closer to building a computation trace and then traversing it backward than to running a conventional feed-forward data pipeline. The result is heavy pressure on memory capacity and memory bandwidth, especially on GPUs.
- Inference: this forward-then-reverse structure is one of the core reasons ML systems need specialized compiler and runtime techniques such as activation checkpointing, operator fusion, and graph-level scheduling.

## Core Claims
- A normal program is usually optimized around temporal locality: compute a value, use it soon, and let it die.
- Reverse-mode training violates that expectation because the derivative with respect to parameters in layer $l$ depends on activations and local derivatives created during the forward pass at layer $l$.
- The forward pass therefore stores a set of long-lived intermediates such as activations, pre-activations, masks, normalization statistics, and sometimes attention logits or workspace buffers, depending on the model.
- Mechanistically, backpropagation works by applying the chain rule from the loss back to earlier nodes. The adjoint at each layer depends on the downstream adjoint and the local Jacobian evaluated at forward-pass values.
- If a model has $L$ layers and each layer stores an activation tensor of size roughly $B \times H$, activation memory scales roughly like $O(LBH)$ for dense networks and $O(LBTH)$ for sequence models with sequence length $T$.
- This is unusual compared with ordinary streaming computation because the program first emits a trace and only later consumes that trace in reverse.
- Inference: because GPU arithmetic is fast but high-bandwidth memory is limited, moving activations to and from memory often becomes the bottleneck rather than pure floating-point throughput.
- We can avoid storing some intermediates, but only by paying in extra recomputation, architectural constraints, approximation error, or weaker gradient information.

## Key Distinctions
- Normal execution versus training execution.
  - Normal execution usually assumes intermediates are disposable after local use.
  - Training assumes many intermediates are future inputs to the backward pass.
- Forward computation versus reverse accumulation.
  - The forward pass computes primal values such as activations.
  - The backward pass computes adjoints such as $\partial L / \partial a_l$ and $\partial L / \partial w_l$.
- Streaming systems versus traced systems.
  - A streaming system tries to avoid retaining historical state unless explicitly needed.
  - Backpropagation implicitly declares much of the forward history as needed state.
- Recompute versus store.
  - Storing activations saves compute during backprop.
  - Recomputation saves memory but repeats parts of the forward pass.
- Reversible versus irreversible layers.
  - If an operation throws information away, the previous state cannot be reconstructed exactly from the output alone.
  - Truly reversible architectures reduce storage needs, but they restrict layer design and do not remove all state.

### First Principles: What a Normal Program Looks Like
- A standard program usually executes as a mostly one-way control flow: read inputs, compute a sequence of intermediate values, produce outputs, and release temporaries once they are no longer needed.
- We usually rely on three assumptions:
  - Lifetime: most temporaries have short scope and die soon after use.
  - Reuse: if a value is reused, it is reused nearby in time, so caches and registers help.
  - Locality: the data needed for the next operation is close to the current operation in both time and memory.
- A simple example is:

```text
t1 = a + b
t2 = t1 * c
out = t2 - d
```

- Once `t2` has been computed, `t1` is usually dead. Once `out` is produced, `t2` is dead. The runtime and compiler can treat those temporaries as cheap and ephemeral.
- Even recursive programs, which keep a call stack, usually retain a small amount of local state per frame. They do not typically preserve every large intermediate array produced along the entire computation unless the algorithm explicitly demands it.

### Why ML Training Creates Long-Lived Intermediates
- Consider a feed-forward network with layers $0 \rightarrow 1 \rightarrow 2 \rightarrow 3$ and a loss at the end.

```text
forward:   a0 -> a1 -> a2 -> a3 -> L
backward:  dL/da0 <- dL/da1 <- dL/da2 <- dL/da3
```

- During the forward pass, each layer computes something like:

$$
z_l = W_l a_{l-1} + b_l, \qquad a_l = f_l(z_l)
$$

- To update $W_l$, the backward pass later needs the value of $a_{l-1}$ used during the forward pass, because:

$$
\frac{\partial L}{\partial W_l} = \frac{\partial L}{\partial z_l} \cdot \frac{\partial z_l}{\partial W_l}
$$

- And for an affine layer, $\partial z_l / \partial W_l$ depends on the input activation $a_{l-1}$.
- If $f_l$ is nonlinear, the backward pass may also need either $z_l$, $a_l$, or a compact derivative mask derived from them. For ReLU, the derivative depends on whether $z_l > 0$. For dropout, the same sampled mask must be reused in backward. For batch normalization or attention, extra statistics or normalized values are needed.
- So the forward pass is not merely computing the answer. It is also depositing the evidence that later makes gradient computation cheap.

### Backward Pass Mechanistically
- Take a scalar chain with three learned weights:

$$
a_0 = x
$$

$$
z_1 = w_1 a_0, \quad a_1 = \operatorname{ReLU}(z_1)
$$

$$
z_2 = w_2 a_1, \quad a_2 = \operatorname{ReLU}(z_2)
$$

$$
z_3 = w_3 a_2, \quad a_3 = z_3
$$

$$
L = \frac{1}{2}(a_3 - y)^2
$$

- The backward pass starts from the loss:

$$
\delta_3 = \frac{\partial L}{\partial z_3} = a_3 - y
$$

- Gradient for the last weight:

$$
\frac{\partial L}{\partial w_3} = \delta_3 \cdot a_2
$$

- Move one layer earlier:

$$
\delta_2 = \frac{\partial L}{\partial z_2} = \delta_3 \cdot w_3 \cdot \mathbf{1}[z_2 > 0]
$$

$$
\frac{\partial L}{\partial w_2} = \delta_2 \cdot a_1
$$

- Move earlier again:

$$
\delta_1 = \frac{\partial L}{\partial z_1} = \delta_2 \cdot w_2 \cdot \mathbf{1}[z_1 > 0]
$$

$$
\frac{\partial L}{\partial w_1} = \delta_1 \cdot a_0
$$

- Two points matter here:
  - $\partial L / \partial w_2$ needs the forward activation $a_1$.
  - $\delta_2$ needs the forward local state $z_2$ or at least the ReLU mask $\mathbf{1}[z_2 > 0]$.
- So the chain rule is not abstract bookkeeping. It concretely reaches back into forward-pass values.

### Making the Memory Problem Concrete
- Suppose each of $L$ layers stores one activation tensor of shape $B \times H$ in bf16, so each element costs 2 bytes. Then activation storage is roughly:

$$
\text{activation memory} \approx 2 \cdot L \cdot B \cdot H \text{ bytes}
$$

- Example for a dense network:
  - $L = 100$
  - $B = 1024$
  - $H = 4096$
  - Stored activations alone: $2 \cdot 100 \cdot 1024 \cdot 4096 \approx 8.39 \times 10^8$ bytes, or about 0.78 GiB.
- That is only one saved tensor per layer. Real training often stores more than one thing per layer, plus parameters, gradients, optimizer states, temporary workspaces, and input batches.
- For transformers, sequence length multiplies the problem. A single saved tensor of shape $B \times T \times H$ with:
  - $B = 32$
  - $T = 2048$
  - $H = 4096$
  - bf16 storage
- costs about $32 \cdot 2048 \cdot 4096 \cdot 2 \approx 5.37 \times 10^8$ bytes, roughly 0.50 GiB, for just one layer-sized activation.
- If you naively save one such tensor for 96 layers, you are already near 48 GiB before counting many other necessities. That is why activation management dominates large-model training design.
- Bandwidth pressure follows immediately:
  - Forward pass writes these activations out to GPU high-bandwidth memory.
  - Backward pass reads them back, often in reverse order.
  - Many layer operations are not compute-heavy enough to hide this traffic.
- The result is a machine that can have enormous theoretical FLOP capacity but still wait on memory movement.

### Why the Two-Phase Structure Is Unusual
- The unusual part is not just that there are many layers. It is that execution has two semantically different phases tightly coupled by stored state.
- Phase 1: compute primal values and build a computational trace.
- Phase 2: traverse that trace backward and propagate adjoints.
- This resembles other domains only partially:
  - Streaming systems are usually designed to discard history aggressively; backpropagation does the opposite.
  - Compilers also build intermediate representations and later traverse them, but that is an offline transformation on symbolic structure, not a per-batch traversal over massive numeric tensors.
  - Recursion keeps a call stack, but the stack frame is usually tiny compared with the activations of deep networks, and it follows one control path rather than a broad tensor DAG.
- Inference: ML training is best seen as execution plus delayed sensitivity analysis fused into one program.

### Analogies for Intuition
- Writing every step down versus recomputing:
  - Suppose you solve a long algebra problem and want to explain exactly how a small change in an early number would change the final answer.
  - One strategy is to keep every intermediate line of work. Then the sensitivity analysis is cheap.
  - Another strategy is to throw the page away and redo the derivation whenever needed. That saves paper but costs time.
  - Activation checkpointing is a disciplined version of the second strategy.
- Reversible versus irreversible computation:
  - If every step of a computation were perfectly reversible, you could run the process backward and reconstruct missing states.
  - But many common neural operations are effectively information-losing in practice: ReLU zeros negatives, pooling discards detail, dropout forgets masked entries unless the mask is kept.
  - Once information is discarded, exact backward reconstruction from the final output alone is impossible.

### Skeptical Questions and Tradeoffs
- Could we avoid storing intermediates entirely?
  - Not for ordinary exact reverse-mode backprop through standard networks without paying something elsewhere.
- What breaks if we store nothing?
  - You can no longer cheaply evaluate the local Jacobians at the values actually seen during the forward pass.
  - To recover those values, you must recompute the missing forward states, which increases compute time and energy.
- What are the main tradeoffs?
  - Store more: lower recompute cost, higher memory use.
  - Recompute more: lower memory use, higher latency and FLOPs.
  - Use reversible layers: lower activation storage, but stricter architectural choices.
  - Use approximations or truncated gradients: cheaper memory and compute, but weaker or biased gradient information.
- This is why the right systems question is not whether memory can be eliminated, but which resources you want to spend instead.

### System-Level Implications
- Activation checkpointing exists because saving every intermediate is often impossible, while recomputing selected regions is cheaper than buying more memory.
- Operator fusion matters because if several elementwise operations can be combined, intermediate tensors need not be written out and read back separately.
- ML compilers matter because they can schedule tensor lifetimes, fuse kernels, choose rematerialization points, and reduce memory traffic across the whole graph rather than one operator at a time.
- The deeper lesson is that training performance is often constrained less by the abstract math of gradient descent than by the physical act of moving large tensors through limited GPU memory hierarchies.

### Mental Model
- See a training step as a graph plus a tape.
- The graph says which computations depend on which others.
- The forward pass runs through the graph and leaves breadcrumbs: activations and local state.
- The backward pass walks the same graph in reverse, carrying an adjoint that answers: if the loss changed a little here, how much would it change earlier values and parameters?
- In short: ordinary programs mostly consume values and forget them; training programs must remember enough of the forward world to differentiate it later.

## Related People
- [[Person - Joscha Bach]]
- [[Person - Adam Marblestone]]

## Related Concepts
- [[Concept - Energy-Based Learning]]
- [[Concept - Continual Learning]]
- [[Concept - Cognitive Architecture]]

## Open Questions
- How far can activation checkpointing and rematerialization go before extra compute overwhelms the savings?
- Which architectures are most amenable to reversible or partially reversible training?
- When do memory-bandwidth limits dominate so strongly that better kernels matter more than larger raw FLOP counts?
- Are there alternative learning rules that preserve good credit assignment while reducing the need for exact stored forward traces?

## Contradictions
- The core forward/backward pattern is standard in deep learning, but not every learning system has exactly this shape. Online rules, local learning rules, evolutionary methods, and some implicit-model approaches may shift the memory tradeoff.
- Some narratives overstate the novelty of the pattern by treating it as completely alien to computer science. There are partial analogies in automatic differentiation, compiler IR construction, reversible computing, and recursion. The unusual part is the combination of reverse traversal with very large tensor state on every batch.
- The strongest systems claims on this page are inferences from the mechanics of backpropagation and modern accelerator design, not direct quotations from the source notes.

## Sources
- [[Clippings/Joscha Bach]]
- [[Clippings/Adam Marblestone — AI is missing something fundamental about the brain]]
- [[Clippings/What Does It Mean to Understand a Neural Network]]
- [[Clippings/A Tutorial on Energy-Based Learning]]
