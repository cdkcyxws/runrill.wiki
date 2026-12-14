[English](https://github.com/cdkcyxws/runrill/wiki/CLI) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/CLI-zh)

# Command-line interface

Runrill `0.1.0rc2` · CLI reference

The installed `runrill` entry point and Python’s `runrill` module expose the same five subcommands. Select one subcommand, then supply its target, positional arguments and options. Use `-h` or `--help` at the top level or on a subcommand for text help. See the [tutorial](https://github.com/cdkcyxws/runrill/wiki/Tutorial) for a walkthrough.

## Commands and targets

| Subcommand | Required positional arguments, in order | Purpose |
| --- | --- | --- |
| `worker` | `module:app` | Start one or more [Worker](https://github.com/cdkcyxws/runrill/wiki/Worker) processes to consume the application queue. |
| `scheduler` | `module:scheduler` | Start one [Scheduler](https://github.com/cdkcyxws/runrill/wiki/Scheduler) process for the registered schedules. Workers execute the resulting jobs. |
| `status` | `module:app`, `job_id` | Read the current status once without waiting for completion. |
| `dead` | `module:app` | List a page of retained failed job IDs from one partition. |
| `redrive` | `module:app`, `job_id` | Submit a new job linked to a retained failed job. Both confirmation options below are required. |

The target contains a dotted, importable Python module name and a single attribute separated by a colon. Each module component and the attribute must be a Python identifier. The attribute names `app` and `scheduler` are placeholders. Supply an existing `Runrill` instance or, for `scheduler`, a `Scheduler` instance. The CLI does not call factories.

All subcommands accept **`--app-dir`**. It defaults to the normal Python import search path. If supplied, it must name an existing absolute directory, which the CLI prepends to that path. Spell out subcommand options in full. Redis settings, queue configuration and task registrations come from the loaded objects.

**Only load trusted modules and directories.** Importing a module executes its top-level code, including for queries. Limit it to configuration and registration. Do not let request data select the module, import directory or stop file. Use protected configuration for credentials and avoid secrets in arguments that may be visible in process listings or shell history.

## Service options

| Option | Applies to | Default | Accepted values and behavior |
| --- | --- | --- | --- |
| `--processes` | `worker` | `1` | Integer 1–64. The supervisor spawns this many child processes. |
| `--concurrency` | `worker` | `8` | Integer 1–1,024 per child across its partitions. The group’s configured capacity is processes multiplied by concurrency. |
| `--lease` | `worker` | `30` | Seconds from 0.1 through 315,360,000. The worker renews the lease while the handler runs. |
| `--shutdown-timeout` | `worker`, `scheduler` | `10` | Seconds greater than 0 and at most 86,400. Sets the supervisor’s grace period and the worker’s wait for active handlers. |
| `--stop-file` | `worker`, `scheduler` | Unset | Filesystem path. The supervisor checks for its existence. A relative path resolves against its working directory. |

The CLI uses `spawn` even with a single child. Each child imports the target and opens its own application connections. Worker polling uses the Python default of 0.05 seconds. Scheduler polling comes from the registered object. Neither service has a CLI poll interval option.

### Shutdown

Send the supervisor `SIGINT`, `SIGTERM` or `SIGBREAK` where the platform supports delivery, or create the stop file in a controlled directory. A pre-existing stop file can prevent any child from starting and still produce exit code `0`. Remove it before restarting. The CLI leaves the file in place.

The supervisor requests shutdown of the group on a stop request or when any child exits. Workers stop taking new jobs and allow current handlers to finish. The scheduler stops submitting new occurrences. The children share a deadline of `--shutdown-timeout` plus two seconds for cleanup. The supervisor kills any remaining children and allows up to one further second for the group to exit. Forced termination counts as failure. Unacknowledged work may run again after recovery.

## Status, dead letters and redrive

Pass the full `job_id` returned by the producer. It contains the queue name, partition and a 32-character lowercase hexadecimal suffix. The target must use the original namespace and queue. A malformed ID or a partition outside this queue can fail before lookup. A well-formed ID with no retained job gives `job_not_found`.

| Option | Command | Default | Accepted values and behavior |
| --- | --- | --- | --- |
| `--partition` | `dead` | `0` | Nonnegative integer smaller than the application’s partition count. The application checks the upper bound at runtime. |
| `--offset` | `dead` | `0` | Nonnegative integer. Skip this many IDs in the selected partition. |
| `--limit` | `dead` | `50` | Integer 1–100. Maximum IDs returned. |
| `--idempotency-key` | `redrive` | Required | New key of 1–256 UTF-8 bytes. Reuse the same key for retries of this exact redrive request. |
| `--confirm` | `redrive` | Required | Flag acknowledging the operation. Restrict access separately through operating-system permissions and Redis ACLs. |

The dead-letter listing excludes expired entries, removes up to 128 expired index entries per call and orders retained IDs by descending expiry time. Read partitions separately. Pages can change as jobs fail or expire. Even a query starts the application, which can initialize queue configuration and consumer groups. Account for these writes when assigning permissions.

Before redrive, verify the original side effects and correct the cause of failure. The CLI validates the stored request against the current task registry and submits it without the original delay. The old job remains failed. The new job can land in another partition and records the original ID as its parent. While both the failed parent and the redrive key are retained, the same request and key return the same new job. Reusing that key for another request causes an idempotency conflict.

## Output and exit codes

The CLI writes one JSON object per output line to standard output. Text help is an exception. Keep application logging separate from this stream.

| Command | Output fields |
| --- | --- |
| `worker`, `scheduler` | Each active child reports `event` (`started` or `stopped`), `role` (`worker` or `scheduler`) and numeric `pid`. An abnormal exit can omit the stop event. |
| `status` | `job_id` and `status`. Possible states are `scheduled`, `queued`, `running`, `retry_wait`, `succeeded`, `failed` and `cancelled`. The response omits arguments and results. |
| `dead` | `jobs`, an array of job IDs that can be empty. |
| `redrive` | `job_id` for the new or reused job and `parent_id` for the original failed job. |

Handled errors go to standard error as JSON with an `error` field. Logs from application code and libraries can also appear there.

| Exit code | Error code | Meaning |
| --- | --- | --- |
| `0` | None | Query or submission succeeded, service shut down normally, or help was displayed. Reading a failed job’s status is a successful query. |
| `1` | `job_not_found` | Job missing or expired. |
| `1` | `idempotency_conflict` | The key already identifies a different request. |
| `1` | `service_failed` | A service child failed or the supervisor had to kill it. Check module loading, Redis access and handler shutdown. |
| `1` | `command_failed` | Other runtime failure, such as a query import error, invalid job ID, out-of-range partition, ineligible redrive or full queue. |
| `2` | `invalid_arguments` | Syntax or option validation failed. The error object also contains a `help` field. |

For access control and recovery, see [Deployment](https://github.com/cdkcyxws/runrill/wiki/Deployment), [Jobs](https://github.com/cdkcyxws/runrill/wiki/Jobs) and [Troubleshooting](https://github.com/cdkcyxws/runrill/wiki/Troubleshooting).
