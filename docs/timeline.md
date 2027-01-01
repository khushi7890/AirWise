# Timeline

[← Back to the overview](../README.md)

Four of us built AirWise over two semesters. This page follows the whole project, with more detail on my part.

```mermaid
timeline
    title AirWise, 2025–2026
    September : Sponsor meetings and proposal
    October : Design document and screen designs
    November : First working version
    December : Prototype demo
    January : Accounts and security
    February : First user testing and school sign-up
    March : Sensors, emails, and action plans
    April : Final testing and release 1.0
```

## September 2025: what are we building?

Our first sponsor meeting left the project wide open. They wanted to teach school staff about air quality, help schools check that the work was being done, and perhaps use sensors. What the app should look like was up to us.

One question shaped much of what followed: how do you make a dry subject something people want to learn? Badges, short lessons, and checklists all came from those first conversations.

## October 2025: design before code

We wrote a design document, ranked our features by priority, and drew the screens in Figma. On October 29 we walked our class through the design with stories about staff at an imaginary school.

## November and December 2025: one full slice

The goal for the first semester was a "full slice": a feature that worked all the way from the screen, through the server, to the database and back.

I connected lessons to the database, built the quiz pages and a basic login, and linked tasks so that completing one was saved. In December we demonstrated the prototype.

## January 2026: accounts and security

The prototype could log people in, but it wasn't secure. I built sign-up with email verification and changed every request to carry a sign-in token, so the server no longer trusted an ID sent by the app. I also added profiles, logout, and account deletion.

**Team milestone:** the backend was split into smaller pieces and prepared for hosting.

## February 2026: real users, new plans

I added school registration with a join code, and the server moved online.

Early tests with peers and a review with our sponsors changed our direction. We dropped the diagnostic tool and took on action plans, recurring tasks, and separate indoor and outdoor readings. We also decided that schools needed a way to manage their own staff, and started the web admin portal.

## March 2026: the sensors arrive

- **Report emails:** hazard reports began reaching administrators, with photos attached
- **Live readings:** the home screen showed real indoor and outdoor data
- **Explanations:** people could open each pollutant to see what it meant
- **Action plans:** readings above a warning level began to trigger steps

**Team milestone:** teachers tested the app, and the web portal was connected to live data.

## April 2026: finishing and handing over

I finished recurring tasks and spent much of the month fixing bugs. We ran one more study with a teacher, gave our final presentation on April 10, and published release 1.0 on April 17.

We also wrote a handoff guide, because the project was always meant to pass from one capstone team to the next.

## How we worked

- Short work cycles of one to two weeks, tracked on an issue board
- Two standups and one merge meeting most weeks, plus regular sponsor and staff meetings
- A separate branch for each feature, reviewed before it was merged
