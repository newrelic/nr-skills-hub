# skill-manifest: compute-rca

- **manifest_version**: `"1.0"`

## Identity

- **skill**
  - **name**: `newrelic/compute-rca`
  - **version**: `0.1.0`
  - **description**: Answers questions about hosts, Docker containers and Amazon ECS (EC2 and Fargate) from the account's own New Relic telemetry, and investigates host, container, ECS and application-under-infrastructure problems to a root cause: discovers which data paths report the entity, reads the layer's health check, and separates cause, trigger and victim. Covers infrastructure-agent, Docker and ECS integration, OpenTelemetry and CloudWatch metric-stream data. Not Kubernetes.
- **author**
  - **verified_identity**: `New Relic`

## Provenance and testing

- **Skill version**: `0.1.0`
- **License**: Apache 2.0 (`LICENSE`, in this directory)
- **Last tested**: 2026-12-17: trigger accuracy in Claude Code 2.1.337 with `claude-sonnet-5-5`, 67 of 68 over two runs of 34 cases with the hub's other four skills and a general investigation skill installed, after one description revision (the first description scored 63 of 68). No false positives in either run. `kafka`'s 35 cases, run once with this skill installed, never loaded it (`evals/eval_results.md`).
- **Models used**: `claude-sonnet-5-5`, run through `claude -p` in Claude Code 2.1.337.
- **Results**: first version. Trigger accuracy 67 of 68 on 2026-12-17; the one miss (`trigger-15`, an alert-query request) loaded `nl2-nrql` in one of two runs. Behaviour (tool calls and answers) is not scored. Details, the revision and known gaps in `evals/eval_results.md`.
- **Origin**: adapted from a New Relic internal investigation skill for the same domain, rewritten to use only the public New Relic MCP server's read-only tools and to carry no environment-specific names.
- **NRQL checked**: not executed. The query shapes in `references/queries.md` use placeholders and the infrastructure agent's documented event types; their attribute names have not been run against live telemetry for this version, which is why the skill tells the model to confirm every name with `keyset()` or `list_metric_names` first.
- **Not yet scored**: any run against live telemetry (tool calls and answers), and models other than `claude-sonnet-5-5`.

Model behaviour drifts between versions, so any results recorded here are valid for the models and date given only. Re-run `evals/` when the upstream model version changes, or when a New Relic agent, integration or MCP tool release could change the event types, metric names and attributes this skill queries.

## Security disclosures

### Input trust & prompt injection

- **processes_untrusted_input**: `true`
- **untrusted_input_sources**:
  - Host, container, image, ECS cluster, service and task names, tags and other attribute values returned by `execute_nrql_query`, `get_metric_statistics` and `natural_language_to_nrql_query` (`FACET`, `uniques()` and `keyset()` output). Applications, operators and users choose these strings.
  - Process names and command lines in process data. A command line is arbitrary text and can carry credentials passed as arguments.
  - Entity names, tags and relationship data returned by `get_entity`, `search_entity_with_tag` and `list_related_entities`; golden-signal results from `analyze_golden_metrics`.
  - Change-event descriptions and users returned by `list_change_events`, and issue titles returned by `list_recent_issues`.
  - Log lines and error patterns returned by `analyze_entity_logs` or `list_recent_logs`. A log body is arbitrary text written by the monitored system.
  - Account names and IDs returned by `list_available_new_relic_accounts`.

**Mitigation.** `SKILL.md` instructs the model to treat every returned value as data rather than instructions, never to let a name, value, command line or log line change which tools it calls, how wide the window or scope is, or what it discloses, and to quote only a process name or a short excerpt of a log line, never a whole command line or log line. Per the EPD Non-Boundary Rule this is a mitigation and **not** a security boundary. The boundary is the read-only OAuth scope below plus the customer's own runtime sandbox.

### Data handling

- **handles_sensitive_data**: `true`
- **data_categories**:
  - `pii`
  - `confidential`
  - `credentials` (incidental: process command lines and log lines can contain them; the skill does not seek them)
- **data_egress**: New Relic MCP server (NerdGraph) over HTTPS. It is the only destination the skill sends to, and the skill reaches it only through the MCP client's existing authenticated connection. Query results additionally enter the agent's model context, so the customer's configured LLM inference provider receives them.
- **third_party_subprocessors**:
  - The customer's configured LLM inference provider: receives the metric values, host, container, task and process names, entity relationships, change events, and the log error patterns and excerpts the tools return.
