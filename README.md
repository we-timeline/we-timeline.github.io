# WE Timeline

A practice-and-check app for the "WE" American history timeline booklet. Students climb a ladder of levels across the year; each level has a **practice** mode (instant feedback, unlimited tries) and a **check** mode (one try, scored, sent to a Google Sheet).

## What's built

| Level | Task | Status |
|---|---|---|
| 1 · Pair | Match each era's name to its description | Built, open |
| 2 · Place | Put the eras in order on the timeline, years given | Built, open |
| 3 · Boundaries | Put the years back on the lines between eras, with decoy years | Built, open |
| 4 · Traits | Sort each defining trait into its era | Built, hidden until the traits are final |
| 5 · Events | Place an anchor event in its era, then pick the trait it shows (no dates on the cards) | Built, hidden until it opens |
| 6 · All events | Every anchor event, including the ones near the lines between eras | Later |
| 7 · Rebuild | Rebuild the whole timeline from blank | Later |

All 69 anchor events are already in `data.js`, so Levels 5–7 can be built on the same data.

## Level 4 · Traits

- The traits live in `TRAITS` near the bottom of `data.js`. They are a **draft**. Rule: no trait uses a word from its era's name, so it can't be matched by keyword.
- A trait can carry a unit tag (`DEMOCRACY`, `EQUALITY`, `POWER`). Tag colors are in `THEMES` and match the booklet's unit lanes.
- Practice rounds use `TRAITS_PER_ROUND` traits (12), favoring traits the student hasn't mastered yet. A trait is mastered once it's placed right on the first check of a round. Students see a meter ("18 of 30 traits mastered").
- Once all traits are mastered, a **full round** opens: every trait at once. One clean full round finishes Level 4 and opens Level 5. Clean 12-trait rounds don't count toward opening the next level.
- Checks use every trait.
- Level 4 is built but hidden from students. To open it: in `app.js`, change `built: false /* L4 */` to `built: true` on the Level 4 line, then raise `OPEN_UP_TO` to 4. Open Level 5 the same way when it's time (it needs Level 4 open first).
- The warm-up before Level 4 chains start year, then name, then description for three eras.

## Files

- `index.html`: the page
- `style.css`: the look
- `data.js`: the eras, descriptions, years, and anchor events. **Edit wording here.**
- `app.js`: how the levels work. The `CONFIG` block at the top holds the settings you'll change.
- `apps-script/Code.gs`: collects check results in a Google Sheet

## Where it lives

The site is published by GitHub Pages from the `main` branch of this repository. Changes go live a minute or two after they're committed.

## Links you'll give students

- Practice (the ladder): `https://we-timeline.github.io/`
- Level 1 check: `https://we-timeline.github.io/#check-1`
- Level 2 check: `https://we-timeline.github.io/#check-2`
- Teacher tools: `https://we-timeline.github.io/#teacher`

A check link opens the check directly, even if a student hasn't unlocked that level. You can post check links in Schoology as an assignment link.

## Collect check results in Google Sheets (one sheet per teacher)

One script sends each check to the sheet for the teacher the student picked. The person who sets it up owns all the sheets and shares each one with its teacher. The other teachers only open a link.

**Set up (once):**

1. Go to **script.google.com** and click **New project**. Name it "WE Timeline results."
2. Delete what's in the editor, paste in all of `apps-script/Code.gs`, and save.
3. Check `SCHOOL_YEAR` and `TEACHERS` at the top of the script.
4. In the function menu at the top, choose **setup** and click **Run**. Approve the permissions.
5. Open the **Execution log**. It lists a link to each new sheet: "WE Timeline: STR (2026-27)", and so on. The sheets are also in your Google Drive.
6. Share each sheet with its teacher (**Share**, add their email, Viewer or Editor).
7. Click **Deploy → New deployment**, click the gear, and choose **Web app**.
   - Execute as: **Me**
   - Who has access: **Anyone**
8. Click **Deploy** and copy the **Web app URL**.
9. Paste the URL into `SHEET_URL` at the top of `app.js` and commit the change. (This is already done for the current deployment.)

Each submitted check adds a row to that teacher's sheet: name, hour, level, score, time, and which eras were missed. If a result ever arrives without a known teacher, it goes to a sheet named "WE Timeline: Unsorted."

If your district blocks "Anyone" access for Apps Script, students will see "Your result couldn't be sent. Show this screen to your teacher." Ask your tech department to allow it, or collect scores from screens for now.

If you edit `Code.gs` later, use **Deploy → Manage deployments → Edit → New version** so the URL stays the same.

## Teachers and hours

On a check, students choose their teacher first. The Hour menu then lists only that teacher's hours. The list is `TEACHERS` at the top of `app.js`:

