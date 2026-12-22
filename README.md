# Fasting & Calorie Tracker

A Claude plugin that builds your own **intermittent fasting timer**, **calorie tracker**
and **daily routine** planner as an **iPhone widget** (Home Screen and Lock Screen).
Works for 16:8, 18:6 and any eating window that fits in one day.

The widget shows:

- whether you are **fasting** or in your **eating window**, with a live countdown
- the **step of your day** you are on (a meal, a workout, wind-down, sleep)
- what is **coming up** next
- an optional **tap-to-add calorie counter** that resets every day
- Lock Screen versions: a ring, a two-line card and an inline timer

You tell Claude your eating window, your daily steps and your sleep times. Claude fills
in the template and builds the widget for you. Different times on weekends and later
bedtimes on Friday and Saturday nights are supported.

## Install

In Claude Code, run:

```
/plugin marketplace add SepidehEntezari/fasting-day-widget
/plugin install fasting-day-widget@fasting-day-widget
```

Then ask Claude something like "Make me a fasting widget".

The widget itself runs in the Claude app on iPhone and iPad. If your session cannot
build Claude app widgets, Claude gives you the finished `widget.js` to paste into the
Claude app on your phone.

## Updates

Each release raises the `version` in
`plugins/fasting-day-widget/.claude-plugin/plugin.json`. To get the newest version:

```
/plugin marketplace update fasting-day-widget
```

Or turn on auto-update: open `/plugin`, go to **Marketplaces**, pick
`fasting-day-widget` and turn auto-update on.

## Edit the template by hand

The template is the code block in
`plugins/fasting-day-widget/skills/fasting-day-widget/template.md`. Copy it into a file
named `widget.js`. Only the **PLAN** section at the top needs changing:

| Setting | What it is |
| --- | --- |
| `EAT_START`, `EAT_END` | Eating window, as 24-hour numbers (`19.5` = 7:30 PM). Same day only. |
| `WEEKEND_MORNINGS` | Days whose mornings use a step's `weekendAt` time (0 = Sunday). |
| `LATE_NIGHTS` | Days whose evenings use a step's `lateAt` time. |
| `STEPS` | Your day: time, name, short name, icon. |
| `SHOW_CALORIES`, `DAILY_KCAL`, `QUICK_ADD` | The calorie counter and its buttons. |
| `COLORS` | Light and dark colors for the fasting and eating states. |

## About the calorie numbers

The numbers in the template are placeholders, not advice. Use your own, or turn the
counter off with `SHOW_CALORIES = false`. For targets that suit you, talk to a doctor
or a dietitian.

## License

MIT

## What this plugin does and doesn't do

It contains one skill and one widget template: no hooks, no MCP servers, no scripts,
no package installs and no network requests. Your plan stays in your conversation with
Claude and in the widget you build.
