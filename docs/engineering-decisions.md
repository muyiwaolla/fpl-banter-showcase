[FPL Banter](../README.md) / Engineering decisions

# Decisions that changed the product

## Using local state for standings

A goal gives everyone a reason to refresh at once. With a [shared matchday refresh](live-scoring.md), more readers increase demand on our service without multiplying requests for the same player scores. The cost is a delay between FPL updating and a new snapshot reaching the browser.

A team lookup or explicit membership check has a different purpose. Those actions can consult FPL when the app needs information it lacks.

## Keeping the season in the data model

A manager keeps their account across seasons. Their FPL entry, league roster and results can change. The gameweek number alone cannot identify a result. I include the season when preparing picks and comparing [rivalry history](rivalries.md), and scope the tracked opponent to a particular league and season.

## Recovering from a misleading success

A worker once finished processing every manager it knew about. The league was still missing teams because the starting list came from app memberships. The [fix](reliability.md) began with the official roster and extended to the read path so the newly finalised result would actually reach the screen.

## Keeping authentication on the right origin

A hard-coded API hostname caused cross-origin login failures when people visited the other version of the site address. I centralised browser request handling and used same-origin API requests in production. Local development can still point at a separate backend.

## Testing analytics

I needed to exercise sign-up, league discovery and sharing without my own test sessions inflating visitor reports. The design answers three questions before sending an event.

1. **Has the visitor opted in?** Without analytics consent, collection stays off.
2. **Is this a production visitor session?** Local and staging builds, admin pages, signed-in admins and designated test accounts are excluded. A restored session waits for its account check.
3. **Is this browser being used for testing?** A reversible browser preference covers signed-out testing too. When consent is present, a local preview shows event names and route templates.

An unmarked signed-out browser looks like an ordinary visitor. The preference needs to be set separately in each browser profile. Changing it leaves historical data and account registration totals intact.

I checked both directions in an isolated browser. With exclusion enabled, a consented visit produced a local preview. After reversal, the browser requested the analytics tag again. The test intercepted that request before it reached Google. This checks browser behaviour without making a claim about downstream reports.

## Releasing a change

I use local tests and fictional league fixtures, exercise critical journeys in a browser, then check the candidate on staging. Before a production change I verify the release files and recovery materials. Afterwards I check the deployed pages and the behaviour that changed.

Each check answers a different question. A matching file digest establishes which build is running. A browser test shows what a visitor can do. Restoring a backup into an isolated environment would establish whether the stored data can be recovered.
