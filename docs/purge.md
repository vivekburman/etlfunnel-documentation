# Purge

ETLFunnel clears out what it no longer needs to keep: disk space used by old runs, and database records nobody can act on anymore. Several independent purge jobs run in the background, each with its own target and its own retention. Some are fixed; two are configurable per workspace.

## Runs: Settled and Stalled

From the **Admin portal**, the super user opens **Retention** and sets purge rules for the workspaces they tick. The same two settings are saved to every ticked workspace, and the list shows each workspace's current disk usage so you can see where space is going before you act.

**Purge Runs** targets **settled** runs — finished, successful or failed, nothing still active:

- **None** — nothing is purged.
- **Periodically** — every settled run older than a number of days you set is purged on the next scheduled pass.
- **One Time** — purges once, immediately when you save: either **All** settled runs, or only those that ended within a **date range** you pick. Saving asks you to confirm first — *"The runs it removes cannot be restored."*

**Stalled Runs** targets **zombies** — runs that never settled but have gone quiet: every one of their active workers has stopped reporting alive for as long as the setting allows. It only offers **None** or **Periodically** (no One Time), since a stalled run is a thing to continually watch for, not a one-off cleanup. A zombie is first marked aborted, so its record is consistent, then purged exactly like a settled run.

Either section, once its mode isn't None, can also tick **"Also trim logs of runs still in progress"**: this doesn't purge a run, it just trims the closed log and folded metric files of runs that are still active, on the same age and the same schedule as Purge Runs (in hours instead of days). For a One Time purge it takes its own, separate "older than" day count, since there's no periodic age to borrow. A 24-hour cooling-off period applies regardless of what you set: nothing closed less than a day ago is ever trimmed.

A purge of a run — settled or zombie — removes it completely: every worker's folder on disk (its code, checkpoints, markers and logs), and the run's database record. Deleting that record cascades to its workers, job claims, metric generations and rollups, alert state, events and notifications, so nothing of the run is left anywhere. A run that can't have all its folders removed is left whole, record included, so the next pass tries it again — it never ends up as a half-deleted record. An active run is never touched by either purge, whatever the settings say.

## Change sets, trash and history

These are not configurable — they run the same way for every workspace, on fixed retentions:

- An **abandoned** change set is removed 90 days after it was abandoned.
- An **idle** change set — open, or changes-requested, with no edit in over a year — is removed, since a draft has a maximum life of a year. A set waiting in review is never touched by this; it waits for its reviewers no matter how old it gets.
- A **merged** change set is removed a year after it merged, along with its delete records.
- **Entity history** — the versions a merge replaced — is removed a year after that merge.
- An entity in **[Trash](./drafts-and-change-sets)** is removed 90 days after it was deleted, the same window a restore stays available for.

## Schedule

| Job | Runs | What it does |
| --- | --- | --- |
| Free up disk space | every 20 hours | Purges settled runs for every workspace with a Periodic Purge Runs setting |
| Purge change sets | every 24 hours | Removes abandoned, idle, merged and history change-set rows past their retention |
| Purge trash | every 24 hours | Removes trashed entities older than 90 days |
| Purge never-settling logs | every 20 hours | Trims closed logs of still-active runs, for every workspace with the trim enabled and Purge Runs set to Periodic |
| Purge stalled runs (zombies) | every 20 hours | Purges zombie runs for every workspace with a Periodic Stalled Runs setting |

A **One Time** purge (Purge Runs or its log trim) ignores this schedule entirely — it runs once, as soon as you save it in Retention, not on the next scheduled pass.
