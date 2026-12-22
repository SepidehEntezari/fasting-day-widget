# Fasting & Calorie Tracker

An **intermittent fasting timer**, **calorie tracker** and **daily routine** planner, as a
Home Screen and Lock Screen **iPhone widget**. Works for 16:8, 18:6 and any eating
window that fits in one day.

Tell Claude when your eating window opens and closes, the steps of your day (meals,
workouts, wind-down, sleep) and, if you like, a few quick-add calorie buttons. Claude
fills in the widget template with your plan and builds the widget for you.

The widget shows:

- whether you are **fasting** or in your **eating window**, with a live countdown
- the **step of your day** you are on, and what is **coming up** next
- an optional **tap-to-add calorie counter** that resets every day
- Lock Screen versions: a ring, a two-line card and an inline timer

Later mornings on weekends and later bedtimes on Friday and Saturday nights are
supported.

## How to use it

Ask Claude something like "Make me a fasting widget". Claude asks a few short questions,
reads your plan back to you, then builds the widget. The widget runs in the Claude app on
iPhone and iPad. Where a session can't build Claude app widgets, Claude gives you the
finished `widget.js` to paste into the Claude app on your phone.

## What this plugin does and doesn't do

- It contains one skill and one widget template. It has no hooks, no MCP servers, no
  scripts and no package installs.
- It makes no network requests and sends your plan nowhere. Your answers stay in your
  conversation with Claude and in the widget you build.
- The calorie counter keeps a list of today's taps inside the widget and clears it when
  the date changes.

## About health numbers

The skill never suggests a fasting length or a calorie target, and the numbers in the
template are placeholders. Use your own, or leave the counter off. For targets that
suit you, talk to a doctor or a dietitian.

## License

MIT, see `LICENSE`.
