# Problems I worked through

[← Back to the overview](../README.md)

This page isn't a list of neat solutions. It's the parts that took me days, broke more than once, or taught me something I didn't want to learn that way. The quotes are from my own commit notes and our team's documents.

## November 2025: nothing works yet

My job was the layer between the app and the server, which meant nothing I did was visible until everything around it worked too.

On November 24, I got lessons to load from the database for the first time. Two hours later I signed off with this:

> "logging off for the day. struggling with json parse of ID? doesn't seem to be stored in 'id' field when documents parse to json"

Our database keeps a record's ID separate from its contents. I was looking for it inside, where it had never been. It's a small thing, but until I understood it, I couldn't ask for the right lesson.

The next day: "lesson pages working / formatting is icky but next button takes you through all pages in a lesson."

Then came Thanksgiving weekend, which I spent joining login, lessons, and tasks together before our first demo. On Saturday, November 29, my notes go from "nothing working yet" at 2:22 in the afternoon, to "not working yet" at 6:29, to "frontend modules fleshed out and working from db" at 9:24 that night.

**What I took from it:** save your work even when it's broken, and say so. Those honest little notes are how I found my way back the next morning.

## The back button

I didn't expect the back button to be the bug that followed me all year.

Someone can reach a lesson from the module list, from another lesson, or by going backward from the next one. Each route leaves a different trail behind it. In December, pressing back twice crashed the app. In January I fixed the login back button, then another back button, then another a week later. In April I was still at it.

The worst stretch was the evening of April 8, nine days before release. Opening a second module could show leftovers from the first. I made the app throw away the old lesson data when you left. That broke something else. My commits that night include:

> "lesson controller fix"
> "final lesson controller bug fix"
> "leson controller fix"
> "lesson fix"

The "final" fix wasn't the last one. In the end I took out the very line I'd added earlier that evening and solved it differently.

**What I took from it:** moving between screens isn't only about what you see. Every screen also leaves data behind, and someone has to decide when it goes away.

## The previous person's tasks

In March, Julia was stress testing the app. She logged out of one account and into another, and the first person's tasks appeared for about a second. Their modules stayed on the screen, and tapping one of these "ghost" modules gave an error. We marked it "Super Important!"

This one was partly my own doing. In February I had made the task and module data stay in memory all the time, so that the home screen could show a live count of pending tasks. That worked nicely. It also meant logging out didn't clear anything.

I changed logout so it removes each piece of personal data before returning to the welcome screen. It took two rounds, on April 1 and April 4, to catch everything.

**What I took from it:** the shortcut that makes an app feel fast can be the same one that leaks someone's information. Now I ask "what happens at logout?" when I add something, not two months later.

## Waiting for an email

I wanted sign-up to feel smooth. You tap the link in your email, and the app simply notices. So I had the app check every three seconds.

Then Wyatt tried it on a real phone and wrote that the app "seemed to get stuck in an infinite loop." He added: "This only happens when you don't verify your email." The app was doing what I'd told it to do, which was to keep checking. From the outside, waiting patiently and being frozen look the same.

There were other holes, too. At first, someone could get an account without verifying at all. And going back to fix a typo erased everything they'd typed.

**What I took from it:** if the app is waiting for something, it has to say so.

## Ten minutes

The server checks a small time stamp on every request. If the clocks on two machines disagree, a perfectly good sign-in can look like it came from the future, and it gets refused.

On the morning of April 8, I decided to be generous and allow ten minutes of difference instead of one. That evening I put it back. Firebase doesn't accept more than sixty seconds.

**What I took from it:** read the documentation before the fix, not after.

## Making sense of two sensor services

I started on the sensors in February by writing small test programs outside the app, just to see what Tellus and EPA AirNow would send back. They turned out to agree on very little. Each has its own names, its own structure, and its own idea of what to do when there's no data.

The harder questions weren't about code:

- **What counts as "your" sensor?** I settled on half a mile for indoor readings, since air inside a building across town tells you nothing about your classroom. Outdoor readings can come from about 25 miles away.
- **What if both services have data?** Our sponsors' advice was to use the nearest sensor, so the backend compares distances and picks the closer one.
- **What if there's nothing?** A zero would look like perfect air. So the backend says plainly that no sensor was found, and the app can say so too.

Real readings appeared in the app on March 14. Then our testers saw them and asked what the numbers meant. I had spent weeks getting the data in and hadn't explained any of it. The pop-ups describing each level and pollutant came out of that.

**What I took from it:** getting data onto the screen is half the job. Someone has to be able to use it.

## How do you test something that happens next month?

Recurring tasks can come back every week, or as rarely as once a year. I couldn't wait a year to find out whether that worked.

So I added one more option: every minute. I'd complete a task, wait, reload, and see whether it came back. It was the most useful thing I built that nobody was ever meant to use.

Testing it also showed me that I didn't need a program running in the background to bring tasks back. It was enough to check the dates whenever someone opened their list.

## Sending the email was the easy part

On March 10, hazard reports started arriving by email, with photos attached. The next day I learned that arriving in *my* inbox wasn't the same as arriving in a school's.

Many school districts filter email strictly. Our messages came from a custom address but were sent through an ordinary email account, and that mismatch looks suspicious. The proper fix was a paid email service for our domain, which we didn't have. I wrote down the cause and the fix for the next team instead of pretending it was solved.

**What I took from it:** "it works for me" is a very low bar when the people you built it for are on someone else's network.

## The day Git fought back

On Friday, April 3, two weeks before release, we merged two branches, one of them mine. We found bugs, and undid the merges with a set of "revert" commits. It seemed like the safe thing to do.

When we tried to merge the repaired branches a few days later, we got a wall of conflicts. Git remembered that we had undone that work, so it kept trying to leave it out. It also settled many of the conflicts by itself, and settled them wrong.

We spent a whole day on it together. In the end, we went back to a clean point on a copy of our main working branch and rebuilt from there. None of us had really understood what a revert does. We do now.

## The one I left alone

There's a bug I know about and didn't fix. If you open **Manage Tasks** and quickly move to another tab, the window can pop up on top of the wrong screen.

I wrote to the team: "I'm a little scared to fix this because I think we would have to dispose of tasks controller and mess with some of our main nav logic which I worry will create more bugs at this point."

After the back button, the ghost tasks, and that April evening, I knew exactly how that could go. Closing the window takes one tap. We left it, and wrote it down for the next team.

**What I took from it:** sometimes the right decision is to know about a bug, say so, and ship.
