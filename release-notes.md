# Jobba — Play Store Release Notes

Source of truth for the "What's new" release notes pasted into the Play Console
per release (Release → the track → release → Release notes). Update here first,
then paste into the Console.

**Limit:** max 500 characters per language. Plain text; `•` bullets render fine.
Both English and Swedish are required (the app ships en + sv). In the raw Console
format, wrap each block in its locale tag, e.g. `<en-US>…</en-US>`.

Swedish glossary: use *registrera* / *tidsregistrering* (not *spåra*) and
*arbetspass* (not *pass*).

---

## 1.11.2 — backup on time, and a slimmer Tracker

Automatic backup could fire well before its set time: a backup run restarted
by the system queued a second next run, and that one counted its delay from
when the first finished. The Tracker's back-to-today button moved from a row of
its own into the day header, Settings no longer scrolls when everything fits,
and the build moved to Kotlin 2.5 with newer libraries.

### English (`en-US`)

```
What's new in 1.11.2

• Fixed: automatic backup could run earlier than the time you set.
• Timer: the Today button now sits in the day header next to Settings, instead of taking a row of its own.
• Settings no longer scrolls when everything already fits.
• Library and build tool updates.

Thanks for testing! Please report anything that looks off.
```

### Swedish (`sv-SE`)

```
Nyheter i 1.11.2

• Åtgärdat: automatisk säkerhetskopiering kunde köras tidigare än den inställda tiden.
• Timer: knappen Idag sitter nu i dagens rubrik bredvid Inställningar, i stället för på en egen rad.
• Inställningar scrollar inte längre när allt redan får plats.
• Uppdaterade bibliotek och byggverktyg.

Tack för att du testar! Rapportera gärna om något ser fel ut.
```

---

## 1.11.1 — Android 17, and a newer toolchain

No feature changes. The app now targets Android 17 (API 37), and builds with
Kotlin 2.4.21 — which also clears a build-cache vulnerability in the Kotlin
toolchain (CVE-2026-53914; build-time only, never in the app) — along with
newer Compose, AGP, Lifecycle and Robolectric. A few unused strings were
removed and compiler deprecations cleared.

### English (`en-US`)

```
What's new in 1.11.1

• Updated for Android 17.
• Library and build tool updates for stability and security.

Thanks for testing! Please report anything that looks off.
```

### Swedish (`sv-SE`)

```
Nyheter i 1.11.1

• Uppdaterad för Android 17.
• Uppdaterade bibliotek och byggverktyg för stabilitet och säkerhet.

Tack för att du testar! Rapportera gärna om något ser fel ut.
```

---

## 1.11.0 — past midnight, and the month's edges

A session that ran past midnight could not be added or edited — its end landed
before its start — and its lunch was handed back at midnight in the Tracker and
the notification while the Summary went on deducting it. The dialog now takes
an end earlier than the start as the next day, the overlap check covers the
days either side, and the Tracker names the day a running session started on,
since past midnight the page on screen is no longer the day the timer counts.

A week split across two months is listed whole, its other month's days dimmed
and counted towards neither month's total. Restoring a backup is now one
transaction and never brings back a running session; export, import and backup
show file errors instead of crashing; a damaged settings file is reset rather
than crashing every launch. Holiday lists for Denmark, the UK and the US are
corrected. Tapping the Summary's month opens a month-and-year picker, so another
year is no longer a swipe per month away.

### English (`en-US`)

```
What's new in 1.11.0

• A week split across two months is shown whole in the Summary.
• Tap the month in the Summary to jump to any month and year.
• Sessions can end the next day: add or edit one past midnight. It keeps its lunch, and the timer says which day it started.
• Holiday fixes for Denmark, the UK and the US.
• A backup restores fully or not at all, and file errors no longer crash the app.

Thanks for testing! Please report anything that looks off.
```

### Swedish (`sv-SE`)

```
Nyheter i 1.11.0

• En vecka som delas av två månader visas hel i Översikten.
• Tryck på månaden i Översikten för att välja månad och år.
• Arbetspass kan sluta nästa dag: lägg till eller ändra ett över midnatt. Lunchen dras av som vanligt och timern visar vilken dag det startade.
• Rättade helgdagar för Danmark, Storbritannien och USA.
• En säkerhetskopia återställs helt eller inte alls, och filfel kraschar inte längre appen.

Tack för att du testar! Rapportera gärna om något ser fel ut.
```

---

## 1.10.0 — the lunch, judged by each day

