# NoteForge

A single-file, browser-only web app for writing psychiatry progress and consult notes faster, alongside Cerner PowerChart templates.

Open `index.html` in a browser. Nothing is sent anywhere: the phrase library, presets and training text are saved in the browser's local storage, and the current note is kept only until the tab closes or **New patient** is pressed.

## Features

- **Dotphrases**: type `.` plus a shortcut and space (e.g. `.dsi `), or type `.` to search the library. Phrases support `***` blanks (Tab/F2 to jump), `{a|b|c}` pick lists, pronoun tokens (`{she} {her} {him} {herself}`) and `{date}`.
- **Text prediction**: local word n-gram model trained on your writing style, your library, pasted training text and what you type in note sections. When you've typed three letters of a word it hasn't seen in your notes, it completes it from a built-in list of about 530 psychiatric and medical terms (medications, disorders, MSE terms, scales, labs, BC legal terms) plus your own word list. Tab accepts, → accepts one word, Esc hides. On a phone or tablet, tap the Accept button that appears under the suggestion.
- **MSE writer**: clickable options in a five-line MSE format, with built-in and saved presets.
- **Impression / diagnosis writer**: diagnosis rows with qualifier, specifier and status (`Diagnosis - status`), plus a summary line.
- **Consult impression writer**: assembles the identifying line, presentation, assessment (can be filled from the MSE), collateral, clinical picture, differential and risk statement.
- **Plan writer**: one-click plan lines (MHA status, capacity, medications, delirium measures, follow-up).
- **Templates**: Progress note and Consult note are built in; duplicate one or make a new template, then name it, reorder sections, pick each section's type (phrase buttons, MSE, impression, diagnosis list, identifying information, impression paragraph, or a Cerner-filled reminder) and choose which phrase categories it shows. Add **fixed text** (headings, labels, blank lines) anywhere; each section's output is placed between the fixed text above and below it, so it lands in the right part of the note whatever order you click in.
- **Format menu**: on the note box; applies to the selected text, or the whole note if nothing is selected — remove/add line breaks, sentence case, title case, UPPERCASE, lowercase, remove bullets or numbering, trim whitespace, remove extra spaces, remove empty lines, double-space lines. Ctrl+Z undoes it.
- **Library**: searchable, editable, import/export as JSON or CSV.

There is one note page; the chosen template decides which sections appear. Each section (Subjective, MSE, Impression, Plan…) has its own text box with **Add**, **Format**, **Clear** and **Copy** below it. **Add** opens that section's phrase buttons or builder inline; builders fill the box automatically. **Copy note** joins all sections with the template's fixed text (headings and blank lines), leaving out empty sections. The left sidebar can be collapsed: phrase buttons insert at the cursor, and the MSE, impression, diagnosis and identifying-information builders have an **Add to note** button (which becomes **Update in note** and replaces its earlier text). Copy the note as plain text with one click. Fields the template already fills (PRNs, medications, labs, vitals) are not generated.

© Bryan Chow 2026
