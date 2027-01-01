# How it works

[← Back to the overview](../README.md)

AirWise has three parts: a mobile app for school staff and students, a web portal for administrators, and a backend that both of them use.

## Why there is a backend in the middle

The apps never contact the sensor services or read the database directly. Everything goes through one backend, which gives three benefits:

- **One set of rules:** permissions and calculations are the same on mobile and web
- **Private keys stay private:** the apps don't carry the keys for outside services
- **Simpler apps:** the backend combines several data sources into one consistent answer

The backend has 35 endpoints, grouped by feature: users, schools, modules, tasks, badges, reports, sensors, and action plans.

## From sensor to screen

```mermaid
sequenceDiagram
    participant App as Mobile app
    participant API as Backend
    participant DB as Database
    participant S as Sensor services
    App->>API: Request readings for my school
    API->>DB: Look up saved readings
    alt Saved readings are over an hour old
        API->>S: Request nearby sensor data
        S-->>API: Indoor and outdoor readings
        API->>DB: Save with the current time
    end
    API-->>App: Air quality, main pollutant, distance
```

## Inside the mobile app

Each screen is split into parts with one job each:

```mermaid
flowchart LR
    V[View<br/>what you see] --> C[Controller<br/>state and logic]
    C --> R[Repository<br/>one place to ask for data]
    R --> S[Service layer<br/>talks to the backend]
    S --> B[Backend]
```

- **Views** only draw the screen. They update themselves when the controller's data changes.
- **Controllers** hold the data and decide what happens when someone taps something.
- **The repository** gives every controller the same simple way to ask for data.
- **The service layer** builds each request, attaches the sign-in token, and turns the reply into objects the app can use. I wrote nearly all of this layer.

Some controllers, such as home and tasks, stay alive the whole time the app is open. That lets the home screen show the right number of pending tasks the moment one is completed elsewhere. Opening a tab also refreshes its data.

## Signing in

Firebase handles passwords, so our own database never stores them. After sign-in, the app sends a short-lived token with each request. The backend verifies the token and uses it to identify the user.

## Keeping bad data out

Our database accepts almost any shape of data, which makes it easy to save something broken by accident. The backend uses Pydantic to check every record against a defined format before using it or sending it to the app, so mistakes show up right away instead of causing odd behavior later. 

## Testing

Automated tests run the backend against a pretend database, so they can't touch real data. We also used Postman to check the live server, and tested the apps by hand, including a round of deliberate attempts to break them.

## Releases

The backend runs in a container on Google Cloud Run. The web portal is built and published automatically when code reaches the main branch. The mobile app is distributed as an Android install file.
