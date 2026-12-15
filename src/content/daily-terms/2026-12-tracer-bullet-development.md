---
title: "Tracer Bullet Development"
termSlug: "tracer-bullet-development"
year: 2026
month: 12
monthName: "December"
day: 9
order: 6
source: "2026/dec-term.md"
sourceUrl: "https://github.com/swegrowthid/daily-term-SE-Growth/blob/main/2026/dec-term.md"
excerpt: "Tracer bullet development builds one thin slice of a feature first. The slice crosses every layer of the system: screen, API, service, database. It runs on day one. The team then fills the gaps aro..."
---
### Definition:

**Tracer bullet development** builds one thin slice of a feature first. The
slice crosses every layer of the system: screen, API, service, database. It
runs on day one. The team then fills the gaps around the slice.

The name comes from tracer ammunition. A tracer bullet leaves a visible
trail. The shooter sees the flight path and corrects the aim. The software
slice does the same job. It shows the real path of the data.

The opposite approach is horizontal layering. The team finishes one layer
before it starts the next. The first end-to-end run happens at the end.
Integration risk waits there too.

```text
WITHOUT (HORIZONTAL LAYERS)          WITH (TRACER BULLET)
one layer at a time                  one thin slice first
═════════════════════════            ═════════════════════════
┌───────────────────────┐            ┌───────────────────────┐
│ week 1-2  UI layer    │            │ week 1: button on the │
├───────────────────────┤            │ screen sends a real   │
│ week 3   API layer    │            │ request to the API    │
├───────────────────────┤            ├───────────────────────┤
│ week 4   data layer   │            │ week 2: API writes    │
├───────────────────────┤            │ one row, UI shows it  │
│ week 5   integrate    │            ├───────────────────────┤
└───────────┬───────────┘            │ week 3: fill the gaps │
            ▼                        │ around the path       │
  first end-to-end run               └───────────┬───────────┘
  happens in week 5                              ▼
  every surprise lands late          first end-to-end run in week 1
```

What the slice does for the team:

- Proves the risky links first: authentication, service calls, schema
  shapes, and the deployment path.
- Gives reviewers a real thing to click in week one.
- Marks the placeholder parts. Fake data, hard-coded IDs, and a plain
  screen are fine at this stage.
- Forces decisions early. Names, formats, and error shapes appear in
  week one instead of week four.

Two limits keep the pattern clear:

- **Not a spike.** A spike answers one question and then gets deleted. A
  tracer bullet stays and becomes part of the product.
- **Not the whole feature.** The bullet covers one happy path. Error
  states, empty states, and permission checks still need work. A team
  that stops at the bullet builds a feature that works only on the
  happy path.

```text
AFTER THE BULLET                  AFTER THE FILL-IN
(one path works)                  (the feature works)
════════════════                  ════════════════
┌─────────────────────┐           ┌─────────────────────┐
│ happy path    ✓     │           │ happy path    ✓     │
│ error states   —    │           │ error states   ✓    │
│ empty states   —    │    ──▶    │ empty states   ✓    │
│ permissions    —    │           │ permissions    ✓    │
│ retries        —    │           │ retries        ✓    │
└─────────────────────┘           └─────────────────────┘
     bullet alone                      bullet + fill-in
```

### Example:

A team of three builds "usage report export" for a billing app. The
deadline is four weeks. The two paths split on day one.

```text
WITHOUT (LAYERS)                WITH (TRACER BULLET)
═══════════════════════════     ═══════════════════════════
week 1  CSV engine              day 2   button exports 1 row
week 2  date filters            day 3   Excel shows one column
week 3  report page                     fix: semicolon, 1 hour
week 4  integrate               week 2  add date range
        │                       week 3  add grouping
        ▼                       week 4  background job
day 22  Excel opens the file
        with one column
        fix costs 3 days
        buffer is gone
```

The hidden bug is the separator. The engine writes `a,b,c`. Indonesian
Excel expects `a;b;c`. The layered team finds this in week 4, when the
first person opens a real file. The fix costs three days, because the
engine, the tests, and the docs all change together.

The tracer team finds the same bug on day 3, with one row of data. The
fix is one hour. The rest of the schedule absorbs it. The deadline holds.

The flow of the first week on the tracer path:

```text
┌──────────────────┐
│ button on screen │
└────────┬─────────┘
         ▼  real request
┌──────────────────┐
│ API handler      │
└────────┬─────────┘
         ▼  one row
┌──────────────────┐
│ database query   │
└────────┬─────────┘
         ▼
┌──────────────────┐
│ screen shows it  │
└────────┬─────────┘
         ▼
            open the file → Excel, one column
            one fix, one hour
```

The rule: build the roughest path that works end to end. Then improve
that same path.
