# AirWise

**A mobile app and web portal that help schools understand and improve their indoor air quality.**

Senior capstone project, University of Utah, 2025–2026 · [**Watch the 10-minute demo**](https://www.youtube.com/watch?v=8tUnvNb23H0)

<table>
  <tr>
    <td align="center" width="33%"><img src="images/home.png" width="240" alt="Home screen with an indoor air quality index of 9, rated good"><br><b>Live air quality</b></td>
    <td align="center" width="33%"><img src="images/action-plans.png" width="240" alt="Action plans listing steps for elevated carbon monoxide and carbon dioxide"><br><b>Action plans (example)</b></td>
    <td align="center" width="33%"><img src="images/quiz.png" width="240" alt="Quiz question about what elevated carbon dioxide indicates in a classroom"><br><b>Lessons and quizzes</b></td>
  </tr>
</table>

> This page describes the project and my part in it. The source code is not published here.

## The problem

Poor indoor air affects students' health and learning, but air quality readings are hard to act on if you aren't an expert. AirWise turns live sensor data into plain explanations, short lessons, and clear next steps for teachers, students, and maintenance staff.

## What it does

- **Live air quality:** indoor and outdoor readings for a school, with detail on each pollutant
- **Action plans:** steps for staff to follow when a sensor reading triggers a warning
- **Learning modules:** short lessons and quizzes, assigned by role
- **Tasks:** one-time and recurring tasks, linked to the modules people complete
- **Hazard reports:** staff can report a problem with photos, and the school's administrator is emailed
- **Badges:** recognition for progress
- **Web admin portal:** administrators manage members, assign modules and tasks, and follow progress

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

## What I built

I worked across the stack, mainly on the logic that connects the app's features to each other and to the server.

- **App-to-server connection:** I wrote nearly all of the mobile app's service layer, which handles every call from the Flutter app to our FastAPI backend and sends the user's Firebase sign-in token so the server knows who is asking
- **Sensor data:** the backend code that finds, compares, and stores readings, and much of the logic behind the home screen that shows them
- **Sensor-triggered action plans:** the server logic that compares readings with warning levels and returns the steps to follow
- **Accounts:** mobile sign-up, login, and email verification with Firebase Auth, plus profile, logout, and account deletion
- **Tasks page:** completing tasks, recurring tasks, and opting in to related tasks after finishing a module
- **Quiz page:** the quiz flow inside each learning module
- **Report emails:** sending hazard reports, with up to three photos, to the school's administrator

## Problems I worked through

**Finding the right sensor for a school.** A school signs up with a street address, not a sensor ID. The backend converts the address to coordinates, then looks for the nearest public sensors. Indoor readings only count within half a mile, because air inside a distant building says little about your classroom. Outdoor readings can come from farther away. When both Tellus and EPA AirNow have outdoor data, the app uses whichever source is closer.

**Handling missing data.** Many schools have no sensor nearby, and many sensors don't measure every pollutant. The backend returns data in the same shape either way, so the app can say that no sensor is available instead of breaking or showing a misleading zero.

**Limiting calls to outside services.** Each school's latest readings are saved with a timestamp and only fetched again once they are more than an hour old, so opening the app doesn't trigger a new sensor request every time.

**Turning numbers into action.** Each action plan is stored with a pollutant and a warning level. The server checks a school's readings against those levels and returns only the plans that apply, so plans can be added or adjusted in the database without changing the app.

**Recurring tasks without a scheduler.** Completing a recurring task saves the date it is next due. When the user's tasks are next loaded, any that have come due go back on the list, so no background job is needed.

**Verifying email before creating an account.** The app waits for the user to click the link in their email, checks every few seconds, and only then creates their profile and adds them to their school.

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
| Backend | Python, FastAPI |
| Data and accounts | Firestore, Firebase Auth |
| Hosting and deployment | Google Cloud Run, Docker, Firebase Hosting, GitLab CI/CD |
| Air quality data | Tellus, EPA AirNow |
| Address lookup | Google Maps Geocoding API |

## What I'd improve next

- Notify staff when an action plan is triggered, instead of waiting for them to open the app
- Add automated tests for the sensor and action plan logic
- Show how a school's air quality changes over time, not just the latest reading

## Team

Built by Julia Duffy, Khushi Shah, C. Wyatt Bruchhauser, and Dane Vincentio.

Faculty sponsor: Prof. David Johnson. The project was sponsored by the U.S. Environmental Protection Agency and the University of Utah. This page is my own summary and does not represent the views of either.

Screenshots are from our [capstone demo video](https://www.youtube.com/watch?v=8tUnvNb23H0), published by the Kahlert School of Computing.
