[FPL Banter](../README.md) / Rivalries

# Keeping a rivalry intact when the table moves

The best moment in a head-to-head is the overtake. A system that always picks the nearest team in the live table can lose the matchup at exactly that moment.

## One league, three questions

| Question | What the manager sees | What determines it |
| --- | --- | --- |
| Who am I chasing this week? | Weekly rival | The latest usable final standings in this league and season |
| Who do I keep trading places with? | Season nemesis | At least five shared completed gameweeks, with evidence such as lead changes and close finishes |
| How am I doing against my mate? | Tracked rival | A private choice scoped to the manager, league and season |

In the [worked example](../screenshots/head-to-head.png), Kings of the Vale are the weekly rival. Bench Mob are the season nemesis. They have swapped places with Sunday Strikers seven times in 15 weeks.

## Follow the same two teams

| Score | Sunday Strikers | Kings of the Vale | Strikers' position |
| --- | ---: | ---: | --- |
| Final total after Gameweek 15 | 892 | 894 | 2 behind |
| Gameweek 16 points so far | 35 | 20 | Gained 15 points |
| Provisional total | 927 | 914 | 13 ahead |

The server selects the pairing from the final table first. It then adds compatible live scores for those teams. A change in rank updates the gap. The next settled table can produce a new weekly suggestion.

## Cases that change the answer

- **A league has no saved final table.** A guest preview can show a provisional comparison when suitable standings are available. It cannot establish a season-long rivalry from one table.
- **Two managers have four shared weeks.** They can have a weekly matchup. The season comparison needs more history.
- **A week is missing.** If the order flips between Gameweeks 10 and 12 but Gameweek 11 is missing, we cannot count a specific week-to-week overtake.
- **A live snapshot is incomplete.** Keep the settled comparison separate from the live figures. A missing score is different from a zero.

Reusing stored league history makes the comparison possible without requesting a full season of results from FPL for every visitor.

[Live scoring](live-scoring.md) · [Finalisation checks](reliability.md)
