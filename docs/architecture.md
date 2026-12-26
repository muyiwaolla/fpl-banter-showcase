[FPL Banter](../README.md) / Architecture

# How a match reaches a mini-league

FPL Banter has two different workloads. A goal affects many leagues at once. A manager following an invitation needs an answer about one team. I handle these through separate paths so ordinary standings reads can share work while a new manager can still get a current membership check.

## Shared matchday work

```mermaid
flowchart TD
    Beat[Celery Beat] -->|Schedules jobs| Broker[(Redis broker)]
    Broker --> Workers[Celery workers]
    FPL[Fantasy Premier League] -->|Rosters, picks and player scores| Workers
    Workers -->|Write snapshots and final results| Store[(MongoDB)]
    Store -->|Read league state| API[FastAPI]
    API -->|Standings and rivalries| UI[React]
```

The background jobs prepare league rosters, reuse manager picks across leagues and collect shared player scores while matches are live. Workers store provisional results separately from settled gameweek data. The API checks access and returns the appropriate view.

A manager can appear in several leagues. Their squad for a given season and gameweek is reusable. Their position, weekly rival and awards belong to a particular league.

[Trace a goal through the system](live-scoring.md) · [See how final scores are checked](reliability.md)

## Interactive lookups

The React client talks to FastAPI. Actions such as looking up a team, discovering a league or confirming a membership can require an upstream request. The server controls those lookups, applies request pacing and handles temporary failures.

The distinction matters for a [new member](joining.md). A membership check can succeed before the shared table refreshes. The interface can acknowledge the successful join without inventing a rank.

## Responsibilities

| Component | Responsibility |
| --- | --- |
| React and Tailwind CSS | Mobile and desktop views, sign-up, commissioner controls and share previews |
| FastAPI and Python | Authentication, permissions, league operations, team checks and presentation of results |
| MongoDB | Accounts, memberships, league rosters, gameweek records, tracked rivals and share records |
| Celery Beat, Redis and Celery workers | Scheduling, queuing, refreshes and reconciliation |
| Linux hosting | Separate staging and production services |

[Engineering decisions and testing](engineering-decisions.md)
