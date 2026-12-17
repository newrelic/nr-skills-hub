# Compute queries

NRQL for `SKILL.md`. Placeholders: `<event type>` is an event type or `Metric`, `<field>` an attribute or metric name, `<member>` the attribute that identifies one host, container, task or process, `<group>` what you report by, `<scope>` the entity filter, `<guid>` an entity GUID. Every query is read-only.

Contents: Discovery · Rules that fail silently · Shapes · Infrastructure agent starting points · Container and ECS starting points · From an application to its compute · Log searches. Read Discovery and Rules for every question, then the sections it needs.

Event types and attribute names below are the ones the New Relic infrastructure agent and its Docker and ECS integrations usually report. Agent versions, OpenTelemetry collectors and CloudWatch metric streams name, scale and split the same measures differently. Treat every name here as a candidate to confirm with `keyset()` or `list_metric_names`, not as a fact about this account.

## Discovery

Run these before the first measurement, in one batch.

```nrql
-- Which event types carry the entity (a type with no rows is a missing data path, not a healthy one)
FROM SystemSample, StorageSample, NetworkSample, ProcessSample, ContainerSample, Metric, Log
SELECT count(*) WHERE entityGuid = '<guid>' OR entity.guid = '<guid>' FACET eventType() SINCE 1 hour ago
```
```nrql
-- Which attributes an event type has for this scope
SELECT keyset() FROM <event type> WHERE <scope> SINCE 1 hour ago
```
```nrql
-- Which dimensional metrics exist (or use list_metric_names with entity_guid or name_like)
FROM Metric SELECT uniques(metricName, 500) WHERE entity.guid = '<guid>' SINCE 1 hour ago
FROM Metric SELECT uniques(metricName, 500) WHERE metricName LIKE '<prefix>%' SINCE 1 hour ago
```
```nrql
-- A metric's type, unit and dimensions
SELECT keyset() FROM Metric WHERE metricName = '<metric>' SINCE 1 hour ago
```

- **Which attribute identifies the entity.** Infrastructure agent samples carry `entityGuid`; dimensional metrics carry `entity.guid`; log rows often carry `entity.guids` (a list). Read the one that exists from `keyset()` before filtering: the wrong one returns zero rows and no error.
- **Candidate event types.** Name them from the entity type and its reporting integration. With nothing known, `SHOW EVENT TYPES SINCE 1 day ago` lists every type in the account.
- **Units and kind.** A field whose name says "per second" is already a rate. A cumulative counter only rises: its increase in a window is `max() - min()` per member. A metric's `unit` attribute is often empty; say the unit is unknown unless the name makes it clear.
- **Handing off.** With names in hand, write the query yourself or give `natural_language_to_nrql_query` the entity GUID, the discovered names, the grain and the window. `get_metric_statistics` reads one metric from `Metric` only, never an event type.

## Rules that fail silently

- Rank with `max()` or `average()`. With `latest()`, `sum()`, `uniqueCount()` and most other functions, `FACET <group> LIMIT N` picks groups by how often they appear, not by the value.
- `ORDER BY <aggregate>` after `FACET` and `HAVING` are syntax errors. Filter an inner result with `WHERE` in an outer query.
- In a nested query, give the inner `FACET` `LIMIT MAX`, or only its top 10 groups reach the outer query. The outer query may use only attributes the inner one faceted by or aliased.
- `SINCE`, `UNTIL` and `COMPARE WITH` go once, at the end of the outermost query. A fixed window is `SINCE '<YYYY-MM-DD HH:MM:SS>+0000' UNTIL '<YYYY-MM-DD HH:MM:SS>+0000'`, or epoch milliseconds.
- `FACET <attr>` returns no rows when `<attr>` is null on every row. A number stored as a string reads null in aggregates: wrap it in `numeric()`.
- Aggregates do not nest, except `rate()` and `filter()`. To average a per-member rate, take the rate per member in a subquery.
- Backtick names with a reserved word or a digit-leading segment (`limit`, `from`, `in`, `as`, `by`, `offset`, `1m`).
- Summary-type metrics (common on CloudWatch metric streams) return null for `latest()`: use `max()`, `min()`, `sum()` or `average()`.
- Before dividing two fields, check both units: a ratio near 0 or in the millions usually means bytes against MiB, or cores against percent.
- Count members with `uniqueCount(<member>)`. `count(*)` counts samples.

