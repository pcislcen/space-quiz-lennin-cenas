# Copilot instructions

## Project structure and behavior

- The app is a self-contained, single-page quiz in the root `index.html`. Markup, styles, question data, and JavaScript live in that file; open it directly in a browser, with no server or build step.
- The `questions` array is the source of truth for quiz content. Each entry has a question, answer choices, a zero-based `correct` index, and a short explanatory `fact`.
- `renderQuestion()` builds the answer buttons from the current question. `selectAnswer()` updates scoring, feedback, and progress. `showResults()` chooses the final emoji and message. Keep these functions and the IDs they update in sync when changing quiz behavior.

## Commands and checks

- There are no package manifests or configured build, test, or lint commands.
- To run the app, open `index.html` directly in a browser. For interaction changes, manually check correct and incorrect answers, progress, the final results, and restarting the quiz.

## Project-specific conventions

- Keep the app self-contained in `index.html`; do not add dependencies or require a server.
- Keep user-facing copy in Spanish and retain `lang="es"`.
- Keep question choices and their `correct` index together in the `questions` data; use the existing feedback fact to explain each answer.
- Use native buttons for answers and actions. Preserve the existing focus flow, visible focus styles, live feedback, and progress-bar ARIA values when changing interactions.
- Respect `prefers-reduced-motion`; only animate decorative stars when the user has not requested reduced motion.
