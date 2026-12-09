# NoteForge

A single-file, browser-only web app for writing psychiatry progress and consult notes faster, alongside Cerner PowerChart templates.

Open `index.html` in a browser. Nothing is sent anywhere: the phrase library, presets and training text are saved in the browser's local storage, and the current note is kept only until the tab closes or **New patient** is pressed.

## Features

- **Dotphrases**: type `.` plus a shortcut and space (e.g. `.dsi `), or type `.` to search the library. Phrases support `***` blanks (Tab/F2 to jump), `{a|b|c}` pick lists, pronoun tokens (`{she} {her} {him} {herself}`) and `{date}`.
- **Text prediction**: local word n-gram model trained on your writing style, your library, pasted training text and what you type in note sections. Tab accepts, → accepts one word, Esc hides.
- **MSE writer**: clickable options in a five-line MSE format, with built-in and saved presets.
- **Impression / diagnosis writer**: diagnosis rows with qualifier, specifier and status (`Diagnosis - status`), plus a summary line.
- **Consult impression writer**: assembles the identifying line, presentation, assessment (can be filled from the MSE), collateral, clinical picture, differential and risk statement.
- **Plan writer**: one-click plan lines (MHA status, capacity, medications, delirium measures, follow-up).
- **Library**: searchable, editable, import/export as JSON or CSV.

Every section adds to one shared note box on the right: phrase buttons insert at the cursor, and the MSE, impression, diagnosis and identifying-information builders have an **Add to note** button (which becomes **Update in note** and replaces its earlier text). Copy the note as plain text with one click. Fields the template already fills (PRNs, medications, labs, vitals) are not generated.

© Bryan Chow 2026
