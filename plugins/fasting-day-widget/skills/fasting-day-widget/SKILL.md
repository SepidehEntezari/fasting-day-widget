---
name: fasting-day-widget
description: Fasting & Calorie Tracker. Build a personal iPhone or iPad widget (intermittent fasting timer, calorie tracker, daily routine) that shows the person's fasting or eating window with a countdown, the step of their day they are on, what comes next, and an optional tap-to-add calorie counter. Use when someone wants a fasting widget, an intermittent fasting timer, or a daily routine or meal-plan widget for their Home Screen or Lock Screen.
---

# Fasting Day widget

This skill turns one person's schedule into a widget. The widget code is the code block in
`template.md`, next to this file. Only its PLAN section changes from person to person;
leave the code under `END OF PLAN` alone unless the person asks for a new feature.

## 1. Ask for their plan

Ask in a few short questions, one topic at a time, in the person's own language.
Offer the example plan in the template as a starting point they can edit.

1. **Eating window**: when it opens and when the fast starts. Both times must fall on
   the same calendar day (for example 12 PM to 8 PM). If theirs crosses midnight, say
   the template does not support that yet.
2. **Steps of the day**: what they do and when (waking up, meals, workouts, a wind-down
   routine, sleep). Ask for a short label for each, used on the small widget.
3. **Weekends and late nights**: whether they wake later on some mornings, or go to bed
   later on some nights. These become `weekendAt` and `lateAt` on the matching steps.
4. **Calorie counter**: whether they want it. If yes, ask for their own daily reference
   number and the quick-add buttons they want (a label and a number each).

Use their words for step names. Do not add steps they did not mention.

## 2. Keep health choices with the person

- Never suggest a fasting length, a calorie target or calorie numbers for foods. Use
  only the numbers the person gives. If they ask what number to use, say that this is a
  question for their doctor or a dietitian, and offer to leave the counter off for now.
- If the person mentions an eating disorder, a medical condition, pregnancy, or signs of
  very restrictive eating, set `SHOW_CALORIES = false` and do not bring calories up again.
- Steps such as medicines or supplements can be named however the person likes. Never
  add advice about them.

## 3. Fill in the template

Copy the code block from `template.md` into a file named `widget.js` and edit only the
PLAN section:

- `EAT_START`, `EAT_END`: hours as 24-hour numbers (`19.5` is 7:30 PM).
- `WEEKEND_MORNINGS`, `LATE_NIGHTS`: day numbers, 0 = Sunday to 6 = Saturday.
- `STEPS`: one entry per step, with `at`, `name`, `short`, `icon`, and optionally
  `weekendAt` and `lateAt`. A night step after midnight uses hours past 24
  (`24.5` is 12:30 AM).
- `SHOW_CALORIES`, `DAILY_KCAL`, `QUICK_ADD`.
- `COLORS`: only if they ask for other colors.

Icons are Phosphor icon names. The template uses `sun`, `barbell`, `fork-knife`,
`moon`, `bed`, `fire`, `egg`, `fish`, `pill`, `person-simple-run` and
`arrow-bend-up-left`; prefer these.

Before moving on, read the plan back to the person as a short list of times and labels
and let them correct it.

## 4. Turn it into a widget

The template is written for the widget runtime of the Claude app on iPhone and iPad.

- If this session can make Claude app widgets (for example, the app offers an iPhone
  widget builder), use that to build and preview a widget from the filled-in file,
  then tell the person how to add it from the Claude app.
- Otherwise, give the person the filled-in `widget.js` and tell them to open the
  Claude app on their iPhone, paste it, and ask Claude to make it into a Home Screen
  widget.

## 5. Later changes

When the person's routine changes, edit only the PLAN section of their widget and keep
the rest. Read the new plan back to them before you rebuild it.
