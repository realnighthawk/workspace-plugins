---
name: study-lab
description: Build or revise an Archive study lab when someone wants to learn a topic step by step, turn notes into a course, or add diagrams, practice and flashcards to lessons. For a quick explanation alone, answer directly.
license: Apache-2.0
---

# What should the learner be able to do?

Use [Archive authoring](../authoring/SKILL.md). Start with the learner's
goal, prior knowledge, available time and any supplied material. Ask only
when the answer changes the learning path. Otherwise state a reasonable
starting assumption and build a usable lab, not just a syllabus.

## Map the chapters

Pick a final task that demonstrates the goal. Work backwards to find its
prerequisites, then teach them first. Give each chapter one observable
outcome, such as “predict which rows a join keeps.” Skip what the learner
already knows. Keep source references beside the claims they support.

Read `workspace_list_pages` with `shapes:true`. Match each chapter's task to
`capabilities` when present, then check `items` and `notebooks` against the
[composition guide](../authoring/reference/composition.md). Use a `sequence`
for a guided course. Open with `frames` introducing the challenge. Only the
opener requires that shape. Choose the simplest page that lets the learner
perform each subsequent task, then close each chapter with `prompts`.
Split long courses at chapter boundaries, keeping each review with its lesson.

For example, to teach inference, let the learner trace the decode loop in a
`network`, scrub through cache growth in `stages` and compare two servers'
first-token delays in `comparison`. Use `tracks` only with a real time field
and a measured series. If the notebook excludes a needed shape, link a
standalone page via `register` or use an inline figure when tracing isn't needed.

Before drafting prose, identify what the learner should **see change** in
each chapter. Choose the representation that exposes it: a real image with
pins for a physical part, a diagram for a branching decision, or a custom
[SVG image](../authoring/reference/visuals.md) for precise spatial changes.
Create the assets, not instructions for the learner to imagine them. For
example, draw the same three cache slots twice and highlight the appended
fourth slot. Animate only the change, briefly, with a readable static state.
Use a ready File page `imageFileId` for a labeled drawing. Prefer an adjacent
caption when supported. On clients that overlay text, keep labels clear
by putting the explanation in the preceding step.

## Build each chapter

1. **Explain in steps.** Open with a concrete question. Give each step one
   new idea or action. Work through one example across the steps, showing
   what changed and why.
2. **Show the difficult part.** Place the visual where the learner needs it.
   Use a labeled `plate` for parts or `stages` for a changing process with
   ready images. Keep labels and pin IDs consistent. Ask the learner to
   predict the next state before revealing it.
   For relationships or flow, put a diagram frame beside the explanation.
   If `items.frames` lists `diagram`, supply `title` and Mermaid in `diagram`.
   Follow the catalog's guidance for accompanying text. On older servers use `insertSlide` after the relevant
   slide with `layout:"diagram"` and Mermaid in `text`. Read back the slide.
   Use [progressive reveals or an animated edge](../authoring/reference/blocks.md)
   only when order or movement explains the idea. Include a caption that
   makes sense without motion. If assets or motion are unavailable, show
   numbered before/after states in the frames.
3. **Let them try.** Change one detail and ask the learner to solve the new
   case unaided. Put the worked answer after the attempt. Explain a likely
   mistake and point to the step to revisit.
4. **End with flashcards.** Use independent `prompt`/`answer` pairs on the
   chapter's `prompts` page. Test one idea per card, with enough context to
   answer out of order. Mix recall, explanation and application. Keep answers
   short and checkable. In later chapters, revisit an earlier idea in a new case.

For example, show two customers and one matching order side by side. Trace
the matched row, then reveal the unmatched customer in a left join. Let the
learner try a second order for the same customer. Review card: “In a left
join from customers to orders, what appears in the order fields for a customer
with no orders?” → “NULL. The left join keeps the customer row.”

## Check the lab

Finish with the final task in a fresh context and give criteria for checking
the result. Read back the saved order, follow visual links and verify that
each chapter teaches what its exercise and cards test. On edits, update the
affected steps, visuals and answers together, preserving learner notes.
Check the rendered lesson at desktop and phone widths when possible: labels
fit, images load, and the learner can reach and reveal the first card. Say
when only stored content was verified. Return the starting link and first action. Mention any unsupported interaction
and the fallback used so the gap is visible for the next iteration.
