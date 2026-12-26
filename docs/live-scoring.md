[FPL Banter](../README.md) / Live scoring

# What happens after a goal?

Two mini-leagues have 40 managers each. Ten managers play in both. A player scores and the group chats fill up with people checking the table.

The refresh needs **70 distinct squads** for this example. Once those squads are cached for the season and gameweek, the next score update can reuse them. The two leagues still need separate standings.

## From the pitch to the screen

```mermaid
sequenceDiagram
    participant FPL as Fantasy Premier League
    participant Worker as Background worker
    participant DB as MongoDB
    participant API as FastAPI
    participant UI as Browser
    Worker->>FPL: Request shared player scores during live play
    FPL-->>Worker: Updated gameweek data
    Worker->>DB: Read saved rosters and picks
    DB-->>Worker: Teams for this gameweek
    Worker->>Worker: Calculate provisional league scores
    Worker->>DB: Save league snapshots
    UI->>API: Open the standings
    API->>DB: Read the league snapshot
    DB-->>API: Current saved result
    API-->>UI: Standings with gameweek and status
```

The upstream service publishes player data on its own schedule. A background check looks for live fixtures and triggers a shared refresh during play. Opening a standings page reads the saved result. Repeated refreshes cannot force a goal to appear sooner.

## What the traffic saving means

Reusing picks avoids duplicate squad work for a manager in multiple leagues. Sharing one player feed avoids fetching the same goal separately for every team. The service still needs roster pages, missing squads and occasional retries. The example counts unique squads. Actual traffic depends on cache coverage and upstream availability.

## Why the live lead can change

A captain might play no minutes. A substitute might come off the bench. Bonus points and official corrections can arrive later. During play, the table and [head-to-head](rivalries.md) carry provisional scores. Once the gameweek settles, a separate [finalisation check](reliability.md) compares the processed teams with the official roster.

A [shared card](sharing.md) keeps the result that prompted the message, including its provisional label.