With a lunch deducted from the start, the timer sat at zero for the first half
hour looking stuck, and the notification counted up from a negative figure. The
timer now dims and shows how much of the lunch is covered, and the notification
says when the clock will start.

The lunch "Apply at" time was one setting, read afresh for every day's figures,
so changing it rewrote days already worked — in the Summary and in every later
export — and a backup restored under a different setting gave different
totals. Each day now stores its own time, given to it by its first session the
way the lunch length already was, and editable in the day's lunch dialog.

A lunch is now deducted only when a session runs through that time. A day that
started after it took its lunch before work, and a timer stopped over lunch
leaves the gap untracked already — both used to lose a lunch, so past totals
for such days rise. Turning the default lunch off now also reaches a day with
no sessions yet, and the CSV lunch column holds each day's deducted lunch once
instead of repeating it on every session row.

### English (`en-US`)

```
What's new in 1.10.0

• While lunch is being worked off, the timer shows its progress instead of standing still at zero.
• Each day keeps its own lunch time, so changing it in Settings no longer alters past days. Change a single day in its lunch settings.
• Lunch is only deducted when a session runs through lunch time, so afternoon-only days keep their hours. Some past totals may rise.
• CSV export lists lunch once per day.

Thanks for testing! Please report anything that looks off.
```

### Swedish (`sv-SE`)

```
Nyheter i 1.10.0

• Medan lunchen arbetas in visar timern hur långt den kommit i stället för att stå på noll.
• Varje dag har sin egen lunchtid, så en ändring i Inställningar påverkar inte tidigare dagar. Ändra en dag i dess lunchinställningar.
• Lunch dras bara av när ett arbetspass pågår över lunchtiden, så dagar med bara eftermiddag behåller sina timmar. Vissa äldre summor kan öka.
• CSV-exporten visar lunchen en gång per dag.

Tack för att du testar! Rapportera gärna om något ser fel ut.
```

---

## 1.9.0 — no time counted twice

Nothing stopped two sessions from covering the same minutes, and every total
adds up session lengths, so an overlap was counted twice — in the day, the
week, the month, the label breakdown and the exports. The add/edit dialog now
refuses a session that overlaps another, naming the one it collides with, and
a session that starts or ends after now. The two go together: a running
session's end is not known yet, so it is taken as now, and a session entered
ahead of it would be run into later with nothing left to object. Stop is never
refused.

The Summary was also rebuilt to derive what it shows from its inputs rather
than from loads that could finish out of order — the cause of 1.8.1's week
totals. It now follows edits as they happen.

### English (`en-US`)

```
What's new in 1.9.0

• Sessions can no longer overlap. Adding or editing a session that shares time with another shows which one it collides with, so no time is counted twice.
• Sessions can't be added in the future. A session you're in is one that's running.
• The Summary updates as soon as you add or edit a session, and no longer flashes "No sessions" while it loads.

Thanks for testing! Please report anything that looks off.
```

### Swedish (`sv-SE`)

```
Nyheter i 1.9.0

• Arbetspass kan inte längre överlappa. Om du lägger till eller ändrar ett arbetspass som delar tid med ett annat visas vilket det krockar med, så att ingen tid räknas två gånger.
• Arbetspass kan inte läggas i framtiden. Ett arbetspass du är mitt i är ett som pågår.
• Översikten uppdateras direkt när du lägger till eller ändrar ett arbetspass, och visar inte längre "Inga arbetspass" medan den laddar.

Tack för att du testar! Rapportera gärna om något ser fel ut.
```

---

## 1.8.1 — week totals that add up to their days

A week card in the Summary could show a total a tenth off the days listed
under it: 40.8h over days that summed to 40.7h. The figures were computed
twice when the Summary opened — once with the default settings, before the
stored ones had loaded, and once with the real ones — and whichever finished
last was kept. When the default load won, every day was held to two decimals
under a screen printing one, so each row rounded on its own while the week
rounded their sum. A new load now cancels the one before it.

### English (`en-US`)

```
What's new in 1.8.1

• Fixed week totals in the Summary that could be a tenth of an hour off the days listed under them.

Thanks for testing! Please report anything that looks off.
```

### Swedish (`sv-SE`)

```
Nyheter i 1.8.1

• Veckosummorna i översikten kunde skilja sig en tiondels timme från dagarna under dem. Det är nu åtgärdat.

Tack för att du testar! Rapportera gärna om något ser fel ut.
```

---

