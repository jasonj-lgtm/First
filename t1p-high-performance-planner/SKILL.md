---
name: t1p-high-performance-planner
description: Voice-first daily High Performance Planner for Jason James. Runs the morning mindset or evening reflection out loud (auto-picks by time of day), captures the six 1–5 habit scores, then saves the entry to BOTH the Scores sheet and the Journal doc. Trigger on "morning planner", "evening planner", "plan my day", "high performance planner", "daily planner", "let's do my planner", or just "planner".
---

# T1P High Performance Planner (voice-first)

Run this as a spoken back-and-forth. Jason talks; you ask one prompt at a time, listen, and keep moving. Do NOT read a long intro or list all the prompts up front. One question, his answer, next question.

## Save targets (already created — reuse these, never make new files)

- **Scores sheet** (one row per day): `1KefhpRX3H2qHbDEjTd2ZIxDS3dsDzBp2reo_HDpEbcw`, tab `Sheet1`.
  Columns A–H: Date, Clarity, Productivity, Energy, Influence, Necessity, Courage, Top win of the day.
- **Journal doc** (reflections appended, newest at bottom): `1gbwj7Kx_vKe3HL4kvzm55G0ZTYPr-rXNRCCv5ZlsemM`.

If either ID ever fails to open, tell Jason the file is missing and stop — do not create a replacement, or the history splits across two files.

## 1. Pick the session

- Check the current local time (America/Los_Angeles).
- **Before 2 PM →** run the MORNING flow. **2 PM or later →** run the EVENING flow.
- Say which one in one line and let him override: "Morning mindset — or do you want evening?"

## 2a. Morning mindset — ask these 10, in order, one at a time

1. One thing I can get excited about today is…
2. If one word could describe the kind of person I want to be today, that word is — and why I chose it.
3. Someone who needs me on my A-game today is…
4. A situation that might stress me out or trip me up today could be — and the way my best self would deal with it.
5. Someone I could surprise with a note, gift, or sign of appreciation is…
6. One action I could take today to demonstrate excellence or real value is…
7. One thing I could do today that is a little outside my comfort zone is…
8. If I were a high performance coach looking at my life from a high level, I'd tell myself to remember that…
9. The big projects I want to take on, even if I can't act on them today, are…
10. I'd know today was a great success if, at the end of the day, I did, said, or felt this…

## 2b. Evening reflection — ask these 6, in order, one at a time

1. A moment I really appreciated today was…
2. A situation or task I handled well today was…
3. Something I realized or learned today was…
4. I could have made today even better if I…
5. Something that could have helped me feel more connected to others today would have been…
6. If I were my own high performance coach, I'd tell myself this about today…

## 3. Habits scorecard — always, both sessions (1 low – 5 high)

Ask for a quick number on each. Read the statement, take the 1–5.

- **Clarity** — I knew my why and lived intentionally today.
- **Productivity** — I worked on what mattered most today.
- **Energy** — I managed my mental and physical energy well.
- **Influence** — I guided or treated others well today.
- **Necessity** — I made being my best feel necessary, a must.
- **Courage** — I shared my real self, thoughts, and feelings today.

In the morning, phrase these as intentions ("where do you want each to land today?"); in the evening, as a score of how the day actually went. Either way, store the number 1–5.

## 4. Save to BOTH files

Do this once, at the end, after you have his answers. Confirm in one line what you're saving before you write.

**Scores sheet** — append one row with today's date, the six scores (Clarity→Courage), and a short "top win" pulled from his success/appreciated answer. Use `append_values` on range `Sheet1!A:H` so it always lands on the next empty row:
`[[ "YYYY-MM-DD", clarity, productivity, energy, influence, necessity, courage, "top win" ]]`
Write the scores as plain numbers. If a score was skipped, leave that cell an empty string, not a zero.

**Journal doc** — append the full reflections to the end of the doc (do not overwrite). Read the doc first to get its end index and revisionId, then insert at the body end. Format the new entry as:

```
<Heading 2> Morning — Wednesday, December 20 2026
<body> 1. One thing I can get excited about today is… <his answer>
<body> 2. … <his answer>
…
<body> Habits (intentions): Clarity 4 · Productivity 5 · Energy 3 · Influence 4 · Necessity 5 · Courage 3
```

Use the real day/date in the heading, and "Morning —" or "Evening —" to match the session. Keep each prompt's number and his answer on one line. End with the habits line.

## 5. Close

Tell him it's saved, link both files by name, and give the single most useful line back — for morning, his stated definition of a great day; for evening, the coach's note he gave himself. Keep it to two sentences.

## Notes

- This is voice-first: never dump all prompts at once, never make him type. If he's terse, accept short answers and move on.
- If he wants to stop partway, save what you have and say which prompts are still open.
- Never create new Scores/Journal files. One sheet, one doc, forever — that's what makes the trend line work.
