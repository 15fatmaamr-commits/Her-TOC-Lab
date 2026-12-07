# HER TOC LAB 🎀
Understand the Theory. Master the Logic. Own the Exam.

## Launch (macOS, Intel or Apple Silicon)
    cd ~/Downloads/her-toc-lab
    python3 server.py
Opens at http://localhost:5180 (Ctrl+C to stop). Needs only Python 3 — no installs.

## Test it (2 minutes)
1. Syllabus: tick only what your course covers.
2. Automata lab -> preset "ends in 01" -> `0101`, `001`, `1001`, `01` are accepted; `11`, `1`, and the empty string are rejected.
3. Pumping lemma -> Easy set: answer wrongly on purpose and read the feedback.
4. Exam simulator -> Practice mode, wrong answer -> misconception + hint + retry.
5. Question bank -> My mistakes shows what you missed. Study center -> flashcards, Pomodoro.
6. 💾 exports your data as JSON, 📂 imports it. Data lives in `data/state.json`.

## Source of truth
Built-in questions/explanations are generic textbook ToC. Add your professor's notation as notes, flashcards and
question-bank entries. Nothing here claims to be from your exams.

## Customize
Everything is in `public/index.html`: `TOP` (topics), `QB` (questions), `SETS` (guided proofs), `CON` (explanations).