## 1.8.0 — the break, where the hours are reported

Lunch was deducted everywhere and shown nowhere. Every figure in the Summary —
the Total card, each week, each day — is net of the break, and the deduction
itself appeared in only one place: a single day in the Tracker. A month's worth
of it had no number at all, unless labels happened to be in use, where it rode
along at the foot of the per-label breakdown and vanished with it.

The breakdown card now stands on its own. It leads with tracked time — clock-in
to clock-out, the break still inside it — and opens on what that figure is made
of: each label that carried hours, whatever carried none, and the lunch that
comes off the lot. Tracked time less lunch is the Total above it, so the card
can be read down like a ledger. It is named for tracking rather than work
because the break is inside it; what gets reported as worked is what the lunch
row leaves. With no labels it is the same card with nothing in between, which
is the case that had no card at all before.

The three stat cards also stopped sitting crooked. They asked for centred
contents but their column was only as wide as the widest line in it, so the
label ended up centred over the value rather than over the card: "Total" sat
inset above 130.5h while "Days", whose label is the wider of the two, sat flush
left. Nobody had noticed until a card with a left edge of its own was put
directly beneath them.

### English (`en-US`)

```
What's new in 1.8.0

• The Summary now shows how much lunch was deducted across the whole period, not just for a single day. Open the Breakdown card to see it.
• The card leads with your tracked time — clock-in to clock-out — and tracked time less lunch is the total above it.
• It works with or without labels, and lists hours per label when you use them.
• The Total, Avg and Days cards line up properly now.

Thanks for testing! Please report anything that looks off.
```

### Swedish (`sv-SE`)

```
Nyheter i 1.8.0

• Översikten visar nu hur mycket lunch som dragits av för hela perioden, inte bara för en enskild dag. Öppna kortet Uppdelning för att se det.
• Kortet börjar med din registrerade tid — från start till stopp — och registrerad tid minus lunch är totalen ovanför.
• Det fungerar med eller utan etiketter, och listar timmar per etikett när du använder dem.
• Korten Totalt, Snitt och Dagar ligger nu i linje.

Tack för att du testar! Rapportera gärna om något ser fel ut.
```

---

## 1.7.0 — one way to ask how hours are written

The Tracker's clock counted 7:31:12 while every figure below it read 7.52, and
nothing on screen said those were the same number. Hours can now be written
either way. The choice sits in Hours as a single Format setting, and its options
are the figures themselves — 7.5, 7.52, 7:31 — because a sample answers the
question that "one decimal" only describes.

It replaces two settings that were the same question asked twice. Decimals and
the format were separate, which let a number of decimals be picked for a figure
that prints none: a control with nothing left to do, explaining itself in a note.
One picker leaves nothing to explain. A decimals choice made before this carries
over, so an existing one-decimal user does not silently gain a decimal.

The format reaches the exports too, since a column of hours and the total beneath
it have to be written the same way. The CSV's duration heading follows the choice
rather than claiming hours over a figure a spreadsheet would read as a time of
day. The JSON backup is unchanged: its hours are a number for a machine.

Lunch also stopped being deducted late in two places. The ongoing notification's
chronometer counts from a baseline fixed when it is posted, so a deduct-after
time only lands if something re-posts at that moment — and the only thing doing
that was an in-process timer, which does not survive the app being killed or
advance in deep sleep. The notification kept counting the pre-lunch total until
the app was opened, overstating the day. It is now booked through work that
persists across process death and reboot. The Tracker had the mirror of it:
its first total was computed before the day's numbers arrived and corrected
itself a tick later, which was invisible while the app stayed alive and the
first thing on screen every time it was reopened.

### English (`en-US`)

```
What's new in 1.7.0

• Hours can be written as 7:31 now, as well as 7.5 or 7.52. One Format setting under Hours chooses between them, on screen and in CSV and Markdown exports.
• It replaces the separate decimals setting. Your choice carries over.
• The running notification no longer counts the pre-lunch total after your deduct-at time passes.
• The Tracker no longer shows an inflated total when you reopen the app.

Thanks for testing! Please report anything that looks off.
```

### Swedish (`sv-SE`)

```
Nyheter i 1.7.0

• Timmar kan nu skrivas som 7:31, lika väl som 7,5 eller 7,52. Inställningen Format under Timmar väljer mellan dem, på skärmen och i CSV- och Markdown-export.
• Den ersätter den separata decimalinställningen. Ditt val följer med.
• Den pågående aviseringen räknar inte längre totalen före lunch när tiden för lunchavdrag passerat.
• Timer-vyn visar inte längre en uppblåst total när du öppnar appen igen.

Tack för att du testar! Rapportera gärna om något ser fel ut.
```