## Shapes

```nrql
-- One value per group
SELECT average(<field>) FROM <event type> WHERE <scope> FACET <group> SINCE <window> LIMIT MAX
-- Top N members (facet by the member identifier; a label shared by replicas merges them)
SELECT max(<field>) FROM <event type> WHERE <scope> FACET <member> SINCE <window> LIMIT 5
-- How many members
SELECT uniqueCount(<member>) FROM <event type> WHERE <scope> FACET <group> SINCE <window>
-- Combine per-member values: reduce each member first
SELECT sum(v) FROM (SELECT latest(<field>) AS v FROM <event type> WHERE <scope> FACET <group>, <member> LIMIT MAX) FACET <group> SINCE <window>
-- Average of a per-member rate
SELECT average(r) FROM (SELECT rate(sum(<field>), 1 second) AS r FROM <event type> WHERE <scope> FACET <member> LIMIT MAX) SINCE <window>
-- Onset
SELECT max(<field>) FROM <event type> WHERE <scope> FACET <member> SINCE <window> TIMESERIES 1 minute
-- Last report per member
SELECT latest(timestamp) FROM <event type> WHERE <scope> FACET <member> SINCE 1 day ago LIMIT MAX
```

## Infrastructure agent starting points

Confirm each name with `keyset()` first.

```nrql
-- Host CPU, I/O wait, steal, memory, swap and load (load is a run queue: compare it with coreCount)
FROM SystemSample SELECT max(cpuPercent) AS cpu, max(cpuIOWaitPercent) AS iowait, max(cpuStealPercent) AS steal,
  max(memoryUsedPercent) AS mem, max(swapUsedBytes) AS swap_used, max(loadAverageFiveMinute) AS load5, latest(coreCount) AS cores
WHERE entityGuid = '<guid>' SINCE <window> TIMESERIES 5 minutes
```
```nrql
-- Disk per mount: the maximum per mount, never an average across mounts
FROM StorageSample SELECT max(diskUsedPercent) AS used, max(inodesUsedPercent) AS inodes, latest(isReadOnly) AS read_only,
  max(totalUtilizationPercent) AS io_busy
WHERE entityGuid = '<guid>' FACET mountPoint SINCE <window> LIMIT MAX
```
```nrql
-- Network errors and drops per interface (already per-second rates)
FROM NetworkSample SELECT max(receiveErrorsPerSecond) AS rx_err, max(transmitErrorsPerSecond) AS tx_err,
  max(receiveDroppedPerSecond) AS rx_drop, max(transmitDroppedPerSecond) AS tx_drop
WHERE entityGuid = '<guid>' FACET interfaceName SINCE <window> LIMIT MAX
```
```nrql
-- Top processes by CPU (per-process CPU is often per core: 100 = one core). Facet by name and id so same-named workers stay apart.
FROM ProcessSample SELECT max(cpuPercent) AS cpu, max(memoryResidentSizeBytes) AS rss, max(threadCount) AS threads
WHERE entityGuid = '<guid>' FACET processDisplayName, processId SINCE <window> LIMIT 10
```
```nrql
-- Crash loop: distinct process ids for one name over time
FROM ProcessSample SELECT uniqueCount(processId) WHERE entityGuid = '<guid>' AND processDisplayName = '<process>' SINCE <window> TIMESERIES 5 minutes
```

To tell a host process from one inside a container, read the container attributes `keyset()` returns on `ProcessSample` (a container identifier is present only for processes inside a container). Never select `commandLine` into the answer: it can hold secrets. Use it only in a `WHERE` filter when the process name is ambiguous.

OpenTelemetry host collectors report on `Metric` (`system.cpu.utilization`, `system.memory.usage`, `system.filesystem.usage` and similar, split by a `state` attribute, scoped by `host.name` or `entity.guid`). A used percent is the used state over the sum of all states in the same window. Discover the names with `list_metric_names` and `name_like = 'system.'`.

