---
name: explain-simple
description: Explain any topic, tool, code change or project in a simple way, with a practical use case and visuals (an animated flow diagram that moves like a GIF, a click-through example, and a chart when there are real numbers). Use when the user invokes explain-simple, or asks to "explain this simply", "explain in a simple way", "explain like before with diagrams", "explain with a practical example", "explain with diagrams, graphs or GIFs", or wants a beginner-friendly visual walkthrough of what something is, what it changes, and how to use it.
---

# explain-simple

Turn the user's topic into a short, friendly explanation that a newcomer can follow by ear (some readers listen with text-to-speech) and by eye. `SKILL_DIR` is this skill's base directory, shown when the skill loads.

Read `SKILL_DIR/references/example.md` once before your first explanation in a session: it is the gold example of tone, order and length.

## Before you write

- If the topic is about this project, a tool or a recent change, look first: read the files, run read-only commands, check docs. Explain what is true, not what is likely.
- If one thing is genuinely unclear and changes the whole explanation, ask one short question. Otherwise go.

## The reply, in this order

1. **The answer in one or two sentences.** What it is, in everyday words. An analogy helps ("the server is the kitchen, the app is the waiter").
2. **"What is it" or "what changed"**: one short paragraph.
3. **Capabilities or effects** as labelled bullets: `**Label:** one or two plain sentences.` Four to six bullets.
4. **Visual 1: how it moves.** One sentence that introduces it, then the visual, then a one-sentence takeaway.
5. **A practical example**: a real, specific scenario from the user's own world (their projects, tools, team), as numbered steps. If it is a story or has levels, also show it as visual 2 (a click-through stepper).
6. **Visual 3: a chart**, only when you have real numbers (sizes, counts, times, costs). With no real numbers, skip it or show a ladder or comparison instead. Never invent data.
7. **What it affects and what it doesn't**, or rules of thumb, as labelled bullets.
8. **What you did not check**, said plainly in one or two sentences, if anything.
9. **Commands or next steps** at the very end. Each command goes in its own fenced `bash` block. Ordered steps the user must do go last, numbered.

At most three visuals. Keep the whole reply around 350 to 600 words of text.

## Style

- Plain words, pitched a little above everyday. No jargon without a plain explanation next to it.
- Write for listening: short sentences, no symbol-heavy lines, no long tables (one small table at most), no emoji.
- Sentence case for headings and labels. Bold only for labels at the start of a bullet or short headings, never mid-sentence.
- Reply in the language the user's own instructions ask for; if they set none, use the language of the request.
- All explanation goes in the reply text. Visuals hold only short labels.

## Choosing visuals

| The idea is about | Draw |
|---|---|
| Things moving between parts (data, requests, work, money) | Animated flow diagram (recipe 1) |
| A story over time, or levels and options | Click-through stepper (recipe 2) |
| Real quantities to compare | Bar list (recipe 3) |
| Order of steps with no movement | The flow diagram without animation |

The recipes, with exact sizing rules, are in `SKILL_DIR/references/visual-recipes.md`. Copy a recipe and change its content; keep its structure.

## Rendering: use the first that is available

1. **Inline picture tool** (`mcp__visualize__show_widget` in the Claude desktop app, `show_widget` in claude.ai chat). Call its `read_me` once per conversation with the modules `diagram` and `interactive`, then make one call per visual. Clickable parts use `sendPrompt('…')` for a follow-up question.
2. **Private artifact page** (the `claude-artifacts` tools: the terminal CLI, cloud sessions). If that server has a `guide` tool, read its `pages` topic first. Put all visuals into one copy of `SKILL_DIR/assets/page-template.html`, one `<section>` each, and publish it as a new artifact with `publish_version` (title "Explained: <topic>", icon `book`). It starts private: do not change who can see it. Give the link in the reply where the visuals would have gone; the text explanation stays in the reply.
3. **claude.ai chat without the picture tool**: one HTML artifact in the chat holding the visuals.
4. **Nothing above**: draw text diagrams (boxes and arrows in a `text` code block, a small table) and say in one line that pictures weren't available here.

Never put secrets, tokens, emails or other personal details into a visual or a page.

## "GIF"

A moving diagram inside the reply is the GIF: dots travelling along the arrows (SVG `animateMotion`), as in recipe 1. Do not make `.gif` files.
