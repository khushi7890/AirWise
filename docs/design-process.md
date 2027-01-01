# Design process

[← Back to the overview](../README.md)

Dane led the app's visual design in Figma, and the whole team shaped the features. These are some of our October 2025 designs beside the finished app.

## Home

<table>
  <tr>
    <td align="center"><img src="../images/early-home.png" width="260" alt="Early home design with one air quality gauge and warnings"><br><b>October 2025 design</b></td>
    <td align="center"><img src="../images/home-top.png" width="260" alt="Finished home screen with an indoor and outdoor switch"><br><b>Finished app</b></td>
  </tr>
</table>

**What changed:** the finished version separates indoor and outdoor air. Our sponsors asked for this, and a teacher later told us it would help her decide whether to keep students inside. We also added a link that explains what the number means, because testers weren't sure how to read it.

## Tasks

<table>
  <tr>
    <td align="center"><img src="../images/early-tasks.png" width="260" alt="Early tasks design with one list"><br><b>October 2025 design</b></td>
    <td align="center"><img src="../images/tasks.png" width="260" alt="Finished tasks screen with past due, urgent and other groups"><br><b>Finished app</b></td>
  </tr>
</table>

**What changed:** one long list became three groups: past due, urgent, and other. **Manage Tasks** lets people choose their own tasks and how often they repeat.

## Quizzes

<table>
  <tr>
    <td align="center"><img src="../images/early-quiz.png" width="260" alt="Early quiz sketch with checkboxes"><br><b>October 2025 sketch</b></td>
    <td align="center"><img src="../images/quiz.png" width="260" alt="Finished quiz screen with large answer buttons"><br><b>Finished app</b></td>
  </tr>
</table>

**What changed:** the layout became simpler, with one clear question and large answers that are easy to tap.

## What we planned and what we shipped

| Feature | Priority | Result |
| --- | --- | --- |
| Accounts with roles | 1 | Shipped |
| Tasks and checklists | 1 | Shipped |
| Lessons and quizzes | 1 | Shipped |
| Hazard reports | 2 | Shipped |
| Live sensor data | 2 | Shipped |
| Badges | 2, later 3 | Shipped |
| Web admin portal | 3 | Shipped |
| Diagnostic tool | 2 | Replaced by action plans |
| Action plans | Added in February | Shipped |
| Interactive simulations | 3 | Dropped |
| Leaderboards | 3 | Dropped |

## The feature we let go

<table>
  <tr>
    <td align="center"><img src="../images/dropped-diagnostic-start.png" width="220" alt="Diagnostic test start screen"></td>
    <td align="center"><img src="../images/dropped-diagnostic-question.png" width="220" alt="Yes or no question about a musky smell"></td>
    <td align="center"><img src="../images/dropped-diagnostic-result.png" width="220" alt="Diagnostic result suggesting mold"></td>
  </tr>
</table>

The diagnostic tool would have asked yes-or-no questions to find the cause of a problem, such as a musty smell. We had designed it and started planning the data behind it.

We dropped it for two reasons. Reporting was one of the app's three main purposes and needed the time first. Then our sponsors asked for something more direct: when a sensor shows a problem, tell people what to do. That became action plans, which I built. They used the diagnostic tool's place in the menu.

## Other changes of plan

- **Hosting:** we planned to run the server on Amazon Web Services, but used Google Cloud Run, which kept it alongside our database and sign-in.
- **Sensor updates:** we planned a job that would fetch readings around the clock. Instead, readings are fetched when someone needs them and reused for an hour, which is simpler and avoids wasted requests. This is because the Tellus API has a request limit of 8000 a month. This number is a constraint of the starter API key they granted us, and should grow when a better key is issued to the next team.
