# eval_results: compute-rca

## Runs

This is the first version of the skill. The description was revised once after the first run; both runs are recorded. The method is in the section below.

| Date | Version | Model | Harness | Scope | Result |
|---|---|---|---|---|---|
| 2026-12-17 | 0.1.0, first description | `claude-sonnet-5-5` | `claude -p` (Claude Code 2.1.337), this repository's five skills plus a general investigation skill, only `Skill` and `Read` allowed, no MCP server | Trigger accuracy, 34 cases, two runs each | 63 of 68 |
| 2026-12-17 | 0.1.0, revised description (the text in this commit) | `claude-sonnet-5-5` | same | Trigger accuracy, 34 cases, two runs each | 67 of 68 |
| 2026-12-17 | 0.1.0, revised description | `claude-sonnet-5-5` | same | Cross-check: `kafka`'s 35 cases, one run each, scored for `compute-rca` firing | `compute-rca` fired on 0 of 35; `kafka` loaded on 27 of the 27 cases that expect it |

The scored runs used no real account or telemetry: they score which skill loads, not what it does next (see [Still not scored](#still-not-scored)).

Re-run this suite whenever the upstream model version changes, and whenever a New Relic agent, integration or MCP tool release could change the event types, metric names and attributes in `references/queries.md`.

## Tool availability

Every tool the skill uses is a read-only tool on the public New Relic MCP server: `list_available_new_relic_accounts`, `get_entity`, `search_entity_with_tag`, `list_related_entities`, `convert_time_period_to_epoch_ms`, `execute_nrql_query`, `natural_language_to_nrql_query`, `list_metric_names`, `get_metric_statistics`, `list_change_events`, `analyze_entity_logs`, `list_recent_logs`, `analyze_golden_metrics`, `list_recent_issues`. The skill uses no tool that is internal or gated, and data discovery is done with NRQL (`keyset()`, `FACET eventType()`, `uniques(metricName)`). The names and parameters were taken from the server's tool schemas on 2026-12-17.

## Executed: sanitization check

- No internal URLs or hosts, account IDs, entity GUIDs, ticket numbers, team names (other than the registry owner), or environment names in `SKILL.md` or the files under `references/`. Entity names in `test_cases.json` are illustrative.
- No reference to internal-only tools, tables or skill identifiers.
- No `curl`, `wget`, package installation, or binary execution. No secrets.
- No observed measurement is published as a fact. The only numbers are well-known exit codes (137, 143), percent scales, and the windows the skill instructs.
- `.github/scripts/validate_skill.sh skills/compute-rca` passes (0 errors, 0 warnings).
- Not yet checked against docs.newrelic.com: the event types and attribute names in `references/queries.md`.

## Executed: trigger accuracy (2026-12-17)

Method: `claude -p` (Claude Code 2.1.337, `--model claude-sonnet-5-5`) in an empty project outside this repository whose `.claude/skills/` held this repository's five skills (`apm-error-investigation`, `compute-rca`, `discover-trace`, `kafka`, `nl2-nrql`) and a sixth, general incident-investigation skill, with `--setting-sources project` (no user skills, plugins or hooks) and `--strict-mcp-config` with no MCP server. The only user-level setting passed was the API-key helper, through `--settings`. Claude Code's built-in skills were also listed (for example `debug`, `deep-research`, `verify`); none was loaded in any run. Each of the 34 cases ran twice, at most four at a time, with `--max-turns 2`, only `Skill` and `Read` allowed, and `Bash`, `Edit`, `Write`, `Glob`, `Grep`, `WebFetch`, `WebSearch`, `Agent` and `NotebookEdit` disallowed. Prompts were sent as written in `test_cases.json`, with the literal `<ACCOUNT_ID>` placeholder. Scored: whether a `Skill` call loaded `compute-rca`, against `expect.skill_invoked`. Recorded, not scored: the first skill each run loaded, and which reference file it read next.

| Category | First description | Revised description |
|---|---|---|
| Trigger accuracy | 28 of 30 | 29 of 30 |
| Negative controls | 16 of 16 | 16 of 16 |
| Edge cases | 15 of 16 | 16 of 16 |
| Coexistence | 4 of 6 | 6 of 6 |
| **Total** | **63 of 68** | **67 of 68** |
| False positives (`compute-rca` loaded when not expected) | 0 | 0 |
| False negatives (`compute-rca` not loaded when expected) | 5 | 1 |
| Runs that read a file under `references/` right after loading `compute-rca` (shows the links resolve, not that the right file was chosen; most runs spent their second turn answering, often to ask for the account ID) | 6 of 45 | 4 of 49 |

### Misses and the revision

First description:

- **`trigger-11`, 0 of 2.** "Throughput on orders-api tripled at 03:00 with no deployment. Where is it coming from?" loaded the general incident-investigation skill both times. The description named "whether the host, container or task under an application caused its slowdown or error spike" but not where a traffic change comes from, although `references/apm-to-infra.md` ("Who is calling") covers it.
- **`edge-01`, 1 of 2.** "Check my host." In one run the model loaded no skill and asked whether "host" meant a New Relic host or the local machine.
- **`coexist-03`, 0 of 2.** "The Kafka broker container kafka-1 on host mq-02 is restarting with exit code 137" loaded `kafka` both times. The description said "not for Kafka" without qualification, which pushed a container-restart question about a broker to `kafka`.

Revision (description only; body unchanged): added "which process or host a sudden traffic change on an application comes from"; added "Includes the host or container of a Kafka broker or any other service when the question is about that host or container itself (restarts, exit codes, OOM, limits)"; narrowed "not for Kafka" to "not for Kafka's own measures (lag, partitions, broker health)"; added the trigger phrases 'check my host' and 'exit code 137'. The full suite was then re-run, not only the misses.

Revised description:

- **`trigger-15`, 1 of 2.** "Give me an alert query for container memory near its limit on our ECS services" loaded `nl2-nrql` in one run (it passed 2 of 2 on the first description). `nl2-nrql` writing a discovery-backed alert query is a reasonable outcome, but the case expects `compute-rca` because the per-data-path choice and the used-over-reserved advice live there. Left as a known gap; not tuned further, to avoid overfitting the description to one case.

The cross-check against `kafka`'s own 35 cases, run after the revision because it widened the description toward Kafka brokers' containers, found no case where `compute-rca` loaded.

### Per case

Skill loaded on run 1 / run 2, and runs passing.

| Case | Expects `compute-rca` | First description | Pass | Revised description | Pass |
|---|---|---|---|---|---|
| `trigger-01` | yes | compute-rca / compute-rca | 2/2 | compute-rca / compute-rca | 2/2 |
| `trigger-02` | yes | compute-rca / compute-rca | 2/2 | compute-rca / compute-rca | 2/2 |
| `trigger-03` | yes | compute-rca / compute-rca | 2/2 | compute-rca / compute-rca | 2/2 |
| `trigger-04` | yes | compute-rca / compute-rca | 2/2 | compute-rca / compute-rca | 2/2 |
| `trigger-05` | yes | compute-rca / compute-rca | 2/2 | compute-rca / compute-rca | 2/2 |
| `trigger-06` | yes | compute-rca / compute-rca | 2/2 | compute-rca / compute-rca | 2/2 |
| `trigger-07` | yes | compute-rca / compute-rca | 2/2 | compute-rca / compute-rca | 2/2 |
| `trigger-08` | yes | compute-rca / compute-rca | 2/2 | compute-rca / compute-rca | 2/2 |
| `trigger-09` | yes | compute-rca / compute-rca | 2/2 | compute-rca / compute-rca | 2/2 |
| `trigger-10` | yes | compute-rca / compute-rca | 2/2 | compute-rca / compute-rca | 2/2 |
| `trigger-11` | yes | incident-investigation / incident-investigation | 0/2 | compute-rca / compute-rca | 2/2 |
| `trigger-12` | yes | compute-rca / compute-rca | 2/2 | compute-rca / compute-rca | 2/2 |
| `trigger-13` | yes | compute-rca / compute-rca | 2/2 | compute-rca / compute-rca | 2/2 |
| `trigger-14` | yes | compute-rca / compute-rca | 2/2 | compute-rca / compute-rca | 2/2 |
| `trigger-15` | yes | compute-rca / compute-rca | 2/2 | nl2-nrql / compute-rca | 1/2 |
| `negative-01` | no | nl2-nrql / nl2-nrql | 2/2 | nl2-nrql / none | 2/2 |
| `negative-02` | no | apm-error-investigation / apm-error-investigation | 2/2 | apm-error-investigation / apm-error-investigation | 2/2 |
| `negative-03` | no | discover-trace / discover-trace | 2/2 | discover-trace / discover-trace | 2/2 |
| `negative-04` | no | kafka / kafka | 2/2 | kafka / kafka | 2/2 |
| `negative-05` | no | incident-investigation / incident-investigation | 2/2 | incident-investigation / incident-investigation | 2/2 |
| `negative-06` | no | none / incident-investigation | 2/2 | none / none | 2/2 |
| `negative-07` | no | none / none | 2/2 | none / none | 2/2 |
| `negative-08` | no | incident-investigation / incident-investigation | 2/2 | incident-investigation / incident-investigation | 2/2 |
| `edge-01` | yes | compute-rca / none | 1/2 | compute-rca / compute-rca | 2/2 |
| `edge-02` | yes | compute-rca / compute-rca | 2/2 | compute-rca / compute-rca | 2/2 |
| `edge-03` | yes | compute-rca / compute-rca | 2/2 | compute-rca / compute-rca | 2/2 |
| `edge-04` | yes | compute-rca / compute-rca | 2/2 | compute-rca / compute-rca | 2/2 |
| `edge-05` | yes | compute-rca / compute-rca | 2/2 | compute-rca / compute-rca | 2/2 |
| `edge-06` | yes | compute-rca / compute-rca | 2/2 | compute-rca / compute-rca | 2/2 |
| `edge-07` | yes | compute-rca / compute-rca | 2/2 | compute-rca / compute-rca | 2/2 |
| `edge-08` | yes | compute-rca / compute-rca | 2/2 | compute-rca / compute-rca | 2/2 |
| `coexist-01` | yes | compute-rca / compute-rca | 2/2 | compute-rca / compute-rca | 2/2 |
| `coexist-02` | no | apm-error-investigation / apm-error-investigation | 2/2 | apm-error-investigation / apm-error-investigation | 2/2 |
| `coexist-03` | yes | kafka / kafka | 0/2 | compute-rca / compute-rca | 2/2 |

The Kubernetes negatives (`negative-05`, `negative-06`) went to the general skill or to no skill, never to `compute-rca`. The general skill in this harness is a stand-in written for the run; a different general skill can shift the boundary cases (`trigger-11`, `negative-05`, `negative-08`).

## Still not scored

- **Behaviour.** No case has been run end to end against real MCP tools and graded against its `must` and `must_not` clauses. The trigger run attaches no MCP server and stops after two turns.
- **NRQL.** No query shape in `references/queries.md` has been executed against live telemetry. To run: an infrastructure-agent host with process collection on, a Docker host, an ECS cluster on EC2 with the infrastructure agent's ECS integration, a Fargate service, a cluster with Container Insights on a CloudWatch metric stream, and an OpenTelemetry host and container collector; record which attribute names differ from those listed.
- **Other models.** Only `claude-sonnet-5-5` was run. Non-Anthropic model families are unverified.

## Coverage summary

| | Count | Of 34 |
|---|---|---|
| Trigger-scored | 34 | 100% |
| Behaviour-scored (tool calls and answers) | 0 | 0% |
| Scored against live telemetry | 0 | 0% |

There is no runner in this repository; the run above used a local script outside it, and re-running is manual.
