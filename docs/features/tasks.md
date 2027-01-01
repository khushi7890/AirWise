# Tasks

[← Back to the overview](../../README.md)

**My part:** I built most of the connection between the app and the task data, along with recurring schedules, due dates, and the dialogs for choosing tasks. Wyatt built the first version of the task routes, and Dane designed the task cards.

<table>
  <tr>
    <td align="center"><img src="../../images/tasks.png" width="240" alt="Task list with past due, urgent, and other tasks"><br><b>Task list</b></td>
    <td align="center"><img src="../../images/task-opt-in.png" width="240" alt="Tasks offered after finishing a module"><br><b>After a module</b></td>
  </tr>
</table>

## Why tasks matter

Lessons explain what to do. Tasks are how it gets done. Examples from the app include inspecting a ventilation intake, turning on air purifiers, and checking windowsills for mold.

## Where tasks come from

1. **After a lesson:** finishing a module offers its related tasks
2. **Manage Tasks:** people can browse every available task, grouped by module, and add or remove them
3. **Administrators:** tasks can be assigned through the web portal

The first two were a response to testing. Teachers wanted a say in their own list, and warned us that an app that piles on work won't get used.

## How the list is organized

- **Past due:** the due date has gone by
- **Urgent:** tasks that affect air quality more immediately
- **Other:** everything else

New tasks are due a week after they're added. Finished tasks move to a separate tab, where they can be undone if someone taps by mistake.

## Repeating tasks

A task can repeat every week, every two weeks, every month, every three months, or once a year. It can also be a one-time job.

Our sponsors pointed out that a teacher may not know how often a vent should be checked. So every task comes with a suggested schedule, and people can change it.

```mermaid
stateDiagram-v2
    [*] --> Pending: Added to list
    Pending --> Completed: Marked complete
    Completed --> Pending: Undone
    Completed --> Pending: Repeat date reached
    Completed --> [*]: One-time task
```

When a repeating task is completed, the backend works out when it should return and saves that date. The next time the person's tasks are loaded, anything that's due goes back on the list. No separate program has to run in the background.

## Staying in sync

Completing a task touches several places: the task list, the count on the home screen, and the person's badge progress. The home screen watches the shared list, so its count changes without a refresh. The backend updates badge progress in the same step that saves the completion.

## What we learned from testing

A teacher in our last study noticed that many tasks were jobs she would never do herself. The next version should mark clearly which tasks are for teachers and which are for maintenance staff.
