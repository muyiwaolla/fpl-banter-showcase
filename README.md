# FPL Banter

I built [FPL Banter](https://www.fplbanter.com/) for the conversations that happen in a Fantasy Premier League mini-league every weekend. Who just overtook you? Who left 25 points on the bench? And will that lead survive the automatic substitutions?

[Try Rival Reveal](https://www.fplbanter.com/) · [Explore leagues](https://www.fplbanter.com/leagues) · [Product tour](screenshots/README.md) · [System architecture](docs/architecture.md)

<p>
  <a href="screenshots/rival-reveal.png"><img src="screenshots/rival-reveal.png" width="32%" alt="Gameweek 15 ends with Sunday Strikers two points behind Kings of the Vale"></a>
  <a href="screenshots/head-to-head.png"><img src="screenshots/head-to-head.png" width="32%" alt="The same two teams in live Gameweek 16, with Sunday Strikers now 13 points ahead"></a>
  <a href="screenshots/benched-beast.png"><img src="screenshots/benched-beast.png" width="32%" alt="Benched Beast share preview for a team with 25 provisional points on the bench"></a>
</p>

*Fictional league examples. Select any image to see it at full size.*

## Two points behind on Friday, 13 ahead on Saturday

Sunday Strikers finished Gameweek 15 on **892 points**, just behind Kings of the Vale on **894**. In the next gameweek they scored 35 and 20 respectively. The live table now reads **927–914**.

If I picked a new rival every time the table moved, the opponent could disappear just as you overtook them. Instead, the weekly pairing comes from the last settled standings. The score can move throughout the weekend while you keep following the same two teams.

[How weekly rivals, tracked opponents and season nemeses work →](docs/rivalries.md)

## Engineering case studies

| Product question | Design decision |
| --- | --- |
| [What happens when everyone refreshes after a goal?](docs/live-scoring.md) | Background workers combine cached squads with a shared player feed. League pages read the saved result. |
| [Can a successful job still produce the wrong winner?](docs/reliability.md) | Check the processed teams against the official league roster before accepting a final result. |
| [Why am I in the league but missing from the table?](docs/joining.md) | Separate invitation approval, official membership and the next standings update. |
| [What if someone shares my award and I change my nickname?](docs/sharing.md) | Preserve the result at share time and check name preferences again when rendering eligible links. |
| [How do I test analytics without counting my own visits?](docs/engineering-decisions.md#testing-analytics) | Separate consent from test traffic and preview events locally. |

## What I built and operate

I work across the **React and Tailwind CSS** interface, **Python and FastAPI** services, **MongoDB** data model and **Celery** jobs with **Redis** as the broker. I test changes with pytest, frontend tests and browser checks, then validate them on staging before a production release.

- [Architecture and data flow](docs/architecture.md)
- [Engineering decisions and release checks](docs/engineering-decisions.md)
- [What changed since September 2026](CHANGELOG.md)

This public showcase covers the live product through **v7.3.4**. It contains documentation and product screenshots. The application source and deployment configuration remain private.

FPL Banter is an independent fan project. It has no affiliation with the Premier League.
