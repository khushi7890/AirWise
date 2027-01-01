# Lessons and quizzes

[← Back to the overview](../../README.md)

**My part:** I worked on modules through every layer, from backend endpoints to the screens people use. I built nearly all of the lesson and quiz experience in the app, the service code that loads it, and several of the endpoints behind it.

<table>
  <tr>
    <td align="center"><img src="../../images/modules.png" width="220" alt="Modules screen"></td>
    <td align="center"><img src="../../images/lesson-list.png" width="220" alt="Lesson list"></td>
    <td align="center"><img src="../../images/quiz-result.png" width="220" alt="Quiz result showing a score"></td>
  </tr>
</table>

## How content is organized

```mermaid
flowchart LR
    M[Module<br/>CO₂ Basics] --> L1[Lesson<br/>Introduction]
    M --> L2[Lesson<br/>Action Items]
    M --> L3[Lesson<br/>Quiz]
    L3 --> P1[Page<br/>Quiz start]
    L3 --> P2[Page<br/>Question]
    L3 --> P3[Page<br/>Results]
```

A **module** covers one topic, a **lesson** is one section of it, and a **page** is one screen. There are four kinds of page: reading, quiz start, quiz question, and quiz results.

Most modules follow the same pattern: an introduction, one or two sections of content, things you can do, a quiz, and a conclusion.

Topics in the finished app include CO₂ basics, mold in classrooms, ventilation basics, an introduction to indoor air quality, and a guide to the app itself.

## Following a module from database to screen

Opening one lesson involves every layer of AirWise. This is what each layer does, and what I built in it:

| Layer | What it does | My work |
| --- | --- | --- |
| **Database** | Stores modules, lessons, and pages in a nested structure | Built on the structure Julia designed |
| **Backend endpoints** | Find the right content, check it, and send it to the app | Starter modules for each role, each module's related tasks, modules a person hasn't been assigned, and sign-in checks |
| **Service layer** | Requests the content and turns the reply into objects the app can use | Nearly all of it, for modules, lessons, and all four kinds of page |
| **Controllers** | Track where someone is and decide what comes next | Lesson and page navigation, quiz scoring, and much of the modules list |
| **Screens** | Show the content | The lesson list, the reading and quiz pages, and the completion window |

```mermaid
sequenceDiagram
    participant S as Lesson screen
    participant C as Page controller
    participant L as Service layer
    participant B as Backend
    participant D as Database
    S->>C: Open a lesson
    C->>L: Which pages are in it?
    L->>B: Request with sign-in token
    B->>D: Look up the pages in order
    D-->>B: Page list
    B-->>L: Checked list
    L-->>C: Page objects
    loop Each page
        C->>L: Load this page
        L-->>C: Reading, quiz start, question, or results
    end
    C-->>S: Show the matching layout
```

The app first asks for a short list of pages, then loads each one and picks the right layout for its type. That's why a lesson can have any mix of reading and quiz pages without special code for each module.

### Teammates' work

- **Julia** designed the database structure, wrote the lesson content, and created the module cards and much of the modules screen
- **Wyatt** built the core module endpoints, the data checks, and the saving of lesson and module progress
- **Dane** created the visual design

## Content without app updates

Reading pages are written in Markdown, a simple text format that supports headings, lists, and pictures. The app turns it into a styled page. Lessons can be written or corrected in the database, and everyone sees the change the next time they open them.

That mattered because the content needed expert review. Our sponsors could ask for changes until late in the project without waiting for a new version of the app.

## Navigation: harder than it looks

To someone using the app, there's just **Next** and **Back**. Behind those buttons, the app has to know which page, lesson, and module they're in, and what comes before and after.

| Situation | What happens |
| --- | --- |
| Next, in the middle of a lesson | The next page opens, scrolled to the top |
| Next, on the last page | The lesson is marked complete and the next lesson opens |
| Next, at the end of the module | The module is marked complete and related tasks are offered |
| Back, on the first page of a lesson | The *last* page of the previous lesson opens |
| Back, on the first page of the module | The lesson list opens |
| Two quick taps | Only one counts |

In our final user study, a teacher said she liked that **Next** carries on through the module without sending her back to the lesson list.

## Quizzes

- **Next** stays off until an answer is chosen
- People can change their answer, and the score follows
- The results page shows the number of correct answers
- Scores aren't held against anyone. The goal is learning, so a low score doesn't block progress.

## Who sees which modules

New users start with modules suited to their role. At first, those were the only ones they could see. Testers told us that was too limiting, so the finished app has two groups: **Modules For You** and **Learn More**, which holds everything else.

## What didn't make it

We wanted interactive lessons, such as a school you could explore room by room to find hazards. It was a favorite idea from the start, but never more urgent than finishing the basics.
