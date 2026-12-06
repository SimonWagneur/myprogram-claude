---
name: training-programs
description: Use when the athlete wants to create, import, change or extend a training program, a session or a WOD in MyProgram ("write me a 4-day program", "change today's session", "add a session on Thursday", "I played tennis yesterday", "fais-moi un programme", "change ma séance du jour", "ajoute une séance jeudi", "créame un programa", "cambia mi sesión"). Picks the right tool so that only what was asked changes.
---

# Writing and changing training in MyProgram

Reply in the language of the athlete's MyProgram profile. Pass `date_du_jour` (YYYY-MM-DD) to every tool that takes it.

## 1. Read before writing

- `lire_profil`: sex, age, weight, height, language, and a summary of their body data.
- `lire_forme`: current discomforts, confirmed instructions from a practitioner, recovery. It answers only if the athlete agreed to share their fitness data in the app; without that agreement, do not bring the subject up and do not ask for these details to record them yourself.
- `lire_semaine`: what their programs plan this week and what they actually did (sets, reps, loads).
- For an existing program: `lister_programmes`, then `lire_programme` for the one concerned. If several could match, ask which one.

## 2. Choose the tool: change only what was asked

| The athlete wants | Tool | What happens |
|---|---|---|
| A new program | `importer_programme` | Waits for their confirmation in the app |
| One session changed ("change today's session") | `modifier_seance` | Saved now; only that session changes; undo in the app |
| One more session on a day the program has none ("add a session on Thursday") | `ajouter_seance` | Saved now; no other session moves; undo in the app |
| A session outside any program, planned or already done ("I played tennis yesterday") | `ajouter_seance_libre` | Saved now; undo in the app |
| Several sessions, or the whole program | `modifier_programme` | Waits for their confirmation in the app |
| A WOD | `lire_guide_wod`, `lister_wods`, then `creer_wod` | Added to their WODs, played in the app outside the rankings |

Never rewrite a whole program to add or change a single session.

## 3. Write

- Check every exercise name with `chercher_exercices` and use the catalogue's name when it exists.
- Keep the structure `lire_programme` returns (parts, blocks, roles) and copy unchanged everything the athlete did not ask to change.
- Take current discomforts and confirmed instructions into account: avoid or adapt what loads the area concerned, respect each instruction until its end date, and say in the program's `conseils` what you adapted. This is the only moment they can be respected: the app does not adapt afterwards what an assistant wrote. A discomfort whose adaptations the athlete declined is adapted only if they ask.
- For a WOD, follow the format `lire_guide_wod` describes and avoid repeating one they already have.
- If a tool refuses the content, fix each error it lists and call it again.

## 4. Tell the athlete what happened

Say plainly whether it is waiting for their confirmation in the app (a whole program) or already saved and undoable in the app (a session).

## Always

- Never guess their program or their numbers.
- No diagnosis and no treatment; strong or persistent pain is for a health professional.
