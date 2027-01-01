# Technology choices

[← Back to the overview](../README.md)

Here is what we used, why we chose it, and how it held up.

## Flutter for the apps

**Why:** our sponsors wanted the app on both Android and iPhone. The need for cross-platform development left us with two major options: Flutter and React Native. The smoothness of UI transitions that comes from flutter widgets, and Dane's familiarity with it, caused us to go with Flutter. This came in handy later on when Flutter adapted fairly seamlessly to build our web admin UI.

**How it held up:** well. We used it for the web portal too, so the team didn't have to learn another tool. We mostly developed on Android, and getting the iPhone version running near the end took real effort. The first tests on real phones also exposed sizing and image problems that the simulator had hidden.

## GetX for app structure

**Why:** it separates how a screen looks from what it does, and updates the screen when data changes.

**How it held up:** it made shared data easy. It also caused some of our trickiest bugs, because we had to decide which parts stay in memory and which start fresh. Most navigation and logout problems came down to that.

## FastAPI for the backend

**Why:** Wyatt had used it before. It also checks incoming data automatically and creates an interactive page listing everything the server can do.

**How it held up:** that page became one of our most useful tools. I could try out a request before writing any app code for it.

## Firestore for the database

**Why:** it's flexible. We could add new information without restructuring what was already there, which suited a project whose features kept changing.

**How it held up:** flexibility has a cost. The database won't stop you from saving something in the wrong shape, so we wrote strict checks in the backend to do that job.

## Firebase Authentication

**Why:** handling passwords safely is hard, and it's a solved problem. Firebase also sends the verification emails.

**How it held up:** reliable, and it let us avoid storing passwords ourselves.

## Google Cloud Run for hosting

**Why:** we first planned to use Amazon Web Services. Since our database and sign-in were already with Google, keeping the server there was simpler.

**How it held up:** the first deployment took several attempts. Packaging the server in a container solved it, and updates became routine.

## Things we decided against

| Option | Why not |
| --- | --- |
| Letting the apps read the database directly | Every rule would have to be written in each app, and private keys would be exposed |
| A background job for sensor data | More to run and maintain than fetching when needed |
| Building our own report inbox | Administrators already use email |
| A tool for administrators to write lessons | Our sponsors preferred content reviewed by experts |
