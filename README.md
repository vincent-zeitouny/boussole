# Boussole

Boussole is a bilingual (English / French) web app that helps school students in Lebanon choose a university major. It was built for the AUF AI Educathon 2026.

**Live app:** https://claude.ai/artifact/66qPVthgkU9husxwB6uFDy (sign in to Claude to use the AI features)

## What it does

1. The student enters their school grades, or uploads a photo of their report card.
2. The student takes a RIASEC interest test online, or uploads a photo of the paper test (`riasec-test.pdf`).
3. Boussole matches them against 94 majors (60% interests, 40% grades in each major's key subjects).
4. Claude picks and explains the 3 best majors, with one thing to watch out for and one next step.
5. Each major page lists courses, careers, Lebanese employers, the universities that offer it and their admission requirements.

## Privacy

- Accounts and answers are saved privately in each person's own Claude account: nobody else, the owner included, can read them. Where that is not available, they stay in the browser.
- Passwords are stored only as hashes.
- The AI never receives the student's name.
- The demo student and the team account are fictional.

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole app, in one file |
| `riasec-test.pdf` | Paper version of the RIASEC test |
| `logo/` | Logo and icon |
| `demo-files/` | Sample report card and RIASEC sheets for demos |
| `video/` | French intro video and its narration script |
| `research/` | Research on Lebanese bachelor programmes, admissions and employers (Nov 2026) |

The app runs as a Claude artifact. Its AI, read-aloud and saving features use Claude's artifact capabilities, so they only work at the live link above.

Demo team account: `team@boussole.demo` / `Educathon2026`