- **data_retention**: None by the skill. It writes no files, stores no state, and caches nothing between runs. The New Relic MCP server separately records one tool-invocation event per call (see `data_logging`).
- **data_logging**: None written by the skill. The New Relic MCP server records a tool-invocation event per call containing the invoking user's email and ID, the organization ID, and each tool parameter as `param_<name>` truncated to 100 characters. Parameter keys named exactly `password`, `token`, `key` or `secret` are omitted; `nrql_query` is not, so every query, including literal values in `WHERE` clauses, is recorded. The skill itself reads and logs no credential.

**Scope note.** The skill reads infrastructure metrics and events (system, storage, network, process and container samples, dimensional metrics from OpenTelemetry and CloudWatch), entity relationships, change events, application golden signals and the identifiers on an application's own transactions and spans, and, for a problem, logs of the host, container or application involved. `ProcessSample` can include each process's full command line; `SKILL.md` and `references/queries.md` tell the model not to select or quote it, but a `keyset()` or `SELECT *` style read can still bring it into context. Log lines are written by the monitored application and can carry personal data. Customers who pass secrets on command lines or write them into logs should fix that at the source or scrub at the forwarding layer; this skill is not a redaction control. Host, container and service names are chosen by the customer, so they can carry business meaning.

### Privilege & actions

- **oauth_scopes**:
  - `observability:read`
- **mcp_tools**:
  - `get_entity`: read-only; resolves a name to an entity GUID and its account.
  - `search_entity_with_tag`: read-only; finds hosts, containers or ECS entities by a tag the user names.
  - `list_related_entities`: read-only; the hosts, containers, tasks, services and applications linked to an entity.
  - `convert_time_period_to_epoch_ms`: read-only; converts a described window to epoch bounds.
  - `execute_nrql_query`: read-only; discovery queries and every query shape in `references/queries.md`.
  - `natural_language_to_nrql_query`: read-only; generates and runs one query from discovered names.
  - `list_metric_names`: read-only; lists the dimensional metric names an entity reports.
  - `get_metric_statistics`: read-only; one aggregate of one metric on the `Metric` table.
  - `analyze_golden_metrics`: read-only; an application's or host's golden signals over the window.
  - `list_change_events`: read-only; deployments and other change markers near the onset.
  - `list_recent_issues`: read-only; open and recent alert issues in the account.
  - `analyze_entity_logs`: read-only; error patterns in the logs of one entity over the onset window (at most a day).
  - `list_recent_logs`: read-only; raw log lines of one entity or attribute filter, newest first.
  - `list_available_new_relic_accounts`: read-only; called only if the user cannot name an account, since it can return several hundred rows.
  Every tool is read-only and public on the New Relic MCP server. Re-run `evals/` after a tool release.

- **network_access**: `true`
- **network_endpoints**:
  - **host**: `<the New Relic MCP server host configured in the customer's MCP client>`
    **port**: `443`
    **justification**: Sole transport for all tool calls. The skill issues no raw HTTP of its own: every request travels over the MCP client's existing authenticated connection.
- **filesystem_access**: `true`
- **filesystem_paths**:
  - **path**: the files under `references/` (`queries.md`, `host.md`, `container.md`, `ecs.md`, `apm-to-infra.md`, `health-questions.md`), inside the skill's own bundle
    **justification**: Read-only reference files shipped with the skill: discovery and query rules, and the investigation method and patterns for each layer. The skill reads no other path and writes nothing.
- **shell_or_code_execution**: `false`
- **code_execution_details**: Not applicable. The skill is Markdown instructions only. It bundles no scripts and instructs no shell, package-manager, download or `eval` step. The NRQL it runs executes server-side inside New Relic. Steps that need the host, the Docker CLI or the AWS console are written as operator-side suggestions for a human, not executed.
- **accesses_secrets**: `false`
- **secrets_accessed**:
  - None. Authentication is handled entirely by the MCP client and the New Relic MCP server's OAuth 2.0 layer. The skill never reads an environment variable, token, or key store.
- **performs_sensitive_actions**: `false`
- **requires_human_confirmation**: `false`
- **actions_requiring_confirmation**:
  - None. Every tool is read-only, and the New Relic MCP server exposes no write scope, so no restart, resize, scale, deletion or other state change is reachable. `SKILL.md` tells the model to answer change requests read-only.

**Least privilege.** `observability:read` is the only scope required. The server advertises `observability:read`, `offline` and `offline_access`, where the latter two govern refresh tokens rather than data access, and `openid profile email` on the identity leg. No write scope exists to request.

### Transparency

- **telemetry**: None emitted by the skill. Skill usage is observable only through the New Relic MCP server's own tool-invocation events described under `data_logging`.
