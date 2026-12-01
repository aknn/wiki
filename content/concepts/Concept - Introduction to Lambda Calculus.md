# Concept - Introduction to Lambda Calculus

## Summary
- Lambda calculus is a tiny formal language for talking about functions, inputs, and substitution. It is useful as a gentle foundation for later topics like functional programming, variable scope, symbolic reasoning, and the idea that computation can emerge from a few simple rules.

## Core Claims
- The core building blocks are simple: variables, function definitions, and function application.
- A lambda expression can be read as "a rule for turning one expression into another."
- Computation happens by substitution: apply a function to an input, then replace the function's parameter with that input in the body.
- The framework is small enough to study by hand, which makes it a good ramp into more advanced formal systems.
- Many later ideas in computer science become easier once lambda calculus makes functions feel concrete rather than mystical.

## Key Distinctions
- A variable name versus the value or expression it stands for.
- Defining a function, written as a lambda abstraction, versus applying a function to an argument.
- Bound variables, which are introduced inside a function, versus free variables, which refer to something outside it.
- Renaming a bound variable without changing meaning, often called alpha-conversion, versus actually performing substitution during evaluation.
- The syntax of an expression versus the reduction steps that show how it evaluates.

## Worked Examples
- Identity function:
	$$(\lambda x.\ x)\ y \to y$$
	Read this as: apply the function "return whatever you receive" to $y$. Beta-reduction replaces $x$ with $y$, so the whole expression becomes just $y$.
- Constant function:
	$$(\lambda x.\ a)\ b \to a$$
	The input is $b$, but the function body ignores $x$ and always returns $a$. After substitution, nothing depends on $b$, so the result stays $a$.
- Nested application:
	$$((\lambda x.\ \lambda y.\ x)\ a)\ b \to (\lambda y.\ a)\ b \to a$$
	The first reduction substitutes $a$ for $x$, producing a new function that always returns $a$. Applying that function to $b$ still returns $a$, because the second argument is ignored.

## Related People
- [[Person - Alonzo Church]]

## Related Concepts
- [[Concept - Program Synthesis]]
- [[Concept - Symbolic vs Subsymbolic Methods]]
- [[Concept - Cognitive Architecture]]

## Open Questions
- When does lambda calculus stop being a helpful intuition pump and start needing the heavier machinery of type systems?
- Which later topics in this vault should explicitly build on lambda calculus: functional programming, symbolic reasoning, or formal semantics?
- Would a follow-on note on typed lambda calculus make the gentle ramp easier or harder?

## Contradictions
- Lambda calculus is elegant and minimal, but that same minimalism can make it feel abstract and detached from the way beginners first encounter programming.
- It clarifies computation through substitution, while real languages usually add state, effects, and richer syntax that obscure the original simplicity.

## Sources
- Foundational study note; no linked clipping yet.
