# Testing and quality

[← Back to the overview](../README.md)

## Automated tests

The backend's tests use a pretend database that is filled with sample data and thrown away afterward. They can run at any time without touching real information.

The task tests cover everyday use and mistakes:

- Listing all tasks, only finished ones, or only unfinished ones
- Completing a task, and undoing it
- Completing a task twice
- Completing a task that doesn't exist, or that belongs to someone else
- Asking for the tasks of a user who doesn't exist

We used Postman to check the live server from the outside, the way the app would.

**An honest gap:** the sensor and action plan features were tested by hand. They would be my first choice for new automated tests.

## Trying to break it

Near the end, we each used the apps with one goal: make something go wrong. We recorded our screens, listed what we found, and gave each item a priority.

| What we found | What we did |
| --- | --- |
| One person's data could linger after logout | Cleared shared data on logout |
| The screen flickered when a quiz started | Fixed the page change |
| Lessons loaded slowly | Improved loading |
| The task window looked odd when empty | Added a clear message |
| Web pages didn't suit an administrator with no school yet | Added guidance and a prompt |
| The school page was briefly blank while loading | Added a loading indicator |

Some bugs we chose to leave. If someone leaves the task screen while the **Manage Tasks** window is still loading, it can open over the next screen. Fixing it meant changing the app's core navigation days before release, and the risk of new bugs was worse than a window that closes with one tap. We wrote it down for the next team.

## Real phones, real surprises

Until February we'd only used simulators. On actual phones, some parts were out of proportion and some pictures looked blurry. Testing on real devices from the beginning would have caught this earlier.

## Habits that helped

- **A branch for every feature,** so unfinished work couldn't break the shared version
- **Reviews before merging,** checking that new code was clear and worked with the rest
- **Weekly merge meetings,** where we combined work together and dealt with conflicts on the spot
- **Messages in the log,** which made it possible to trace what the app and server were doing