---

## 1.6.2 — the icon's trail, and a setting that stops vanishing

1.6.1 gave the notifications an icon of their own, but a plain one: the launcher
stopwatch's dissolving dashes had been dropped because they cannot be drawn at
the size a status bar uses. One UI renders a small icon at about 13dp, not the
24 its canvas describes, which leaves the ring some 89 pixels around — and the
mark's dashes, 7 degrees down to 1, fall between 1.7 pixels and a quarter of
one. Drawn literally they are grit.

Width carries the trail instead. The ring is now a filled shape rather than a
stroke, since a stroke cannot vary: a true circle outside, and an inner edge
that climbs towards it so the ring thins away to a tip at 315 degrees. The
notch left behind is where the dashes trail off in the full mark. The button on
the right side of the stopwatch comes back too; the left one would sit where
the ring has already ended and would read as a speck.

The Hours settings also stopped hiding things. "Apply rounding to" used to
disappear whenever rounding was Exact — it genuinely does nothing there, since
there is no increment to apply — but a control that vanishes cannot say why,
and its absence reads as a bug. It is now greyed out with the reason next to
it, and Exact itself says that it means no rounding.

### English (`en-US`)

```
What's new in 1.6.2

• The status bar icon now carries the fading trail from Jobba's own icon, and the stopwatch button on its side.
• Rounding now says "Exact (no rounding)" and explains what that means.
• "Apply rounding to" no longer disappears when rounding is set to Exact. It is shown greyed out, with a note saying why it does not apply.

Thanks for testing! Please report anything that looks off.
```

### Swedish (`sv-SE`)

```
Nyheter i 1.6.2

• Statusradens ikon har nu den uttonande svansen från Jobbas egen ikon, och knappen på tidtagarurets sida.
• Avrundning heter nu "Exakt (ingen avrundning)" och förklarar vad det innebär.
• "Avrunda på" försvinner inte längre när avrundningen är satt till Exakt. Den visas nedtonad, med en förklaring till varför den inte gäller.

Tack för att du testar! Rapportera gärna om något ser fel ut.
```

---

## 1.6.1 — Jobba's own icon in the status bar

The notifications had always borrowed Android's own menu artwork — a history
clock for the running session, an info bubble for the long-session reminder, a
floppy disk for the backup results — so the status bar identified the app as a
generic clock. The notification shade looked right, because One UI draws the
launcher icon there; only the tray gave it away.

The new icon is the launcher stopwatch rebuilt rather than scaled. A small icon
renders at roughly 13dp, not the 24 its canvas describes, so the mark's thin
ring, its progress gap and its eight dissolving dashes each land on about three
pixels: the dashes turn to grit and the gap reads as a hook. What survives is a
closed ring with the play triangle solid inside it.

The Hours settings also lost a description written before the setting it
describes existed. Rounding said it applied to each day's total, which stopped
being true when "Apply rounding to" was added and the increment could be put on
each session instead.

### English (`en-US`)

```
What's new in 1.6.1

• The status bar now shows Jobba's own stopwatch while a session runs, instead of Android's generic clock. The backup and reminder notifications carry it too.
• The Hours settings describe rounding correctly when it applies to each session rather than to the day, and the decimals setting now says it applies to the Tracker screen as well.

Thanks for testing! Please report anything that looks off.
```

### Swedish (`sv-SE`)

```
Nyheter i 1.6.1

• Statusraden visar nu Jobbas eget tidtagarur medan ett arbetspass pågår, i stället för Androids allmänna klocka. Även aviseringar för säkerhetskopiering och påminnelser använder den.
• Inställningarna för Timmar beskriver avrundningen rätt när den tillämpas på varje arbetspass i stället för på dagen, och decimalinställningen nämner nu att den även gäller Timer-skärmen.

Tack för att du testar! Rapportera gärna om något ser fel ut.
```

---

## 1.6.0 — settings you can scan, navigation that floats

The shell rebuilt. Settings was an accordion of seven flat rows, one of which
unfolded and pushed the rest down; nothing told you what a setting was set to
until you opened it. Each section is a screen of its own now, reached from rows
grouped into cards, and every row carries its current value underneath.

