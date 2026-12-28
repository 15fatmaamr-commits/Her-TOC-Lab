# Her TOC Lab 🎀

**Interactive Theory of Computation learning platform**

> Understand the theory. Master the logic. Own the exam.

## Project overview

Her TOC Lab is a browser-based educational application for students studying Theory of Computation. The project turns abstract formal-language and automata concepts into interactive exercises, visual simulations, guided proofs and measurable learning progress.

### Main idea and objective

Topics such as automata, the pumping lemma and undecidability are difficult to master through passive reading alone. The objective is to give students an environment where they can experiment, practice, receive feedback and identify weak areas before examinations.

## Main functionality

| Module | Functionality |
| --- | --- |
| Dashboard | Tracks mastery, accuracy, weakest topics, daily goals, study streaks and upcoming exams. |
| Syllabus | Selects the topics covered in a course and allows students to add their own topics. |
| Professor mode | Provides predefined explanations and practice challenges, with visual lab links for selected topics. |
| Automata Lab | Builds or selects DFA, NFA and ε-NFA examples, visualizes states and transitions, and simulates input strings step by step or automatically. |
| Pumping Lemma & Induction Studio | Guided proof exercises with feedback on logical mistakes. |
| Exam Simulator | Configurable question count and time limit; practice mode gives hints and retries, while exam mode withholds feedback until submission. |
| Question Bank | Records mistakes and supports targeted revision. |
| Study Center | Pomodoro timer, spaced-repetition flashcards, notes and exam tracking. |
| Garden & Badges | Rewards progress through XP, levels, achievements and visual milestones. |

**Topics covered:** alphabet and language foundations, finite automata, regular languages, context-free languages, pushdown automata, Turing machines, decidability and reductions. The automata simulator specifically models finite automata.

## Tools and technologies

| Technology | Role in the project |
| --- | --- |
| HTML5 | Application structure, forms and views |
| CSS3 | Responsive dashboard, visual state cues and themed interface |
| Vanilla JavaScript | Simulation logic, question evaluation, routing, state management and analytics |
| SVG | Visual state and transition diagrams in the automata lab |
| Python 3 standard library | Lightweight local HTTP server |
| JSON & Web Storage | Progress persistence, backups and import/export |
| Git & GitHub Actions | Version control and automated GitHub Pages deployment |

No external application framework or additional Python packages are required.

## System architecture

```mermaid
flowchart LR
    U["Student"] --> UI["Browser interface"]
    UI --> SIM["Automata and exercise logic"]
    UI --> TRACK["Progress and analytics"]
    TRACK --> LS["Browser localStorage"]
    UI -->|"GET / PUT api/state (local mode)"| PY["Python HTTP server"]
    PY --> JSON["JSON state and backup"]
```

- **Presentation layer:** HTML/CSS and JavaScript provide the single-page learning interface.
- **Application logic:** JavaScript implements the state-set simulation, ε-closure, question scoring and feedback.
- **Persistence:** Browser localStorage provides client-side saving. In local-server mode, the state endpoint also persists progress to JSON with a backup of the previous save. GitHub Pages serves the static front end; it does not run the Python server.

## Repository structure

```text
Her-TOC-Lab/
├── public/index.html       # UI, simulator, topics and exercises
├── server.py               # Local HTTP server and JSON persistence
├── data/                   # Local state and backup
└── .github/workflows/      # GitHub Pages deployment
```

## Setup and usage

**Prerequisites:** Python 3 and a modern browser.

1. Clone this repository or download its ZIP.
2. Open Terminal in the project directory.
3. Start the local server:

```bash
python3 server.py
```

4. Open the URL printed in Terminal (normally `http://localhost:5180`). If the port is occupied, the server selects another available port. Press `Ctrl+C` to stop.

## Demonstration and manual test cases

| Test | Expected result |
| --- | --- |
| DFA preset: strings ending in 01 | `0101`, `001`, `1001`, `01` accepted; `11`, `1`, and ε rejected |
| Step through an input | The active state or state set and tape position update |
| Incorrect practice answer | Misconception, hint and retry flow |
| Timed examination | Feedback is withheld until submission |
| Export/import JSON | Saved progress can be backed up and restored |

Try the NFA and ε-NFA presets as well to observe nondeterministic state sets and epsilon transitions.

## Engineering concepts demonstrated

- Finite automata and ε-closure algorithms.
- Interactive visualization of computational states.
- Modular educational content and deterministic assessment logic.
- Client-side state management, HTTP communication and JSON persistence.
- Accessible learning design and feedback-driven revision.

## Scope and future improvements

The current built-in content uses generic textbook material, not official university exams, and the explanations are predefined rather than generated by a live AI service. Future ideas include more formal-language simulations, expanded proof question coverage and automated regression tests. Keep personal study records and backup files out of public commits.
