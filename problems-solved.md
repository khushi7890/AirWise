# Problems I worked through

[← Back to the overview](../README.md)

These are the bugs and design problems that took up most of my time on AirWise, roughly in order. Quotes are from my commit messages and our team's notes.

## Getting the first data on screen (November 2025)

I was working on the layer between the Flutter app and our FastAPI server, so for the first couple of weeks there wasn't much to show. I started with modules loading from dummy JSON and then swapped in real requests.

Lessons loaded from Firestore for the first time on November 24. A couple of hours later I stopped for the day with this commit:

> logging off for the day. struggling with json parse of ID? doesn't seem to be stored in 'id' field when documents parse to json

Firestore keeps a document's ID separate from its fields, so when you convert a document to JSON the ID isn't in there. I needed those IDs to request the right lesson, so the server has to add them to the response separately.

Most of the prototype came together over Thanksgiving weekend, when I was merging login, lessons, quizzes and tasks. My commits from that Saturday go from "nothing working yet. committing before messinf with bindings" at 2:22pm to "frontend modules fleshed out and working from db. ready for merge into develop" at 9:24pm.

## Navigation and the back button

This one kept coming back. You can get to a lesson page from the module list, from the lesson list, by hitting Next at the end of the previous lesson, or by hitting Back from the next one. GetX keeps a route stack, and depending on how you got there, Back could take you somewhere strange or crash the app. I fixed a back/back crash in December, a few more back button bugs in January, and then more in April.

The April ones were about controllers more than routes. On April 8, if you opened one module and then another, the lessons controller from the first one could still be around. I tried deleting the controller when you left the lesson list, which caused a different problem, and I ended up making five lesson commits between 6 and 9pm. One of them is called "final lesson controller bug fix" and there are two more after it. I took the delete back out in one of those.

If I did it again I'd work out which controllers are permanent and which belong to a single screen before building any of the pages. We added that structure in February, after a lot of the screens already existed.

## Old data after logging out

During stress testing in March, Julia logged out of one account and into another and saw the first account's tasks for about a second. The modules from the first account stayed on screen, and tapping one gave an error. It went on our bug list as "Super Important!"

It came from a change I'd made in February. I had registered the tasks and modules controllers globally so the home page could show a live count of pending tasks. That meant they stayed in memory for as long as the app was open, including through a logout.

The fix was to delete the user-specific controllers (profile, tasks, modules, action plans, home) on logout so they get rebuilt for the next user. I did most of it on April 1 and fixed the rest on April 4.

## Email verification

When you register, Firebase sends you a verification email, and the app checks every three seconds to see if you've clicked the link. Once you have, it creates your user in our database and sends you to login.

Wyatt tested this on a real phone in February and reported that the app "seemed to get stuck in an infinite loop," but only if you didn't verify your email. That was the three-second check, which runs until you verify. I'd been testing it knowing exactly what it was doing, so it hadn't occurred to me how it would look to someone else.

I also had to fix a bug that let you create a user without verifying, and make the form fields carry over between the welcome, register and login screens, because going back to fix a typo cleared everything.

## Token clock skew

The server verifies a Firebase token on every request. If the server's clock is slightly behind, a brand new token can look like it was issued in the future and gets rejected. There's a setting for how many seconds of difference to allow, and ours was 60.

On the morning of April 8 I raised it to 600. The maximum Firebase accepts is 60, so that night I changed it back.

## Combining Tellus and AirNow

I started on sensors in February by writing test queries in Google Colab, so I could see what the two APIs returned before putting anything in the app. Tellus gives you a list of sensors with coordinates and a value for each pollutant. AirNow gives you a row per pollutant for the area around a point. I wrote a helper for each one that returns the same set of fields, so the app doesn't have to know which source it's getting.

Then there were some decisions to make about which reading to use:

- Indoor readings only count if the sensor is within half a mile of the school. Any further and it's a different building.
- Outdoor readings can come from up to about 20 miles away for Tellus and 25 for AirNow.
- If both have outdoor data, we use the closer one. Our sponsors wanted the nearest sensor.
- If there's nothing in range, the response says so, and the app shows a "no sensors" message. Otherwise it would have shown an AQI of 0, which looks like perfect air.

It was working in the app by March 14. In our user studies around then, people kept asking what the AQI number meant and what the pollutants were, so I added the info dialogs for AQI categories, sensitive groups and each pollutant.

## Recurring tasks

Tasks can repeat every week, two weeks, month, three months or year. To test it I added a "1 minute" option, so I could complete a task, wait, refresh and see if it came back.

There's no scheduled job behind this. When you complete a recurring task, the server saves the date it should come back. The next time your tasks are fetched, it checks those dates and moves anything that's due back to your list.

## Report emails

Reports were sending with images attached by March 10. The harder part was getting them accepted by Outlook and Office 365, which a lot of school districts use.

Our emails say they're from our own domain but they actually go out through Gmail, so the DKIM signature doesn't match the address, and stricter filters treat that as suspicious. Fixing it properly means paying for Google Workspace on our domain, about $90 a year. We didn't do that before the project ended, so I documented the problem and the steps to fix it for the next team.

## The revert commits

On April 3, two weeks before release, we merged two feature branches into develop, and one of them was mine. We found bugs, so we reverted both merges.

When we tried to merge the fixed branches the next week, we got a huge number of conflicts. As far as Git was concerned those branches had already been merged, and the reverts were newer changes that removed the work. It resolved a lot of the conflicts on its own and got them wrong, which was worse than the ones it asked us about.

Sorting it out took us a full day. We ended up doing a hard reset on a copy of develop and force pushing that. None of us had used revert much before this.

## A bug I didn't fix

If you open Manage Tasks and switch tabs while it's still loading, the dialog opens on top of whatever page you're on now. My note on the bug list was:

> I'm a little scared to fix this because I think we would have to dispose of tasks controller and mess with some of our main nav logic which I worry will create more bugs at this point

You can just close the dialog, so we left it on the bug list and didn't touch it before release.
