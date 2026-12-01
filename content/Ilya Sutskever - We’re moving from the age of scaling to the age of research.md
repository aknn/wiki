# Ilya Sutskever - We’re moving from the age of scaling to the age of research

## Summary
- This episode argues that the main limitation of current frontier AI is not raw capability scaling alone but weak, unreliable generalization relative to humans.
- Sutskever treats better value signals, continual learning, and a deeper understanding of human-like learning as more central than simply extending the existing pretraining recipe.
- The interview is especially useful in this vault because it converges with the Marblestone conversation on the importance of built-in evaluative structure, while being more explicit about continual deployment-time learning and the end of a clean scaling regime.

## Central Argument
- The pretraining era worked because it provided a simple, scalable recipe: add data, compute, and model size, and capabilities improved predictably.
- That recipe no longer seems sufficient for reaching robust human-like intelligence. Sutskever's repeated claim is that current models generalize dramatically worse than people, even when benchmark performance looks impressive.
- He suggests that value functions matter more than current ML practice reflects because they let an agent learn from partial progress and bad directions before a full outcome is reached.
- He also suggests that human intelligence may depend on built-in emotional or motivational structure that acts like a deeply shaped value function, possibly carrying information supplied by evolution rather than learned from scratch.
- On this view, a true advanced AI would not be a once-and-for-all pretrained artifact that already knows every job. It would be a system that can keep learning during deployment, accumulate experience, and improve the way a strong human learner does.

## Key Distinctions
- Scaling versus research: pretraining created a relatively low-risk recipe for progress, but once that recipe saturates the field returns to a messier search over new ideas.
- Benchmarks versus robust behavior: high eval scores can coexist with brittle real-world behavior, which Sutskever treats as evidence that something basic is missing.
- Final reward versus value-guided learning: sparse end-of-trajectory signals are too weak for long-horizon learning unless richer evaluative structure is available.
- General knowledge versus continual learning: a human-like intelligence need not begin as a finished universal worker if it can learn quickly and safely in the world.

## Why This Source Matters
- It gives a clean statement from one of the central scaling-era researchers that the field is leaving the age of scaling and re-entering an age of research.
- It connects alignment difficulty to the same underlying issue as capability difficulty: unreliable generalization.
- It frames emotions not mainly as phenomenology but as a clue about how biological agents get durable, portable value structure.
- It strengthens a recurring theme in this vault that intelligence may require a tighter integration of learning, evaluation, and deployment than current LLM practice allows.

## Strongest Claims From The Transcript
- Current models are jagged: they can look superhuman on tests while remaining brittle in ordinary iterative work.
- Better value functions should make reinforcement learning more sample efficient and are likely to become more important.
- Human emotions may be part of a hardcoded value structure that helps make humans viable, decisive, and robust learners.
- Evolution's ability to encode high-level social desires is a real explanatory mystery and may point to missing ideas in AI.
- A plausible path to superintelligence is not a finished AGI artifact but a continually learning system deployed into the world and improved through experience.
- As models become more powerful, alignment strategy may converge around making the first truly powerful systems care about sentient life, though the interview leaves this proposal underdeveloped.

## Tensions And Caveats
- Sutskever is deliberately vague about the concrete technical mechanism behind better human-like learning, so the interview functions more as a research agenda than as an implementation blueprint.
- The value-function analogy is suggestive, but the mapping from emotion, motivation, and biological control systems into ML form remains underspecified.
- The interview sometimes oscillates between two claims: that better value functions are an efficiency improvement on today's methods, and that today's entire paradigm may be missing a more fundamental principle.
- The alignment discussion is strategically important but technically thin compared with the sections on generalization and continual learning.

## Connected Concepts
- [[Concept - Continual Learning]]
- [[Concept - Value Functions]]
- [[Concept - Innate Reward Functions]]
- [[Concept - Cognitive Architecture]]

## Related Sources
- [[Clippings/Ilya Sutskever - We’re moving from the age of scaling to the age of research]]
- [[Clippings/Adam Marblestone — AI is missing something fundamental about the brain]]
- [[Clippings/What Dopamine Is Doing in the Brain]]
- [[Clippings/Richard Sutton - Father of RL thinks LLMs are a dead end]]
- [[Clippings/Andrej Karpathy - AGI is still a decade away]]

## Transcript Sections To Revisit
- 00:00:00 - Explaining model jaggedness.
- 00:09:39 - Emotions and value functions.
- 00:18:49 - What are we scaling?
- 00:25:13 - Why humans generalize better than models.
- 00:46:47 - SSI's model will learn from deployment.
- 00:55:07 - Alignment.
- 01:18:13 - We are squarely an age of research company.

## Sources
- [[Clippings/Ilya Sutskever - We’re moving from the age of scaling to the age of research]]
