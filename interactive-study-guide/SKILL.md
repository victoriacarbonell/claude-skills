---
name: "interactive-study-guide"
description: "Turns a course syllabus (PDFs, PPTX, notes) into an interactive study web page with per-topic summaries, visual explainers and shuffleable quizzes. Use when asked to study or summarize course material."
---

# Interactive study guide

This skill turns a course syllabus into a single HTML page that is quick to study from. The page has a detailed summary of each topic, drawings and interactive tools that explain the concepts, exam-style quizzes that can be reshuffled, and review flashcards. The aim is understanding, not rote memorization: plain, friendly explanations that stay accurate to the material.

**Language:** write the guide in the language of the user's request or course material. The UI labels in this skill are given in English; translate them to that language.

This skill does not fix colours, fonts or which interactive tools to build. Those depend on the subject. What is fixed is the structure and the quality of the content.

## 1. Read ALL the material first

- Read every document in full: project docs, attachments, folders. Do not summarize from memory or from titles.
- Some slides are image-only with no extractable text. Note them: anything you fill in there must be marked as "Beyond the syllabus" or "approximate".
- While reading, note:
  - literal definitions;
  - figures, dates and proper names;
  - formulas;
  - regulations;
  - classifications;
  - local cases and the lecturer's own examples (these often show up in exams);
  - likely errata (odd units, mistyped isotopes, values that don't add up).
- Group the material into logical topics (8 to 15). They need not match the files one to one. For each topic, record which documents it comes from.

## 2. Fixed structure of each topic

Each topic is a section with:

1. **Number and a title** that states what it is about. Underneath, a small line naming the source documents.
2. **"In one sentence"**: a highlighted box explaining the core idea as if to someone who knows nothing about it. This is the most important part of the topic.
3. **Detailed summary** covering everything the exam could ask. Use short prose, lists, comparison tables (A vs B, classifications, timelines, regulations) and formulas in their own block, with every term explained. Explain the why, not just the what.
4. **At least one visual or interactive element** that shows how the topic works (see section 3).
5. **"Must know"**: 6 to 8 bullet points with the facts most likely to be examined.
6. **"Test yourself"**: the topic quiz (see section 4).

Two kinds of notes go in boxes:

- **"Beyond the syllabus" box** (distinct, low-key style): for added context that helps understanding but is not in the material. Never mix added content with syllabus content without marking it.
- **Erratum or controversy warning**: if the material contains a likely error, say so next to the figure and state what to answer in the quiz. If the material argues a minority or disputed position, summarize it faithfully ("according to the course…") and add a short, neutral note with the mainstream view. For the quiz, the lecturer's material is what counts.

## 3. Interactive elements (chosen per subject)

There is no fixed list. For each topic, ask: what thing, if the student could move it, would make the topic click? Some ideas:

- **Simulator of a mechanism:** sliders that change one variable and redraw the result. For example, atmospheric stability and plume shape, a circuit, a chemical equilibrium or a supply-and-demand curve.
- **Calculator for a formula from the syllabus:** inputs next to a large result, a chart of the result against one variable with the current point marked, and a warning when the inputs fall outside the formula's range of validity.
- **Scale or ruler:** sizes, orders of magnitude or application ranges, with a slider that shows which category a value belongs to.
- **Regulatory decision tree:** "what does the regulation require in this case?".
- **Category explorer:** chips that show a schematic drawing and its examples.
- **Diagrams:** a header illustration with clickable parts, process chains, bar charts with real figures from the syllabus.

Rules:

- Use only data from the syllabus. If a range or value is not in the material, mark it as approximate.
- Every interactive element opens in a useful state, with realistic example values.
- Charts are SVG drawn at the container's real pixel size (with ResizeObserver), with labels at 13 to 15 px. Below 520 px wide, use fewer ticks and shorter labels.
- Compute results in the script from the data. Do not hard-code numbers into the drawing.

## 4. Quizzes (keep exactly this behaviour)

**Question bank.** An array `BANK` of objects `{t:"t3", d:1|2|3, q:"…", o:["correct", "distractor", …], e:"explanation"}`.

- The correct option is always first in `o`; options are shuffled when rendered.
- 7 to 15 questions per topic. Over 100 in total if the syllabus allows.
- `d` is the difficulty: 1 = easy (definitions), 2 = medium (figures and classifications), 3 = hard (reasoning, applied cases, "why…?").
- Distractors must be plausible: neighbouring figures, concepts that are easily confused, other regulations from the same syllabus.
- The explanation `e` says why the answer is right and clears up the typical confusion, e.g. "148 is the USEPA level; 300 is the Spanish one".
- Avoid near-duplicate questions.

**Per-topic quiz** (`<div class="mini" data-t="tN">` at the end of each topic):

- Shows all of the topic's questions, ordered easy to hard, each with a topic and level tag.
- When an option is clicked:
  - it turns green or red;
  - on a wrong answer, the correct one is highlighted too;
  - the explanation appears, starting with "Correct." or "No.";
  - the question locks.
- Live score: "X of N right".
- A **"Shuffle and retry"** button that re-renders the quiz with options in a new order and resets the score.

**Mock exam** (final section):

- One chip per topic, all on at the start, each toggleable (at least one always stays on).
- A selector for the number of questions: 15, 25, 40 or all.
- A **"New exam"** button that picks random questions from the active topics, sorts them by difficulty and shuffles their options.
- Score: "correct / answered · % · N left".

**Key-number flashcards**:

- 25 to 40 cards, each showing a key figure, date or value. Tapping a card flips it to show what it refers to.
- Shuffled on page load.

## 5. Format and design

- One self-contained HTML page: inline CSS and JS, no libraries unless they do real work, and Google Fonts with fallbacks. That way it also works as a standalone file, offline.
- At the top: the title, one line saying what the guide is, and a large illustration that represents the subject, with something clickable or interactive.
- Below that, a sticky navigation bar with links to each topic, the exam and the flashcards.
- The palette and typography come from the subject's own world. Before designing, read the artifact design guide if the tool offers one.
- It must read well in light and dark themes, at 400 px wide and at about 700 px. Tables sit in their own scroll container.
- Buttons and controls at least 44 px tall, with a visible focus state.
- All script inside one `{ }` block at the end of `<body>`.

## 6. Checks before delivering

1. Assemble the file and validate the script syntax with `node --check`.
2. Run the page in jsdom with a mocked ResizeObserver and clientWidth/clientHeight values. Check that there are no errors, that every topic quiz has questions, that the exam builds, that the flashcards render and that the interactive tools give sensible numbers.
3. Check two or three calculator results by hand.
4. Check that every figure in the "Must know" boxes and the flashcards is in the material.

## 7. Delivery

- Publish the page as an artifact. If the project allows it, also save a copy in the project's documents.
- In the reply, say in a few lines what the guide contains (topics, interactive tools, number of questions) and flag three things: the errata found, the controversial parts, and anything approximate because it came from image-only slides.
- Offer the standalone `.html` file for sharing with classmates who don't use Claude. It opens with a double click and works offline.