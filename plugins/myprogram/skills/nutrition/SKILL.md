---
name: nutrition
description: Use when the athlete talks about food, calories or body weight in MyProgram — logging a meal ("I had a chicken salad for lunch", "note mon petit-déj", "apunta mi cena"), saving a food or a recipe, checking calories or macros, comparing intake with expenditure ("did I eat enough this week?", "est-ce que je mange assez ?"), changing nutrition targets, or logging a weigh-in.
---

# Nutrition in MyProgram

MyProgram ties nutrition to training: it computes what the athlete burns from their metabolism and their sessions. Reply in the language of their MyProgram profile, and pass `date_du_jour` (YYYY-MM-DD) to every tool that takes it.

## Log a meal

1. Find each food: `lister_aliments_et_plats` for their own foods and dishes, `chercher_aliment` for the MyProgram database and Open Food Facts.
2. When a match is ambiguous (brand, raw or cooked, portion), check with the athlete that it is the right product.
3. Log the whole meal with ONE `noter_repas` call, each food by its `aliment_id` and its quantity: MyProgram computes the values exactly as the app does. A saved dish is logged with `noter_plat`.
4. For a food you cannot find, give your own values and tell the athlete they are estimates.

Everything is written directly in their app.

## Read

- `lire_journal`: their log for one day, or a range of up to 400 days.
- `lire_bilan_nutrition`: intake against expenditure (metabolism and sessions, the same numbers as their app).
- `lire_objectifs`: their goal and their targets.

Answer with the tools' numbers; never estimate what the app already knows.

## Change

- `modifier_ligne_journal`, `supprimer_ligne_journal`: correct their log, only when they ask.
- `modifier_objectif`: change their goal or targets, only when they ask.
- `noter_poids`: log a weigh-in.
- `ajouter_aliment`, `creer_plat`: save a food or a dish without logging anything.

## Always

- No medical diet and no advice for a medical condition: that is for a health professional.
