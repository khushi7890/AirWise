# Reports, badges, and the web portal

[← Back to the overview](../../README.md)

## Hazard reports

**My part:** the backend that turns a report into an email. Dane built the report screen and photo picker.

<p align="center"><img src="../../images/report.png" width="240" alt="Report screen with description and photos"></p>

A report is deliberately simple: describe what you see, add up to three photos, and send it. The backend looks up the school's contact address and sends a formatted email with:

- The description
- The name, role, and email of the person reporting
- The photos, as attachments

We considered building an inbox inside AirWise. Email won because every administrator already checks it, and because schools already have their own ways of handling repairs. We didn't want to compete with those.

**A late discovery:** sending an email is easy, but getting it *delivered* is not. Some school districts filter messages strictly, especially when a custom address is sent through a general email service. The lasting fix is a proper email account for the project's own domain, which we recommended to the next team.

**What testing changed:** teachers said reports felt like "sending into a void." The app now says where the report went.

## Badges

**Built by Wyatt and Dane.**

<p align="center"><img src="../../images/badges.png" width="240" alt="Badges, some earned and some still hidden"></p>

Badges reward finishing a number of lessons, finishing a number of tasks, or completing a particular module. Those not yet earned appear as question marks with a hint about how to get them.

They were one of our earliest ideas for making a dry subject more inviting, and testers loved them. We also considered leaderboards but dropped them.

## The web admin portal

**Designed and led by Julia, with Dane.**

<p align="center"><img src="../../images/admin-portal.png" width="720" alt="Web portal page for assigning modules"></p>

The portal wasn't part of our sponsors' original request. As the app grew, a gap became clear: someone had to register the school, invite staff, and receive the reports. In February we decided to build it.

Administrators can:

- Register a school and update its details
- Share the join code, and manage who belongs to the school
- Assign modules and tasks to one or more people
- See what each person has been assigned and completed

It's a separate web app that uses the same backend and the same accounts as the mobile app, so a module assigned on the web appears on a teacher's phone.
