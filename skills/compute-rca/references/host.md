# Host

Read when the subject or a mapped layer is a host (VM, bare metal, cloud instance), or you query its CPU, memory, disk, network, processes or logs. Discover its data first ("Discovery" in `queries.md`): a host can report through the infrastructure agent, an OpenTelemetry host collector, or both. Each source measures the whole machine: read one and cross-check with the other, never add them.

## First moves

The value now on what the alert names (per mount, process or interface), then how far it spreads: one process, mount or container is its own cause; everything on the host is the host. A host hosts its containers; a cloud instance is the host entity.

## Reading the numbers

- **CPU:** know the scale before comparing. A host-wide percent is 0–100 over all cores; a per-process percent is often per core (100 = one core). A load average is a raw run queue: divide it by the core count.
- **Memory:** read used memory as a percent of total. Free memory often counts reclaimable cache as free. Swap in use with page-ins rising is pressure.
- **State-split measures** (CPU or memory split by state, common on OpenTelemetry): a percent is the used state over the sum of all states in the same window. A counter split by direction is two quantities: never add them.
- **Disk:** read each mount on its own, not the host total. Leave out read-only package images (snap and similar squashed filesystems), but keep a data mount that turned read-only: that is a finding.
- **Network:** interfaces include bridges, tunnels and loopback; read the primary interface.
- **Processes:** process collection is often off by default. Group per process name and process id, so same-named workers stay apart.

## Health check

When the host is the subject, cover every row in one batch from one source.

| Cover | A finding when |
|---|---|
| CPU busy, I/O wait, steal; load per core | busy near 100%, load per core above 1, I/O wait or steal above baseline |
| Memory and swap | used near total with swap in use; an OOM-killer message in logs |
| Per mount: bytes, inodes, read-only | near full or climbing; a data mount read-only |
| Disk utilisation | near 100% with I/O wait up |
| Network errors and drops on the primary interface | errors above 0, or drops above baseline |
| Per process: CPU, memory, threads, open files | one process holding most of a resource, or climbing steadily |

## Patterns

| Pattern | Discriminator | Conclusion |
|---|---|---|
| Disk filling | slope per mount and time to full, then inodes, then writers | a writer is a lead only when its write rate matches the mount's growth. Per-directory size is not telemetry. The container runtime's data or log directory filling points to container logs with no size limit (`container.md`) |
| Process crash loop | a rising count of short-lived process ids for one name (host processes have no restart counter) | the process; read its logs for the exit reason |
| Critical process missing | no process rows for that name since a time, while the host still reports | the process stopped; confirm process collection is on for the host |
| Not reporting | the host's last report time | before calling it a failure, check whether autoscaling terminated the instance (`ecs.md`, autoscaling) and whether the host was short-lived |
| One process saturates CPU or memory | it holds most of the resource; host busy follows its curve | that process. Say whether it runs on the host or in a container |
| CPU steal | steal rises while the host's own busy work is flat | the hypervisor or a burstable instance out of credit; operator-side check |
| Network by process | asked which process sends the traffic | neither the infrastructure agent nor host collectors measure network bytes per process. Say so, name the busy interface, and offer the process with the most CPU as a lead, not a finding |
| Connection tracking full | the host reports connection-tracking table usage near its maximum | new connections drop for every container on the host |

## Logs

Logs hold only what the host forwards: no rows means unobservable, not clean. Scope by the host's GUID (see "Log searches" in `queries.md`) and look for kernel and OS failure messages: the OOM killer, no space left, read-only filesystem, I/O errors, too many open files, kernel panic, segmentation faults. `analyze_entity_logs` summarises error patterns for the host.
