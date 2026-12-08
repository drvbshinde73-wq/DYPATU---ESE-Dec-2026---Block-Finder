# DYPATU-ESE Dec 2026 - Block Finder

A one-page website where a student of D. Y. Patil Agriculture & Technical University, Talsande, Kolhapur enters their PRN and sees the **block, classroom, floor and bench** allotted to them for the End Semester Examination (ESE), December 2026, with the paper, date, session time and reporting time.

It is a static site (plain HTML and JavaScript, no server). Open `index.html` in a browser, or host it with **GitHub Pages** (Settings → Pages → Deploy from branch → `main` / root).

## Files

| File | What it holds |
| --- | --- |
| `index.html` | The Block Finder page |
| `assets/seating.js` | Seating data, one entry per exam session: PRN → block, classroom, bench, paper |
| `assets/dyp-atu-logo.png` | University logo |

## Privacy

This repository is public, so `assets/seating.js` holds only PRN and seat details. It has **no student names and no answer-book (suspension) numbers**.

## Adding the next exam day

Add another object to `window.SEATING` in `assets/seating.js`, with the same fields: `date`, `day`, `session`, `time`, `report`, `rooms`, `papers` and `seats`. A student with several exams sees one card per exam.

Current data: 09/12/2026, Session I. 576 candidates in 17 blocks, each room filled to capacity.
