# AirWise

**A mobile app and web portal that help schools understand and improve their indoor air quality.**

Senior capstone project, University of Utah, September 2025 – April 2026 · [**Watch the 10-minute demo**](https://www.youtube.com/watch?v=8tUnvNb23H0)

<table>
  <tr>
    <td align="center" width="33%"><img src="images/home.png" width="240" alt="Home screen with an outdoor air quality index of 121, unhealthy for sensitive groups"><br><b>Live air quality</b></td>
    <td align="center" width="33%"><img src="images/action-plans.png" width="240" alt="Action plans listing steps for elevated carbon monoxide and carbon dioxide"><br><b>Action plans (example)</b></td>
    <td align="center" width="33%"><img src="images/quiz.png" width="240" alt="Quiz question about what elevated carbon dioxide indicates in a classroom"><br><b>Lessons and quizzes</b></td>
  </tr>
</table>

> This repo is a case study of eight months of work and my part in it. The source code is not published here.

## The problem

Students spend six to seven hours a day inside school buildings, and poor indoor air is linked to asthma, absences, fatigue, and trouble focusing. Good guidance exists, but much of it is long checklists and fine print that busy school staff don't have time for.

AirWise is part of a $6.5 million grant from the U.S. Environmental Protection Agency (EPA) to the University of Utah. Our job was to turn that guidance, along with live sensor data, into something a teacher could use in a few minutes.

## What it does

| | |
| --- | --- |
| **Monitor** | Live indoor and outdoor air quality, with plain explanations of each pollutant |
| **Respond** | Action plans with steps to follow when readings cross a warning level |
| **Learn** | Short lessons and quizzes on topics such as mold, ventilation, and CO₂ |
| **Act** | One-time and recurring tasks, tied to the lessons people complete |
| **Report** | Hazard reports with photos, emailed to the school's administrator |
| **Earn** | Badges for finishing lessons and tasks |
| **Manage** | A web portal where administrators manage staff and assign lessons and tasks |

<table>
  <tr>
    <td align="center" width="33%"><img src="images/tasks.png" width="240" alt="Pending tasks grouped into past due, urgent and other"><br><b>Tasks</b></td>
    <td align="center" width="33%"><img src="images/report.png" width="240" alt="Report form with a description and space for three pictures"><br><b>Hazard reports</b></td>
    <td align="center" width="33%"><img src="images/badges.png" width="240" alt="Badges earned by completing modules and tasks"><br><b>Badges</b></td>
  </tr>
</table>

<p align="center">
  <img src="images/admin-portal.png" width="760" alt="Web admin portal page for assigning learning modules"><br>
  <b>Web admin portal:</b> assigning learning modules
</p>

## My role: data layer engineer

I built the part of AirWise that connects everything: the service layer between the app and our server, and the backend behind sensors, action plans, and accounts.

- **Sensor integration:** connected AirWise to Tellus and EPA AirNow, found the nearest sensors to each school, and saved readings hourly
- **Action plans:** built the feature that compares readings with warning levels and returns the steps to follow
- **Accounts:** sign-up with email verification, login, joining a school by code, profile, and account deletion
- **Service layer:** one place in the app that builds every request and attaches the user's sign-in token
- **Tasks:** completing, undoing, and opting in to tasks, with recurring schedules and due dates
- **Learning modules:** worked through every layer, from backend endpoints and the service layer to the lesson and quiz screens, including navigation and scoring
- **Report emails:** formatted emails to administrators with photos attached

I wrote about 30% of the project's code, including nearly all of the service layer, sensor, action plan, and lesson code. See [my contributions, measured with Git](docs/contributions.md).

I didn't work on the web admin portal's interface. That was Julia's excellent work, with a bit of help from Dane. Much of the web admin backend shared and repurposed the mobile app's backend, with some new FastAPI routes and endpoints written to support specific web admin features. 

## Explore the project

**Start here**

| Page | What's in it |
| --- | --- |
| [A walk through the app](docs/walkthrough.md) | One teacher's experience, screen by screen |
| [Background](docs/background.md) | Why this matters |
| [Timeline](docs/timeline.md) | From the first sponsor meeting to release 1.0 |

**The features in depth**

| Page | What's in it |
| --- | --- |
| [Sensors and action plans](docs/features/sensors-and-action-plans.md) | Finding the right sensor and turning readings into steps |
| [Lessons and quizzes](docs/features/lessons-and-quizzes.md) | How content is organized, and navigation that feels simple |
| [Tasks](docs/features/tasks.md) | Recurring schedules and letting people choose |
| [Accounts and schools](docs/features/accounts-and-schools.md) | Sign-up, security, and roles |
| [Reports, badges, and the web portal](docs/features/reports-badges-and-web-portal.md) | The rest of the system |

**Design and research**

| Page | What's in it |
| --- | --- |
| [Design process](docs/design-process.md) | Early designs next to the finished app, and the features we dropped |
| [User research](docs/user-research.md) | What teachers, sponsors, and peers told us, and what we changed |

**Engineering**

| Page | What's in it |
| --- | --- |
| [How it works](docs/how-it-works.md) | The design of the app and backend, with diagrams |
| [Technology choices](docs/technology-choices.md) | What we used, why, and how it held up |
| [Problems I worked through](docs/problems-solved.md) | The hardest parts of my work |
| [Testing and quality](docs/testing-and-quality.md) | Automated tests, trying to break it, and known gaps |

**Looking back**

| Page | What's in it |
| --- | --- |
| [My contributions](docs/contributions.md) | What Git shows about my share of the work, and how I counted |
| [How we worked](docs/teamwork.md) | Roles, routines, and the handoff |
| [What I learned](docs/lessons-learned.md) | What I'd do differently, and what should come next |

## How it fits together

```mermaid
flowchart LR
    A[Mobile app<br/>Flutter] --> C[Backend API<br/>FastAPI]
    B[Web admin portal<br/>Flutter Web] --> C
    A --> G[Firebase Auth]
    B --> G
    C --> D[(Firestore)]
    C --> E[Tellus sensors]
    C --> F[EPA AirNow]
    C --> H[Google Maps<br/>address lookup]
```

| Area | Tools |
| --- | --- |
| Mobile and web | Flutter, Dart, GetX |
| Backend | Python, FastAPI, Pydantic |
| Data and accounts | Firestore, Firebase Auth, Cloud Storage |
| Testing | Pytest, Postman |
| Hosting and deployment | Google Cloud Run, Docker, Firebase Hosting, GitLab CI/CD |
| Design and planning | Figma, GitLab issue boards |

## Where it stands

Release 1.0 was finished in April 2026 and handed over for a future capstone team to continue. It isn't in the app stores yet.

## Team

- **Julia Duffy:** database, cloud setup, web admin portal, and lesson content
- **Khushi Shah:** data layer, sensors, action plans, accounts, tasks, and the lesson and quiz experience
- **C. Wyatt Bruchhauser:** backend architecture, module completion, and badges
- **Dane Vincentio:** app design and front-end development

With thanks to our sponsors, David Johnson, Kerry Kelly, and Nancy Daher, and to everyone who tested the app. The project was sponsored by the EPA and the University of Utah. This case study is my own summary and does not represent the views of either.

Screenshots are from our team's poster and [demo video](https://www.youtube.com/watch?v=8tUnvNb23H0).