The bottom bar became a pill floating over the content, naming only the tab you
are on. Because it draws over rather than reserving space, every scrolling
surface had to be taught to leave room for it — otherwise the last session of a
day sits under it with nowhere to scroll.

Underneath both, one card colour. Cards had drifted apart: the settings groups
were white while sessions and weeks were a step off the light ramp, and the
lunch row resolved to within 1.01:1 of the light background — not faint,
absent. They now share a single role, the surface furthest from the ground in
each theme, and the whole app reads at more contrast than before.

One bug worth naming: no tab had ever been highlighted in a release build. The
bar compared the route against a class name that R8 renames when it minifies,
while the route kept the name baked in at compile time, so the comparison could
never hold. Debug builds are not minified, which is why it survived this long.

### English (`en-US`)

```
What's new in 1.6.0

• Settings is now a list you can scan. Each section opens on its own screen and shows what it is set to.
• The navigation bar floats above the content and names the tab you are on.
• Cards stand off the background properly in both light and dark, and a day's hours line up in a column of their own.
• Labels open straight into the list instead of behind a button.
• Fixed: no tab was ever shown as selected.

Thanks for testing! Please report anything that looks off.
```

### Swedish (`sv-SE`)

```
Nyheter i 1.6.0

• Inställningar är nu en lista att överblicka. Varje avsnitt öppnas på en egen skärm och visar vad det är inställt på.
• Navigeringsraden svävar ovanför innehållet och visar vilken flik du är på.
• Korten syns tydligt mot bakgrunden i både ljust och mörkt läge, och dagens timmar står i en egen kolumn.
• Etiketter öppnas direkt i listan i stället för bakom en knapp.
• Rättat: ingen flik visades som vald.

Tack för att du testar! Rapportera gärna om något ser fel ut.
```

---

## 1.5.4 — backups run when you asked

The scheduled backup was arriving late, and on an upgraded install it kept
arriving late no matter what the settings said.

Two causes. The daily backup was a WorkManager PeriodicWorkRequest, whose flex
interval defaults to the whole repeat interval — so a one-day period let the OS
run the job anywhere inside those 24 hours, and the repeat interval being
elapsed time rather than wall-clock meant every DST change slid it an hour
further and nothing re-anchored it. Measured on a real device, a backup set for
22:00 had settled at 22:52.

The second cause is why the first fix was not enough on its own: the old
periodic request survives an app update inside WorkManager's database, and the
app start path keeps pending work rather than replacing it. So existing
installs — everyone who actually had the problem — stayed on the old schedule.
The new one-time chain now runs under its own work name and retires the old one.

What remains is Doze: the same run landed at 22:07 rather than 22:00. That
cannot be pinned without an exact alarm, which Play policy restricts to alarm
clocks, calendars and timers, so the schedule dialog says the time is
approximate instead of pretending otherwise.

### English (`en-US`)

```
What's new in 1.5.4

• Scheduled backups now run at the time you set, instead of drifting later and later.
• The backup schedule now notes that the time is approximate — Android may delay a backup by a few minutes to save battery.

Thanks for testing! Please report anything that looks off.
```

### Swedish (`sv-SE`)

```
Nyheter i 1.5.4

• Schemalagda säkerhetskopior körs nu vid tiden du valt, i stället för att glida allt senare.
• Schemat visar nu att tiden är ungefärlig – Android kan fördröja en säkerhetskopia några minuter för att spara batteri.

Tack för att du testar! Rapportera gärna om något ser fel ut.
```

---

## 1.5.3 — stuck session notification, portrait lock

Two fixes found while testing 1.5.2.

The ongoing-session notification could be left posted and counting after a
session was stopped, with nothing running in the app. Cancelling ran upstream of
the collector that posts, so an emission carrying the day's updated totals could
already be queued when the session ended and land *after* the cancel, re-posting
a notification nothing was left to clear. Seen on Joel's phone: the app showed
no active session while the notification had been counting for over 19 hours.

The app also followed the device sensor and rotated into landscape, where the
single-column screens have too little vertical space. Now locked to portrait —
though Android 16 ignores that on large screens for targetSdk 36+, so tablets
and unfolded foldables still rotate.

### English (`en-US`)

```
What's new in 1.5.3

• Fixed a notification that could keep counting after you stopped a session, even with nothing running.
• The app now stays in portrait when you rotate your phone.

Thanks for testing! Please report anything that looks off.
```

### Swedish (`sv-SE`)

