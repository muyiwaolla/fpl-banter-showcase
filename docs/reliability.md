[FPL Banter](../README.md) / Reliability

# A job finished successfully. Where were the other teams?

In an early version, a completed refresh could publish a partial league result. The worker had processed every team in the list it received. The problem was the list itself.

An FPL league might have 40 teams and only six registered FPL Banter members. Processing six out of six would look successful while leaving 34 teams out of contention for an award. These numbers illustrate the failure.

## Fixing the input

I changed finalisation to start with the official league roster. It establishes which managers must be represented for the relevant season and gameweek. Official manager history supplies settled gameweek scores, total points and transfer costs.

```mermaid
flowchart TD
    A[Gameweek finished] --> B[Load the official league roster]
    B --> C[Collect manager results for this gameweek]
    C --> D{Expected teams covered?}
    D -->|No| E[Withhold final result and allow recovery]
    D -->|Yes| F[Calculate standings and awards]
    F --> G[Store the final result]
    G --> H[Prefer the final result on subsequent reads]
```

An unavailable manager record needs investigation or a retry. Treating it as a score of zero could change the league winner.

## Fixing what the browser reads

A second issue appeared when a gameweek ended. The live snapshot correctly stopped being shown, but the standings page could fall back to an older cached table even when the new final result was available.

I changed the order of the reads to prefer the finished aggregate for that league, season and gameweek. That made the finalisation work visible to managers.

## Regression cases

| Situation | Expected behaviour |
| --- | --- |
| Only registered members have scores | Withhold the final result if other official teams are missing. |
| One manager's history is temporarily unavailable | Leave the week incomplete and allow recovery. |
| A complete result and an older table both exist | Show the complete result for the requested week. |
| A previous season has the same gameweek number | Keep that season's result separate. |
| A provisional card was sent earlier | Keep its original result and label on the [shared page](sharing.md). |

[Back to the architecture](architecture.md)
