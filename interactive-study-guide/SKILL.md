---
name: "interactive-study-guide"
description: "Turns a course syllabus (PDFs, PPTX, notes) into an interactive study web page with per-topic summaries, visual explainers and shuffleable quizzes. Use when asked to study or summarize course material."
---

# Interactive study guide

This skill turns a course syllabus into a single HTML page that is quick to study from. The page has a detailed summary of each topic, drawings and interactive tools that explain the concepts, exam-style quizzes that can be reshuffled, and review flashcards. The aim is understanding, not rote memorization: plain, friendly explanations that stay accurate to the material.

**Language:** write the guide in the language of the user's request or course material. The UI labels in this skill are given in English; translate them to that language.

This skill does not fix colours, fonts or which interactive tools to build. Those depend on the subject. What is fixed is the structure, the quality of the content, the from-zero explanations (section 2b), the amount of interactivity (section 3), the mistake review (section 4a), the game layer (section 4b) and the locked levels (section 4c).

**Assume the student knows nothing about the subject.** The guide is written for an absolute beginner: someone smart who has never seen the topic. Accuracy stays the same; only the way of explaining changes.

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
4. **At least one interactive element per level, ideally one per main idea** (see section 3). Checkpoints and quizzes do not count toward this.
5. **"Must know"**: 6 to 8 bullet points with the facts most likely to be examined.
6. **"Test yourself"**: the topic quiz (see section 4).

Two kinds of notes go in boxes:

- **"Beyond the syllabus" box** (distinct, low-key style): for added context that helps understanding but is not in the material. Never mix added content with syllabus content without marking it.
- **Erratum or controversy warning**: if the material contains a likely error, say so next to the figure and state what to answer in the quiz. If the material argues a minority or disputed position, summarize it faithfully ("according to the course…") and add a short, neutral note with the mainstream view. For the quiz, the lecturer's material is what counts.

## 2b. Explain from zero ("for dummies" mode)

- **Start with context.** The first level explains what the subject is about and the basic places, objects and words everything else relies on (e.g. what a treatment plant is, what sludge is) before any technical content.
- **No unexplained acronym or scientific name, ever.** The first time an acronym appears, write what it stands for and what it means in plain words, e.g. "**EDAR** (Estación Depuradora de Aguas Residuales): the plant that cleans dirty water". Same for chemical formulas ("CH₄, methane, the gas in a kitchen hob"), Latin names and jargon ("anaerobic means without oxygen").
- **Everyday analogies.** Each level has at least one "Think of it like this:" box comparing the mechanism to something from daily life (a factory assembly line, a clogged straw, limescale on a tap). The analogy must not contradict the material.
- **Short sentences, the why before the what.** Explain cause and effect as a chain ("too much food → acids build up → pH drops → the microbes die").
- **"For the exam" box** for the classic confusions (e.g. "slowest stage ≠ most sensitive stage").
- **Acronym dictionary** at the end of the page, always unlocked, with every acronym and symbol used and a one-line plain explanation.
- When the user asks for a summary in the chat instead of a page, apply the same rules: context first, every acronym spelled out and explained, analogies, a final "if you only remember N things" list.

## 3. Interactive elements (chosen per subject)

The guide should be full of things to touch: every level has at least one, and the most important ideas get their own. Checkpoints and locks are added on top of this, never instead of it. There is no fixed list. For each idea, ask: what thing, if the student could move it, would make it click? Some ideas:

- **Simulator of a mechanism:** sliders that change one variable and redraw the result. For example, atmospheric stability and plume shape, a circuit, a chemical equilibrium or a supply-and-demand curve.
- **Calculator for a formula from the syllabus:** inputs next to a large result, a chart of the result against one variable with the current point marked, and a warning when the inputs fall outside the formula's range of validity.
- **Scale or ruler:** sizes, orders of magnitude or application ranges, with a slider that shows which category a value belongs to.
- **Regulatory decision tree:** "what does the regulation require in this case?".
- **Category explorer:** chips that show a schematic drawing and its examples.
- **Diagrams:** a header illustration with clickable parts, process chains, bar charts with real figures from the syllabus.
- **"Try not to break it" simulator:** sliders for the operating variables of a process (load, temperature, buffer…) with meters and a status line that goes from "all good" to "collapse", so the student sees cause and effect. If the model is qualitative, say so in a small note and keep the syllabus thresholds exact.
- **Physical mechanism drawing:** an SVG that redraws as a slider moves (e.g. applied pressure vs osmotic pressure with water levels and flow arrows; a pipe that corrodes or scales as an index changes).
- **Technology comparer:** chips that show how each option works, its pros, its cons and a bar with its range from the syllabus.
- **Mini-games:** put the steps of a process in order (wrong taps shake), classify cases into categories, reveal "waste or resource?" cards. Each gives XP when completed.

Rules:

- Use only data from the syllabus. If a range or value is not in the material, mark it as approximate.
- Every interactive element opens in a useful state, with realistic example values.
- Charts are SVG drawn at the container's real pixel size (with ResizeObserver), with labels at 13 to 15 px. Below 520 px wide, use fewer ticks and shorter labels.
- Compute results in the script from the data. Do not hard-code numbers into the drawing.

## 4. Quizzes (keep exactly this behaviour)

**Question bank.** An array `BANK` of objects `{id:"t3-ph-drop", t:"t3", d:1|2|3, q:"…", o:["correct", "distractor", …], e:"explanation"}`.

- `id` is unique across the whole page and never changes (see section 4a).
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
- Each card belongs to a level and stays locked (shown as a padlock with "Pass level N") until that level is passed: the cards are the level's reward.

## 4a. Mistake review

The guide remembers every question the student gets wrong and lets them practise only those.

- **Stable ids.** Every question in `BANK`, the checkpoints and the final challenge has its own `id` and a topic `t`. Write the `id` by hand from the content (e.g. `t3-ph-drop`), never from the array position or the option order, because both get shuffled. If a guide is updated, a question keeps its `id`; a new question gets a new one.
- **What goes in:** any question answered wrong in a topic quiz, a checkpoint, the mock exam or the final challenge. Each `id` is stored once, however many times and wherever it is missed.
- **Where it shows:** a **"Review my mistakes"** section with a link in the navigation bar showing the number pending. With nothing pending, show a short message ("No mistakes to review") instead of an empty section.
- **Review rounds:** a "New review" button starts a round, which asks each pending question once, with its topic tag, shuffled options and the same feedback as the quizzes. Chips filter by topic. Changing the filter or reloading the page continues the same round: a question already answered in it is not asked again until the next one.
- **What comes out:** a question leaves the list after being answered correctly in two different rounds, so remembering the answer just read is not enough. A wrong answer anywhere, in the review or outside it, sets its count back to zero. Correct answers outside the review do not count.
- **XP:** 5 XP when a question leaves the list, only the first time for each `id`, so missing questions on purpose earns nothing. Single correct answers in the review give no XP.
- **Levels:** the review never passes a checkpoint or unlocks a level. Pending questions from a locked level stay saved but are neither shown nor counted until that level opens.
- **Saving:** keep the pending questions with their counts, the current round and the `id`s that already gave XP in localStorage, together with the rest of the progress and inside try/catch. Without localStorage, the review works for the session. Ignore saved `id`s that no longer exist. "Start over" clears all of this too.

## 4b. Game layer (XP and levels)

The guide should feel like a game or a challenge:

- A sticky **XP bar** under the header: current rank name, a progress bar and the XP total. Every 100 XP is a new rank; rank names come from the subject's world (e.g. for water: Drop, Puddle, Stream, River, Reservoir…).
- **XP sources**: exploring an interactive element for the first time (5–15 XP, once each), finishing a mini-game (15–20 XP), reaching a target state in a simulator (e.g. the right operating zone), each correct checkpoint answer (10 XP), passing a level (30 XP), each correct answer in the final challenge with a **streak multiplier** (×2 from 2 in a row, ×3 from 3), flipping a card for the first time (5 XP), clearing a question from the mistake review for the first time (5 XP), a bonus for a high final score.
- A small **toast** ("+10 XP", "Level unlocked!", "You reach River!") that fades out; respect prefers-reduced-motion.
- A **streak counter** (🔥) in the final challenge.
- Save XP and progress in localStorage inside try/catch, and render fine without it.

## 4c. Locked levels (unlock by understanding)

Content unlocks only when the student has shown they understood what the next part needs:

- Split the material into **levels in prerequisite order** (10 to 15), not just by file: each level only uses ideas from earlier levels. Level 1 is the context and is always open.
- A **level map** near the top: one node per level with its title and state (done ✓, open, locked 🔒), plus the final challenge. Nodes link to their level.
- Each level ends with a **checkpoint** of 2 or 3 questions on that level's essentials, the ones the next level depends on. Same option and feedback behaviour as the quizzes (correct first in the data, shuffled, green/red, explanation starting "Correct."/"No.").
- **All checkpoint questions must be answered correctly** to pass. A wrong answer shows the explanation and a "Review and retry" button that re-asks only that question with its options reshuffled.
- A locked level shows a padlock panel ("Locked: pass the level N checkpoint to open it") instead of its content. On passing, the next level opens with a short reveal animation, the map updates and its cards unlock. Drawings inside a locked level must redraw when it opens (they observe their container with ResizeObserver).
- The **final challenge** (mixed exam-style questions, or the full mock exam of section 4) unlocks after the last level.
- At the end, a low-key **"Review mode: unlock everything"** button (for revising before the exam) and a **"Start over"** button that resets progress.
- Checkpoint questions are basic comprehension (difficulty 1–2) and different from the final challenge questions.

## 5. Format and design

- One self-contained HTML page: inline CSS and JS, no libraries unless they do real work, and Google Fonts with fallbacks. That way it also works as a standalone file, offline.
- At the top: the title, one line saying what the guide is, and a large illustration that represents the subject, with something clickable or interactive.
- Below that, a sticky navigation bar with links to each topic, the exam, the mistake review and the flashcards.
- The palette and typography come from the subject's own world. Before designing, read the artifact design guide if the tool offers one.
- It must read well in light and dark themes, at 400 px wide and at about 700 px. Tables sit in their own scroll container.
- Buttons and controls at least 44 px tall, with a visible focus state.
- All script inside one `{ }` block at the end of `<body>`.

## 6. Checks before delivering

1. Assemble the file and validate the script syntax with `node --check`.
2. Run the page in jsdom with a mocked ResizeObserver and clientWidth/clientHeight values. Check that there are no errors, that every topic quiz has questions, that the exam builds, that the flashcards render and that the interactive tools give sensible numbers. Check the locks: at load only level 1 is open; answering every checkpoint correctly opens all levels, the final challenge and all cards, and the XP total rises. Move every slider to its extremes and play every mini-game to the end.
3. Check the mistake review: all question `id`s are unique; missing a question adds it once, even if it is missed again elsewhere; one correct answer in the review does not remove it; two in different rounds do; missing it again resets the count; the list is still there after reloading the page.
4. Count interactive elements per level: every level has at least one besides its checkpoint.
5. Read the text once looking only for acronyms, formulas and scientific names: each must be explained the first time it appears.
6. Check two or three calculator results by hand.
7. Check that every figure in the "Must know" boxes and the flashcards is in the material.

## 7. Delivery

- Publish the page as an artifact. If the project allows it, also save a copy in the project's documents.
- In the reply, say in a few lines what the guide contains (topics, interactive tools, number of questions) and flag three things: the errata found, the controversial parts, and anything approximate because it came from image-only slides.
- Offer the standalone `.html` file for sharing with classmates who don't use Claude. It opens with a double click and works offline.