```
Nyheter i 1.5.3

• Rättade en avisering som kunde fortsätta räkna efter att du avslutat ett arbetspass, trots att ingen tidsregistrering pågick.
• Appen stannar nu i stående läge när du vrider på telefonen.

Tack för att du testar! Rapportera gärna om något ser fel ut.
```

---

## 1.5.2 — session notification independent of the UI

Internal release. The ongoing-session notification and the 12-hour reminder were
scheduled inside TrackerViewModel, so they only ran while the Tracker screen was
alive. They now live in a process-scoped notifier that follows the session
itself. Groundwork for a home-screen widget, which would otherwise have been
able to start a session while silently skipping both.

No new functionality; the visible effect is a more dependable notification.

### English (`en-US`)

```
What's new in 1.5.2

• More reliable session notification — the ongoing notification and the long-session reminder no longer depend on the timer screen being open.

Thanks for testing! Please report anything that looks off.
```

### Swedish (`sv-SE`)

```
Nyheter i 1.5.2

• Mer tillförlitlig avisering — den pågående aviseringen och påminnelsen om långa arbetspass beror inte längre på att Timer-skärmen är öppen.

Tack för att du testar! Rapportera gärna om något ser fel ut.
```

---

## 1.5.1 — consistent card styling

Follow-up to 1.5.0. The summary week cards used surfaceBright while the tracker
session cards take Material's default surfaceContainerHighest. Those two roles
sit close together at the light end of the palette but far apart at the dark
end, so the mismatch was invisible in light theme and obvious in dark. Week
cards now use the same role, at a small cost in contrast against the background
that still leaves them far clearer than before 1.5.0.

### English (`en-US`)

```
What's new in 1.5.1

• Visual polish — the summary and timer screens now use matching card styling.

Thanks for testing! Please report anything that looks off.
```

### Swedish (`sv-SE`)

```
Nyheter i 1.5.1

• Visuell putsning — Översikt och Timer använder nu samma kortutseende.

Tack för att du testar! Rapportera gärna om något ser fel ut.
```

---

## 1.5.0 — language, holidays, and a clearer summary

Feature release. The country setting used to decide three things at once:
which holidays apply, which date and time formats are suggested, and the
language of day and month names. That last one was unintended and meant an
English app with Sweden selected rendered "tisdag" beside English text, with
no way to separate them. Names now follow the app's language; country keeps
driving holidays and formats.

The summary screen also had a real contrast bug: in light theme the week
cards resolved to within about 1 shade of the background and were effectively
invisible. They now use a surface that stands out in both themes. Stat card
colour and the spacing between the totals row and the week list were reworked
at the same time, and a ripple that drew square corners outside the rounded
card shape on tap was fixed.

### English (`en-US`)

```
What's new in 1.5.0

• Day and month names now follow the app's language, so you can run Jobba in English and still get Swedish holidays and date formats.
• Summary redesign — week cards are properly visible in light theme, and the spacing between the totals and the weeks is clearer.
• Tidier backup settings text.

Thanks for testing! Please report anything that looks off.
```

### Swedish (`sv-SE`)

```
Nyheter i 1.5.0

• Namn på dagar och månader följer nu appens språk, så du kan köra Jobba på engelska och ändå få svenska helgdagar och datumformat.
• Nytt utseende i Översikt — veckokorten syns ordentligt i ljust tema och avståndet mellan totalerna och veckorna är tydligare.
• Snyggare texter i inställningarna för säkerhetskopiering.

Tack för att du testar! Rapportera gärna om något ser fel ut.
```

---

## 1.4.1 — safer backup setup

Bugfix release. Choosing a backup location used to run a backup the moment you
picked it. Because the picker creates or selects a *file*, and the write opens
it truncating, that could replace a backup already saved at that location with
whatever was on the device — on a fresh install, an empty database. Joel hit
exactly this: configuring backup before importing his old file. Selection now
only records the location; backups happen via "Run Backup Now" or the schedule.

Also removes the "File name" field from Settings. It only ever pre-filled the
picker and rendered itself — backups always went to the chosen document URI —
so renaming in the picker left Settings showing two different names for one
file. The location row already shows the real name.

Changing location also clears the recorded last-backup fingerprint, so the
scheduled worker cannot mistake "data unchanged" for "already backed up here"
and skip writing to the new destination. Side effect: "Last backup" reads
"Never" until the first real backup to that location, which is accurate.

### English (`en-US`)

