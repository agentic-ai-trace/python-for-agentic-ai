# python-for-agentic-ai

A Python book for AI engineers who want to build agentic AI systems.

## Getting started

With Python 3.11 or newer and uv installed, run `uv sync --locked` from the repository root.

## Project layout

- [knowledge/](knowledge/) holds the question list, answers, mistakes, lessons, and progress.
- [src/python_master/](src/python_master/) holds reusable Python examples.
- [exercises/](exercises/) holds practice exercises.
- [tests/](tests/) holds tests for the examples.
- [book/](book/) holds the outline and chapter drafts.

## Python Master learning workflow

- [Question list](knowledge/question_list.md): stable QL IDs, favorites and recall summaries.
- [Mistakes](knowledge/mistakes.md), [lessons](knowledge/lessons.md), [progress](knowledge/progress.md).
- [Book outline](book/outline.md).

Use one canonical answer per question. Check for duplicates before assigning a new ID. Chat conventions: `ql` hides recall; `ql | Fav` filters favorites; `ql | Recall` shows recall; `7 | Answer` retrieves the answer; `7 | Recall` retrieves recall; `7 | Fav` marks a favorite; `sync` requests persistence. These are conversational conventions, not executable commands or automatic synchronization.

Migrated answers are consolidated reconstructions, not guaranteed verbatim transcripts. Exercises are not marked complete without evidence.
