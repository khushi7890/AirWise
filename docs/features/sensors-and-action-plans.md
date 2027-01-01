# Sensors and action plans

[← Back to the overview](../../README.md)

**My part:** I coded these features from the backend to the screens: the sensor connections, the logic for choosing and storing readings, the indoor and outdoor switch, the explanations, and all of the action plan feature. I also designed the pollutant list (the middle screen below). Dane designed the gauge and built its first version, which I then connected to live data and extended.

<table>
  <tr>
    <td align="center"><img src="../../images/home.png" width="220" alt="Home screen with air quality gauge"></td>
    <td align="center"><img src="../../images/pollutants.png" width="220" alt="All pollutants with readings"></td>
    <td align="center"><img src="../../images/action-plans.png" width="220" alt="Example action plans"></td>
  </tr>
</table>

## Two sources of data

- **Tellus** sensors include units installed in schools as part of the wider university project. They can measure indoor air and several pollutants.
- **EPA AirNow** is the national network of outdoor monitoring stations.

Neither covers everything. Tellus has indoor data but only where sensors are installed. AirNow reaches much further but only measures outdoor air.

## Choosing a reading

```mermaid
flowchart TD
    A[School address] --> B[Convert to map coordinates]
    B --> C{Indoor sensor<br/>within half a mile?}
    C -- Yes --> D[Use the nearest]
    C -- No --> E[Say that none is nearby]
    B --> F{Outdoor data from<br/>Tellus or AirNow?}
    F -- Both --> G[Use the closer one]
    F -- One --> H[Use that one]
    F -- Neither --> I[Say that none is nearby]
```

The limits differ on purpose. Indoor readings must be within half a mile, which in practice means the school itself or a very close neighbor. Outdoor readings can come from about 20 to 25 miles away, because outdoor air changes more gradually from place to place.

AirNow returns a separate score for each pollutant. We show the highest, since the worst pollutant is the one people need to know about.

## Making two services look like one

The two services use different names, units, and structures. I converted both into a single format before anything else touched them. The app doesn't need to know where a reading came from, and a third source could be added later without changing the screens.

Each reading includes:

- Whether a sensor was found at all
- The index value and its category
- The main pollutant
- How far away the sensor is
- For indoor sensors, a value for each pollutant it measures

## Saving readings

The latest readings for each school are stored with the time they were fetched. When someone opens the app, the backend checks the age. If the readings are over an hour old, it asks the services again and saves the result.

Our first design had a background job fetching data constantly. Fetching on request turned out simpler, and a school where nobody is using the app costs nothing.

## Explaining the numbers

In testing, almost everyone asked some version of "what does this mean?" We added three kinds of explanation:

- What each index category means, in color order
- Who counts as a "sensitive group"
- What each pollutant is, shown by tapping its name

## From reading to action

An action plan has a title, a pollutant, a warning level, and a list of steps. When the app asks for plans, the backend:

1. Gets the school's latest readings
2. Matches each plan's pollutant to the right reading, checking indoor air first and then outdoor
3. Compares the reading with the plan's warning level
4. Returns only the plans that apply

The home screen shows how many are active, so people don't have to go looking.

Plans live in the database and not in the app. An air quality expert could adjust a warning level or reword a step, and every school would see it without an app update.

> The plans in the screenshot are examples from our demo. For testing and demonstrations we set warning levels low, so that plans would appear.

## What I'd do next

- Keep older readings, so schools can see trends
- Let a school link its own sensors rather than relying on distance
- Ask air quality experts to confirm the warning levels before real use