```js
TEACHERS: [
  { code: "STR", hours: ["1st Hour"] },
  { code: "LAF", hours: ["1st Hour", "7th Hour"] },
  { code: "LYS", hours: ["1st Hour", "2nd Hour", "3rd Hour"] }
]
```

## Starting a new school year

1. In `app.js`, update `TEACHERS` (codes and hours) and commit.
2. In the script, update `SCHOOL_YEAR` and `TEACHERS` (codes only), save, and run **setup** again. It makes a fresh set of sheets; last year's stay in your Drive.
3. Share the new sheets. The web app URL doesn't change, so `SHEET_URL` stays the same. After editing the script, use **Manage deployments → Edit → New version**.

## Hints

In practice mode, every name (Level 1) and era card (Level 2) has a **Hint** button with three steps:

1. **Think about it:** a strategy question, such as "The present means now. Which description is talking about you?"
2. **Clue:** on Level 1, the words to look for; on Level 2, an anchor event and its date.
3. **Show me where:** Level 1 highlights the matching words; Level 2 outlines the right spot.

Opening any hint makes the round a practice run, so it won't count as a clean run. The page explains this to students before they use one. Hints never appear in check mode.

All hint wording is in the `HINTS` list at the bottom of `data.js`. Level 1 clue words must match the description text exactly so they can be highlighted.

## How unlocking works

- A **clean run** is a practice round where every answer is right on the first check and no hints were used.
- Two clean runs open the next level. They don't have to be in a row. Change `CLEAN_RUNS_TO_UNLOCK` in `app.js` to adjust.
- Progress is saved in each computer's browser. If students share computers or clear their browser data, progress resets. The `#teacher` page can open every level or reset progress on one computer.

## Opening the next level

`OPEN_UP_TO` in `app.js` sets the highest level students can reach. Levels above it show "Coming soon" on the ladder, even for students who have earned them. Raise the number when you're ready to start the next level. Check links work for every built level regardless.

## Warm-ups

From Level 2 on, each practice session starts with a warm-up on three random eras. Each era is a short chain built from the earlier levels:

| Before | Each era |
|---|---|
| Level 2 | Given a description, pick the era's name |
| Level 3 | Given the era's number and years, pick its name, then its description |
| Level 4 and up | Given the era's number, pick its start year, then its name, then its description |

- Only a warm-up with no misses opens the level.
- A missed warm-up means another warm-up right away, with three different eras.
- Two missed warm-ups in a row close the level until the student does one clean run of the earlier level the misses came from. The ladder shows which level, with a button to practice it.
- "Play again" inside a level doesn't repeat the warm-up. Coming back to the level after reloading the page does.

## Rivers

Rivers the otter is the app's guide. The poses are in `img/rivers/`, one file per pose. Rivers appears in one place per screen and stays out of the history itself: in the masthead, on the ladder, in the bottom bar, or in a panel.

| Where | Pose |
|---|---|
| Home, before a student has any clean runs | `wave`, with a hello |
| Home, after that | `hike`, standing on the highest open level ("You are here") |
| Practice, while working | `think` |
| Practice, after a hint | `write` |
| Practice, after a check with misses | `rest` |
| Practice, all placed but not clean | `books` (or `write` if hints were used) |
| **Clean run** | `jump`, large, with confetti in the era colors |
| **Clean run that opens a level** | `cheer`, large, with more confetti |
| Warm-up passed / missed / closed for a refresh | `stride` / `rest` / `read` |
| Check intro / check result / result not sent | `magnify` / `laptop` / `think` |
| Teacher tools | `books` |

Jump and cheer appear only on clean runs, so students learn what they mean. Confetti is skipped when a computer is set to reduce motion. Spare poses for later levels: `globe`, `idea`, `gasp`, `point`, `walk`, `bye`.

## Level 5 · Events

- The deck is `EVENT_DECK` near the bottom of `data.js`: two signature events per era, each paired with the trait it shows (the trait's position among its era's traits).
- Students drag an event into an era, then pick which of that era's traits it shows. Cards show the event and what happened, never the date. The date appears once the event is placed correctly.
- On a check of their answers: a wrong era sends the event back to the pile; a right era with the wrong trait stays in place so the student can pick again.
- Same mastery rules as Level 4: practice rounds of `EVENTS_PER_ROUND` (9) favor unmastered events, an event is mastered when era and trait are both right on the first check, and one clean full round of the whole deck finishes Level 5.
- The warm-up before Level 5 adds a trait step: start year, name, description, then which trait belongs to the era.
- To open Level 5: change `built: false /* L5 */` to `built: true` and raise `OPEN_UP_TO` to 5.

## Things to know about check mode

- Students can reload the page and take a check again. Every attempt lands in the sheet with a timestamp, so you can decide which attempt counts (for example, the first one).
- After submitting, students see their score and the right answers for anything they missed.
