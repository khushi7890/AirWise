# My contributions, measured with Git

[← Back to the overview](../README.md)

This case study says a lot about what I built. This page shows where those claims come from.

**In short:** I wrote about 30% of the code in a four-person project, and nearly all of it in the areas I led.

## Areas I led

The share of lines last written by me, just before release 1.0:

| Area | My lines | Total lines | Share | |
| --- | ---: | ---: | ---: | --- |
| Sensor backend | 372 | 372 | **100%** | `██████████` |
| Action plans, app | 339 | 339 | **100%** | `██████████` |
| Action plans, backend | 122 | 122 | **100%** | `██████████` |
| Hazard report backend, including emails | 130 | 130 | **100%** | `██████████` |
| Lesson and quiz screens and navigation | 1,214 | 1,263 | **96%** | `██████████` |
| Service layer between app and server | 666 | 699 | **95%** | `██████████` |

## Areas I shared

| Area | My lines | Total lines | Share | |
| --- | ---: | ---: | ---: | --- |
| Profile, menu, and settings | 488 | 647 | 75% | `████████░░` |
| Tasks, app | 593 | 939 | 63% | `██████░░░░` |
| Home screen | 1,100 | 1,776 | 62% | `██████░░░░` |
| User accounts, backend | 110 | 179 | 61% | `██████░░░░` |
| Sign-up and login, app | 431 | 757 | 57% | `██████░░░░` |
| Tasks, backend | 180 | 429 | 42% | `████░░░░░░` |
| Modules screen | 124 | 364 | 34% | `███░░░░░░░` |
| Module endpoints | 109 | 335 | 33% | `███░░░░░░░` |

## The whole project

| Part | My lines | Total lines | Share |
| --- | ---: | ---: | ---: |
| Mobile app | 5,745 | 11,887 | 48% |
| Backend | 1,205 | 2,810 | 43% |
| Web admin portal | 0 | 8,565 | 0% |
| **Everything** | **6,950** | **23,262** | **30%** |

**I didn't work on the web portal's interface.** Julia designed it, led it, and wrote about 90% of its code, with Dane contributing the rest. That's why my overall share is lower than my share of the mobile app and backend.

## Commits over time

I made 102 of the team's 413 commits, on 40 different days.

| Month | My commits | |
| --- | ---: | --- |
| November 2025 | 26 | `██████████████████████████` |
| December 2025 | 4 | `████` |
| January 2026 | 17 | `█████████████████` |
| February 2026 | 16 | `████████████████` |
| March 2026 | 18 | `██████████████████` |
| April 2026 | 21 | `█████████████████████` |

Merge commits aren't counted.

## How I counted

- **Lines** come from `git blame`, which records who last changed each line. Blank lines and whitespace-only changes are ignored.
- **Files** are the Dart and Python source files. Generated configuration, images, and libraries are left out.
- **Version:** I used the development branch from April 17, 2026, at commit `b1da18a`. The release itself was published as a single commit under my name, containing the whole team's work. Counting from that would have credited me with my teammates' code.

Anyone with access to the project can repeat the count:

```bash
# Who last changed each line of a file
git blame -w --line-porcelain b1da18a -- path/to/file | grep '^author ' | sort | uniq -c

# Commits by author, without merges
git shortlog -sn --no-merges b1da18a
```

Some of us committed under more than one name, so each person's names need to be added together.

## What these numbers can't tell you

- **The project's repository is private,** on the University of Utah's GitLab. You can't check these figures from here, but I'm happy to talk through any of the work.
- **Lines aren't value.** A short fix can matter more than a long screen. As a team, we didn't believe in judging work by line counts.
- **Git misses a lot:** visual design, database setup, lesson writing, sponsor meetings, testing, and solving problems together. Much of my teammates' most important work is in that list.
- **Blame shows the last person to edit a line,** not always the one who first wrote it.
