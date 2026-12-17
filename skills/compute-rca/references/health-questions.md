# Health questions

Read for a question with no alert and no "why": what exists, whether it is up or reporting, a value, a ranking, a trend, "is X healthy", or which data exists. Discover the data paths first ("Discovery" in `queries.md`), then answer from the path that has rows.

## Answer rules

- Name the measure, scope, window, unit and grain (container, task, service or host). For a ranking, say how many members exist in total.
- "Healthy" needs the layer's health-check rows all in range: list the signals checked and the ones not measured, and do not invent an issue or recommend a change.
- A value the path does not carry: say it is not in the data and which data path would carry it.

## Questions and how to answer them

| Question | What to read | Watch for |
|---|---|---|
| What exists, how many | distinct member identifiers (container, task, host) per group | count identifiers, not samples or names |
| Tell me about X | latest image, state, status, host and first-seen time, one row per member | replicas share a name; first seen inside the window is not "ever" |
| Is it up, did it exit | latest state and exit status per member | some collectors carry no state or exit code |
| Is it still reporting | the latest report time per member | an exited container may keep reporting rows with no measures |
| CPU or memory now, top N | per-member peak or average with its limit | rank with `max()` or `average()`, never `latest()`; state the unit |
| Near its limit | peak usage over the limit, per member | an empty limit means no limit; check both units |
| Throttled | throttled periods or time as a rate, and as a share of periods | unit of throttled time |
| Restarted or replaced | Docker: the restart counter's increase per member; ECS: distinct task and container identifiers, or running dipping while desired holds | ECS restart counters stay at 0 |
| Running vs desired tasks | Container Insights running, desired and pending counts per service | without Container Insights there is no desired count: say so |
| Network or disk I/O per container | the container's network and block I/O counters as rates | pick one level (device or partition) |
| Which process inside a container | the host's process data filtered by the container identifier | needs process collection on |
| Containers on a host; hosts running containers | distinct container identifiers per host; distinct hosts with containers | |
| Fargate vs EC2 | distinct members per launch type, at the grain asked | spellings and case of launch type differ across paths |
| Which clusters have Container Insights | clusters seen in the Container Insights namespace against the plain ECS namespace | filter by namespace, not metric-name prefix |
| Which data exists | the event types, attributes and metrics from discovery | several paths can coexist |
| A trend or comparison | the same query with `TIMESERIES` or `COMPARE WITH` | say the bucket size; a wide window averages spikes away |

For a host, use the health-check table in `host.md`.

## Alert condition requests

When asked for an alert query, give the NRQL only, one per data path in use, and explain the difference: a share of the container's limit, a rate of CPU time, or a service-grain used-over-reserved ratio. Prefer a used-over-reserved ratio to a per-task absolute value on autoscaled services. The skill does not create the condition.
