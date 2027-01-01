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

**Why:** Firestore is a NoSQL database. It stores data as flexible documents instead of tables with fixed columns, so we could add new information without restructuring what was already there. That suited a project whose features kept changing.

**How it held up:** flexibility has a cost. A SQL database rejects data that doesn't fit its tables, but Firestore will save almost any shape, so we used Pydantic in the backend to do that checking. It also can't join related data the way SQL can, so we sometimes had to make extra reads or store the same information in two places. For example, we stored the link between users and schools on both sides, so each user listed their school and each school listed its users. That made lookups easy in both directions, but every change had to update both records or they would stop matching.

## Firebase Authentication

**Why:** handling passwords safely, and security in general is a difficult, high-consequence endeavor. Firebase solved this problem, and included seamless infrastructure to send the verification emails.

**How it held up:** reliable, and it let us avoid storing passwords ourselves.

## Google Cloud Run for hosting

**Why:** Since our database and sign-in were already with Google, keeping the server there was simpler.

**How it held up:** the first deployment took several attempts. Packaging the server in a container solved it, and updates became routine.

## Things we decided against

| Option | Why not |
| --- | --- |
| Letting the apps read the database directly | Every rule would have to be written in each app, and private keys would be exposed |
| A background job for sensor data | More to run and maintain than fetching when needed |
| Building our own report inbox | Administrators already use email |
| A tool for administrators to write lessons | Our sponsors preferred content reviewed by experts |