## Container and ECS starting points

```nrql
-- Docker or ECS container: state, restarts, CPU and memory against limits
FROM ContainerSample SELECT latest(state) AS state, latest(exitCode) AS exit_code, max(restartCount) AS restarts,
  max(cpuUsedCoresPercent) AS cpu_of_limit, latest(cpuLimitCores) AS cpu_limit,
  max(memoryUsageBytes) AS mem, latest(memorySizeLimitBytes) AS mem_limit
WHERE <scope> FACET containerId, name SINCE <window> LIMIT MAX
```
```nrql
-- Throttling: discover the throttle attributes for this agent version, then read them as a rate per container
SELECT keyset() FROM ContainerSample WHERE <scope> SINCE 1 hour ago
```
```nrql
-- Replacements: identifiers per name over time (a new identifier for the same name is a recreated container or task)
FROM ContainerSample SELECT uniqueCount(containerId) WHERE <scope> FACET name SINCE <window> TIMESERIES 5 minutes
```

The infrastructure agent's ECS integration adds ECS attributes to `ContainerSample` (cluster, task ARN, task-definition family, launch type); read their exact names from `keyset()`. OpenTelemetry Docker and ECS collectors report on `Metric` (`container.*`, `ecs.task.*` and similar: discover with `name_like`).

```nrql
-- CloudWatch ECS data on a metric stream: which metrics exist, by namespace (Container Insights and the plain ECS namespace share a prefix)
FROM Metric SELECT uniques(metricName, 200) WHERE metricName LIKE 'aws.ecs.%' FACET aws.Namespace SINCE 1 hour ago
```
```nrql
-- Running against desired against pending per service, once the three metric names are discovered
FROM Metric SELECT max(`<running metric>`) AS running, max(`<desired metric>`) AS desired, max(`<pending metric>`) AS pending
WHERE <cluster scope> FACET <service attribute> SINCE <window> TIMESERIES 1 minute
```

## From an application to its compute

```nrql
-- Which host, container and task identifiers the app's own data carries
SELECT keyset() FROM Transaction WHERE entityGuid = '<app guid>' SINCE 1 hour ago
SELECT keyset() FROM Span WHERE entity.guid = '<app guid>' SINCE 1 hour ago
```
```nrql
-- Their distinct values in the window (replace with the attributes keyset() returned)
FROM Transaction SELECT count(*), average(duration) WHERE entityGuid = '<app guid>' FACET <host or container attribute> SINCE <window> LIMIT MAX
```
```nrql
-- Who is calling: request sources per 5 minutes (discover which request attributes exist first)
FROM Transaction SELECT count(*) WHERE entityGuid = '<app guid>' FACET <request source attribute> SINCE <window> TIMESERIES 5 minutes LIMIT 10
```

## Log searches

Scope by the entity's GUID in the attribute the log rows carry (`entity.guids` on most infrastructure-agent rows, `entity.guid` on OpenTelemetry and APM rows). Start with the presence query; if `=` finds nothing, retry once with `LIKE '%<guid>%'`. Container logs often carry the container name or identifier instead of a GUID: filter on that. Zero rows after the retry means no logs reach this scope, not that they are clean.

```nrql
FROM Log SELECT count(*) WHERE entity.guids = '<guid>' OR entity.guid = '<guid>' SINCE <window>
```
```nrql
-- Kernel and OS failure messages
FROM Log SELECT count(*) WHERE (entity.guids = '<guid>' OR entity.guid = '<guid>')
  AND (message LIKE '%Out of memory%' OR message LIKE '%oom-kill%' OR message LIKE '%No space left%' OR message LIKE '%Read-only file system%'
    OR message LIKE '%I/O error%' OR message LIKE '%Too many open files%' OR message LIKE '%segfault%')
FACET substring(message, 0, 60) SINCE <window> LIMIT 20
```
```nrql
-- A short excerpt, never the whole line
FROM Log SELECT substring(message, 0, 200) AS excerpt, timestamp WHERE <log scope> AND message LIKE '%<error text>%' SINCE <window> LIMIT 10
```

Severity is spelled differently by source, and some sources have none: filter on the message text then.
