[FPL Banter](../README.md) / Sharing

# A result can stay fixed while a name changes

A friend posts a Benched Beast card on Saturday. By Sunday night, an automatic substitution has rescued some of those points. What should the link show on Monday?

<p>
  <a href="../screenshots/benched-beast.png"><img src="../screenshots/benched-beast.png" width="39%" alt="Provisional Gameweek 16 award for 25 points left on the bench"></a>
  <a href="../screenshots/shared-result.png"><img src="../screenshots/shared-result.png" width="39%" alt="Shared page preserving the original 25-point result and explaining the provisional status"></a>
</p>

The link preserves the **25 points** that started the conversation. A provisional label tells the reader when the result was captured. The [final league results](reliability.md) can still change as FPL settles the gameweek.

## Whose name belongs on a card?

A manager can share an award won by someone else. The person pressing Share therefore cannot decide whether the winner's nickname appears.

<img src="../screenshots/nickname-settings.png" width="340" alt="Separate nickname choices for standings and shared cards or banter links">

- A manager can choose to show a nickname in standings and keep it off shared cards.
- A provisional award can show the team result without attaching the manager's nickname.
- On eligible final awards, the server checks the result against the winning entry and the manager's current sharing preference. A team name alone can match several managers.
- A reopened link or newly generated card can reflect a later preference change. A downloaded image already in someone's chat stays as sent.

## A useful regression test

Start with a final award in a public league. Give two teams the same name and turn on sharing for only one manager. Share the award from a third account. Check the link, change the winner's preference, then open the same link again.

The score should stay fixed. Only the correct winner's permitted nickname should ever appear. A private standings table should never be needed to view the public result.
