# Application to infrastructure

Read when an application alert (throughput, error rate, response time, Apdex), or "is it the infrastructure under my app", needs to know whether the host, container or ECS task under the service caused it. The alert's condition, threshold and open time set the window. Three batches: find the compute, read it, decide. Root-causing the application's own exceptions belongs to a dedicated APM error skill: hand off when the compute layer is cleared and the errors are in the app's code path.

## Batch 1: find the compute it runs on

Send together:
- `list_related_entities` for the app: host, container, task and service neighbours.
- `analyze_golden_metrics` for the app over the window, and `list_change_events` for it (deployments near the onset).
- "From an application to its compute" in `queries.md`: which attributes on the app's own transactions or spans carry the host, container and task identifiers, then their distinct values in the window, with throughput and duration per instance, so you can see which instances degraded.
- If the alert is on throughput or error rate, also the request sources ("Who is calling").

A relationship edge or a shared identifier (host name, container identifier, task identifier) is the link. With neither, say "the compute layer is not linked to this service in the data" and continue with the application. Never pair an app with a container or task by a similar name: many collector-instrumented apps have no edge to their task, so the task identifier on the app's own data is often the only link.

## Batch 2: read the compute layer at the onset

Read the layer's reference (`host.md`, `container.md` or `ecs.md`) and run its health check, scoped to the identifiers from batch 1, for the alert window. Look for:
- saturation: CPU, I/O wait or steal, memory and swap, a full disk or inodes;
- a limit reached: memory at its limit, CPU throttling, a CPU limit that dropped, threads or processes at their limit, task memory at its reservation;
- members leaving: restarts or a new container identifier, task replacements, a host not reporting, a scale-in;
- network drops or errors on the host or container interface.

## Decide the layer

| Pattern | Conclusion |
|---|---|
| A compute breach, restart or replacement starts at or before the app's onset, on the instances that carry the bad transactions | Compute is the cause; the app is the victim |
| Every instance of the app degrades and the compute stays flat | Not compute: the app, a dependency or a deployment |
| One instance degrades and its siblings do not | That instance's host or container |
| Latency rises with throughput and CPU rises with both | The load is the trigger; name the caller and whether a limit capped it |
| Throughput or errors change with no deployment and no compute change | The traffic changed; name the caller |
| Errors are client-side or input errors (4xx responses, validation or bad-argument exceptions) | A caller sends bad requests; name the caller |
| Response time rises with CPU at the container's limit or throttling rising | The CPU limit is the cause; check whether the limit changed |

App code is the cause only when the errors are in the app's own code path, and the traffic, the callers and the compute have all been cleared.

## Who is calling

- Upstream entities from `list_related_entities`, and the parent service of the slow or failing spans.
- The request-source attributes on the app's own transactions or spans (user agent, client address, host header, path; discover which exist), counted per source over the window in 5-minute buckets, so a source that starts at the onset stands out.
- Judge every source by its rate, not by its path or name: health checks call the app at a steady rate all the time, so a source whose rate is flat across the window is background, and a source whose rate changes at the onset is the trigger, whatever endpoint it calls.
- A command-line or script HTTP client (not a browser, and not another instrumented service) whose rate jumps at the onset usually means a process on the same host or task. In batch 2, find it in the host's process data: the process name, its user, its first-seen time, and whether it carries a container identifier. Process collection may be off; say so when the host has no process data.
- Inside or outside the container: a process row that carries a container identifier runs inside that container; one with none runs on the host itself, outside every container. Say which, because the owner differs (the app team for its own container, the host owner for a host process).

Report the caller (entity, or process with its user and whether it runs on the host or in a container), what it sent, and when it started.
