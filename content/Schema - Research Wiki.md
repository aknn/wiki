# Schema - Research Wiki

## Naming Convention
- Concepts: `Concept - Name`
- People: `Person - Name`
- Themes: `Theme - Name`

## Entity Graph
- A `Person` links to one or more `Concept` pages.
- A `Theme` groups related `Concept` and `Person` pages.
- A `Concept` links back to the people and sources that develop it.

## Concept Schema
- Use for durable ideas, distinctions, theories, methods, and technical terms.
- Good examples:
  - `Concept - Program Synthesis`
  - `Concept - ARC Challenge`
  - `Concept - Solomonoff Induction`
  - `Concept - Cognitive Architecture`
- Threshold: create a concept page when the idea is central to a source or appears across multiple sources.

## Person Schema
- Use for researchers, writers, and thinkers with repeated presence or clear conceptual influence in the clipping set.
- A person page should summarize ideas, not just biography.
- Include caveats when a clipping contains important controversy or credibility concerns.

## Theme Schema
- Use for clusters of related pages when the graph starts to spread.
- Themes should help navigation and synthesis, not duplicate concept pages.
- Good examples:
  - `Theme - ARC and Program Synthesis`
  - `Theme - Cognitive Architectures`
  - `Theme - Concept Representation`

## Source Rules
- Source files stay in `Clippings/`.
- Cite the original clipping file in every synthesized page.
- Prefer direct quotes or clearly delimited paraphrases when a claim is strong or controversial.

## Suggested Workflow
- Add new source material to `Clippings/`.
- Ask the LLM to identify new concepts, people, and tensions.
- Update `wiki/index.md` when new hubs emerge.

## Compile Prompts
- "Read all files in Clippings and create missing concept pages for central technical ideas."
- "Build person pages for recurring figures and connect them to the concepts they argue for or criticize."
- "Find tensions across the source set and record them on the relevant concept pages."