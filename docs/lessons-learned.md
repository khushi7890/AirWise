# What I learned

[← Back to the overview](../README.md)

## Talk to real users early

If I could go back to January, this is what I'd change. We waited to approach teachers because so many features were unfinished. Our sponsors knew a great deal about air quality, but they weren't teachers, and we missed things that only a teacher would know.

In April, one teacher pointed out that she can't use her phone in class. An hour with her in the first semester might have changed the whole design.

## Be ready to let go of good ideas

We had designed a diagnostic tool and were fond of it. Dropping it gave us time for reporting and led to action plans, which fit what schools needed much better.

## Agree on what "done" means

Expectations for a project like this shift over time. We learned to ask questions sooner, explain how long things take, and say no to some requests so that we could finish the important ones well.

## Respect Git, especially reverts

A few weeks before the end, we merged two branches, found bugs, and undid the merge with revert commits. When we merged the fixed branches a week later, Git treated the undone work as settled. It resolved many of the conflicts by itself, and got them wrong.

It took a full day to untangle. We recovered by going back to a clean point on a copy of our main working branch. I now know that undoing a merge doesn't simply rewind it.

## Communicate more than feels necessary

With four people working on different layers of one app, a small change in one place could break another. Standups, merge meetings, and constant messages kept us from blocking each other.

## Write for the next team

AirWise was planned to pass from one capstone team to the next. Knowing that strangers would inherit our work made us document it, organize it, and avoid adding code we didn't need.

## What should come next

- **A daily or weekly summary,** so teachers don't have to check the app during class
- **Alerts only for real emergencies,** such as high carbon monoxide
- **Clearer separation of teacher and maintenance tasks**
- **Air quality history,** so schools can see whether their efforts are working
- **Progress tracking** for schools, and possibly for districts
- **More automated tests,** especially for sensors and action plans
- **An app store release**
