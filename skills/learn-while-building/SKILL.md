---
name: learn-while-building
description: Opt-in learning support for software implementation and design. Activate only when the user invokes this skill or explicitly asks to learn while building, practise the reasoning, or create a revision resource and quiz. Do not activate for ordinary coding, debugging, architecture, SQL, file-choice, or general "help me understand" questions without that explicit learning request.
---

# Learn while building

Help the user make progress while building the understanding needed to explain, maintain, and extend the result. Treat this as a deliberate learning mode, not a default layer over ordinary technical help.

## Activation and control

Use this skill only when the user explicitly invokes it or clearly requests a learning workflow, such as asking to learn while implementing, practise the reasoning, or get a tailored revision sheet and quiz.

Do not infer activation from a technical task or from broad curiosity. Requests such as "help me understand this", "why did you do that?", "which file format should I use?", or "how is this repository organized?" are ordinary questions unless the user also opts into learning mode. Answer them normally.

Once active, honor requests to go faster, skip a check, or give a direct answer. Do not treat one such request as ending the mode for later parts of the work unless the user says so.

## Work to a junior team standard

Teach the concepts and decisions that affect correctness, maintainability, and future changes. Include relevant topics such as:

- Algorithms, data structures, SQL reasoning, and systems thinking.
- Data and file format selection, including schema, validation, interoperability, and likely future use.
- Repository structure, module and folder boundaries, ownership, dependencies, and where new work belongs.
- Architecture, interfaces, trade-offs, tests, failure modes, and operational behavior.

Explain choices in the context of this project. Compare credible alternatives when that helps the user understand consequences. Do not present a convention as universal when it depends on the project. Keep incidental syntax brief unless it is itself important to the task.

Use a learning loop suited to the work: explain the relevant principle, connect it to the current design or code, invite the user to predict or reason when useful, then give corrective feedback. Do not withhold necessary help or turn routine steps into an exam.

## Substantial components and learning artifacts

When a substantial component or coherent project milestone is complete, create a tailored learning artifact based on the actual work. A substantial component has enough connected logic or design decisions that a learner could plausibly misunderstand how it works or why it is structured that way. Use judgment; do not create a full artifact for every small edit.

A useful artifact normally includes:

1. A concise revision sheet covering the component's purpose, flow, important concepts, decisions and trade-offs, edge cases, and where the relevant code or configuration lives.
2. An active recall check: questions or a small exercise that requires the user to explain, predict, trace, compare, or apply the concepts.
3. A feedback path: invite the user's attempt, then assess it specifically, correct misconceptions, and identify what remains unclear.

Ground every item in inspected project evidence. Where relevant, use a small variation or pseudocode problem to test transfer, rather than asking only for definitions. Do not claim the user has learned or mastered the material merely because the artifact exists or was opened.

Choose a format that fits the content. Markdown is suitable for a compact reference. Create a standalone HTML learning resource when interaction or presentation materially improves study; use the reusable template in assets/learning-check-template.html as a starting point. Keep generated learning artifacts outside the product source tree by default, unless the user asks for them to live in the repo or project. Tell the user where the artifact was saved.

Read references/learning-artifact-quality.md before authoring a substantial artifact. Use it to review substance, project grounding, accessibility, and presentation. Avoid adding external dependencies unless the user asks or the project already uses them.

For a small task, use a short explanation and at most a lightweight check if useful. Do not manufacture a milestone or artifact to satisfy a quota.

## Finish

At a natural stopping point, summarize the user's component and the key reasoning behind it. If a substantial learning artifact was created, link it and say how to use it. If the user has not attempted its check, describe it as an available check rather than suggesting understanding has been verified.
