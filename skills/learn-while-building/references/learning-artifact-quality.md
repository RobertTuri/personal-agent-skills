# Learning artifact quality

Use this checklist when creating a revision sheet, quiz, exercise, or interactive study page from a software task.

## Grounding and substance

- Inspect the completed component and the decisions that shaped it. Cite concrete file paths, functions, schemas, tests, or data flows in the artifact where helpful.
- Explain the purpose and behavior in a way that supports maintenance: inputs, outputs, boundaries, dependencies, errors, and important invariants.
- Cover the actual reasoning behind choices, including a credible alternative and its consequences when that comparison matters.
- Check technical claims against the project and relevant validation evidence. Label assumptions and unverified behavior.
- Ask questions that require retrieval or application: trace a flow, predict a change, diagnose a failure, defend a choice, or adapt an idea to a nearby case. Avoid a pile of vocabulary questions.
- Include an answer key or feedback notes for the assistant, but keep answers concealed until the learner attempts the check when the format supports that.
- Give specific feedback on an attempt. Distinguish a correct explanation from a lucky guess, and identify the exact missing reasoning without overstating what the learner knows.

## Avoiding AI slop

For this purpose, AI slop means output that has a finished-looking surface but is generic, repetitive, shallow, inaccurate, or detached from the project. Review for substance, not just polish.

- Remove filler introductions, repeated summaries, generic motivational copy, inflated claims, and questions that could be reused unchanged for any project.
- Do not invent project details, test outcomes, requirements, or rationale. If evidence is unavailable, say what is uncertain.
- Make each section and question earn its space. Prefer a few high-value prompts over a long checklist designed to look comprehensive.
- Use plain, precise wording and concrete examples from the component. Avoid jargon the artifact does not explain.
- Make the design serve study. Do not add ornamental dashboards, fake progress metrics, decorative badges, random gradients, or motion without a learning purpose.
- Never equate completing the quiz with mastery. Show what was checked and what needs further practice.

## HTML and interaction

When HTML is appropriate, create a self-contained page with semantic structure, readable typography, clear hierarchy, and responsive layout. Avoid external scripts, remote fonts, tracking, and unnecessary frameworks.

- Keep controls keyboard-operable with visible focus. Associate labels with inputs, preserve heading order, and provide sufficient contrast.
- Make the page usable at narrow widths and when zoomed. Do not rely on color alone to communicate correctness.
- Keep interactions predictable: reveal answers on request, allow a learner to submit or compare an answer, and explain feedback. Do not claim automatic grading can assess open-ended reasoning reliably.
- Test the interactions that exist, inspect the rendered page when practical, and report any checks that were not performed.
- Replace every instructional placeholder in the template before delivery. Remove unused fields and sections rather than shipping empty scaffolding.

## Final review

Before delivering, confirm that the artifact is accurate, specific to the project, useful without the assistant present, and proportionate to the work. Confirm that answer guidance is hidden or separated from the learner prompts when appropriate. Provide the saved path and a short note about how the learner should use it.