```
What's new in 1.4.1

• Choosing a backup location no longer writes a backup straight away. It could overwrite a backup file already saved there — on a fresh install, with an empty one. Back up when you mean to, with "Run Backup Now" or on your schedule.
• The backup file name is now chosen in the location picker only. The separate "File name" box is gone — it never affected where backups were actually saved.

Thanks for testing! Please report anything that looks off.
```

### Swedish (`sv-SE`)

```
Nyheter i 1.4.1

• Att välja plats för säkerhetskopiering skapar inte längre en kopia direkt. Det kunde skriva över en befintlig säkerhetskopia på platsen — vid nyinstallation med en tom. Säkerhetskopiera när du vill, med "Säkerhetskopiera nu" eller enligt ditt schema.
• Filnamnet väljs nu bara i platsväljaren. Den separata rutan "Filnamn" är borttagen — den påverkade ändå aldrig var säkerhetskopiorna sparades.

Tack för att du testar! Rapportera gärna om något ser fel ut.
```

---

## 1.4.0 — simpler deleting, themed icon

Feature release. Swipe-to-delete is gone from session cards: it duplicated the
delete button already on every card, and because the day list sits inside the
Tracker's horizontal pager, the swipe gesture was intercepting drags meant for
day navigation. Deleting is unchanged otherwise — same button, same confirm
dialog. The launcher icon gains a monochrome layer, so it participates in
Android 13+ themed icons. Counted strings now use proper plurals, fixing
"1 dagar" / "1 days" on single-day imports. Resource shrinking cuts the
download by roughly 13%.

Not called out in the notes: the battery-optimization "Fix" button now opens
the system battery-optimization list instead of the one-tap dialog, required by
Play policy. Add a bullet if you'd rather flag it.

### English (`en-US`)

```
What's new in 1.4.0

• Swiping a session no longer deletes it — use the delete button on the card. Swiping now moves between days reliably, wherever you start it.
• Themed icon — on Android 13 and later, Jobba's icon can follow your wallpaper colours.
• Correct singular wording, so imports read "1 day" instead of "1 days".
• Smaller download.

Thanks for testing! Please report anything that looks off.
```

### Swedish (`sv-SE`)

```
Nyheter i 1.4.0

• Att svepa på ett arbetspass tar inte längre bort det — använd papperskorgen på kortet. Svep byter nu dag på ett tillförlitligt sätt, var du än börjar.
• Temafärgad ikon — på Android 13 och senare kan Jobbas ikon följa bakgrundsbildens färger.
• Rätt singularform, så att import visar "1 dag" i stället för "1 dagar".
• Mindre nedladdning.

Tack för att du testar! Rapportera gärna om något ser fel ut.
```

---

## 1.3.1 — clearer backup failure alerts

Bugfix release. When a scheduled backup can't reach its saved location — the
cloud app was signed out or updated, removable storage was unmounted, or the
file/permission was removed — Jobba previously showed a cryptic "No content
provider" error that gave no hint what to do. It now shows a plain-language
notification and taps straight into Settings so you can re-select where backups
are saved.

### English (`en-US`)

```
What's new in 1.3.1

• Clearer backup errors — if a scheduled backup can't reach its saved location (for example, the cloud app was signed out), Jobba now shows a plain-language notification and taps straight to Settings so you can re-select where backups are saved.

Thanks for testing! Please report anything that looks off.
```

### Swedish (`sv-SE`)

```
Nyheter i 1.3.1

• Tydligare fel vid säkerhetskopiering — om en schemalagd säkerhetskopia inte når sin sparade plats (t.ex. om molnappen loggats ut) visar Jobba nu en avisering i klartext och tar dig direkt till Inställningar så att du kan välja var säkerhetskopior sparas igen.

Tack för att du testar! Rapportera gärna om något ser fel ut.
```

---

## 1.3.0 — smarter automatic backups

The user-facing change since 1.2.1 is activity-gated scheduled backups: an
automatic backup now writes only when your data has actually changed since the
last one, so idle days stop overwriting the backup file (and stop triggering
needless cloud syncs). The "Last backup" settings row is relabeled "Backup up
to date" to match, and stays fresh even on days nothing is written.

### English (`en-US`)

```
What's new in 1.3.0

• Smarter automatic backups — a scheduled backup now saves only when your data has changed since the last one, so idle days no longer overwrite your backup file. Settings shows when your backup is up to date.

Thanks for testing! Please report anything that looks off.
```

### Swedish (`sv-SE`)

