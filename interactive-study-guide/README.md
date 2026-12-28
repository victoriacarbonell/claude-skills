# interactive-study-guide

A Claude skill that turns a course syllabus (PDFs, PPTX, notes) into a single interactive study page: a detailed summary of each topic explained from zero, visual explainers, simulators and mini-games, exam-style quizzes you can reshuffle, a mock exam and review flashcards. It plays like a game: you earn XP, rank up, and each level unlocks only after you pass a short checkpoint on the previous one.

## Why

Studying straight from slides is slow, and generic summaries skip what actually shows up in exams. This skill reads all the material first and builds a page aimed at understanding, not rote memorization, while staying faithful to the syllabus.

## How it works

1. **Reads all the material.** Every document in full, noting definitions, figures, formulas, regulations, the lecturer's own examples and likely errata. Groups it into 8 to 15 topics.
2. **Builds each topic with a fixed structure.** Title and sources, "In one sentence", detailed summary, interactive elements, "Must know" and a topic quiz.
3. **Explains from zero.** Assumes you know nothing about the subject: starts with context, spells out and explains every acronym, formula and scientific name the first time it appears, uses everyday analogies and flags classic exam confusions. Ends with an acronym dictionary.
4. **Marks what is not in the syllabus.** Added context goes in a "Beyond the syllabus" box; errata and disputed positions get a warning saying what to answer in the exam.
5. **Fills every level with things to touch.** At least one interactive element per level, chosen per subject: "try not to break it" simulators, drawings that redraw with a slider, formula calculators, scales, technology comparers and mini-games (put the steps in order, classify the case), using only data from the material.
6. **Adds a game layer.** XP for exploring, playing and answering, ranks named after the subject, streak multipliers and key-number cards earned as rewards. Progress is saved in the browser.
7. **Locks levels behind checkpoints.** The material is split into levels in prerequisite order, with a level map. Each level ends with 2 or 3 questions; answer them all correctly to open the next one. A review mode unlocks everything before the exam.
8. **Generates the quizzes.** A question bank with three difficulty levels and plausible distractors, a quiz per topic with "Shuffle and retry", a final challenge or configurable mock exam and 25 to 40 key-number flashcards.
9. **Remembers your mistakes.** Questions you miss go to a "Review my mistakes" section until you answer them correctly in two different review rounds.
10. **Checks before delivering.** Validates the script, runs the page in jsdom, tests every slider, mini-game and lock, checks calculator results by hand and makes sure every key figure comes from the material.

## Output

- One self-contained HTML file (inline CSS and JS) that works offline and opens with a double click, so it can be shared with classmates who don't use Claude.
- Readable in light and dark themes and on phones.
- The guide is written in the language of your request or of the course material.

## Requirements

- A Claude environment that can read your files (PDF, PPTX, notes) and write an HTML file.
- Optional: an artifact tool to publish the page, and Node.js for the syntax and jsdom checks.

## Installation

**Claude Code**: copy the `interactive-study-guide` folder into your skills directory:

```
~/.claude/skills/interactive-study-guide/SKILL.md
```

or into `.claude/skills/` inside a project to enable it for that project only.

**Claude apps**: upload the `interactive-study-guide` folder as a custom skill.

## Usage

Attach or point to your course material and ask something like:

- "Make me a study guide for this subject"
- "Summarize these slides so I can study for the exam"

## Limitations

- **Image-only slides.** Content Claude cannot extract as text is filled in and marked as approximate or "Beyond the syllabus"; check those parts against your notes.
- **Quality depends on the material.** If the syllabus is incomplete, so is the guide.
- **Long courses produce large pages.** Very long syllabi may need to be split by unit.
