# Problems I worked through

[← Back to the overview](../README.md)

These are the parts of AirWise that took the most thought on my side.

## Sensors

### Finding the right sensor for a school

**Problem:** a school signs up with a street address, but sensor services work with coordinates, and a school doesn't know which sensor is "its" sensor.

**Approach:** the backend converts the address to coordinates, measures the distance to each public sensor, and picks the nearest one. Indoor readings only count within half a mile, because air inside a distant building says little about your classroom. Outdoor air is shared over a wider area, so outdoor readings can come from up to about 25 miles away.

### Combining two sources

**Problem:** outdoor data can come from Tellus or from EPA AirNow, and either one may have nothing nearby.

**Approach:** the backend checks both. If only one has data, it uses that one. If both do, it uses the closer one, following our sponsors' advice to pick the nearest sensor. The app also shows the distance, so people can judge how relevant the reading is.

### Being honest about missing data

**Problem:** many schools have no sensor nearby, and many sensors don't measure every pollutant. A blank could look like a bug, and a zero could look like perfect air.

**Approach:** the backend always replies in the same format and says clearly whether a sensor was found. The app can then explain that no sensor is available instead of showing a misleading number.

### Limiting requests

**Problem:** asking the sensor services for data every time anyone opened the app would be slow and wasteful.

**Approach:** each school's latest readings are saved with the time they were fetched, then reused until they are more than an hour old.

## Action plans

**Problem:** "CO₂ is 1,200 ppm" doesn't tell a teacher what to do.

**Approach:** each plan is stored with a pollutant, a warning level, and a list of steps. The backend compares a school's readings with those levels and returns only the plans that apply. Because plans live in the database, new ones can be added without releasing a new version of the app.

## Tasks

### Recurring tasks without a scheduler

**Problem:** jobs like checking vents need to come back every week, month, or year. A scheduler would be one more system to run and maintain.

**Approach:** completing a recurring task saves the date it is next due. Whenever that person's tasks are loaded, anything that has come due goes back on the list.

### Keeping counts in step

**Problem:** the home screen shows how many tasks are pending, but tasks are completed on a different screen.

**Approach:** both screens share one task list, and the home screen listens for changes to it, so the count updates right away.

## Lessons and quizzes

**Problem:** a lesson can mix reading pages, a quiz introduction, questions, and a results page, in any order set by the content.

**Approach:** the app builds each lesson from a list of pages and picks the right layout for each type. Several details make it feel smooth:

- **Next** stays disabled until a quiz question is answered
- Going back from the first page of a lesson opens the *last* page of the previous one
- Quick double taps can't skip a page
- Changing an answer updates the score correctly

## Accounts

**Problem:** creating a profile before an email is confirmed would fill the database with unfinished or mistyped accounts.

**Approach:** after sign-up, the app waits while the user opens the link in their email and checks every few seconds. Only then does it create the profile, add the person to their school, and load their first modules.

### Clearing everything on logout

**Problem:** while testing before release, we found that if one person logged out and another logged in on the same phone, the first person's tasks could appear briefly and some lessons stayed on screen. Parts of the app stay in memory to keep it fast, and they were holding on to old data.

**Approach:** I changed logout so that it also clears what those shared parts remember, and the next person starts fresh.

## Report emails

**Problem:** a hazard report is only useful if the right person sees it.

**Approach:** the backend emails the report to the contact address saved for that school, with up to three photos, and includes who sent it. Getting the email accepted was its own challenge, because the filters used by some school districts are strict about messages sent on behalf of a custom domain.