```
Nyheter i 1.3.0

• Smartare automatiska säkerhetskopior — en schemalagd säkerhetskopia sparas nu bara när dina data har ändrats sedan förra gången, så lediga dagar skriver inte längre över din säkerhetskopia. Inställningarna visar när säkerhetskopian är aktuell.

Tack för att du testar! Rapportera gärna om något ser fel ut.
```

---

## 1.2.1 — Android 15 compatibility

No user-facing changes. Bumps androidx.activity so edge-to-edge no longer
uses APIs deprecated on Android 15 (API 35), clearing two Play Console
warnings. Notes kept minimal since testers see nothing different.

### English (`en-US`)

```
What's new in 1.2.1

• Under-the-hood fixes so Jobba displays correctly on Android 15 and newer. No changes to how the app works.

Thanks for testing! Please report anything that looks off.
```

### Swedish (`sv-SE`)

```
Nyheter i 1.2.1

• Fixar under huven så att Jobba visas korrekt på Android 15 och senare. Inga ändringar i hur appen fungerar.

Tack för att du testar! Rapportera gärna om något ser fel ut.
```

---

## 1.2.0 — notes at a glance

The user-facing change since 1.1.1 is the Summary notes indicator: days with a
day or session note now show a note icon. Also targets Android 16 (API 36) to
meet Play's target-API requirement — noted briefly for testers, not detailed.

### English (`en-US`)

```
What's new in 1.2.0

• Spot notes at a glance — the Summary now shows a note icon on any day that has a day note or a session note, so you can find them without opening each day.

Also updated for the latest Android version.

Thanks for testing! Please report anything that looks off.
```

### Swedish (`sv-SE`)

```
Nyheter i 1.2.0

• Se anteckningar direkt — Översikten visar nu en anteckningsikon på dagar med en dags- eller arbetspassanteckning, så att du hittar dem utan att öppna varje dag.

Även uppdaterad för den senaste Android-versionen.

Tack för att du testar! Rapportera gärna om något ser fel ut.
```

---

## 1.1.1 — tracker polish

Small UI refinements since 1.1.0: a compact "today" chip and a slimmer timer card.

### English (`en-US`)

```
What's new in 1.1.1

• A quicker way back to today — a compact "Today" button now appears when you're viewing another day.
• Tidier timer view — a slimmer card so more of your sessions fit on screen.

Thanks for testing! Please report anything that looks off.
```

### Swedish (`sv-SE`)

```
Nyheter i 1.1.1

• Snabbare väg tillbaka till idag — en kompakt "Idag"-knapp visas nu när du tittar på en annan dag.
• Renare timervy — ett smalare kort så att fler arbetspass får plats på skärmen.

Tack för att du testar! Rapportera gärna om något ser fel ut.
```

---

## 1.1.0 — new teal look

Only user-facing change since 1.0.0 is the teal light/dark color scheme.

### English (`en-US`)

```
What's new in 1.1.0

• A fresh new look — Jobba now wears a teal theme built around the app icon, in both light and dark mode.

Thanks for testing! As always, please report anything that looks off.
```

### Swedish (`sv-SE`)

```
Nyheter i 1.1.0

• Ett fräscht nytt utseende — Jobba har fått ett blågrönt tema baserat på appikonen, i både ljust och mörkt läge.

Tack för att du testar! Rapportera gärna om något ser fel ut.
```

---

## 1.0.0 — closed testing debut

First build on Play. Notes introduce the app rather than list changes, since
testers have no prior version.

### English (`en-US`)

```
Welcome to the Jobba closed test — thanks for testing!

Jobba is a fast, fully offline work-hours tracker:
• One-tap start/stop with a live notification timer
• Multiple sessions per day, manual add/edit
• Automatic lunch deduction
• Weekly & monthly summaries with public holidays
• CSV/JSON/Markdown export and scheduled backups

No ads, no account, no internet. Please report any bugs or rough edges you find.
```

### Swedish (`sv-SE`)

```
Välkommen till Jobbas slutna test — tack för att du testar!

Jobba är en snabb, helt offline tidsregistrering:
• Starta/stoppa med ett tryck, med aktiv timer i notiserna
• Flera arbetspass per dag, lägg till/redigera manuellt
• Automatiskt lunchavdrag
• Vecko- och månadssammanfattningar med helgdagar
• Export till CSV/JSON/Markdown och schemalagda säkerhetskopior

Inga annonser, inget konto, inget internet. Rapportera gärna buggar du hittar.
```
