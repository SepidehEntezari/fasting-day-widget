# Widget template

The widget code for the Claude app on iPhone and iPad. Copy the code block below into a file named `widget.js`, then change only the PLAN section at the top.

```js
// Fasting Day widget: template for the Claude app's iPhone / iPad widgets.
// Shows whether you are fasting or in your eating window, a countdown, the step of
// your day you are on, what comes next, and an optional tap-to-add calorie counter.
//
// Edit only the PLAN section below. Everything under it reads from these constants.
// Hours are 24-hour numbers in the phone's own time zone:
//   7 = 7:00 AM, 19.5 = 7:30 PM, 24 = midnight at the end of that day, 24.5 = 12:30 AM.

// ======================= PLAN =======================

// Eating window. It must open and close on the same calendar day (EAT_START < EAT_END).
const EAT_START = 12; // eating window opens
const EAT_END = 20;   // eating window closes and the fast begins

// Days are numbered 0 = Sunday ... 6 = Saturday.
const WEEKEND_MORNINGS = [0, 6]; // mornings where a step's `weekendAt` time is used
const LATE_NIGHTS = [5, 6];      // evenings where a step's `lateAt` time is used (Fri, Sat)

// Steps of the day, in any order. `icon` is a Phosphor icon name.
// Optional per step: `weekendAt` (used on WEEKEND_MORNINGS), `lateAt` (used on LATE_NIGHTS).
const STEPS = [
  { at: 7, weekendAt: 9, name: "Wake up", short: "Wake up", icon: "sun" },
  { at: 8, name: "Workout", short: "Workout", icon: "barbell" },
  { at: 12, name: "First meal", short: "Meal 1", icon: "fork-knife" },
  { at: 15.5, name: "Snack", short: "Snack", icon: "fork-knife" },
  { at: 19.5, name: "Last meal", short: "Meal 2", icon: "fork-knife" },
  { at: 22.5, lateAt: 23.5, name: "Wind-down", short: "Wind-down", icon: "moon" },
  { at: 23, lateAt: 24, name: "Sleep", short: "Sleep", icon: "bed" },
];

// Calorie counter. These numbers are placeholders: put in your own, or set
// SHOW_CALORIES to false to hide the counter. They are not a recommendation.
const SHOW_CALORIES = true;
const DAILY_KCAL = 2000; // the bar is full at this number
const QUICK_ADD = [
  { label: "Meal", kcal: 500 },
  { label: "Snack", kcal: 200 },
  { label: "+100", kcal: 100 },
];

// Colors for the two states, as [light mode, dark mode].
const COLORS = {
  fast: { ground: ["#272C72", "#141838"], well: ["#FFFFFF1F", "#FFFFFF14"], ink: ["#F3F2FF", "#F3F2FF"], soft: ["#F3F2FFC4", "#F3F2FFB8"], faint: ["#F3F2FFAD", "#F3F2FF9E"], accent: ["#FFD27A", "#FFD27A"] },
  eat: { ground: ["#FFC79B", "#3C1E01"], well: ["#FFB06E", "#512A01"], ink: ["#321800", "#FEEFE3"], soft: ["#321800BF", "#FEEFE3B8"], faint: ["#321800B8", "#FEEFE39E"], accent: ["#6B3900", "#FFB578"] },
};

// ===================== END OF PLAN =====================

const HOUR = 3600000;
const formats = {};
const fmt = (locale, options) => {
  const key = locale + "|" + JSON.stringify(options);
  return formats[key] || (formats[key] = new Intl.DateTimeFormat(locale, options));
};

// Calendar date and clock time of a moment, as read in `zone`.
function partsIn(ms, zone) {
  const out = {};
  const f = fmt("en-US", { timeZone: zone, hourCycle: "h23", year: "numeric", month: "numeric", day: "numeric", hour: "numeric", minute: "numeric", second: "numeric" });
  for (const { type, value } of f.formatToParts(new Date(ms))) if (type !== "literal") out[type] = +value;
  out.hour %= 24;
  return out;
}

// The moment when the clock in `zone` shows `hour` on day y-mo-d. Day and hour may overflow.
function momentAt(y, mo, d, hour, zone) {
  const target = Date.UTC(y, mo - 1, d) + Math.round(hour * 60) * 60000;
  const offset = ms => {
    const p = partsIn(ms, zone);
    return Date.UTC(p.year, p.month - 1, p.day, p.hour, p.minute, p.second) - Math.floor(ms / 1000) * 1000;
  };
  return target - offset(target - offset(target));
}

const weekday = (y, mo, d) => new Date(Date.UTC(y, mo - 1, d)).getUTCDay();

// The hour a step happens on day y-mo-d, after the weekend and late-night rules.
function stepHour(step, y, mo, d) {
  const wd = weekday(y, mo, d);
  if (step.weekendAt != null && WEEKEND_MORNINGS.includes(wd)) return step.weekendAt;
  if (step.lateAt != null && LATE_NIGHTS.includes(wd)) return step.lateAt;
  return step.at;
}

// The fasting or eating period that contains `now`.
function periodAt(now, zone) {
  const p = partsIn(now, zone), h = p.hour + p.minute / 60;
  const at = (dd, hour) => momentAt(p.year, p.month, p.day + dd, hour, zone);
  if (h >= EAT_END) return { fast: true, start: at(0, EAT_END), end: at(1, EAT_START) };
  if (h < EAT_START) return { fast: true, start: at(-1, EAT_END), end: at(0, EAT_START) };
  return { fast: false, start: at(0, EAT_START), end: at(0, EAT_END) };
}

// The next `n` things that happen: steps (kind = index in STEPS), "fast" and "eat".
function upcoming(now, zone, n) {
  const p = partsIn(now, zone), all = [];
  for (let dd = -1; dd < 7; dd++) {
    const y = p.year, mo = p.month, d = p.day + dd;
    const items = STEPS.map((s, i) => ({ h: stepHour(s, y, mo, d), kind: i }));
    items.push({ h: EAT_END, kind: "fast" });
    if (!items.some(it => it.h === EAT_START)) items.push({ h: EAT_START, kind: "eat" });
    for (const it of items) {
      const at = momentAt(y, mo, d, it.h, zone);
      if (at > now) all.push({ at, kind: it.kind });
    }
  }
  return all.sort((a, b) => a.at - b.at).slice(0, n);
}

// The step you are on: the latest one that has started in the last 12 hours.
function currentStep(now, zone) {
  const p = partsIn(now, zone);
  let best = null;
  for (let dd = -1; dd <= 0; dd++) {
    const y = p.year, mo = p.month, d = p.day + dd;
    for (const s of STEPS) {
      const at = momentAt(y, mo, d, stepHour(s, y, mo, d), zone);
      if (at <= now && (!best || at > best.at)) best = { at, step: s };
    }
  }
  return best && now - best.at < 12 * HOUR ? best.step : null;
}

const clock = (ms, ctx) => fmt(ctx.locale, { timeZone: ctx.timeZone, hour: "numeric", minute: "2-digit", hourCycle: ctx.units?.hours === 24 ? "h23" : "h12" }).format(new Date(ms));
function dayWord(ms, ctx) {
  const a = partsIn(ms, ctx.timeZone), b = partsIn(ctx.now, ctx.timeZone);
  const diff = Math.round((Date.UTC(a.year, a.month - 1, a.day) - Date.UTC(b.year, b.month - 1, b.day)) / 86400000);
  if (diff === 0) return "Today";
  if (diff === 1) return "Tomorrow";
  return fmt(ctx.locale, { timeZone: ctx.timeZone, weekday: "short" }).format(new Date(ms));
}
const when = (ms, ctx) => dayWord(ms, ctx) + " " + clock(ms, ctx);
const todayAt = (hour, ctx) => { const p = partsIn(ctx.now, ctx.timeZone); return momentAt(p.year, p.month, p.day, hour, ctx.timeZone); };

// Calorie log: one list of numbers per day, cleared when the date changes.
const dayKey = (now, zone) => { const p = partsIn(now, zone); return p.year + "-" + p.month + "-" + p.day; };
const todaysLog = ctx => (ctx.state.kDay === dayKey(ctx.now, ctx.timeZone) ? ctx.state.kLog || [] : []);
const todaysTotal = ctx => todaysLog(ctx).reduce((a, b) => a + b, 0);

const pair = ([light, dark]) => ({ light, dark });
const look = fast => Object.fromEntries(Object.entries(fast ? COLORS.fast : COLORS.eat).map(([k, v]) => [k, pair(v)]));
const FILL = { maxWidth: "infinity", maxHeight: "infinity" };

widget = {
  layout: 2,
  initialState: { kDay: null, kLog: [] },
  actions: {
    async addKcal(ctx, args) {
      const today = dayKey(ctx.now, ctx.timeZone);
      if (ctx.state.kDay !== today) { ctx.state.kDay = today; ctx.state.kLog = []; }
      ctx.state.kLog = [...(ctx.state.kLog || []), args?.kcal ?? 100];
    },
    async undoKcal(ctx) {
      if (ctx.state.kDay !== dayKey(ctx.now, ctx.timeZone)) return;
      ctx.state.kLog = (ctx.state.kLog || []).slice(0, -1);
    },
  },
  leftOut: { small: ["addKcal", "undoKcal"], medium: ["addKcal", "undoKcal"] },
  refreshMinutes: 720,

  timeline(ctx) {
    const now = ctx.now, zone = ctx.timeZone, p = partsIn(now, zone);
    const marks = upcoming(now, zone, 40).map(e => e.at).filter(at => at < now + 30 * HOUR);
    marks.push(momentAt(p.year, p.month, p.day + 1, 0, zone));
    return [...new Set(marks)].sort((a, b) => a - b).map(at => ({ at: at + 1000, state: {} }));
  },

  render(ctx) {
    const fam = ctx.family, zone = ctx.timeZone;
    const period = periodAt(ctx.now, zone), C = look(period.fast), step = currentStep(ctx.now, zone);
    const stateIcon = period.fast ? "moon" : "fork-knife";
    const stateName = period.fast ? "Fasting" : "Eating window";
    const nextLine = (period.fast ? "Eat at " : "Fast starts at ") + clock(period.end, ctx);

    const text = (s, size, weight, o = {}) => Text(String(s), { font: size, weight, color: C.ink, lineLimit: 1, ...o });
    const quiet = (s, size = 15, o = {}) => text(s, size, "regular", { color: C.soft, ...o });
    const iconCell = (name, size, color = C.accent) => Icon(name, { font: size, style: "fill", color, width: 20, frameAlign: "leading" });

    const stateRow = HStack({ spacing: 6 }, iconCell(stateIcon, 17), text(stateName, 17, "semibold", { maxWidth: "infinity", frameAlign: "leading" }));
    const stepRow = size => HStack({ spacing: 6, height: Math.round(size * 1.2), maxWidth: "infinity", frameAlign: "leading" },
      iconCell(step ? step.icon : stateIcon, size),
      text(step ? (fam === "small" ? step.short : step.name) : "", size, "semibold", { minScale: 0.7, maxWidth: "infinity", frameAlign: "leading" }));
    const countdown = size => Text({ timerInterval: [period.start, period.end], countsDown: true, font: size, weight: "bold", monospacedDigit: true, color: C.ink, lineLimit: 1, height: Math.round(size * 1.2), maxWidth: "infinity", frameAlign: "leading", accentable: true });
    const progress = withTimes => VStack({ spacing: 4, maxWidth: "infinity" },
      ZStack({ height: 8, maxWidth: "infinity" }, Progress({ timerInterval: [period.start, period.end], tint: C.accent })),
      withTimes ? HStack({ spacing: 0 }, quiet(clock(period.start, ctx), 13, { color: C.faint }), Spacer({ minLength: 0 }), quiet(clock(period.end, ctx), 13, { color: C.faint })) : null);
    const root = { containerBackground: { linear: [C.ground, C.ground] }, tint: C.accent, color: C.ink, lineGap: 3, padding: 4, design: "rounded", ...FILL, align: "leading" };

    // Calorie counter.
    const total = todaysTotal(ctx), log = todaysLog(ctx);
    const kcalBar = () => ZStack({ height: 8, maxWidth: "infinity" }, Progress({ value: Math.min(total, DAILY_KCAL), total: DAILY_KCAL, tint: C.accent }));
    const kcalButtons = minScale => [
      ...QUICK_ADD.map(q => Button({ action: "addKcal", args: { kcal: q.kcal }, style: "plain", maxWidth: "infinity" },
        Text(q.label, { font: 13, weight: "semibold", color: C.ink, lineLimit: 1, minScale, maxWidth: "infinity", height: 36, background: C.well, cornerRadius: 10 }))),
      Button({ action: "undoKcal", style: "plain", hidden: log.length === 0 },
        Icon("arrow-bend-up-left", { font: 15, weight: "bold", color: C.ink, width: 36, height: 36, background: C.well, cornerRadius: 10, label: "Undo last" })),
    ];
    const kcalWide = () => VStack({ spacing: 8, maxWidth: "infinity" },
      HStack({ spacing: 6, height: 20, maxWidth: "infinity" },
        iconCell("fire", 15),
        Text(total + " kcal", { font: 17, weight: "semibold", color: C.ink, monospacedDigit: true, contentTransition: "numericText", lineLimit: 1, privacy: true }),
        quiet("of " + DAILY_KCAL + " today", 13, { color: C.faint, maxWidth: "infinity", frameAlign: "leading" })),
      kcalBar(),
      HStack({ spacing: 8, maxWidth: "infinity" }, ...kcalButtons(0.8)));
    const kcalCompact = () => VStack({ spacing: 6, maxWidth: "infinity" },
      HStack({ spacing: 8, height: 36, maxWidth: "infinity" },
        Text(total + " kcal", { font: 15, weight: "semibold", color: C.ink, monospacedDigit: true, contentTransition: "numericText", lineLimit: 1, minScale: 0.8, width: 76, frameAlign: "leading", privacy: true }),
        ...kcalButtons(0.75)),
      kcalBar());

    // Coming up list.
    const compactRows = fam === "large";
    const label = kind => kind === "fast" ? ["moon", "Fast starts"]
      : kind === "eat" ? ["fork-knife", compactRows ? "Eat window" : "Eating window opens"]
      : [STEPS[kind].icon, compactRows ? STEPS[kind].short : STEPS[kind].name];
    const calorieRoom = SHOW_CALORIES ? (fam === "extraLarge" ? 96 : fam === "large" ? 62 : 0) : 0;
    const room = fam === "extraWide" ? ctx.height - 40 : fam === "extraLarge" ? ctx.height - 40 - 214 - calorieRoom : ctx.height - 40 - 88 - calorieRoom;
    const rowCount = Math.min(7, Math.max(1, Math.floor((room - 32) / (compactRows ? 32 : 56))));
    const rowH = Math.max(compactRows ? 32 : 44, (room - 32) / rowCount);
    const row = e => {
      const [ic, name] = label(e.kind);
      return compactRows
        ? HStack({ height: rowH, spacing: 10, maxWidth: "infinity" },
            Icon(ic, { font: 15, style: "fill", color: C.soft, width: 20 }),
            text(name, 15, "semibold", { maxWidth: "infinity", frameAlign: "leading" }),
            quiet(when(e.at, ctx), 13, { fixedSize: true }))
        : HStack({ height: rowH, spacing: 12, maxWidth: "infinity" },
            Icon(ic, { font: 17, style: "fill", color: C.soft, width: 20 }),
            VStack({ align: "leading", spacing: 1, maxWidth: "infinity", frameAlign: "leading" }, text(name, 15, "semibold"), quiet(when(e.at, ctx), 13)));
    };
    const comingUp = () => List({ id: "next", spacing: 0 },
      Header({ height: 32 }, text("Coming up", 17, "semibold", { maxWidth: "infinity", frameAlign: "leading", minScale: 0.8 })),
      upcoming(ctx.now, zone, 12).map(row));

    // Day by the hour: one dot per hour, filled in the eating window.
    const dots = (from, tag) => HStack({ spacing: 8 }, quiet(tag, 13, { color: C.faint, width: 28 }),
      Dots({ data: Array.from({ length: 12 }, (_, i) => (from + i + 1 > EAT_START && from + i < EAT_END) ? C.accent : { color: C.ink, opacity: 0.25 }), columns: 12, gap: 0.3, shape: "rounded", maxWidth: "infinity" }));
    const dayByHour = () => VStack({ align: "leading", spacing: 6, maxWidth: "infinity" },
      text("Your day by the hour", 15, "semibold"), dots(0, "AM"), dots(12, "PM"),
      HStack({ spacing: 16 },
        HStack({ spacing: 6 }, Circle({ fill: C.accent, width: 10, height: 10 }), quiet("Eat " + clock(todayAt(EAT_START, ctx), ctx) + "–" + clock(todayAt(EAT_END, ctx), ctx), 13)),
        HStack({ spacing: 6 }, Circle({ fill: { color: C.ink, opacity: 0.25 }, width: 10, height: 10 }), quiet("Fast " + clock(todayAt(EAT_END, ctx), ctx) + "–" + clock(todayAt(EAT_START, ctx), ctx), 13))));

    const header = (timerSize, bigIcon, withBar) => VStack({ spacing: 10, maxWidth: "infinity" },
      HStack({ align: "top", spacing: 12 },
        VStack({ align: "leading", spacing: 2 }, stateRow, countdown(timerSize), step ? stepRow(15) : quiet(nextLine)),
        Icon(stateIcon, { font: bigIcon, style: "fill", color: C.accent, label: stateName })),
      withBar ? progress(false) : null);

    if (fam === "small") return VStack({ ...root, spacing: 2 },
      HStack({ spacing: 6 }, iconCell(stateIcon, 17), text(period.fast ? "Fasting" : "Eating", 17, "semibold", { maxWidth: "infinity", frameAlign: "leading" })),
      countdown(20), step ? stepRow(13) : null, quiet((period.fast ? "Eat at " : "Fast at ") + clock(period.end, ctx), 13),
      Spacer({ minLength: 0 }), progress(true));

    if (fam === "medium") return VStack({ ...root, spacing: 0 },
      HStack({ align: "top", spacing: 12 },
        VStack({ align: "leading", spacing: 2 }, stateRow, countdown(34), step ? stepRow(17) : quiet(nextLine)),
        VStack({ align: "trailing", spacing: 6, fixedSize: true },
          Icon(stateIcon, { font: 28, style: "fill", color: C.accent, label: stateName }),
          quiet(period.fast ? "Eat at" : "Fast at", 13, { color: C.faint }),
          text(clock(period.end, ctx), 13, "semibold"))),
      Spacer({ minLength: 10 }), progress(true));

    if (fam === "extraWide") return HStack({ ...root, spacing: 32, align: "top" },
      VStack({ spacing: 16, maxWidth: "infinity", maxHeight: "infinity" },
        header(34, 64, true), Spacer({ minLength: 0 }), SHOW_CALORIES ? kcalWide() : null),
      VStack({ maxWidth: "infinity", maxHeight: "infinity" }, comingUp()));

    if (fam === "extraLarge") return VStack({ ...root, spacing: 16 },
      header(28, 48, true), SHOW_CALORIES ? kcalWide() : null, dayByHour(), comingUp());

    return VStack({ ...root, spacing: 12 }, header(28, 48, false), SHOW_CALORIES ? kcalCompact() : progress(false), comingUp());
  },

  extraWide: ctx => widget.render(ctx),

  lockScreen: {
    circular: ctx => {
      const period = periodAt(ctx.now, ctx.timeZone);
      return ZStack({ width: 58, height: 58 },
        Progress({ timerInterval: [period.start, period.end], style: "circular" }),
        Icon(period.fast ? "moon" : "fork-knife", { font: 20, style: "fill", label: period.fast ? "Fasting" : "Eating window" }));
    },
    rectangular: ctx => {
      const period = periodAt(ctx.now, ctx.timeZone), step = currentStep(ctx.now, ctx.timeZone);
      return VStack({ align: "leading", spacing: 0, maxWidth: "infinity", frameAlign: "leading" },
        HStack({ spacing: 4 },
          Icon(period.fast ? "moon" : "fork-knife", { font: 14, style: "fill" }),
          Text(period.fast ? "Fasting" : "Eating till " + clock(period.end, ctx), { font: 15, weight: "semibold", lineLimit: 1, minScale: 0.6 })),
        step
          ? HStack({ spacing: 4 }, Icon(step.icon, { font: 14, style: "fill" }), Text(step.name, { font: 15, lineLimit: 1, minScale: 0.6 }))
          : Text((period.fast ? "Eat at " : "Fast at ") + clock(period.end, ctx), { font: 15, lineLimit: 1, minScale: 0.6 }),
        Progress({ timerInterval: [period.start, period.end] }));
    },
    inline: ctx => {
      const period = periodAt(ctx.now, ctx.timeZone);
      return HStack(Text(period.fast ? "Fasting" : "Eating"), Text({ date: period.end, style: "timer" }));
    },
  },
};
```
