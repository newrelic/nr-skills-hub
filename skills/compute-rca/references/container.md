# Container

Read when the subject or a mapped layer is a container outside Kubernetes (Docker on a host, or a container in an ECS task), or you query a container's CPU, limits, throttling, memory, restarts, I/O, network or logs. Pods and their containers are out of scope. Discover the container's data first ("Discovery" in `queries.md`): the infrastructure agent's Docker and ECS integrations and OpenTelemetry container collectors name, scale and split the same measures differently.

## First moves

Its state now: running or exited and the exit code, restarts, and memory peak and CPU against their limits. Then how far it spreads: its siblings (same image or service) and its host. One container is its own limit or process; every sibling is the workload or its load; everything on the host is the host (`host.md`).

## Reading the numbers

- **Identity:** the long container identifier. Names and images are shared by replicas: never rank or count by them. A recreated container gets a new identifier and its restart count starts again, so count identifiers per name to see replacements.
- **CPU:** find out whether the measure is cores in use, a share of the limit, or a share of the host, and whether a CPU limit is reported at all. When no limit is reported, the "limit" a source shows may be the host's core count: say "CPU limit not reported" and judge by throttling.
- **Throttling:** read throttled periods or time as a rate over the window, and as a share of all periods when both are reported. Check the unit of throttled time; sources differ.
- **Memory:** use the peak, from a measure that excludes page cache. Limit fields are often empty when no limit is set, which is common: check before assuming a limit. Without a limit, some sources report the host's memory as the "limit".
- **Threads and processes:** compare the count with its limit when both are reported.
- **Exit codes:** 137 is SIGKILL (the OOM killer or a forced kill), 143 SIGTERM, 0 a clean exit. Sources do not flag OOM themselves: claim OOM only when memory reached its limit just before the exit.

## Health check

Cover every row in one batch, for the container and its siblings.

| Cover | A finding when |
|---|---|
| CPU against the limit; throttling | throttling rising, cores at the limit, or a limit that dropped |
| Memory against its limit | the peak near the limit, then an exit or a new identifier |
| State, restarts, exit code | restarts increasing in the window, not running, a non-zero exit, a new identifier for the same name |
| Threads or processes against their limit | climbing toward the limit |
| Network drops and errors; block I/O | drops or errors above baseline; I/O high on a neighbour |
| The host | saturated while the container is under its limits: read `host.md` |

## Patterns

| Pattern | Discriminator | Conclusion |
|---|---|---|
| OOM-kill loop | memory climbs to its limit, then a SIGKILL exit or a new identifier | its own limit; host and siblings unaffected |
| No limits, host overcommitted | no container reports a memory limit; host memory rises with the sum of container usage | missing limits; the killed container may be the victim, so name the one whose usage grew |
| CPU throttling | throttling on one container while the host is not saturated | that container's CPU limit. If it is a shared sidecar (security scanner, log shipper, monitoring agent) throttled on many hosts at once, it is the sidecar, not the app: check for a new image at the onset |
| Thread or process limit | count at its limit; failures to create threads in logs | the limit; then what spawns them (a leak or unreaped processes) |
| Noisy neighbour | the alerting container is normal while another container on the same host is the top consumer | the neighbour; the alerting container is the victim |
| Network drops | container or host drop counters rise with app timeouts or retries | network; confirm the app impact before concluding |
| Container logs fill disk | the runtime's data or log directory on the host fills; one container's log volume dominates | a log driver with no size limit |
| Memory over 100% with no OOM | the ratio uses a soft reservation or includes cache | use usage without cache over the hard limit; OOM happens only at the hard limit |
| Runtime heap capped, container still near limit | container memory is heap plus non-heap and native memory | watch container usage against its limit, not the heap |

## Logs and gaps

- Container logs often carry no container GUID: search the host's logs filtered by the container's name or identifier (discover which attributes the log rows have).
- Processes inside a container appear in the host's process data with the container identifier only when process collection is on.
- Collectors differ in coverage: state, exit code, restarts and throttling may be absent on some. Every measure at 0 means the stats were not read: unobservable, not idle.
