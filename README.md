# Her TOC Lab 🎀

**Understand the Theory. Master the Logic. Own the Exam.**

A browser-based Theory of Computation study companion that turns abstract concepts into interactive practice. Designed to help engineering students understand formal languages, build intuition and learn from their mistakes.

## Features

- Interactive automata lab with acceptance and rejection feedback.
- Guided pumping lemma and formal proof practice.
- Exam simulator with misconceptions, hints and retries.
- Question bank, mistake tracking, flashcards and Pomodoro.
- Customizable syllabus and JSON progress backup/import.

**Tech stack:** HTML · CSS · JavaScript · Python 3

## Run locally

Clone or download this repository, then open Terminal inside the project directory:

```bash
python3 server.py
```

Open <http://localhost:5180> in your browser. Use `Ctrl+C` to stop. The local server requires only Python 3, no extra packages.

## Try it in two minutes

1. In Syllabus, tick only what your course covers.
2. Automata Lab → preset “ends in 01”: `0101`, `001`, `1001`, and `01` are accepted; `11`, `1`, and the empty string are rejected.
3. Pumping Lemma → Easy set: try an answer and read the feedback.
4. Exam Simulator → Practice Mode: try an incorrect answer to see the misconception, hint and retry flow.
5. Question Bank → My Mistakes shows what you missed. Study Center contains flashcards and Pomodoro.
6. 💾 exports progress as JSON; 📂 imports it.

## Project structure

- `public/index.html` — interface, topics (`TOP`), questions (`QB`), guided proofs (`SETS`), explanations (`CON`).
- `server.py` — lightweight local server.
- `data/state.json` — study progress; keep personal records and backups out of public commits.

## Learning scope

Built-in questions and explanations are generic textbook Theory of Computation, not official exams. Add your professor's notation to your own notes, flashcards and question bank.

The project demonstrates how formal computer science can be turned into an approachable, interactive learning experience.
