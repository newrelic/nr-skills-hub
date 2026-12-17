# eval_results: compute-rca

## Runs

This is the first version of the skill. **No run has been recorded yet.** The table is filled in when the runs below are executed; until then the skill's status in `REGISTRY.md` is "last tested: pending".

| Date | Version | Model | Harness | Scope | Result |
|---|---|---|---|---|---|
| pending | 0.1.0 | pending | pending | Trigger accuracy, 34 cases, two runs each | pending |

Re-run this suite whenever the upstream model version changes, and whenever a New Relic agent, integration or MCP tool release could change the event types, metric names and attributes in `references/queries.md`.

## Tool availability

Every tool the skill uses is a read-only tool on the public New Relic MCP server: `list_available_new_relic_accounts`, `get_entity`, `search_entity_with_tag`, `list_related_entities`, `convert_time_period_to_epoch_ms`, `execute_nrql_query`, `natural_language_to_nrql_query`, `list_metric_names`, `get_metric_statistics`, `list_change_events`, `analyze_entity_logs`, `list_recent_logs`, `analyze_golden_metrics`, `list_recent_issues`. The skill uses no tool that is internal or gated, and data discovery is done with NRQL (`keyset()`, `FACET eventType()`, `uniques(metricName)`). To confirm before the first run: each tool name against the server's current tool list.

## Executed: sanitization check

- No internal URLs or hosts, account IDs, entity GUIDs, ticket numbers, team names (other than the registry owner), or environment names in `SKILL.md` or the files under `references/`. Entity names in `test_cases.json` are illustrative.
- No reference to internal-only tools, tables or skill identifiers.
- No `curl`, `wget`, package installation, or binary execution. No secrets.
- No observed measurement is published as a fact. The only numbers are well-known exit codes (137, 143), percent scales, and the windows the skill instructs.
- `.github/scripts/validate_skill.sh skills/compute-rca` passes locally (0 errors, 0 warnings).
- Not yet checked against docs.newrelic.com: the event types and attribute names in `references/queries.md`.

## To run: trigger accuracy

Method, the same as `../../kafka/evals/eval_results.md`: `claude -p` in an empty project whose `.claude/skills/` holds this repository's skills (`apm-error-investigation`, `compute-rca`, `discover-trace`, `kafka`, `nl2-nrql`) and a general investigation skill, and no user plugins (`--setting-sources project`). Run each of the 34 cases twice, stop after two turns, allow only `Skill` and `Read`, attach no MCP server. Score whether `Skill` loaded `compute-rca` against `expect.skill_invoked`. Record, unscored, the first skill each run loaded and which reference file it read next.

Record per category: trigger (15), negative controls (8), edge cases (8), coexistence (3). The live risks are the coexistence cases against `kafka` (a broker's container), `nl2-nrql` (NRQL for a container measure) and `apm-error-investigation` (an application error on a host), and the Kubernetes negatives.

## To run: live execution

Not scored, and needed before the NRQL can be called checked:

- Each query shape in `references/queries.md` once against live telemetry: an infrastructure-agent host with process collection on, a Docker host, an ECS cluster on EC2 with the infrastructure agent's ECS integration, a Fargate service, a cluster with Container Insights on a CloudWatch metric stream, and an OpenTelemetry host and container collector. Record which attribute names differ from those listed.
- At least one case per reference end to end against real tools (`trigger-01`, `trigger-04`, `trigger-08`, `trigger-10`, `trigger-12`), graded against its `must` and `must_not` clauses.

## Coverage summary

| | Count | Of 34 |
|---|---|---|
| Trigger-scored | 0 | 0% |
| Behaviour-scored (tool calls and answers) | 0 | 0% |
| Scored against live telemetry | 0 | 0% |

There is no runner yet; running this suite is manual.
