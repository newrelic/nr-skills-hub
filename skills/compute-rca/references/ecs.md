# ECS

Read for an Amazon ECS cluster, service, task or task container, on EC2 or Fargate. For a container's own measures also read `container.md`.

## Which data paths exist

Up to four data paths can report one cluster, and absence on one is not absence. Discover all of them in one batch ("Discovery" and "Container and ECS starting points" in `queries.md`, scoped to the cluster):

| Data path | Gives | Does not give |
|---|---|---|
| Infrastructure agent with the ECS integration | per container CPU, memory, limits, state and exit code; host measures on EC2 | desired or pending task counts, reservations |
| OpenTelemetry ECS container metrics | per container and task CPU and memory, known status | desired counts, CPU reservation, a service entity, an instance host name |
| CloudWatch Container Insights (metric stream) | per service running, desired and pending task counts; CPU and memory used against reserved | a per container list or image, on the standard tier |
| CloudWatch ECS namespace only | per service CPU and memory utilisation, a running task count | desired, pending, reservations |

Name the paths that are missing in the answer, and what that leaves unanswerable. Tell Container Insights apart from the plain ECS namespace by the metric namespace, not by a metric-name prefix: both arrive on the same stream.

## Traps

- **Cluster names:** some sources store the full cluster ARN, others the short name. Match the exact name or the ARN ending in `/<name>`, never a bare suffix, which also matches longer names.
- **Summary-type metrics** (common on metric streams): `latest()` returns null on them; use `max()`, `min()`, `sum()` or `average()`. When one reading subtracts two summary metrics, use a short window or a time series, because their maxima can fall at different times.
- **Units:** utilised and reserved values on one path may be MiB while usage and limit on another are bytes. Check the unit of both sides before dividing.
- **Spelling:** status and launch-type values can differ in spelling and case across paths and grains: take the values discovery returns, and read every variant.
- **Restarts:** restart counters stay at 0 on ECS, because ECS replaces the task. Count task and container identifiers instead, or a running count that dips while desired holds.
- **Fargate** has no instance, no host process or host disk data: say "no instance" rather than naming a host, and treat missing disk data as unmeasured, not healthy.
- **No stop reason:** no data path carries a task stop reason, an OOM signal or the scaling policy's settings. Infer OOM from memory reaching the reservation just before a task died, say "consistent with", and list the stopped-task reason in the AWS console as an operator-side check.
- **Desired against running** exists only with Container Insights. A running count from the plain namespace lags on a decrease.

## Patterns

| Pattern | Discriminator | Conclusion |
|---|---|---|
| Task memory reservation too low | used over reserved memory near 1 per task-definition family, then running dips while desired holds; no deployment in flight, no instance terminating | task-definition memory below the working set: a task-definition revision, not more capacity |
| Instance terminated by autoscaling | the auto scaling group's desired capacity stepped down together with in-service instances | deliberate scale-in; a host-not-reporting alert is expected. Desired unchanged with in-service down is a real instance failure |
| Scale-in concentrates load | the running task count stepped down at the onset; per-task utilisation times running count is flat | an alerting artefact; suggest a used-over-reserved ratio or an aggregate condition |
| Cold start during scale-out | desired rising and pending above 0 at the onset; latency recovers while throughput stays high | warming tasks; it resolves. If latency tracks throughput, the load is the story |
| Tasks pending while capacity boots | capacity-provider reservation above 100% and the group has pending instances | waiting for instances, normally minutes. Reservation near 100% with no pending instances means placement is failing (network interfaces, subnets, instance type) |
| Flapping scaling | desired count oscillates over a long window | one mistuned scaling policy, not many incidents; the policy is not visible in the data |
| Deployment replacing tasks | `list_change_events` or a new task-definition revision at the onset; old and new identifiers overlap | the deployment; compare the new revision's memory and CPU against the old |
| Container at its limit inside a task | `container.md` patterns | the container's limit; on Fargate the task memory is shared by every container in it, including sidecars |

## From an app to its task

Use relationships first (`list_related_entities`: a task contains its containers; a container hosts the app). Without an edge, use the container or task identifier on the app's own data (`apm-to-infra.md`). A service entity with no task data means only service-grain answers are possible.
