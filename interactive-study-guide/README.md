# interactive-study-guide

A Claude skill that turns a course syllabus (PDFs, PPTX, notes) into a single interactive study page: a detailed summary of each topic, visual explainers and small simulators, exam-style quizzes you can reshuffle, a mock exam and review flashcards.

## Why

Studying straight from slides is slow, and generic summaries skip what actually shows up in exams. This skill reads all the material first and builds a page aimed at understanding, not rote memorization, while staying faithful to the syllabus.

## How it works

1. **Reads all the material.** Every document in full, noting definitions, figures, formulas, regulations, the lecturer's own examples and likely errata. Groups it into 8 to 15 topics.
2. **Builds each topic with a fixed structure.** Title and sources, "In one sentence", detailed summary, at least one visual or interactive element, "Must know" and a topic quiz.
3. **Marks what is not in the syllabus.** Added context goes in a "Beyond the syllabus" box; errata and disputed positions get a warning saying what to answer in the exam.
4. **Chooses the interactive tools per subject.** Simulators, formula calculators, scales, decision trees or category explorers, using only data from the material.
5. **Generates the quizzes.** A question bank with three difficulty levels and plausible distractors, a quiz per topic with "Shuffle and retry", a configurable mock exam and 25 to 40 key-number flashcards.
6. **Checks before delivering.** Validates the script, runs the page in jsdom, checks calculator results by hand and makes sure every key figure comes from the material.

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
