# CrunchTime 📡

**See the crunch before it hits.**

Built for LaunchPad Hacks 2026 (Hack4TodayOrg).

**Live demo:** https://elizabeth-cubamestre.github.io/CrunchTime/
**Demo video:** https://youtu.be/6z43ggnMx6I

## The problem
Students track assignments in lists, which hide the days when too many deadlines pile up. Most only notice they're behind when it's too late to fix it.

## Who it's for
High school and college students juggling multiple courses, exams, and projects.

## What it does
1. You enter tasks, due dates, and estimated hours, plus how many hours you can study per day.
2. CrunchTime schedules the work using **earliest-deadline-first** within your daily limit.
3. A **14-day heatmap** shows workload: green (comfortable), yellow (near your limit), red (over your limit).
4. If a task **cannot fit** before its deadline, it tells you how many hours are left over and suggests fixes: start earlier, ask for an extension, or raise your daily hours.
5. A **day-by-day plan** can be copied as plain text.

An "example semester crunch" button loads sample data so you can see the app react immediately.

## Try it
Open the live demo link, or run locally: download `index.html` and open it in any modern browser. No install, build step, account, or backend is needed.

Quick test: click **Load example semester crunch**, look at the red days, then raise "Hours you can study per day" from 4 to 6 and watch the warnings clear.

## Tech
- HTML, CSS, and vanilla JavaScript in a single file
- `localStorage` to save tasks in your own browser (no data leaves your device)
- Accessibility: keyboard navigation, visible focus, labeled inputs, ARIA live regions, color-plus-number heatmap cells, dark mode, reduced-motion support, mobile layout

## How the scheduler works
Tasks are sorted by due date. Starting today, each task's hours are placed into the earliest days that still have capacity under your daily limit. Any hours that can't fit before the due date are placed on the due date, marked as over the limit, and flagged with a suggestion.

## Challenges
- Deciding what to do with work that can't fit in the time available (we surface it clearly instead of hiding it)
- Making the heatmap understandable without depending only on color
- Keeping the app useful with zero setup

## What I learned
I learned how important it is to think beyond just making a schedule and actually account for the time someone has available. One of the biggest challenges was handling deadlines that simply couldn't fit within a student's daily study limit, while still giving useful suggestions instead of just showing an error. I also learned a lot about accessibility and how to make information easy to understand at a glance, as this product is intended for students and is to be used as an organized suggestion of workflow. 

## Limitations and next steps
- Assumes your hour estimates are accurate
- Does not yet account for fixed commitments (classes, work shifts)
- Next: calendar export (.ics), recurring tasks, task priorities, and learning from estimated vs. actual time

## Credits and disclosure
- Built during the hackathon period by Elizabeth Cuba Mestre
- Code written with assistance from Claude (Anthropic), then reviewed and tested by me.
- No third-party libraries, datasets, or assets were used.
- No personal data or credentials are included.
