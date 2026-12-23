# MasonCareerLaunch: Events and Resources

A career site for George Mason University students. They can find career events, register, join a waitlist when an event is full, and browse resources and jobs. Career Services staff post events and manage seats.

This is one of eight subsystems in MasonCareerLaunch, built by my team for CS 321 (Fall 2026).

https://github.com/user-attachments/assets/38263253-20e6-4af9-83c5-4e3fe79a2768

*Demo video: 1 min 23 sec, with captions and no sound. Filmed on a local demo with the real website and database design, and a stand-in API server.*

**Code:** this page is a summary. The full code is in the team repo: https://github.com/gmu-cs321-fall2026/Events_and_Resources

## My part

- **Registration:** the Register button, seat limits, and the API behind them
- **Waitlist:** students join the line and see their place. When someone cancels or staff add seats, the next person is registered automatically
- **Login checks:** who can do what, plus the connection to the shared login system
- **Pages:** Create Event, the Resources page, search on the Events page, and the "My events" calendar view
- **Setup:** Docker, so one command runs the site, API and database, and a workflow that publishes our image

My teammates built other parts, including the calendar, event pop-up, navigation, home page, jobs page and resource review.

## How I used AI

I used Claude to plan, write code, explain concepts and debug. Some examples of what I decided along the way:

| What came up | What I decided |
|---|---|
| Claude sent full replacement copies of my teammate's files | I added only my new lines by hand, so her work stayed under her name |
| Its first Dockerfile was too basic to build our app | I asked again with more detail and got a setup that runs everything |
| It suggested waiting for a teammate's database table | I asked for my own local setup, so I could keep working |
| Should staff be able to go over an event's limit? | As a team, we chose no: staff raise the limit and the waitlist fills the seats |

## A problem I like

Two students click Register at the same moment, and there is one seat left. Checking the count and then saving it would let both in. Instead, the check and the save happen in one database step. In a test with 50 sign-ups at once for 30 seats, exactly 30 got in.

## Built with

Java 17, Spring Boot, PostgreSQL, React, Vite, Docker, GitHub Actions

## Run it

You need Docker Desktop.

```bash
git clone https://github.com/gmu-cs321-fall2026/Events_and_Resources.git
cd Events_and_Resources
docker compose up --build
```

Open http://localhost:8080. The team repo's README lists test logins for students and staff.
