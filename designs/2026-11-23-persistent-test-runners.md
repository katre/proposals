---
created: 2026-11-23
last updated: 2026-11-30
status: Draft
reviewers:
title: Persistent Test Runners
authors:
  - katre
contributors:
  - TheGrizzlyDev
---

# Abstract

Every Bazel test starts a new process, and that process pays its startup cost before the first
assertion runs: process creation, JVM startup and JIT warmup, loading fixtures. Persistent
workers have reduced this cost for build actions, but tests cannot use them.

This proposal adds a `PersistentTestInfo` provider. A Starlark test rule returns it to declare a
*test runner* that Bazel can keep alive as a persistent worker, and reuse across test attempts
and targets. When a test runs persistently, Bazel sends the runner one `WorkRequest` per test
attempt, carrying the test's arguments and its complete environment. When it
does not, for example because the worker strategy is not selected, the same
runner is started through the existing test wrapper exactly as a test binary is
today (see [Enabling persistent mode](#enabling-persistent-mode) for every
case where tests might not be persistent).

The first version runs test runners only in singleplex workers, which serve one test at a time.
Multiplex workers are part of a second version (see
[Version 2: multiplex workers](#version-2-multiplex-workers)).

The work is based on a Bazel prototype by John Cater ([@katre](https://github.com/katre)) and
Antonio Di Stefano ([@TheGrizzlyDev](https://github.com/TheGrizzlyDev)), and a matching runner for
`java_test` in [`rules_java`](https://github.com/bazelbuild/rules_java) by Antonio Di Stefano. On Bazel's own medium-size Java tests, that
prototype finished in 6.2x less wall time than sandboxed single-shot runs at the
same concurrency, and 1.5x less than single-shot runs using all 24 cores. Small tests gained
little. Much of the gain comes from state the prototype runner keeps between tests, and this
proposal requires runners to keep that state from changing results. A runner that meets the
requirement might gain less (see [Measured results](#measured-results)).

# Background

## Terminology

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT",
"RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as
described in BCP 14 ([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119),
[RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)) when, and only when, they appear in all
capitals, as shown here. They state requirements on runners, on the rules that return
`PersistentTestInfo`, and on test authors whose tests run in a runner. What Bazel does is
described in plain language.

- **Persistent test runners:** the feature this proposal describes.
- **Runner:** the process started from `PersistentTestInfo.worker_executable`. The Test
  Encyclopedia uses "test runner" mostly for the part of Bazel that runs a test (the test
  strategy and the wrapper), and sometimes for a test framework. In this proposal, *runner*
  always means the test process. In persistent mode the Encyclopedia's test-runner duties are
  split: Bazel does the ones it can do from outside the runner process, and the runner does the
  rest (see [Per-test duties](#per-test-duties)).
- **Persistent test spawn:** a test spawn whose rule returns `PersistentTestInfo`, in whichever
  mode it runs. Bazel records the runner's position in its command line on the spawn (see
  [Single-shot](#single-shot)).
- **Persistent test worker:** a worker process that runs a runner in persistent mode.
- **Worker modes:** unsandboxed, sandboxed and hardened sandboxed (see
  [Enabling persistent mode](#enabling-persistent-mode)). `local` names only the strategy, as in
  `--strategy=TestRunner=worker,local`.
- **Single-shot:** the runner is started once for one test attempt, through the test wrapper.
- **Persistent mode:** the runner is started with `--persistent_worker` and receives test attempts
  as `WorkRequest`s.
- **Test attempt:** one execution of one shard of one test, including each flaky retry.
- **Base env:** the environment the runner process is started with. It is part of the WorkerKey.
- **Request env:** `WorkRequest.environment` for one test attempt.
- **Path base:** the directory that relative paths in a request are relative to (see
  [Path bases](#path-bases)).
- **Runfiles path:** an rlocation path, relative to `RUNFILES_DIR`, that starts with the
  repository's canonical name or `_main` (`File.rlocation_path`, `$(rlocationpath)`). `short_path`
  and `$(rootpath)` are not runfiles paths in this sense: they are relative to
  `TEST_SRCDIR/TEST_WORKSPACE`, and start with `../` for external repositories.
- **Fresh worker:** a runner process that has served no other request.

## Tests today

A test rule creates an executable and returns it in `DefaultInfo`. Bazel runs it inside a test
wrapper: `tools/test/test-setup.sh` on Unix and `tw.exe` on Windows. The contract between Bazel,
the wrapper and the test is the
[Test Encyclopedia](https://bazel.build/reference/test-encyclopedia):

- the environment carries everything the test needs: `TEST_TMPDIR`, `TEST_SRCDIR`, sharding
  (`TEST_TOTAL_SHARDS`, `TEST_SHARD_INDEX`, `TEST_SHARD_STATUS_FILE`), filtering
  (`TESTBRIDGE_TEST_ONLY`), `XML_OUTPUT_FILE`, undeclared outputs and so on;
- the exit code decides pass or fail;
- stdout and stderr become `test.log`;
- the test can write `test.xml`, and if it does not, Bazel generates one from the log and the
  exit code in a separate spawn.

The wrapper does real work before and after the test. It makes path variables absolute, creates
directories, sets `HOME` and the `GTEST_*` aliases, changes into the runfiles directory, writes
the log header that `--test_output=streamed` looks for, runs the test in its own process group,
cleans up child processes, and after the test writes the undeclared-outputs manifest,
concatenates annotations and zips the undeclared outputs.

## Persistent workers today

A worker action is created with `ctx.actions.run` and execution requirements such as
`supports-workers`, `supports-multiplex-workers`, `requires-worker-protocol` and
`worker-key-mnemonic`. Bazel decides whether the action actually runs persistently. A worker
therefore has to support two modes:

- **single-shot:** the tool is started with its arguments, including a param file, and exits;
- **persistent:** the tool is started with `--persistent_worker`, reads `WorkRequest` messages
  from stdin, writes `WorkResponse` messages to stdout, and waits for the next `WorkRequest`.

Workers are pooled based on WorkerKey, which includes the tool, its startup arguments, its
environment, the mnemonic and the sandboxing and multiplexing bits. A worker can be singleplex
(one request at a time per process) or multiplex (many concurrent requests in one process), and
either can be sandboxed. `worker_protocol.proto` already has most of the fields this proposal
needs: `cancel` and `sandbox_dir` on `WorkRequest`, and `was_cancelled` on `WorkResponse`.
`WorkRequest` has no field for per-request environment variables. This proposal adds one (see
[Protocol changes](#protocol-changes)).

## History

Bazel first tried persistent tests in December 2016, with a `WorkerTestStrategy` selected by
`--test_strategy=experimental_worker`
([`25120df`](https://github.com/bazelbuild/bazel/commit/25120df651ae7d0ac9e85cbbea54921d1f2c4ae4)).
It only re-ran the same test without restarting the runner. Bazel later had a persistent test
runner, `--experimental_persistent_test_runner`, from January 2020
([`02f8da9`](https://github.com/bazelbuild/bazel/commit/02f8da948bf3955304a4cef9399bd3907430bbc4))
to March 2022
([`1f33504`](https://github.com/bazelbuild/bazel/commit/1f33504af3ebe3a43aa91e607e94edc07b1807f8),
"Turn down unused `--experimental_persistent_test_runner` experiment"). It was a Java test runner
embedded in Bazel and tied to the native `java_test`. Its problems were classpath changes during
incremental builds, state leaking between tests, and dependencies shared between the runner and the
code under test. Its removal commit gives no reason other than that the experiment was unused. This
proposal does not revive it. Instead, this proposes that Bazel provides a
generic mechanism for persistent tests, and each language's rules provide their
own runner.

## Measured results

The prototype runner for `java_test` starts a coordinator that manages child JVMs. Before reusing
a child for a test it checks that the JVM startup configuration matches and that every jar the
child has loaded is unchanged. It then injects the test, runs JUnit and keeps the child alive.

**Method.**
- **Tests:** Bazel's own Java tests under `//src/test/java/...` at commit `4ba1787`: all 491
  medium targets (760 test actions, counting shards) and all 70 small ones.
- **Setup:** one 24-core Linux laptop, everything local, no remote or disk cache, and
  `--nocache_test_results`. Runs were warm: nothing was rebuilt.
- **Baseline:** each test single-shot under the processwrapper sandbox (linux-sandbox was not
  available).
- **Persistent:** singleplex, unsandboxed workers (`--strategy=TestRunner=worker,sandboxed`), 4–5
  at a time under the default `--worker_max_instances`.
- **Build:** the prototype at the commits listed in [Prototype](#prototype): Bazel at `a2dc06c`
  and rules_java at `bb15268`. It creates the test action differently from this design; a
  control configuration showed that this does not change timing.
- **Harness:**
  [katre/ptr_performance at `5430b6b`](https://github.com/katre/ptr_performance/tree/5430b6b1033be9635318077f7eb7c0c3eaadca43),
  which pins Bazel and rules_java to those commits as Git submodules.
- **Timing source:** Bazel's profile and the BEP.

| Medium set | Concurrency | Wall time |
| --- | --- | --- |
| Single-shot | 24 (default `--local_test_jobs`) | 762 s, 771 s |
| Single-shot | 4 (`--local_test_jobs=4`) | 3,180 s |
| Persistent | 4–5 workers | 515 s, 534 s |

- At the same concurrency, persistent runs took 6.2x less wall time. Against single-shot runs
  using all 24 cores, they took 1.5x less.
- Time outside the test framework (JVM start, wrapper, coordinator) fell from about 2.4 s to
  0.25 s per test action.
- Most of the gain is inside the tests. Over the 476 targets that passed in every run, JUnit time
  fell from 9,785 s to 1,756 s, a median of 9.5x per target. The child JVMs already had classes
  loaded and JIT-compiled, and kept static caches that earlier tests had filled.
- I/O-bound and sleep-bound tests did not change.
- Small tests gained little. At 4 jobs the small set did less work persistently (85 s against
  about 100 s of execution), but one 27-second test and the scheduling order set its wall time.

These numbers don't show:

- **Isolation.** The measured runner does not isolate tests. In every persistent run, 3 to 11
  tests that pass single-shot failed, 17 distinct targets in all. They failed because of state
  that earlier tests had left in the same JVM. The most common case is the serialization codec
  registry, which is built once per JVM from the classpath of the first suite that uses it.
  - This proposal requires runners to keep state left by one test from changing a later test's
    result (see [Requirements for runner authors](#requirements-for-runner-authors)).
  - A runner that meets that requirement can still reuse loaded and compiled classes, but not
    caches like that registry, so it might gain less.
  - How much less is an open question (see [Open questions](#open-questions)).
- **Memory and scale.** Five workers used 96 child JVMs. A run with 24 workers ran out of memory
  and was discarded. Memory per worker, and scaling past about 4 workers, were not measured.
- **Other modes.** Sandboxed and hardened workers, multiplex workers, cold workers, runs after
  inputs change, and other languages were not measured.

An earlier announcement of the prototype reported that the total of median per-target times
across 46 targets fell from 36.5 to 19.6 minutes, against the `local` strategy. Its method was
not recorded, and the measurements above replace it.

# Proposal

## Overview

```mermaid
sequenceDiagram
    participant B as Bazel
    participant R as Runner (persistent)
    participant T as Test process
    B->>R: start: <runner> <worker_args> --persistent_worker
    loop each test attempt
        B->>B: create dirs, write log header, build request env
        B->>R: WorkRequest(arguments, inputs, environment)
        R->>T: run test with request env, cwd, output to TEST_OUT_PATH
        T-->>R: exit code
        R-->>B: WorkResponse(exit_code, output)
        B->>B: check marker files, write test.log:<br/>TEST_OUT_PATH, then WorkResponse.output
        B->>B: helper spawns: package undeclared outputs,<br/>generate test.xml if missing
    end
```

The rule author writes one runner that works in both modes. In single-shot mode it is an ordinary
test binary and the wrapper does its usual work. In persistent mode there is no wrapper: Bazel
does every per-test duty that can be done from outside the runner process, and the runner does
the rest.

## Goals

1. Any language's rules can let their tests run in a persistent runner, through a provider,
   with no language-specific code in Bazel.
2. For a runner that meets the [Requirements for runner authors](#requirements-for-runner-authors),
   a persistent run gives the same result and the same outputs as a single-shot run: `test.log`,
   `test.xml`, undeclared outputs and the BEP.
3. Persistent and single-shot runs share cache entries.
4. Tests whose rules don't return the provider see only the changes listed in
   [Changes for existing builds](#changes-for-existing-builds).
5. A test that cannot run persistently runs single-shot, as it does today.

## Scope

In scope:

- The `testing.PersistentTestInfo` provider and its validation.
- An error when anything other than the provider sets worker execution requirements on a test
  action: always for tests whose rules return the provider, and for other tests under
  `--incompatible_tests_disallow_worker_requirements`.
- Persistent mode for unsandboxed, sandboxed and hardened sandboxed singleplex workers, on platforms
  other than Windows. Hardened sandboxing exists only on Linux. On macOS, unsandboxed and sandboxed
  persistent test workers work, and hardened ones fail to start, as hardened build workers do.
- The `--experimental_persistent_test_workers` flag, the use of `--experimental_worker_allowlist`
  and a new `--experimental_worker_denylist` to choose runners, and the single-shot fallback when a
  test cannot run persistently.
- The split of per-test duties between Bazel and the runner, including `test.log`, `test.xml`
  and `--test_output=streamed`.
- Moving undeclared-output packaging out of `test-setup.sh` and `tw.exe` into a separate spawn
  that Bazel runs in both modes, behind `--incompatible_test_undeclared_outputs_spawn`.
- Crash handling, flaky retries, caching, and timeouts. The timeout behavior is an open
  question, which will be decided before this proposal is accepted.
- The new `WorkRequest.environment` field.
- The param-file handling in `test-setup.sh` and `tw.exe`, which single-shot mode needs on every
  platform.

Non-goals:

- **Multiplex and multiplex-sandboxed workers.** These are version 2 of this proposal, described
  in [Version 2: multiplex workers](#version-2-multiplex-workers). Version 1 does not depend on
  them. Version 2 adds provider fields, worker modes and table rows, but does not change version
  1 behavior. The one constraint runs the other way: the timeout option chosen for version 1 has
  to work for multiplex workers (see [Timeouts](#timeouts)).
- **Remote execution.** The worker strategy runs workers on the machine that runs Bazel, and the
  duties Bazel does at request start (log header, directories) run there too. A remote executor
  receives today's wrapper command line, which works without changes. Bazel does not mark test
  spawns for remote persistent workers (see [Remote spawns](#remote-spawns)). Running test
  runners persistently on a remote executor would need the executor to do those duties, which is
  a separate design between Bazel and remote execution services. Remote execution support is left
  to a separate proposal.
- **Coverage.** Coverage collection is implemented in the wrapper by `collect_coverage.sh`, which
  runs around a single test process and post-processes its output for each language. Supporting
  it in persistent mode would mean reimplementing that work in Bazel or in every runner. Coverage
  runs work single-shot without changes.
- **`--run_under`.** `--run_under` puts a command, such as a debugger or a profiler, in front of
  the test binary, so it wraps one test process. A runner that serves many tests from one
  long-lived process cannot be wrapped that way.
- **Windows persistent mode.** Single-shot runs on Windows work through `tw.exe`, with only the
  param-file change. Persistent mode would need Windows implementations of the Bazel-side
  request-start duties, the log directory and the path handling. The prototype
  does not support Windows, so none of this has been tried. Windows support for persistent mode
  is left to a separate proposal.
- **Runners for specific languages, including changes to rules_java.** Each language's rules own
  their runner, and the language-specific decisions, such as when a JVM can be reused, belong
  there. This proposal defines the mechanism. The prototype runner for `java_test` (linked in
  [Prototype](#prototype)) is an example of what a runner has to do.
- **Changes to the single-shot contract.** Single-shot runs keep the Test Encyclopedia contract.
  Tests that do not adopt the provider see no change, and tests that do adopt it see the same
  contract whenever they run single-shot.
- **Isolation between tests beyond what the runner provides.** Bazel cannot reset state inside a
  runner process. Isolation is the runner's responsibility, and a state leak between tests is a
  bug in the runner. Bazel reports worker reuse but does not detect leaks (see
  [Failures, retries and caching](#failures-retries-and-caching)).
- **`WorkRequest.environment` for other workers.** The field has one meaning for every worker:
  merge it over the worker's base environment. Bazel sets it only for persistent test workers
  in this proposal. Using it for other workers is a later change.

The execution modes this proposal covers, and what each does:

| Execution | Persistent | Behavior |
| --- | --- | --- |
| Unsandboxed singleplex worker | yes | as described in this proposal |
| Sandboxed singleplex worker | yes | as described in this proposal |
| Hardened sandboxed singleplex worker | Linux only | as described in this proposal; on macOS the worker fails to start, as a hardened build worker does |
| Multiplex, multiplex-sandboxed worker | version 2 | see [Version 2: multiplex workers](#version-2-multiplex-workers) |
| Remote execution | no | single-shot, no error; no remote worker properties (see [Remote spawns](#remote-spawns)) |
| Dynamic execution | local branch only | the local branch runs in a sandboxed worker, and the remote branch runs single-shot (see [Enabling persistent mode](#enabling-persistent-mode)) |
| Hardened sandboxed, test tagged `requires-network` | no | single-shot (see [Sandboxing and isolation](#sandboxing-and-isolation)) |
| Coverage | no | single-shot |
| `--run_under` | no | single-shot |
| Windows | no | single-shot through `tw.exe` |

Version 1 uses only singleplex workers (see the Non-goals above). Runners can still implement
multiplex support before Bazel does. Until version 2 lands, Bazel sends such a runner one request at
a time with no `request_id`, as it does to any singleplex worker. After version 2, the rule sets
`multiplex = True` to use the runner's multiplex support.

## The `PersistentTestInfo` provider

### Fields

| Field | Type | Default | In WorkerKey | Execution requirement | Meaning |
| --- | --- | --- | --- | --- | --- |
| `worker_executable` | File or FilesToRunProvider | required | yes | (spawn tools) | The runner. It replaces the test executable in both modes. |
| `worker_key_mnemonic` | string | required | yes | `worker-key-mnemonic` | Names the runner for gating, worker flags and pooling. |
| `worker_args` | list of string or Args | `[]` | yes | none | Startup arguments. A change starts a new worker. |
| `test_args` | list of string or Args | `[]` | no | none | Per-test arguments, passed in the param file. |
| `test_inputs` | depset of File | empty | no | none | Per-request inputs. Bazel adds them to the test's runfiles, and the runner reads them by runfiles path. |
| `requires_worker_protocol` | `"proto"` or `"json"` | `"proto"` | yes | `requires-worker-protocol` | The worker protocol. |
| `supports_cancellation` | bool | `False` | yes | `supports-worker-cancellation` | The runner honors cancel requests. |

Version 2 adds the `multiplex` and `supports_multiplex_sandboxing` fields (see
[Version 2: multiplex workers](#version-2-multiplex-workers)).

Notes:

- Bazel adds `worker_executable` and its own runfiles to the test's runfiles, as it does for
  `test_inputs`. A rule does not need to add them itself. `TEST_BINARY` is the runner's runfiles
  path.
- `worker_executable` is built in the target configuration, as a test executable is: the
  attribute has no `cfg`, or `cfg = "target"`. In single-shot mode it is the test executable, and
  in both modes it runs on the test's execution platform and loads target-configured test code.
  A runner built with `cfg = "exec"` can be built for a different platform than the one the test
  runs on.
- `DefaultInfo.executable` follows today's rules: the test rule MUST create it. Bazel does not run
  it under `bazel test` in either mode; the test action runs `worker_executable` instead. Running
  `bazel-bin/<pkg>/<test>` directly, and IDE launchers, run it, so the rule SHOULD make it run the
  runner single-shot. The example below uses a symlink to the runner, which runs it without
  `test_args`; a rule whose tests need `test_args` when run directly writes a launcher script
  instead.
- `bazel run` on the test runs the single-shot command line (see [Single-shot](#single-shot)).
  Bazel builds the param file for `bazel run` as it does for `bazel test`.
- `worker_args` are runfiles-relative: path-valued arguments MUST be runfiles paths
  (`File.rlocation_path`, `$(rlocationpath)`) into the runner's own runfiles. The runner resolves
  them through the worker's `RUNFILES_DIR` in persistent mode and through the test's `RUNFILES_DIR`
  in single-shot mode (see [Environment](#environment)). They MUST NOT contain `@...`,
  `--flagfile=` or `--persistent_worker`.
- `test_args` are runfiles-relative too: path-valued arguments, such as files from `test_inputs`,
  MUST be runfiles paths, and the runner resolves them through the request's `RUNFILES_DIR` in
  both modes, as it does for `worker_args`. Exec paths are not supported. This matches
  `$(rlocationpath)` in the rule's `args` attribute. An argument therefore
  means the same thing in both modes, and neither Bazel nor the wrapper rewrites it.
- The WorkerKey includes the digests of `worker_executable` and of its own runfiles (the
  runfiles of its `FilesToRunProvider`), not of the test's runfiles.
  - A change to any of those files starts a new worker. Files that differ between tests SHOULD NOT
    be in the runner's runfiles: put them in the test's runfiles or in `test_inputs`.
  - A File passed as `worker_executable` MUST come from an executable attribute, so that its
    runfiles are known; any other File is an error. A rule that generates a `worker_executable`
    per target gets one worker per target.
- `test_inputs` are per-request inputs.
  - Bazel adds them to the test's runfiles, so they have a runfiles path in both modes. A rule
    does not need to add them to `DefaultInfo.runfiles` itself.
  - They are never part of the WorkerKey.
  - They are sent in `WorkRequest.inputs` with their digests, so the runner can see which files
    changed between requests.
- `WorkRequest.inputs` paths are exec paths, relative to the path base, as for every worker. They
  are not runfiles paths. A runner that needs the digest of a file it reads by runfiles path finds
  the exec path through the request's runfiles manifest or by resolving the runfiles symlink. It
  MUST NOT derive the exec path from the runfiles path by rewriting the string: the exec path
  depends on the output root and the external-repository layout, and one file can have several
  runfiles paths.
- Every field that affects execution reaches the test action's key through the command line, the
  inputs or the execution info. Enabling or disabling persistent mode does not change the key.

### Example

```python
def _rlocation_path(f):
    return f.rlocation_path

def _worker_test_impl(ctx):
    runner = ctx.attr._runner[DefaultInfo].files_to_run
    test_args = ctx.actions.args()
    test_args.add_all(ctx.files.srcs, map_each = _rlocation_path)
    launcher = ctx.actions.declare_file(ctx.label.name)
    ctx.actions.symlink(
        output = launcher,
        target_file = runner.executable,
        is_executable = True,
    )
    return [
        DefaultInfo(executable = launcher),
        testing.PersistentTestInfo(
            worker_executable = runner,
            worker_key_mnemonic = "WorkerTest",
            requires_worker_protocol = "proto",
            worker_args = ["--protocol=proto"],
            test_args = [test_args],
            test_inputs = depset(ctx.files.srcs),
        ),
    ]

worker_test = rule(
    implementation = _worker_test_impl,
    test = True,
    attrs = {
        "srcs": attr.label_list(allow_files = True),
        "_runner": attr.label(
            default = "//tools:test_runner",
            executable = True,
        ),
    },
)
```

### Validation

- Returning `PersistentTestInfo` from a rule that is not a test rule is an error.
- A File `worker_executable` that does not come from an executable attribute is an error.
- A `worker_args` element that starts with `@` or `--flagfile=`, or equals `--persistent_worker`,
  is an error. Strings are checked during analysis. `Args` values are checked when Bazel builds
  the test spawn, and the test action fails.
- `--persistent_worker` in `test_args`, the rule's `args` attribute or `--test_arg` is an error.
  Without this check, `--test_arg=--persistent_worker` would switch a single-shot runner into
  worker mode, the runner would read end-of-file on stdin and exit 0, and the test would pass
  without running.
- An argument in `test_args`, the rule's `args` attribute or `--test_arg` that contains a newline
  is an error, because the param file holds one argument per line.
- Worker execution requirements that come from anywhere other than `PersistentTestInfo` are an
  error for targets whose rules return the provider, and for every test under
  `--incompatible_tests_disallow_worker_requirements` (see
  [Worker requirements from other sources](#worker-requirements-from-other-sources)).

`testing.PersistentTestInfo` is not behind a flag. A rule that also has to work with Bazel versions
that lack the provider SHOULD use a feature check, and return the provider only when it exists.

### Worker requirements from other sources

`PersistentTestInfo` is the only way to set worker execution requirements on a test action.
Today `TestTargetProperties` collects a test action's execution requirements from five sources:

- the target's `tags`, for tags that start with `supports-` or `requires-`, and the exact tag
  `worker-key-mnemonic`;
- the target's `exec_properties`;
- the `exec_properties` of the target's execution platform;
- the `testing.ExecutionInfo` provider returned by the rule;
- `--modify_execution_info` for the `TestRunner` mnemonic.

Analysis fails if any of these sources sets one of these keys: `supports-workers`,
`supports-multiplex-workers`, `supports-multiplex-sandboxing`, `supports-worker-cancellation`,
`requires-worker-protocol` or `worker-key-mnemonic`. The error names the target and the key.

- The check runs on the merged requirements, after `--modify_execution_info` is applied. Bazel
  adds the requirements derived from `PersistentTestInfo` after the check.
- For a test whose rule returns the provider, the check always applies. The provider is new, so
  this breaks no existing build, and it ensures that only the provider makes a test persistent.
- For every other test, the check applies only under
  `--incompatible_tests_disallow_worker_requirements`. With the flag off, those tests keep their
  requirements and behave as today. The flag follows Bazel's usual incompatible-change process.
  To migrate, remove the keys: they do not make a test persistent today (see below).
- An execution platform whose `exec_properties` set one of these keys makes the tests that run on
  it fail: the tests whose rules return the provider, and under
  `--incompatible_tests_disallow_worker_requirements`, every test.

These keys do not make a test persistent today. The worker strategy runs only spawns that have
tool files, and Bazel builds the test spawn with none, so the worker strategy skips such a test
and the next strategy in the list runs it. The keys have no effect. The error makes that visible
at analysis time. It also means no rule can return both a
worker key in `ExecutionInfo` and `PersistentTestInfo`, so there is no question of which one
wins.

This check lands as a separate change, before the rest of this proposal (see
[Staging](#staging)).

## Execution modes

The test spawn is built once, before Bazel chooses a strategy. Both modes therefore use the same
command line and the same param file. What differs is how Bazel starts the runner.

### Single-shot

The command line is today's test command with the runner in place of the test executable:

```text
test-setup.sh [collect_coverage.sh] [run_under] <runner> <worker_args...> @<paramfile>
```

The param file contains `test_args`, then the rule's `args`, then `--test_arg` values, one per
line. Single-shot mode keeps the wrapper (`test-setup.sh` / `tw.exe`), with two changes. It no
longer packages undeclared outputs; Bazel does that in a separate spawn (see
[Undeclared outputs](#undeclared-outputs)). The wrapper also handles the runner's param file.

The `@<paramfile>` argument holds an exec path, which does not exist from the runfiles directory
the wrapper changes into. Bazel will set `TEST_RUNNER_PARAM_FILE` to the param file's exec path,
and before it changes directory the wrapper:

1. rewrites the last argument to `@<absolute path>`, only if that argument is `@` followed by
   `TEST_RUNNER_PARAM_FILE`;
2. removes `TEST_RUNNER_PARAM_FILE` from the test's environment.

The wrapper does not touch any other argument, and it does not read or rewrite the param file's
contents, which hold only runfiles paths (see [Fields](#fields)). Other `@...` arguments, such as
`@repo//pkg:target` labels passed to a test, are passed through unchanged. Tests whose rules do not
return the provider have no `TEST_RUNNER_PARAM_FILE`, so the wrapper does nothing for them.

`test-setup.sh` and `tw.exe` both need this change.

Single-shot keeps the wrapper because:

- **One spawn serves both modes.** The spawn is built before the strategy is chosen, so it cannot
  differ by mode. In persistent mode Bazel removes the wrapper prefix from the command line. It
  does this from structured data recorded on the spawn (the runner's position in the command),
  not by matching file names such as `test-setup.sh`.
- **Coverage and `--run_under` keep working.** Both are implemented in the wrapper
  (`collect_coverage.sh`, the run_under prefix). Neither needs new code.
- **Windows keeps working.** `tw.exe` runs the runner like any other test binary.
- **Remote execution needs no new code.** It sends the same wrapper command line it sends today,
  and so does the remote branch of dynamic execution.
- **The single-shot contract stays the Test Encyclopedia.** Nothing changes for tests that do not
  adopt the provider, and adopting the provider does not change what the test sees in
  single-shot mode.

What this means for runner authors:

- The runner MUST behave as an ordinary test binary when it is *not* started with
  `--persistent_worker`. It reads its per-test arguments from the param file. It MUST NOT repeat
  any duty the wrapper already does, such as making paths absolute, or that Bazel does in both
  modes, such as packaging undeclared outputs.
- The runner decides its mode only from its own startup arguments, never from request arguments.
  In persistent mode, `--persistent_worker` can be followed by values from
  `--worker_extra_flag`.
- The runner receives `worker_args` in both modes.

### Persistent

Bazel starts the runner as:

```text
<runner> <worker_args...> --persistent_worker [worker extra flags...]
```

with the base env (see [Environment](#environment)) and the path base as its working directory.
For each test attempt Bazel sends a `WorkRequest`:

- `arguments`: the contents of the param file, one level deep (Bazel does not expand `@` lines
  inside it), in the same order as single-shot;
- `inputs`: every input of the test action, by exec path, with digests (see [Fields](#fields));
- `environment`: the request env, merged over the base env. Bazel fills it with the complete
  test environment. This is a new field in `WorkRequest` (see
  [Protocol changes](#protocol-changes)).

### Enabling persistent mode

Persistent mode is off by default. A test runs persistently only if all of these hold:

1. its rule returns `PersistentTestInfo`;
2. `--experimental_persistent_test_workers` is set;
3. the worker allow and deny lists permit its `worker_key_mnemonic`;
4. the `TestRunner` strategy list selects `worker` for the spawn, for example
   `--strategy=TestRunner=worker,local`;
5. These conditions force single-shot: `--incompatible_test_undeclared_outputs_spawn` unset,
   coverage, `--run_under`, Windows host OS, or a test tagged `requires-network` under
   `--experimental_worker_sandbox_hardening`.

**`--experimental_persistent_test_workers`** turns persistent test workers on or off for the whole
invocation. When it is off, rules can still return `PersistentTestInfo`: Bazel validates the
provider and builds the test action from it as usual, but every test runs single-shot. The flag
is an execution option, so changing it does not discard the analysis cache. It does not change
the test action's key either. The worker execution requirements derived from the provider are
always part of the action's execution info, which is part of the action key, whatever the flag
says. The flag is read at execution time, when Bazel builds the test spawn from the action. When
the flag is off, Bazel leaves the worker execution requirements off the spawn, so no worker
strategy accepts it and the test runs single-shot. The remote action key does not depend on the
flag either (see [Remote spawns](#remote-spawns)). The flag defaults to true once the criteria in
[Staging](#staging) hold, and is then removed.

**Dynamic execution.** Bazel adds nothing for it. The local branch runs persistently when the
conditions above hold, and the remote branch runs single-shot (see [Remote spawns](#remote-spawns)).
Bazel already sandboxes every singleplex worker under dynamic execution
([`WorkerParser`](https://github.com/bazelbuild/bazel/blob/fb0b34f7f41b3873eb60ad3fa7cad89c67194ae4/src/main/java/com/google/devtools/build/lib/worker/WorkerParser.java#L156-L164)), so the
local branch runs in a sandboxed worker, whatever `--worker_sandboxing` says. When the local
branch loses the race, the worker strategy handles it as it does for build workers
(`finishWorkAsync`): it sends a cancel request if the runner sets `supports_cancellation = True`
and `--experimental_worker_cancellation` is set, reads and discards the response in the
background, and returns the worker to the pool once the response arrives. For the test, this
means:

- The test strategy stops following `--test_output=streamed` when the spawn ends, whether it
  returns or is interrupted.
- The finish hook does not run, and Bazel does not copy the request's log file. The file stays in
  the worker's log directory until the worker is destroyed (see
  [Test log and test.xml](#test-log-and-testxml)).
- Until the response arrives, the worker keeps its pool slot. Without cancellation, that lasts
  until the test ends. A test that hangs keeps it until the worker is destroyed, as a hung build
  worker does today.

**Allow and deny lists.** Users choose which runners run persistently with the worker flags that
already choose other workers, by `worker_key_mnemonic`:

- `--experimental_worker_allowlist` already exists. It is a comma-separated list of mnemonics.
  When it is non-empty, only workers with those mnemonics run persistently.
- `--experimental_worker_denylist` is new. It is a comma-separated list of mnemonics that never run
  persistently, and it wins over the allowlist.

Both lists apply to every persistent worker, not only test runners. The worker strategy checks
them when it decides whether it can run a spawn (`WorkerSpawnRunner.canExec`), so a spawn they
exclude goes to the next strategy in the list. Because the allowlist covers every worker, a user
who sets it for build workers also has to list the test runners that are to run persistently. The
denylist turns off one runner without listing every other worker.

This proposal moves both flags out of experimental, as `--worker_allowlist` and
`--worker_denylist`, with the experimental names kept as aliases. They become the user-facing way
to choose runners, so they need to stay stable.

| Provider | `--experimental_persistent_test_workers` | Strategy list | Excluded by the lists, or forced single-shot | Result |
| --- | --- | --- | --- | --- |
| no | any | any | any | Single-shot, as today. |
| yes | off | any | any | Single-shot. |
| yes | on | `worker` absent or not first | any | Single-shot. |
| yes | on | `worker` first | no | Persistent. |
| yes | on | `worker,local` or `worker,sandboxed` | yes | Single-shot through the next strategy. One INFO message per invocation lists the reasons. |
| yes | on | `worker` only | yes | Error: no usable spawn strategy (Bazel's existing error). |

The last row also applies to the test.xml, undeclared-outputs and coverage helper spawns, which
use the `TestRunner` mnemonic. They are built from the test action's execution info, so Bazel
removes the worker execution requirements from it when it builds them, and no worker strategy
accepts them. We recommend always listing a
fallback strategy after `worker`. There is no per-target opt-out tag in this version; a rule can
leave out the provider, and users can add the runner's mnemonic to
`--experimental_worker_denylist`.

The effective worker mode comes from the existing worker flags:

| Flags | Mode |
| --- | --- |
| `--worker_sandboxing` off for the mnemonic | Unsandboxed |
| `--worker_sandboxing` on | Sandboxed |
| `--worker_sandboxing` and `--experimental_worker_sandbox_hardening` | Hardened sandboxed (Linux only; see [Sandboxing and isolation](#sandboxing-and-isolation)) |

### Remote spawns

A test spawn sent to remote execution runs single-shot, with today's wrapper command line.

Bazel already has a mechanism for remote persistent workers
([Remote Persistent Workers](2021-03-06-remote-persistent-workers.md)). Under
`--experimental_remote_mark_tool_inputs`, Bazel marks the tool inputs of any spawn that has
`supports-workers` and tool files, and adds the `persistentWorkerKey` and
`persistentWorkerProtocol` platform properties to its remote action. An executor that honors
them starts the tool from the spawn's command line without its param file and sends it work
requests. A test spawn's command line starts with the wrapper, so such an executor would start
`test-setup.sh` as the worker, which cannot work.

Bazel therefore does not apply that mechanism to persistent test spawns. When it builds the remote
action for a persistent test spawn, it does not mark tool inputs and does not add the two platform
properties, whatever `--experimental_remote_mark_tool_inputs` says. The worker execution
requirements stay on the spawn for the worker strategy.

This applies wherever Bazel builds a remote action: remote execution, the remote branch of
dynamic execution, and remote cache lookups and uploads for local runs. As a result, a test's
remote action key does not depend on `--experimental_remote_mark_tool_inputs`, and persistent and
single-shot runs keep sharing cache entries. The future remote-execution proposal can replace
this rule.

## Per-test duties

In persistent mode the wrapper does not run. This table assigns every per-test duty in persistent
mode to Bazel or to the runner, and gives the phase in which it is done:

- **request start:** Bazel, in the test strategy's *prepare* hook, after the worker's sandbox is
  prepared and before the request is sent (see [Request hooks](#request-hooks));
- **during the request:** the runner, between receiving the `WorkRequest` and sending the
  `WorkResponse`;
- **request end (reserved):** Bazel, in the test strategy's *finish* hook, after the response and
  before outputs are copied out of the sandbox. No duty uses this phase in this proposal;
- **after the spawn:** Bazel, in the test strategy, where these checks already run for every
  strategy.

| Duty | Owner | Phase |
| --- | --- | --- |
| Set `TEST_OUT_PATH` | Bazel | request start |
| Write the log header to `TEST_OUT_PATH` | Bazel | request start |
| Under `--test_output=streamed`, start following `TEST_OUT_PATH` after the header (see [Test log and test.xml](#test-log-and-testxml)) | Bazel | request start |
| Set `BAZEL_TEST=1`, `USER` if unset, the `GTEST_*` aliases and the `RUNFILES_MANIFEST_*` variables | Bazel | request start |
| Make path variables absolute against the path base: `HOME` (if set and relative), `TEST_SRCDIR`, `TEST_TMPDIR`, `RUNFILES_DIR`, `JAVA_RUNFILES`, `PYTHON_RUNFILES`, `XML_OUTPUT_FILE`, `TEST_SHARD_STATUS_FILE`, `TEST_PREMATURE_EXIT_FILE`, `TEST_WARNINGS_OUTPUT_FILE`, `TEST_INFRASTRUCTURE_FAILURE_FILE`, `TEST_LOGSPLITTER_OUTPUT_FILE`, `TEST_UNUSED_RUNFILES_LOG_FILE`, `TEST_UNDECLARED_OUTPUTS_DIR`, `TEST_UNDECLARED_OUTPUTS_ANNOTATIONS_DIR` | Bazel | request start |
| Prepend the test's absolute working directory (`TEST_SRCDIR/TEST_WORKSPACE`, or the path base under `RUNTEST_PRESERVE_CWD`) to `PATH`; the wrapper prepends `.` after it changes into that directory | Bazel | request start |
| Leave `TEST_UNDECLARED_OUTPUTS_MANIFEST`, `_ZIP` and `_ANNOTATIONS` out of the request env | Bazel | request start |
| Fail the test if `RUNFILES_DIR` does not exist | Bazel | request start |
| Create `TEST_TMPDIR` (empty), the shard-status, XML, undeclared-outputs and annotations directories | Bazel | request start |
| Decide what to do with request environment variables it cannot apply (see [Environment](#environment)) | Runner | during the request |
| Run the test with the request env merged over the base env, minus `TEST_OUT_PATH` and the worker's runfiles variables; a runner that runs tests inside its own process honors the intent of each variable instead (see [Sandboxing and isolation](#sandboxing-and-isolation)) | Runner | during the request |
| Run the test in `TEST_SRCDIR/TEST_WORKSPACE`, unless `RUNTEST_PRESERVE_CWD` is set | Runner | during the request |
| Give the test an empty stdin | Runner | during the request |
| Send the test's stdout and stderr to `TEST_OUT_PATH` | Runner | during the request |
| Test filtering (`TESTBRIDGE_TEST_ONLY`), sharding (including touching `TEST_SHARD_STATUS_FILE`), `XML_OUTPUT_FILE`, warnings, premature-exit and infrastructure-failure files, `TEST_RANDOM_SEED`, `TEST_RUN_NUMBER` | Runner, or the test framework it runs | during the request |
| Kill the test's child processes when the test ends or is cancelled | Runner | during the request |
| Report the exit code in `WorkResponse.exit_code`, with 128+N for a test killed by signal N | Runner | during the request |
| Isolate tests from each other and reset state between them | Runner | during the request |
| Check and delete the premature-exit file; check the shard-status file | Bazel | after the spawn (existing) |
| Append `WorkResponse.output` and Bazel's own messages to `test.log` | Bazel | after the spawn (partially existing) |
| Package undeclared outputs: manifest, annotations, and the zip under `--zip_undeclared_test_outputs` (see [Undeclared outputs](#undeclared-outputs)) | Bazel | after the spawn (new in both modes) |
| Generate `test.xml` if the runner did not write it | Bazel | after the spawn (existing) |

Notes:

- The spawn's environment is the complete single-shot test environment, as today. It feeds the
  action cache key. Bazel does not put per-request absolute paths, `TEST_OUT_PATH`, `USER` or
  `BAZEL_TEST` into it, so they do not split the cache.
- The spawn's environment does not feed the WorkerKey: it holds per-target values such as
  `TEST_TARGET` and `TEST_SRCDIR`, which would give every target its own worker. The WorkerKey
  uses the base env from the spawn's worker settings instead (see
  [Worker settings](#worker-settings)).
- Bazel already sets `HOME` to `TEST_TMPDIR` in the test environment, in both modes. Users can
  override it with `--test_env=HOME=...` or unset it with `--test_env==HOME`. The wrapper only
  makes a relative `HOME` absolute, and so does Bazel in persistent mode.
- Duties that are not needed in persistent mode: coverage and `--run_under` (always single-shot),
  `TEST_SHORT_EXEC_PATH` and `BUILD_EXECROOT` (used for `bazel run` and coverage), and the
  wrapper's runfiles shim (the runner resolves runfiles itself, through the worker's and the
  request's runfiles variables; see [Environment](#environment)).

### Request hooks

The request-start and request-end duties are test logic, so they stay in the test strategy
(`StandaloneTestStrategy`), which already does the after-the-spawn checks. The worker strategy
does not learn about tests. Instead, the test strategy attaches a *request hook* to the test
spawn, and the worker strategy calls it at two points:

- **prepare:** after the worker strategy has prepared the worker's sandbox
  (`Worker.prepareExecution`) and before it sends the request. The hook receives the path base
  and the worker's log directory, and returns the request's `environment`. It does every
  request-start duty in the table above.
- **finish:** after the worker strategy has received the response and before it copies outputs
  out of the sandbox (`Worker.finishExecution`). The hook receives the response and does every
  request-end duty. No duty needs it in this proposal: undeclared-output packaging, its only
  earlier use, is now a separate spawn (see [Undeclared outputs](#undeclared-outputs)). The test
  strategy's finish hook does nothing. It is kept as an extension point for later duties that
  have to run inside the worker's sandbox before outputs are copied out.

Rules:

- The hook describes a request, not a test. This proposal attaches it only to test spawns.
- A spawn without a hook runs in the worker strategy exactly as today.
- Strategies other than the worker strategy ignore the hook. In single-shot mode the wrapper does
  these duties.
- If prepare fails, Bazel does not send the request. The test fails with the hook's error, and
  the worker is kept, because it has not seen the request.
- If finish fails, the test fails with the hook's error. The worker is kept.
- Whether finish runs after a timeout or a cancelled request depends on the timeout option
  chosen (see [Timeouts](#timeouts)).

### Worker settings

The hook describes one request. What belongs to the worker, and so follows the worker's lifetime,
is in a second, generic spawn attribute, the *worker settings*. The test strategy attaches both to
the test spawn. The worker settings hold:

- **The base env.** The test strategy records it when it builds the spawn: the policy constants
  and the `--action_env` values, the "Base env: yes" rows of the table in
  [Environment](#environment) apart from the ones the worker strategy adds. The worker strategy
  applies local environment rewriting to it, starts the worker with it, and uses it for the
  WorkerKey in place of `spawn.getEnvironment()`.
- **A per-worker log directory** (see [Test log and test.xml](#test-log-and-testxml)). When the
  settings ask for one, the worker strategy creates it when it starts the worker, keeps it
  writable in every sandbox mode, and deletes it when the worker is destroyed. It passes the
  directory's path to the prepare hook, and does not know what the hook writes there.

Rules:

- `WorkerParser` keys a spawn without worker settings on `spawn.getEnvironment()`, and creates no
  log directory for it, as today.
- Strategies other than the worker strategy ignore the worker settings.
- This proposal attaches worker settings only to test spawns. Other workers can use them later,
  for example to keep per-target variables out of their WorkerKey.

### Path bases

| Mode | Path base |
| --- | --- |
| Unsandboxed | the execroot |
| Sandboxed, hardened sandboxed | the worker's sandbox directory |

Bazel creates `TEST_TMPDIR` and the output directories under the path base. In sandboxed modes
the sandbox is cleaned before each request, which also cleans up after the previous test.

## Environment

Bazel computes the test environment as it does today, then applies the changes the wrapper would
make (table above). The result is the *test-visible environment*: what the wrapper would start the
test with, apart from the test-system variables described below. Bazel sends all of it in
`WorkRequest.environment`.

| Origin | Example | Base env | Request env |
| --- | --- | --- | --- |
| Policy constants | `TZ=UTC`, `LANG` | yes | yes |
| `--action_env` | `PATH` | yes | yes |
| Local environment rewriting | `TMPDIR`, `DEVELOPER_DIR`, `SDKROOT` | yes | yes |
| `--test_env`, rule `env` | user values | no | yes |
| Per-test setup | `TEST_TARGET`, `HOME`, shard and run variables, `TESTBRIDGE_TEST_ONLY` | no | yes |
| Wrapper-derived | `BAZEL_TEST`, `USER`, `GTEST_*` | no | yes |
| Worker runfiles | the runner's own `RUNFILES_DIR` and `RUNFILES_MANIFEST_FILE` | yes | no; the request carries the test's runfiles variables |
| Hidden | `TEST_UNDECLARED_OUTPUTS_MANIFEST`, `_ZIP`, `_ANNOTATIONS` | no | no |
| Wrapper only | `TEST_RUNNER_PARAM_FILE`, `INCOMPATIBLE_TEST_UNDECLARED_OUTPUTS_SPAWN` | no | no; Bazel reads the param file itself, and the wrapper doesn't run |
| Persistent only | `TEST_OUT_PATH` | no | yes; not passed to the test |

Rules:

- The base environment holds only values that are the same for every test that can share a
  worker. A change to `--action_env` therefore starts a new worker, which matches the action key.
- Bazel takes the base environment from the spawn's worker settings, not from the spawn's
  environment (see [Worker settings](#worker-settings)).
- The request environment repeats the base values, except the worker runfiles variables. Where a
  key is in both, the request value wins.
- The runner removes the worker runfiles variables from its base environment, then merges the
  request environment over it, as any worker does with `WorkRequest.environment`. Because the
  request repeats every other base value, the result is exactly the test-visible environment, and
  Bazel never needs to unset a variable for a test.
- `TEST_OUT_PATH` is a reserved name. The runner removes it from the environment it gives the
  test.

Most of the test-visible environment is the same in every mode and under every strategy. The
exceptions are *test-system variables*: variables that describe how the test system runs the test,
not the test itself. Whether they are set can change with the execution strategy or with
persistent mode. They are the last three rows of the table:

- `TEST_UNDECLARED_OUTPUTS_MANIFEST`, `_ZIP` and `_ANNOTATIONS` name files that the test system
  writes after the test (see [Undeclared outputs](#undeclared-outputs)). The single-shot env keeps
  them because existing tests might read them. The persistent request env leaves them out.
- `TEST_RUNNER_PARAM_FILE` tells the wrapper which argument to rewrite, and
  `INCOMPATIBLE_TEST_UNDECLARED_OUTPUTS_SPAWN` tells it not to package undeclared outputs (see
  [Undeclared outputs](#undeclared-outputs)). The wrapper removes both before it starts the test.
- `TEST_OUT_PATH` names the per-worker log in persistent mode. The runner removes it before it runs
  the test.

Tests SHOULD NOT depend on test-system variables. Every other variable in the table is set the
same way in both modes.

`TMPDIR` and `TEST_TMPDIR` are different directories:

- `TMPDIR` is the temporary directory of the persistent worker process. Bazel's worker strategy
  sets it when it starts the worker, through the local environment rewriting that Bazel applies to
  every local spawn (which also sets `DEVELOPER_DIR` and `SDKROOT` on macOS). It is part of the
  base env, so it is the same for every test the worker runs.
- `TEST_TMPDIR` is the temporary directory for one test request. The test system sets it, and
  Bazel creates it empty before each request (see the duty table above). A test that needs files
  no other test can see uses `TEST_TMPDIR`.

The worker process and each test request also have separate runfiles:

- **The worker's runfiles** are the runner's own runfiles: the runfiles of `worker_executable`'s
  `FilesToRunProvider`, which are already in the WorkerKey. Bazel's worker strategy already stages
  this tree for every worker, but it does not tell the worker where the tree is: today a worker
  finds its runfiles from its own path. For persistent test workers, Bazel also sets
  `RUNFILES_DIR` and, when a runfiles manifest exists, `RUNFILES_MANIFEST_FILE` in the worker's
  base env when it starts the worker. The values are relative to the worker's working directory
  (the execroot, or the worker's sandbox directory), so they are the same for every test that can
  share the worker. The runner makes them absolute at startup and uses them to find its own files,
  including path-valued `worker_args`.
- **The test's runfiles** are the runfiles of the test target, which include the runner. Bazel sets
  `RUNFILES_DIR`, `TEST_SRCDIR` and the other runfiles variables in each request's env, as the
  wrapper would. The runner MUST resolve `test_inputs`, path-valued `test_args` and every other
  test file through the request's variables, never through the worker's, and MUST NOT pass the
  worker's runfiles variables to the test.

In single-shot mode there is only one process, so the test's runfiles variables serve both
purposes.

A runner applies a variable by honoring its intent. That need not mean setting it in a process
environment: a runner that runs tests inside its own process applies `TEST_TMPDIR`, for example,
by using it as the test's temporary directory (see
[Sandboxing and isolation](#sandboxing-and-isolation)).

Some variables cannot be applied per test by every runner. For example, a runner that reuses a
JVM cannot change `JAVA_TOOL_OPTIONS` for a JVM that is already running. Bazel does not classify
variables. The runner decides what to do with each one. For a variable it cannot apply, it MUST
either:

- print an error to `TEST_OUT_PATH` and fail the test; or
- ignore a variable that makes no sense for how it runs tests. If it does, it MUST name every
  ignored variable in the test log, so a difference between persistent and single-shot results
  can be traced back to it.

## Test log and test.xml

Bazel produces `test.log` in both modes, and generates `test.xml` when the runner does not write
it. In persistent mode:

1. When the worker starts, Bazel creates a log directory for it. The directory is owned by Bazel
   and is writable by the worker from the start, in every mode.
2. At request start, Bazel creates a new file in that directory, writes the same header the
   wrapper writes, and sets `TEST_OUT_PATH` to the file's absolute path:

   ```
   exec ${PAGER:-/usr/bin/less} "$0" || exit 1
   Executing tests from //pkg:target
   -----------------------------------------------------------------------------
   ```

3. The runner opens the file for appending, never truncates it, and sends the test's stdout and
   stderr there. Before it sends the `WorkResponse`, it MUST make sure that the test and all its
   children have stopped writing.
4. While the test runs, `--test_output=streamed` follows the file. Today the test strategy starts
   following `test.log` before the spawn runs, but in persistent mode `test.log` exists only after
   the response. So in persistent mode the prepare hook starts following `TEST_OUT_PATH` after it
   writes the header, and the test strategy stops after the response and before it copies the
   file into `test.log`, so no output is printed twice. Streamed output forces
   `--test_strategy=exclusive` and disables sharding, but it does not force a local spawn, so
   streamed tests can still run persistently.
5. After the response, Bazel copies the file into `test.log`, then appends `WorkResponse.output`
   and its own messages, as it does today (see [Test log copy](#test-log-copy)).

The runner MUST write the test's output to `TEST_OUT_PATH`, and SHOULD use `WorkResponse.output`
only for its own diagnostics. The runner's stdout is the protocol channel and its stderr goes to
the worker log, which users do not normally see. Bazel appends whatever `WorkResponse.output`
holds to `test.log`, so a runner that puts test output there still produces a log, but that output
is held in memory, limited to 2 GB, has to be UTF-8, and does not stream.

The log directory is shared by every test the worker runs, so a test can read or write log files
of earlier tests on the same worker. Bazel deletes each file after copying it and
deletes the directory when the worker is destroyed.

A per-worker directory is used, rather than a path per test, for these reasons:

- **The hardened worker sandbox fixes its writable paths when the process starts.** A per-test log
  path cannot be made writable later.
- **Log paths are not known when the worker starts.** `test.log` paths depend on the target, the
  configuration and the attempt.
- **Making `bazel-testlogs` writable would expose every test's logs to every test.** The
  per-worker directory exposes only logs of earlier tests on the same worker, until Bazel copies
  and deletes them.
- **One mechanism for every mode.** The runner contract is the same unsandboxed, sandboxed and
  hardened, and stays the same for the multiplex modes in version 2.
- **It follows existing practice.** Sandboxed workers already have a per-worker temporary
  directory that survives cleanup between requests.

Other log designs are in [Logs and outputs](#logs-and-outputs).

## Undeclared outputs

Today the wrapper packages undeclared outputs after the test exits. It writes `MANIFEST`, with one
line per file giving its path, size and MIME type. It concatenates the `*.part` and `*.pb` files in
the annotations directory into `ANNOTATIONS` and `ANNOTATIONS.pb`. Under
`--zip_undeclared_test_outputs` it zips the directory into `outputs.zip` and deletes the
originals. `test-setup.sh` and `tw.exe` each have their own copy of this code, and the copies
differ: a zip failure fails the test in both, a manifest or annotations failure fails it only in
`tw.exe`, and `tw.exe` writes `MANIFEST` only under `--zip_undeclared_test_outputs`.

This proposal moves packaging out of both wrappers into a separate spawn, the *undeclared-outputs
spawn*, which the test strategy runs in both modes. It is modeled on the test.xml spawn.

**Incompatible flag.** The change is behind `--incompatible_test_undeclared_outputs_spawn`,
because it moves files that existing tests can see (see
[Changes for existing builds](#changes-for-existing-builds)):

- With the flag off, the paths, the packaging in the wrappers and the cache keys are as today, and
  Bazel runs no undeclared-outputs spawn. Persistent mode needs the spawn, because the wrapper does
  not run, so every test runs single-shot, and the INFO message names the flag as the reason (see
  [Enabling persistent mode](#enabling-persistent-mode)).
- With the flag on, Bazel uses the paths below, runs the spawn after every attempt, and sets
  `INCOMPATIBLE_TEST_UNDECLARED_OUTPUTS_SPAWN=1` in the single-shot environment. The wrappers skip
  packaging when it is set.
- The flag changes the test action's outputs, so it is a build option, and changing it discards
  the analysis cache.
- The flag follows Bazel's usual incompatible-change process. When it is removed, the packaging
  code and `INCOMPATIBLE_TEST_UNDECLARED_OUTPUTS_SPAWN` are removed from both wrappers.

The spawn:

- **Tool.** A script in `tools/test` on Unix, taken from the `test-setup.sh` code, and a binary on
  Windows, taken from the `tw.exe` code, as `xml.exe` is. Test rules get a new implicit attribute
  for it, and `TestActionBuilder` picks the tool for the execution platform, as it picks
  the test.xml generator today (`$xml_generator_script`, which is `generate-xml.sh`, or
  `$xml_writer`, which is `xml.exe`).
- **Paths.** The test spawn writes its raw files to directories that hold none of the packaged
  files, so that the undeclared-outputs spawn never writes inside its own inputs:
  - Annotations go to a new `test.outputs_annotations` directory, and
    `TEST_UNDECLARED_OUTPUTS_ANNOTATIONS_DIR` names it. Today that variable names
    `test.outputs_manifest`, which also holds `MANIFEST` and `ANNOTATIONS`.
  - Without `--zip_undeclared_test_outputs`, undeclared outputs go to `test.outputs`, as today.
  - Under `--zip_undeclared_test_outputs`, they go to a new `test.outputs_raw` directory, and
    `TEST_UNDECLARED_OUTPUTS_DIR` names it. Today they go to `test.outputs`, which also holds
    `outputs.zip`.

  The test action declares the raw directories as tree artifacts, and the test spawn lists them
  as outputs. Tests that use the variables see the new paths. Tests that build the paths
  themselves from `test.outputs_manifest` or `test.outputs` break under the cases above.
- **Inputs.** The raw directories. Bazel passes their metadata from the output metadata store with
  `withOutputsAsInputs`, as it does for the coverage post-processing spawn. A spawn that runs
  locally fetches the files it needs, so the spawn works under `--remote_download_minimal` and
  `--remote_download_toplevel`. A spawn that runs remotely reads them from the remote cache.
- **Outputs.** `MANIFEST`, `ANNOTATIONS`, `ANNOTATIONS.pb`, and `outputs.zip` under
  `--zip_undeclared_test_outputs`, at the same paths as today. The spawn writes them in place:
  Bazel moves and deletes nothing. `MANIFEST` is written with or without zipping, on every
  platform.
- **When.** After each attempt's test spawn, next to the test.xml spawn. Bazel skips it when both
  raw directories are empty. The wrapper also writes nothing for empty directories.
- **Execution.** The spawn uses the test action's execution info, the `TestRunner` mnemonic and
  fixed resources, as the test.xml spawn does, so the same strategy runs it as the test spawn.
  Bazel removes the worker execution requirements from its execution info, as for the other
  helper spawns (see [Enabling persistent mode](#enabling-persistent-mode)).
- **Raw files.** The raw directories are outputs of the test action, so they stay in
  `bazel-testlogs` and in the action cache and remote cache. Deleting them would make the cached
  action's outputs disagree with the disk. Under `--zip_undeclared_test_outputs`, this means
  `test.outputs_raw` sits next to `test.outputs/outputs.zip`. The BEP reports the same files as
  today, and does not report `test.outputs_raw` or `test.outputs_annotations`.
- **Failure.** If the tool fails to write any packaged file, the attempt fails with the tool's
  error, on every platform.
- **`bazel run`.** There is no test spawn under `bazel run`, so nothing is packaged, as today.
- **Environment.** The single-shot test environment keeps `TEST_UNDECLARED_OUTPUTS_MANIFEST`,
  `_ZIP` and `_ANNOTATIONS`, because existing tests might read them, even though the wrapper no
  longer uses them. The persistent request env leaves them out (see [Environment](#environment)).

**Why every test, in both modes.** Bazel builds the test spawn before it knows which strategy
runs it, so the spawn's outputs cannot depend on the mode, just as its command line cannot (see
[Alternatives considered](#alternatives-considered)). If the wrapper packaged in single-shot mode
and the spawn packaged in persistent mode, the two modes would declare different outputs. They
would then have different action keys and remote action keys, and persistent and single-shot
runs would stop sharing cache entries (see
[Failures, retries and caching](#failures-retries-and-caching) and
[Remote spawns](#remote-spawns)).

The same design also prepares for remote test workers, which a later proposal can add. A
remote executor that runs a test spawn persistently gets the same command line and outputs as a
single-shot run. Bazel runs the undeclared-outputs spawn after it in either case, and that spawn
can run remotely next to the raw files. Bazel doesn't need to know which mode the executor used,
and the executor doesn't need to package anything. If packaging depended on the mode, the
remote-worker design would need one of those.

Consequences:

- One packaging tool per platform, used in both modes. Bazel does not need a third copy in Java,
  and persistent and single-shot runs produce the same files.
- Packaging time no longer counts toward the test timeout. After a timeout, Bazel still packages
  what the test wrote. Under timeout option A (see [Timeouts](#timeouts)), a test that keeps
  running might still be writing while the outputs are packaged.
- Tests that write undeclared outputs or annotations run one more spawn per attempt. Locally this
  adds one process start; the packaging work itself moves out of the test spawn, it isn't added.
  With remote execution it adds one remote action per attempt.
- Under `--zip_undeclared_test_outputs`, storage grows. For a test that writes N bytes of
  undeclared outputs, the local output tree and the remote cache hold N bytes plus the zip,
  instead of only the zip. Without the flag, storage is unchanged.
- Both spawns use the same strategy, so they normally run in the same place. With a remote cache
  and local execution, the raw files are also uploaded. If the two spawns run on different
  machines, the raw files are transferred between them. For example, the remote executor sends
  the spawns to different machines, or the test spawn is a remote cache hit and the
  undeclared-outputs spawn runs locally under Build without the Bytes.
- Turning on `--incompatible_test_undeclared_outputs_spawn` changes every test's cache key once,
  because the test spawn's environment and outputs change.

This change does not depend on the rest of this proposal, and it lands first (see
[Staging](#staging)). Persistent mode needs the flag on.

## Sandboxing and isolation

**Isolation.** cwd, environment, file descriptors, `HOME`, signal handling and process groups
belong to a whole process, not to one test. In every mode, a runner MAY
run each test in a process it starts with the request's environment, working directory and file
descriptors, or MAY run tests inside its own process.

- A runner that runs tests inside its own process MUST still honor the intent of each request
  variable, even when it does not apply it as a process environment variable. For example, it
  uses the request's `TEST_TMPDIR` as the test's temporary directory, writes `test.xml` to the
  request's `XML_OUTPUT_FILE`, runs only the shard given by `TEST_SHARD_INDEX`, and resolves the
  test's relative paths against the request's working directory, not its own.
- A variable whose intent the runner cannot honor is a variable it cannot apply (see
  [Environment](#environment)): the runner fails the test, or ignores the variable and names it in
  the test log.
- A runner that runs tests inside its own process MUST document which Test Encyclopedia guarantees
  it weakens.
- In every mode, test code MUST NOT write to the runner's stdout or read the runner's stdin. Either
  would corrupt the protocol.

How a runner keeps tests apart, and how it cuts their startup cost, is its own choice and depends
on its language. Not every runner runs JVM tests. Some strategies a runner can use:

- Fork each test from a warmed-up parent process, where the runtime can fork safely.
- Restore each test from a checkpoint of a warmed-up process, for example with CRaC on the JVM.
- Start a fresh process for each test, and cut that process's startup cost with a cache such as
  JVM class-data sharing.
- Run tests inside its own process, and reset the state it knows about between tests.

Bazel doesn't depend on which strategy a runner uses. Each one MUST still meet the
[Requirements for runner authors](#requirements-for-runner-authors).

**Non-hardened sandboxing.** Sandboxed workers stage inputs into a separate directory, but they
do not confine the filesystem. A test can read and write outside its sandbox.

**Hardened sandboxing.** Hardened sandboxing uses linux-sandbox, so it exists only on Linux.
Today `--experimental_worker_sandbox_hardening` makes every hardened worker fail to start on
macOS, because Bazel embeds a stub linux-sandbox there. Persistent test workers get no special
handling: they fail on macOS under that flag in the same way, and the fix for build workers, a
separate change, fixes them too. Without the flag, unsandboxed and sandboxed persistent test
workers work on macOS as they do on Linux.

Under `--experimental_worker_sandbox_hardening` on Linux:

- the worker always runs in a network namespace with no network, so tests tagged
  `requires-network` run single-shot instead;
- `/tmp` and `TMPDIR` are shared by every test the worker runs. `TEST_TMPDIR` points at the
  per-test directory, so tests that use it do not share files (see [Environment](#environment)).

## Failures, retries and caching

| Case | Result | Cached | Worker |
| --- | --- | --- | --- |
| Response with exit code 0 | PASSED | as single-shot | kept |
| Response with a non-zero exit code | FAILED | as single-shot | kept |
| Runner exits or closes stdout while this request is running | FAILED, "test runner exited" | no | discarded |
| Response cannot be parsed (for example, test code wrote to the runner's stdout) | FAILED, "test runner exited" | no | discarded |
| `was_cancelled` set without a cancel request | FAILED, "test runner exited" | no | discarded |
| Test killed by signal N | FAILED, exit code 128+N | as single-shot | kept |
| Runner exited after a complete response | not a test result | n/a | replaced before the next request |

Bazel treats a response with exit code 128+N as it treats a single-shot test process killed by
signal N: the wrapper re-raises the signal, and both give raw exit code 128+N, the same status and
the same caching. `--experimental_local_retries_on_crash` does not apply to persistent tests.

For a persistent test spawn, the worker strategy reports the "test runner exited" cases as a
failed spawn result, not as an exception, so that the test strategy records a failed attempt and
retries it as it does for any failed test.

In the "test runner exited" cases, Bazel appends the end of the worker log to the test's log.
Those results are not cached: the runner did not return a verdict on the test, so the result says
nothing about the test itself, and the cause might be state left by an earlier test. A complete
response is the runner's verdict, and Bazel trusts it as it trusts a single-shot exit code (see
**Caching** below).

A runner MAY exit on purpose after it has written and flushed a complete response, for example
when it detects state it cannot reset. That is not a failure: Bazel starts a new worker for the
next request.

**Retries.** Failed attempts are retried only through `--flaky_test_attempts`. A retry is an
ordinary request: it uses the same WorkerKey as the failed attempt and can run on any worker in
that pool, including the one that ran the failed attempt. The retry does not get a fresh process
unless the failure discarded the worker (see the table above). When the failed attempt ran on a
reused worker, Bazel says so in the retry's log and in the Build Event Protocol.

**Caching.** Persistent results are cached the same way as single-shot results, and the two share
cache entries, including remote cache uploads from local runs (see [Remote spawns](#remote-spawns)).
Bazel trusts PASSED and FAILED results from a complete response because the runner MUST isolate
tests from each other (see [Requirements for runner authors](#requirements-for-runner-authors)).
A runner that lets one test's state change another test's result has a bug, and the fix belongs
in the runner, not in Bazel. Until it is fixed, such a runner can put a result in the local or
remote cache that a single-shot run would not reproduce. The runner's files are inputs of every
test that uses it, so releasing a fixed runner also invalidates the results it cached. Bazel does
not try to detect leaks. It records worker reuse in the log and in the BEP fields listed under
Reporting, so a suspect result can be traced to the worker that produced it.

**Reporting.** The BEP `TestResult.execution_info` of each attempt records:

- `strategy`, an existing field, which is `worker` when the attempt ran persistently;
- `worker_id`, a new field: the ID of the worker process that ran the attempt;
- `worker_prior_requests`, a new field: how many requests that worker had served before this one.

Single-shot attempts leave the new fields unset. Users and BEP tools use these fields to trace a
suspect result to the worker that produced it, and to find the tests that ran on that worker
before it. Worker IDs are unique for the lifetime of the Bazel server, and a worker can serve
several invocations, so tracing works across the invocations of one server. The ID is also in the
worker's log file name. Time spent waiting for a free worker is reported separately from test
time, using the existing spawn metrics.

## Timeouts

**This is unresolved.** The option will be chosen before this proposal is accepted, and before
any implementation change is sent for review, so that Staging builds toward one known behavior
(see [Staging](#staging)). The following applies whichever option is chosen:

- The worker strategy enforces the deadline while it waits for the response, and reports a
  request that passes it as a timed-out spawn result. The test strategy already reports such a
  result as TIMEOUT.
- Test status is TIMEOUT, the exit code is 142 (128 + SIGALRM, as for a single-shot timeout), and
  the `test.xml` fallback runs with that code.
- If `supports_cancellation = True`, Bazel sends a cancel request at the timeout. Today Bazel
  cancels a worker request only for a sandboxed worker, under `--experimental_worker_cancellation`,
  for a spawn with `supports-worker-cancellation`. Test requests need none of these.
- Runners SHOULD implement cancellation.
- `TEST_TIMEOUT` is in the request env, so runners can enforce their own timeout.
- A retry after a timeout does not run on the worker that timed out: options B and C kill it, and
  option A does not reuse it until its late response arrives.

The options for a runner that does not finish by the timeout:

| Aspect | A: report, never kill | B: kill after a grace period | C: kill at the timeout |
| --- | --- | --- | --- |
| Behavior | Report TIMEOUT. Discard any later response. Never kill the worker. | Cancel, wait for a grace period (for example `--local_termination_grace_seconds`), then kill the worker. | Kill the worker at the timeout, without a cancel. |
| Worker | Kept; not reused until its late response arrives. | Killed. | Killed. |
| Resources | The process and its pool slot stay held. If enough tests hang, later tests for that WorkerKey wait for `--worker_max_instances`. | Released after the grace period. | Released at once. |
| Late writes | The test can keep writing to its log file and, if unsandboxed, to output directories. | Until the kill. | None. |

Version 2 adds a multiplex row to this table (see
[Version 2: multiplex workers](#version-2-multiplex-workers)). The option chosen for version 1
has to work for that row too, so that version 2 does not need a different timeout behavior.

## Protocol changes

**`WorkRequest.environment`.** A new field is added to `WorkRequest` in `worker_protocol.proto`:

```proto
  // Environment variables for this request.
  //
  // These variables are merged with the environment the worker was started
  // with. They override any variables with the same name.
  //
  // Bazel sends this field to persistent test workers (workers started for a
  // test rule that returns PersistentTestInfo). For them it holds every
  // variable of the test's environment, including the ones that are also in
  // the worker's start environment, and the runner applies the merged
  // result to the test, honoring the intent of each variable even when it
  // runs the test inside its own process.
  map<string, string> environment = 7;
```

Bazel
sets the field only on requests to persistent test workers. The field has the same merge meaning
for every worker, so a later change can send per-request environment variables to other workers
without changing it, and one worker binary can serve both test and non-test requests.

The worker-side JSON readers drop keys they do not know, so they are updated to read
`environment` and `cancel` before persistent mode lands, in Bazel and in the published
`bazel_worker_java` module (see [Staging](#staging) and
[JSON worker message readers](#json-worker-message-readers)). A JSON runner MUST read the keys
that [Requirements for runner authors](#requirements-for-runner-authors) lists.

**Reserved names.** `--persistent_worker` is reserved in test arguments (see
[Validation](#validation)). `TEST_OUT_PATH` is a reserved environment variable.

## Requirements for runner authors

A runner MUST:

- behave as an ordinary test binary unless started with `--persistent_worker`, reading per-test
  arguments from the param file;
- decide its mode only from its startup arguments, and accept worker extra flags after
  `--persistent_worker`;
- give the test `WorkRequest.environment` merged over its base environment, and remove
  `TEST_OUT_PATH` and the worker's runfiles variables from what it gives the test;
- find its own files, including path-valued `worker_args`, through the worker's runfiles
  variables, and the test's files, including `test_inputs` and path-valued `test_args`, through
  the request's (see [Environment](#environment));
- either fail the test with an error, or ignore and name in the log, any request variable it
  cannot apply;
- run the test in `TEST_SRCDIR/TEST_WORKSPACE` unless `RUNTEST_PRESERVE_CWD` is set, with an empty
  stdin;
- append the test's stdout and stderr to `TEST_OUT_PATH`, and make sure nothing is still writing
  to it before sending the response;
- honor test filtering, sharding (including the shard-status file), `XML_OUTPUT_FILE` and the
  other Test Encyclopedia variables, as a test framework would in single-shot mode;
- kill the test's child processes when the test ends or is cancelled;
- report the exit code, using 128+N for a test killed by signal N;
- keep test code away from its own stdin and stdout;
- if it uses `requires_worker_protocol = "json"`, read `WorkRequest.environment`, and `cancel`
  when it sets `supports_cancellation = True`, for example by using an updated JSON reader;
- isolate tests from each other, so that no state left by one test changes the result of a later
  test on the same worker;
- if it runs tests inside its own process, in either mode, honor the intent of every request
  variable and document which Test Encyclopedia guarantees it weakens.

A runner MUST NOT:

- repeat duties Bazel does in persistent mode, such as writing the log header;
- package undeclared outputs, in either mode;
- repeat duties the wrapper does in single-shot mode.

A runner SHOULD:

- implement cancellation and set `supports_cancellation = True`;
- exit after a complete response when it detects state it cannot reset;
- use `WorkResponse.output` only for its own diagnostics (see
  [Test log and test.xml](#test-log-and-testxml));
- use `WorkRequest.inputs` digests, keyed by exec path, to decide when cached state is stale (see
  [Fields](#fields)).

## Risks and mitigations

| Risk | Mitigation or accepted limit | Owner |
| --- | --- | --- |
| State left by one test changes a later test's result, and the wrong result is cached and shared with single-shot runs. | The runner MUST isolate tests, and a leak is a runner bug. The runner's files are inputs of every test, so releasing a fixed runner invalidates the results it produced (see [Failures, retries and caching](#failures-retries-and-caching)). A runner SHOULD exit after a complete response when it detects state it cannot reset. | Runner |
| A test reads data that an earlier test on the same worker left behind: files in `/tmp` or `TMPDIR`, log files in the worker's log directory, or memory. | Accepted. `TEST_TMPDIR` is per test, and Bazel deletes each log file after copying it (see [Test log and test.xml](#test-log-and-testxml)). Anything else is covered by the isolation requirement. | Runner |
| A test reads or writes files outside its sandbox. | Accepted for unsandboxed and sandboxed workers, as for build workers today. Hardened sandboxing confines the filesystem on Linux (see [Sandboxing and isolation](#sandboxing-and-isolation)). | Bazel |
| Test code writes to the runner's stdout or reads its stdin, which corrupts the protocol or forges a response. | The runner MUST keep test code away from both. A forged response gains a test nothing it couldn't get single-shot by exiting with 0, because Bazel trusts test code in both modes. | Runner |
| A test hangs past its timeout. Under timeout option A, the worker keeps its pool slot, and enough hung tests block later tests with the same WorkerKey. A test that hangs after losing a dynamic-execution race keeps its slot in the same way. | Open question 1, decided before this proposal is accepted (see [Timeouts](#timeouts)). The lost race is accepted, as it is for build workers today (see [Enabling persistent mode](#enabling-persistent-mode)). A runner that implements cancellation limits the damage in both cases. | Bazel, runner |
| Idle workers hold memory. Each distinct runner, `worker_args`, mnemonic and base env has its own pool. In the measurement, 5 workers used 96 child JVMs, and a run with 24 workers ran out of memory (see [Measured results](#measured-results)). | The existing worker limits apply: `--worker_max_instances`, `--experimental_worker_memory_limit_mb`, and `--experimental_total_worker_memory_limit_mb` with `--experimental_shrink_worker_pool`. The runner decides how many child processes it keeps. | Bazel, runner |
| Child processes that a runner starts are not visible to Bazel's scheduler, which counts only the resources the test declares. | Accepted. Bazel's worker memory limits count the worker's whole process tree. A runner that keeps a pool of child processes is responsible for sizing it. | Runner |
| Under hardened sandboxing, the limits set by `--experimental_sandbox_limits` apply to the worker's cgroup, so they cover the runner's own state as well as the current test. | Accepted. A singleplex worker runs one test at a time, so the limit is not shared between concurrent tests. | Bazel |
| Every request lists every input with its digest, and sandboxed workers stage inputs again for each request. | Accepted. This is the same cost build workers pay today. A runner can use the digests to keep its cached state valid. | Bazel |
| Under `--incompatible_test_undeclared_outputs_spawn`, which every test sees: a test that builds the undeclared-outputs paths itself, from `test.outputs_manifest` or `test.outputs`, instead of reading the variables, breaks. Under `--zip_undeclared_test_outputs`, the raw files stay next to the zip, so storage and file count grow. Each attempt that writes undeclared outputs runs one more spawn. | The flag lets users migrate before it flips. To migrate, read `TEST_UNDECLARED_OUTPUTS_DIR` and `TEST_UNDECLARED_OUTPUTS_ANNOTATIONS_DIR`. The storage and spawn costs are accepted (see [Undeclared outputs](#undeclared-outputs)). | Bazel, test authors |
| A runner that isolates tests gains less than the measured runner, and small tests might get slower. | Open question 2 (see [Open questions](#open-questions)). Rules opt in, users can turn persistent test workers off with `--experimental_persistent_test_workers`, and they can exclude a runner with `--experimental_worker_denylist`. | Runner, user |

# Version 2: multiplex workers

Version 1 runs test runners only in singleplex workers, which serve one test at a time per
process. Version 2 adds two modes:

- **Multiplex:** one runner process serves several tests at the same time. This is meant for
  languages where a process per test is expensive.
- **Multiplex-sandboxed:** a multiplex worker that also gives each request its own sandbox
  directory.

Version 2 starts after version 1 has landed (see [Scope](#scope) for the boundary). Everything
in version 1 still applies to multiplex workers. This section lists only what version 2 adds.

## Multiplex provider fields

Version 2 adds two fields to `PersistentTestInfo`. Adding fields to the
provider does not affect rules written for version 1.

| Field | Type | Default | In WorkerKey | Execution requirement | Meaning |
| --- | --- | --- | --- | --- | --- |
| `multiplex` | bool | `False` | yes | `supports-multiplex-workers` | The runner can serve concurrent requests in one process. |
| `supports_multiplex_sandboxing` | bool | `False` | yes | `supports-multiplex-sandboxing` | The runner honors `WorkRequest.sandbox_dir`. |

`supports_multiplex_sandboxing = True` without `multiplex = True` is an error. These execution
requirements are still rejected from every source other than the provider (see
[Worker requirements from other sources](#worker-requirements-from-other-sources)).

## Multiplex worker modes

The effective worker mode comes from the provider fields and the existing worker
flags:

| `multiplex` | Flags | Mode |
| --- | --- | --- |
| `False` | `--worker_sandboxing` off for the mnemonic | Unsandboxed |
| `False` | `--worker_sandboxing` on | Sandboxed |
| `False` | `--worker_sandboxing` and `--experimental_worker_sandbox_hardening` | Hardened sandboxed (Linux only) |
| `True` | `--worker_multiplex` (the default) | Multiplex |
| `True` | `--worker_multiplex`, `--experimental_worker_multiplex_sandboxing`, and `supports_multiplex_sandboxing = True` | Multiplex-sandboxed |
| `True` | `--noworker_multiplex` | One of the singleplex rows above |

## Multiplex requests

In addition to the fields in [Persistent](#persistent), each `WorkRequest` has:

- `sandbox_dir`: set for multiplex-sandboxed workers;
- `request_id`: set for multiplex workers.

## Multiplex path bases

Multiplex workers add these rows to [Path bases](#path-bases):

| Mode | Path base |
| --- | --- |
| Multiplex | the execroot |
| Multiplex-sandboxed | `WorkRequest.sandbox_dir` |

## Multiplex test logs

Multiplex workers use the same per-worker log directory as singleplex workers (see
[Test log and test.xml](#test-log-and-testxml)). Because a multiplex worker runs tests at the same
time, a test can read or write the log files of concurrent tests on the same worker, as well as
earlier ones.

## Multiplex isolation and sandboxing

The rules in [Sandboxing and isolation](#sandboxing-and-isolation)
apply to multiplex runners. A multiplex runner that runs tests inside its own process runs them
concurrently, which adds one requirement (see
[Multiplex runner requirements](#multiplex-runner-requirements)).

Multiplex-sandboxed workers, like sandboxed singleplex workers, stage inputs into a separate
directory but do not confine the filesystem. A test can read and write outside its sandbox.

## Multiplex failures and retries

Version 2 adds one row to the table in
[Failures, retries and caching](#failures-retries-and-caching):

| Case | Result | Cached | Worker |
| --- | --- | --- | --- |
| Another request in the same multiplex process caused it to exit | FAILED, "test runner exited while running another test" | no | discarded |

Retries work as in version 1: a retry uses the same WorkerKey as the failed attempt, so with
multiplex it can run in the same process, next to other tests. If that proves to be a problem,
Bazel could add the attempt number to the WorkerKey of retry spawns, so that each retry runs in a
separate process that is discarded after the attempt. This is skipped for now, because it adds a
WorkerKey dimension and a cold start per retry.

## Multiplex timeouts

In addition to [Timeouts](#timeouts):

- Multiplex runners SHOULD implement cancellation, as singleplex runners SHOULD.
- Multiplex test workers are subject to the timeout. Bazel waits for a multiplex response with a
  deadline, as it does for singleplex.

The timeout options have these effects on multiplex workers:

| Aspect | A: report, never kill | B: kill after a grace period | C: kill at the timeout |
| --- | --- | --- | --- |
| Multiplex | Bazel has to track the abandoned request and drain its response. | The kill fails every other test in the process. | Same as B. |

## Multiplex runner requirements

In addition to
[Requirements for runner authors](#requirements-for-runner-authors), a multiplex runner that runs
tests inside its own process MUST keep no per-test state in process-wide settings.

# Alternatives considered

Each entry gives the alternative and the reason it was rejected.

## Provider and rules

- **Set worker execution requirements through `testing.ExecutionInfo`** instead of the
  `worker_key_mnemonic`, `requires_worker_protocol` and `supports_cancellation` fields (and, in
  version 2, `multiplex` and `supports_multiplex_sandboxing`). Rejected because execution info is
  a map of free-form strings. Bazel ignores a key it doesn't know, so a misspelled key would make
  the test run single-shot without any error. Bazel also couldn't require a key, such as the
  mnemonic, or check a value's type. Typed fields put everything a runner needs in one provider,
  and Bazel checks them at analysis time. The cost of the chosen design is that a worker execution
  requirement added to Bazel later needs a matching provider field before test runners can use
  it. Setting these keys any other way is an error
  (see [Worker requirements from other sources](#worker-requirements-from-other-sources)).
- **Extend `ctx.actions.run` with a `test = True` parameter to create test actions.** A rule
  would build the test's command line and execution info itself, so it could run its runner as
  an ordinary worker spawn, with no wrapper and no new provider. Rejected because a test action is
  more than a command line. Sharding, flaky retries, `test.xml`, coverage, `--run_under`,
  test-result caching and the BEP test events all depend on `TestRunnerAction` and the wrapper.
  Each would need a design for test actions that rules create, which is a much larger change than
  a provider and would take much longer to land.
- **Revive `--experimental_persistent_test_runner`** (see [History](#history)). Rejected because
  that runner was embedded in Bazel and tied to the native `java_test`, so it could not serve
  Starlark rules or other languages. Its problems with classpath changes and with dependencies
  shared between the runner and the test came from Bazel owning a Java runner. In this design,
  Bazel provides the mechanism, and each language's rules own their runner.

## Command line and wrapper

- **No wrapper in single-shot mode either.** Coverage, `--run_under`, Windows and remote
  execution all depend on the wrapper. Removing it would need new code in each, including
  strategies that are out of scope.
- **Run the wrapper inside the persistent worker.** The wrapper's environment is fixed when its
  process starts, so it cannot serve per-test values. It would also require every runner to start
  a subprocess for each test, which this proposal does not require.
- **Inline arguments, with a param file only in persistent mode.** The spawn is built before the
  strategy is chosen, so its command line cannot depend on the mode.
- **No param file in either mode,** with Bazel building `WorkRequest.arguments` directly. This
  needs new code in the worker strategy, which today requires a flag file. Keeping the param file
  gives the runner the same arguments in both modes.
- **Remove wrapper arguments by matching file names** (as the prototype matches `test-setup.sh`).
  This misses `tw.exe` and `--run_under`. The runner's position is recorded on the spawn instead.
- **Collect coverage inside the persistent runner.** Rejected because `collect_coverage.sh`
  runs around one test process and post-processes its output for each language (see
  [Scope](#scope)). Collecting coverage persistently would mean reimplementing that work in Bazel
  or in every runner, and separating each test's coverage data inside one long-lived process.
  Coverage runs single-shot instead, where `collect_coverage.sh` works unchanged.

## Choosing runners

- **A separate mnemonic for persistent test spawns.** Keeping `TestRunner` means existing
  `--strategy=TestRunner=...` settings apply unchanged.
- **A test-specific regex flag, `--enable_persistent_test_runners=<regex>`,** matched against
  `worker_key_mnemonic`, instead of the worker allow and deny lists. It keeps choosing test
  runners separate from choosing other workers, but it adds another way to choose workers next to
  `--strategy` and the allowlist. The lists give one mechanism for every worker, and the on/off
  flag still lets users turn off persistent test workers alone.

## Environment variables

- **Put the whole test environment in the WorkerKey.** Per-test values would mean no worker is
  ever reused.
- **A fixed list of test variable names in Bazel's worker code,** naming the per-test variables
  that go in the request env. Rejected because `--test_env` and a rule's `env` attribute can set
  any name, so no list of names can tell per-test values from per-worker ones. The split by
  origin, base env and request env, needs no list (see [Environment](#environment)).
- **A provider field listing variables to include in the WorkerKey.** Bazel would start a new
  worker when those values change. Rejected because it adds a provider field and a second
  WorkerKey input, and every change to a listed value costs a cold start. Only the runner knows
  which variables it can apply to each test, and it already has a way to handle the rest: it
  fails the test, or ignores the variable and names it in the log (see
  [Environment](#environment)).
- **A second meaning for test runners, in which `environment` replaces the base env**, either
  stated in the field's comment or chosen by a separate `environment_is_complete` field. Bazel
  sends every base value in each test request, so merging gives the same result. One meaning
  keeps the protocol the same for all workers.

## Logs and outputs

- **A log file inside the sandbox, declared as a spawn output.** Rejected because spawn outputs
  are copied out only after the request finishes, so `--test_output=streamed` would show nothing
  until the end (see [Test log and test.xml](#test-log-and-testxml)).
- **Return the whole log in `WorkResponse.output`.** This is the simplest for runners. Rejected
  as the way to return test output because the whole log is held in memory, a proto message is
  limited to 2 GB, the field has to be UTF-8, and streamed output would appear only at the end.
- **Run the undeclared-outputs spawn only in persistent mode,** and keep the wrappers packaging
  in single-shot mode, with the code shared between the wrapper and the tool. Tests that don't
  adopt the provider would keep today's spawns, timeout behavior and storage. But the two modes
  would declare different outputs, which the spawn cannot do because it is built before the mode
  is known. The two modes would also stop sharing cache entries. And a later remote-test-worker
  design would need Bazel to learn the mode the executor used, or would need the executor to
  package (see [Undeclared outputs](#undeclared-outputs)).
- **Move the packaged files into place and delete the raw files after the spawn,** so that
  `bazel-testlogs` and the cache hold only today's files. The raw files are outputs of the cached
  test spawn, so deleting them makes the action cache disagree with the disk. Under Build without
  the Bytes there are no local files to move or delete.
- **Package undeclared outputs in Bazel's Java code at request end, in persistent mode only,**
  and keep packaging in the wrappers for single-shot. This avoids an extra spawn and keeps the
  single-shot cache keys. But it adds a third copy of the packaging code, which would have to
  match the other two (MIME detection already differs between `test-setup.sh` and `tw.exe`), and
  it runs on the machine that runs Bazel, after the worker has finished.

## Retries and caching

- **Run flaky retries on a fresh worker**, by adding the attempt number to the WorkerKey of retry
  spawns and discarding that worker after the attempt. This adds a WorkerKey dimension and a cold
  start per retry. Version 2 might add it for multiplex workers (see
  [Version 2: multiplex workers](#version-2-multiplex-workers)).
- **Run flaky retries single-shot.** This needs a non-worker strategy in the list and gives up
  the warm runner for retries.
- **Invalidate the worker after any failure.** The retry would not run on the worker that failed,
  but it might still get another reused worker, so it does not guarantee a fresh process.
- **Keep persistent results apart from single-shot results in the cache.** The options are to
  skip remote cache uploads for persistent results, to add a cache-key component for persistent
  mode, or to keep persistent PASSED results in the local cache only. Each treats a runner's
  verdict as less trustworthy than a single-shot exit code. But the runner MUST isolate tests,
  and a leak is a runner bug, so this design trusts the verdict instead. A separate key would also
  make turning persistent mode on or off invalidate results, and would stop persistent and
  single-shot runs from reusing each other's results. Skipping uploads would stop CI jobs that run
  tests persistently from filling the remote cache.

## Scope of version 1

- **Run tests single-shot under dynamic execution.** The worker strategy cannot tell in `canExec`
  whether a spawn is the local branch of dynamic execution, so the test strategy would resolve the
  `TestRunner` strategy list when it builds the spawn, drop the worker execution requirements when
  the first strategy is `dynamic`, and warn. This was meant to avoid stopping a test in the middle
  of a run. But the worker strategy already handles a lost race for singleplex workers, which
  dynamic execution always sandboxes: it cancels if it can and otherwise reads the response in the
  background (see [Enabling persistent mode](#enabling-persistent-mode)). The extra mechanism
  would tie the test strategy to strategy resolution for no gain.
- **Multiplex in the first version.** The duty split and the isolation rules cover multiplex, and
  multiplex runners are needed for languages where a process per test is expensive. But no
  multiplex runner exists, and the multiplex modes have not been measured. Multiplex also adds
  its own isolation rule, crash case, timeout behavior, path base and provider fields. It is
  therefore version 2 (see [Version 2: multiplex workers](#version-2-multiplex-workers)).
- **Let remote persistent workers run test runners in this version.** An executor would start the
  wrapper as the worker, and it would also have to do the request-start duties that Bazel does
  locally. That needs an agreement between Bazel and remote execution services, so it is left to
  a separate proposal (see [Remote spawns](#remote-spawns)).

# Implementation

## Prototype

- Bazel, by John Cater and Antonio Di Stefano:
  [TheGrizzlyDev/bazel at `a2dc06c`](https://github.com/TheGrizzlyDev/bazel/tree/a2dc06cdfed6d5e2819413516117e4bc397d077e)
  (branch `persistent-test-workers`)
- rules_java, by Antonio Di Stefano:
  [TheGrizzlyDev/rules_java at `bb15268`](https://github.com/TheGrizzlyDev/rules_java/tree/bb152685c6840454749095703519ef93175cbc81)
  (branch `persistent-test-workers`)

These are the commits measured in [Measured results](#measured-results).

The prototype implements the provider, its own gating flag (`--enable_persistent_test_runners`),
the `WorkRequest.environment` field, singleplex unsandboxed and sandboxed workers, the param-file
handling in `test-setup.sh`, and a `java_test` runner. The changes this design needs relative to
the prototype are listed in
[Changes required relative to the prototype](#changes-required-relative-to-the-prototype).

## Staging

[Open question 1](#open-questions) (timeouts) will be decided before this proposal is accepted,
and so before any of these steps is sent for review. Steps 6 and 7 implement the chosen option.

In the Files lines, Java paths are relative to `src/main/java/com/google/devtools/build/lib/`, and
Java test files are in the matching directory under `src/test/java/`. Other paths are relative to
the Bazel repository root, except those marked as in `bazelbuild/bazel-worker-api`. Each list says
which files are created; the others are modified.

Version 1:

1. The error for worker execution requirements from sources other than the provider, behind
   `--incompatible_tests_disallow_worker_requirements` (see
   [Worker requirements from other sources](#worker-requirements-from-other-sources)). This is a
   separate change and does not depend on the provider. Step 5 makes the check unconditional for
   tests whose rules return the provider.
   Files (modify): `analysis/test/TestTargetProperties.java`,
   `analysis/test/TestActionBuilder.java`, `analysis/test/TestConfiguration.java`; tests in
   `TestActionBuilderTest.java`.
2. The undeclared-outputs spawn, behind `--incompatible_test_undeclared_outputs_spawn`, with
   `test-setup.sh` and `tw.exe` skipping packaging when the flag is on, and the Test
   Encyclopedia's description of undeclared outputs updated (see
   [Undeclared outputs](#undeclared-outputs)). This is also a separate change, and it can land in
   parallel with step 1. Persistent mode at step 6 works only with the flag on.
   Files:
   - Create: `tools/test/package_undeclared_outputs.sh` and
     `tools/test/windows/package_undeclared_outputs.cc` (the packaging tool; final names are
     settled in code review).
   - Modify: `analysis/starlark/StarlarkRuleClassFunctions.java` (the implicit attribute),
     `analysis/test/TestActionBuilder.java` (reads it; the new directories' tree artifacts),
     `analysis/test/TestRunnerAction.java` (the new directories: deleted before execution,
     declared as spawn outputs, and named in the env), `analysis/test/TestConfiguration.java`,
     `exec/StandaloneTestStrategy.java` (the spawn, and `renameOutputs`), `tools/test/BUILD`,
     `tools/test/BUILD.tools`, `tools/test/windows/BUILD`, `tools/test/test-setup.sh`,
     `tools/test/windows/tw.cc`,
     `src/test/java/com/google/devtools/build/lib/analysis/mock/BazelAnalysisMock.java`,
     `docs/reference/test-encyclopedia.mdx`.
   - Tests: `StandaloneTestStrategyTest.java`, `src/test/shell/integration/test_test.sh`,
     `tools/test/windows/tw_test.cc`, `src/test/py/bazel/test_wrapper_test.py`.
3. The `WorkRequest.environment` field in `worker_protocol.proto`; the JSON request readers updated
   to read `environment` and `cancel`, in Bazel's `JsonWorkerMessageProcessor` and in
   `bazel_worker_java`, with a new release of that module; and Bazel's JSON response reader
   updated to read `wasCancelled` (see
   [JSON worker message readers](#json-worker-message-readers)). This is also a separate change.
   It can land in parallel with steps 1 and 2, and has to land before step 6. Bazel builds its own
   workers from the in-tree proto, so it does not wait for the `bazel_worker_java` release.
   Files:
   - Modify: `src/main/protobuf/worker_protocol.proto`,
     `worker/JsonWorkerMessageProcessor.java`, `worker/JsonWorkerProtocol.java`; in
     `bazelbuild/bazel-worker-api`, its copy of `worker_protocol.proto` and the JSON reader in
     `java/`.
   - Tests: `WorkerTest.java`, and the JSON reader tests in `bazel-worker-api`.
4. The param-file change in both wrappers. The wrappers act only when `TEST_RUNNER_PARAM_FILE` is
   set, so this changes nothing until step 5.
   Files (modify): `tools/test/test-setup.sh`, `tools/test/windows/tw.cc`; tests in
   `src/test/shell/integration/test_test.sh` and `tools/test/windows/tw_test.cc`.
5. The provider, its validation (including `--persistent_worker` in test arguments), the
   structured runner command and the action key, with single-shot only.
   - Bazel writes the param file with a `ParameterFileWriteAction` at analysis time, in
     `TestActionBuilder`, with `ParameterFileType.UNQUOTED`. It is an input of the test action,
     so its contents are in the action key, and `bazel run` builds it. An argument that contains
     a newline is an error for a test whose rule returns the provider.
   - To check a File `worker_executable`, Bazel compares it with the executable of each of the
     rule's attributes declared with `executable = True`. If none matches, the provider is an
     error.
   - Bazel adds the runner, its own runfiles and `test_inputs` to the test's runfiles, adds the
     runner and its runfiles tree to the test action's inputs, and sets `TEST_BINARY` to the
     runner. The runner and its own runfiles become the test spawn's tool files.
   - The provider's execution requirements, with `supports-workers` set to `"1"`, are added to
     the action's execution info, so they are part of the action key. Until step 6,
     `StandaloneTestStrategy` always leaves them off the test spawn, as it does with the flag off
     (see [Enabling persistent mode](#enabling-persistent-mode)), so no worker strategy accepts
     it and every test runs single-shot. Bazel removes them from the helper spawns.

   Files:
   - Create: the provider in `analysis/test` and its Starlark API in `starlarkbuildapi/test`
     (`ExecutionInfo` is the template).
   - Modify: `analysis/RuleConfiguredTargetBuilder.java` (passes the provider to
     `TestActionBuilder`, and rejects it on a non-test rule),
     `analysis/starlark/StarlarkRuleConfiguredTargetUtil.java` (the runner's runfiles and
     `test_inputs`), `starlarkbuildapi/test/TestingModuleApi.java`,
     `rules/test/StarlarkTestingModule.java`, `analysis/test/TestActionBuilder.java` (param file,
     inputs, validation), `analysis/test/TestRunnerAction.java`,
     `analysis/test/TestTargetExecutionSettings.java` (`TEST_BINARY`),
     `analysis/test/TestStrategy.java` (`expandedArgsFromAction`),
     `runtime/commands/RunCommand.java`, `exec/StandaloneTestStrategy.java`.
   - Tests: `TestActionBuilderTest.java`, `TestRunnerActionTest.java`, and a `bazel run` case in
     `src/test/shell/integration/run_test.sh`.
6. Persistent test spawns in singleplex unsandboxed workers, behind
   `--experimental_persistent_test_workers`, and `--experimental_worker_denylist`. This step adds:
   - `--experimental_persistent_test_workers` in `ExecutionOptions`. `StandaloneTestStrategy`
     checks it and the forced single-shot cases it can see
     (`--incompatible_test_undeclared_outputs_spawn` unset, coverage, `--run_under`, Windows),
     and leaves the worker execution requirements off the spawn when any applies.
     `WorkerSpawnRunner.canExec` checks the allow and deny lists, and `requires-network` under
     `--experimental_worker_sandbox_hardening`;
   - the INFO message: the test strategy and `canExec` each post an event with the target and the
     reason, `WorkerModule` collects them (reset in `beforeCommand`), and prints one INFO message
     listing the reasons at the end of the command;
   - the request hooks, with the prepare hook's `environment` added to the request after
     `prepareExecution` (through `request.toBuilder()`), the worker settings and the worker's
     runfiles variables. The request hook and worker settings types live in `actions`, next to
     `Spawn`. The finish hook receives the response's exit code, output and `was_cancelled` as
     plain values, so `actions` does not depend on the worker protocol;
   - for test spawns, `WorkerParser` treats only the last argument as the flag file, as under
     `--strict_flagfiles`, and the worker strategy reads it without expanding `@` lines inside it;
   - the per-worker log directory, `TEST_OUT_PATH`, the copy into `test.log` and deletion of each
     log file, and following the file under `--test_output=streamed`;
   - the timeout, for singleplex workers, as the chosen option describes (see
     [Timeouts](#timeouts));
   - the crash table, with the "test runner exited" cases reported as a failed spawn result and
     the end of the worker log appended to the test's log;
   - the BEP worker fields, and the note in a retry's log when the failed attempt ran on a reused
     worker;
   - keeping persistent test spawns out of remote persistent workers (see
     [Remote spawns](#remote-spawns)): `RemoteExecutionService` skips tool-input marking and the
     persistent-worker properties when `Spawns.isPersistentTestSpawn` is true, which is when the
     spawn records the runner's position;
   - until step 7, a test spawn that would run in a sandboxed worker: `WorkerSpawnRunner.canExec`
     declines it when `--worker_sandboxing`, the per-mnemonic sandboxing setting or path mapping
     would sandbox it, using the same logic as `WorkerParser`, so it runs through the next
     strategy. Under dynamic execution, which `canExec` cannot detect, the local branch fails the
     test with an error saying that sandboxed test workers are not supported yet. Step 7 removes
     both.

   Files:
   - Create: the request hook and worker settings types in `actions`; the single-shot reason
     event in `exec`; `src/test/shell/integration/persistent_test_runner_test.sh`; the reference
     runner, `ExampleTestRunner.java`, and its shared superclass with `ExampleWorker`,
     `ExampleWorkerBase.java`, in the `worker` test directory (see [Testing](#testing)).
   - Modify: `actions/Spawn.java`, `actions/SimpleSpawn.java`, `actions/Spawns.java`,
     `actions/SpawnResult.java` (worker ID and prior-request count), `exec/ExecutionOptions.java`,
     `exec/StandaloneTestStrategy.java`, `analysis/test/TestStrategy.java`,
     `worker/WorkerSpawnRunner.java`, `worker/WorkerParser.java`, `worker/WorkerKey.java` (base
     env), `worker/WorkerFactory.java` and `worker/SingleplexWorker.java` (the log directory),
     `worker/WorkerOptions.java`, `worker/WorkerModule.java`, `remote/RemoteExecutionService.java`,
     `buildeventstream/proto/build_event_stream.proto`, and the `BUILD` files of these packages
     for the new dependencies; in the `worker` test directory, `ExampleWorker.java`,
     `ExampleWorkerOptions.java` and `BUILD`.
   - Tests: `WorkerSpawnRunnerTest.java`, `WorkerParserTest.java`,
     `StandaloneTestStrategyTest.java`, `src/test/shell/bazel/remote/remote_execution_test.sh`,
     and the new shell test with its target in `src/test/shell/integration/BUILD`.
7. Sandboxed and hardened sandboxed workers, with the log directory among the hardened sandbox's
   writable paths. This step also makes the local branch of dynamic execution persistent,
   because Bazel sandboxes every singleplex worker under dynamic execution, and removes the
   step 6 handling of sandboxed test spawns.
   Files (modify): `worker/SandboxedWorker.java`, `worker/WorkerExecRoot.java`,
   `worker/WorkerSpawnRunner.java`; tests in `SandboxedWorkerTest.java` and the step 6 shell test.
8. Documentation, and renaming `--experimental_worker_allowlist` and
   `--experimental_worker_denylist` to `--worker_allowlist` and `--worker_denylist`, with the old
   names kept as aliases.
   Files (modify): `docs/remote/persistent.mdx`, `docs/remote/dynamic.mdx`,
   `worker/WorkerOptions.java`; tests in `src/test/shell/integration/bazel_worker_test.sh`.

`--experimental_persistent_test_workers` defaults to true once all of these hold, and is later
removed:

1. The timeout option chosen for open question 1 is implemented for every worker mode.
2. Open question 2 is answered. A runner that meets the requirements has been measured in
   sandboxed workers, for memory per worker, and on runs after inputs change. On the same tests,
   with the default `--local_test_jobs`, it is no slower than single-shot.
3. Step 7 (sandboxed and hardened sandboxed workers) has landed.
4. At least one language's rules ship a runner that meets the
   [Requirements for runner authors](#requirements-for-runner-authors).
5. One Bazel release has shipped with the flag available, and no cache-correctness bug in
   persistent mode is open. The implementor of this feature decides which open bugs count as
   cache-correctness bugs. A bug in a runner that does not meet the requirements does not count.
6. `--incompatible_test_undeclared_outputs_spawn` defaults to true. Otherwise the default flip would
   leave every test single-shot.

Version 2:

9. The `multiplex` and `supports_multiplex_sandboxing` provider fields, and multiplex workers.
10. Multiplex-sandboxed workers.
11. Documentation updates for the multiplex modes.

Class, method and attribute names, and BEP field numbers, are settled in code review.

## Testing

Unit tests live next to the code each step changes (see the Files lines in [Staging](#staging)).
Integration tests use a *reference runner*: a small Java runner, `ExampleTestRunner.java`, next to
`ExampleWorker` in `src/test/java/com/google/devtools/build/lib/worker`. The two share a
superclass, `ExampleWorkerBase.java`, which holds as much of their code as possible: the
`WorkRequestHandler` setup, the choice of `proto` or `json`, and the controls whose meaning carries
over (`exit_after`, `exit_during`, `poison_after`, `wait_for_cancel`, `worker_protocol`). The
runner runs each test as a child process, and can also be told to hang, write to stdout, or keep
writing after its response.

- Step 1:
  - A worker key from tags, `exec_properties`, `ExecutionInfo`, an execution platform or
    `--modify_execution_info` is an analysis error under
    `--incompatible_tests_disallow_worker_requirements` that names the target and the key.
- Step 2, with the flag off and on, with and without `--zip_undeclared_test_outputs`:
  - With the flag off, no spawn runs, and the wrappers package as today.
  - With the flag on, the packaged files (`MANIFEST`, `ANNOTATIONS`, `ANNOTATIONS.pb` and
    `outputs.zip`) and the outputs the BEP reports match today's Unix behavior, on Unix and on
    Windows (`src/test/py/bazel/test_wrapper_test.py`). `bazel-testlogs` also holds the raw
    directories.
  - A test with no undeclared outputs or annotations runs no undeclared-outputs spawn.
  - A failure to write any packaged file fails the attempt.
  - Each retried attempt keeps its own packaged outputs.
  - The spawn works under `--remote_download_minimal`, with remote execution and with a remote
    cache.
  - Changing the flag discards the analysis cache.
- Step 3:
  - Both JSON request readers return `environment` and `cancel`.
  - Bazel's JSON response reader returns `wasCancelled`.
- Step 4:
  - The wrapper makes the runner's `@<paramfile>` argument absolute only when it matches
    `TEST_RUNNER_PARAM_FILE`, and removes `TEST_RUNNER_PARAM_FILE` from the test's environment.
  - Other `@...` arguments and the file's contents are unchanged.
  - With `TEST_RUNNER_PARAM_FILE` unset, the wrapper behaves as today.
- Step 5:
  - Each error in [Validation](#validation) fails the build, including a non-test rule returning
    the provider, a File `worker_executable` that is not from an executable attribute,
    `--persistent_worker` in `worker_args` (string and `Args`), `test_args`, `args` or
    `--test_arg`, and an argument that contains a newline.
  - A worker key from any other source is an error for a test whose rule returns the provider,
    without `--incompatible_tests_disallow_worker_requirements`.
  - `TEST_BINARY` is the runner's runfiles path, and the runner and `test_inputs` are in the test's
    runfiles.
  - Under `bazel run`, the test runs the single-shot command line with its param file.
  - Helper spawns carry no worker keys.
  - The provider is validated, the action's execution info holds the worker requirements, and the
    test spawn carries none, so the test runs single-shot.
- Step 6, in unit tests:
  - Each request-start duty in [Per-test duties](#per-test-duties) has a test: the request env is
    split by origin; the listed path variables are absolute and `PATH` starts with the test's
    working directory; `BAZEL_TEST`, `USER` and the `GTEST_*` aliases are set; the hidden
    `TEST_UNDECLARED_OUTPUTS_*` variables and the wrapper-only variables are absent;
    `TEST_OUT_PATH` is set and the worker's runfiles variables are only in the base env; a missing
    `RUNFILES_DIR` fails the test; `TEST_TMPDIR` is empty before each request; the log starts with
    the header.
  - A test argument that starts with `@` reaches the runner unchanged.
  - The action key is the same with `--experimental_persistent_test_workers` on and off.
  - Two targets with the same runner and `--action_env` share a WorkerKey. A changed runner file
    makes Bazel replace the worker before the next request.
  - With `--incompatible_test_undeclared_outputs_spawn` unset, every test runs single-shot.
  - A spawn without a request hook is unchanged. A prepare or finish hook failure fails the test
    and keeps the worker.
  - A spawn without worker settings is keyed as today, and its worker gets no log directory.
  - The allow and deny lists: the denylist wins, and both apply to build workers.
  - Until step 7, a test spawn that `--worker_sandboxing`, a per-mnemonic sandboxing setting or
    path mapping would sandbox runs through the next strategy, and under dynamic execution the
    local branch fails with the "not supported yet" error.
  - The test log has the header, then the test's output, then `WorkResponse.output`, then
    Bazel's messages. The per-test log file is deleted after the copy, and the log directory when
    the worker is destroyed.
  - With `--experimental_remote_mark_tool_inputs` set, the remote action of a persistent test
    spawn has no `persistentWorkerKey`, no `persistentWorkerProtocol` and no tool-input markers.
    With it unset, the remote action key is the same as with it set.
- Steps 6 and 7, in integration tests with the reference runner, for each worker mode that the
  step supports (step 6: singleplex unsandboxed) and for `proto` and `json`:
  - `--test_output=streamed` prints each line once.
  - Undeclared outputs, shard and premature-exit files, and `test.xml` (from the runner and from
    Bazel) match single-shot.
  - When a failed attempt ran on a reused worker, the retry's log and BEP say so. The BEP worker
    fields are set for persistent attempts and unset for single-shot ones.
  - Each row of the crash table gives its result, cache behavior and worker outcome, including
    `was_cancelled` without a cancel request.
  - Timeouts give status TIMEOUT and exit code 142, and follow the chosen option.
  - Each forced single-shot case runs single-shot, and the INFO message names the reason.
  - Step 7 only: under dynamic execution, the local branch runs in a sandboxed worker. After a
    lost race, with and without cancellation, the worker goes back to the pool and the next test
    on it passes.
  - Step 7 only: in the hardened sandbox, the runner can write the log directory. On macOS, a
    hardened test worker fails to start, as a hardened build worker does.
- Step 8: the old flag names are accepted as aliases.
- Version 2 adds multiplex and multiplex-sandboxed runs of these integration tests, including the
  multiplex crash case and multiplex timeouts.

# Backward-compatibility

Existing builds see two behavior changes, each behind its own incompatible flag: a new analysis
error, and the move of undeclared-output packaging. The other items below are new options, fields
and wrapper code that have no effect until a user sets them or a rule adopts the provider.

## Changes for existing builds

- Under `--incompatible_tests_disallow_worker_requirements`, worker execution requirements on a
  test action that do not come from `PersistentTestInfo` become an analysis error (see
  [Worker requirements from other sources](#worker-requirements-from-other-sources)). Today these
  keys have no effect: the worker strategy skips every test spawn, because test spawns have no
  tool files, and the next strategy in the list runs the test. Such tests fail at analysis once
  the flag is set. To migrate, remove the keys.
- Under `--incompatible_test_undeclared_outputs_spawn`, undeclared outputs are packaged by a
  separate spawn instead of the wrapper, for every test (see
  [Undeclared outputs](#undeclared-outputs)). The packaged files keep their paths, and the BEP is
  the same as today. The effects:
  - `TEST_UNDECLARED_OUTPUTS_ANNOTATIONS_DIR` names a new directory, `test.outputs_annotations`,
    and under `--zip_undeclared_test_outputs`, `TEST_UNDECLARED_OUTPUTS_DIR` names a new
    `test.outputs_raw`. Tests that read the variables are unaffected. Tests that build the paths
    themselves from `test.outputs_manifest` or `test.outputs` break, because the files they write
    there are not packaged. To migrate, read the variables.
  - Under `--zip_undeclared_test_outputs`, the raw files stay in `bazel-testlogs` and in the
    remote cache next to `outputs.zip`. For a test that writes N bytes of undeclared outputs, the
    output tree and the cache hold N bytes plus the zip, instead of only the zip.
  - Each attempt of a test that writes undeclared outputs or annotations runs one more spawn:
    one more process locally, or one more remote action with remote execution.
  - Packaging no longer counts toward the test timeout.
  - Turning the flag on changes every test's cache key once.
  - Changing the flag discards the analysis cache.
  - On Unix, a failure to write `MANIFEST` or `ANNOTATIONS` now fails the attempt. On Windows,
    `MANIFEST` is now written under `--nozip_undeclared_test_outputs`.
- `--experimental_worker_denylist` is new. It has no effect unless set, and when set it also
  applies to build workers. `--experimental_worker_allowlist` now also applies to test runners,
  which changes nothing until a rule adopts the provider. After that, a user who already sets the
  allowlist for build workers gets no persistent test workers until they add the runners'
  mnemonics, which matches the allowlist's meaning.
- Step 8 of [Staging](#staging) renames both lists to `--worker_allowlist` and `--worker_denylist`.
  The old names keep working as aliases.
- `WorkRequest.environment` is a new field. Bazel sets it only on requests to persistent test
  runners, so other workers receive the same requests as today.
- `test-setup.sh` and `tw.exe` gain the param-file change, but they act only when
  `TEST_RUNNER_PARAM_FILE` is set, which Bazel does only for tests whose rules return the
  provider.

## Effects of adopting the provider

- The test's command line changes once (the runner replaces the test executable and a param file
  is added). This changes the test's cache key, whatever `--experimental_persistent_test_workers`
  is set to.
- `TEST_BINARY` is the runner's runfiles path, and the test's runfiles grow by the runner, its own
  runfiles and `test_inputs`.
- Worker execution requirements from any other source are an analysis error for the test, with or
  without `--incompatible_tests_disallow_worker_requirements`.
- `--test_arg=--persistent_worker` is an error for the test.
- The wrapper rewrites the runner's `@<paramfile>` argument. Other `@...` arguments are
  unchanged.
- With `--experimental_persistent_test_workers` unset (the default), the test runs single-shot
  under the single-shot contract. Setting or clearing the flag does not change its cache key.
- When the test runs persistently, its results share cache entries with single-shot results (see
  [Failures, retries and caching](#failures-retries-and-caching)).

# Open questions

1. **Timeout behavior.** Which of options A, B or C applies when a runner does not finish by the
   timeout? See [Timeouts](#timeouts). This will be decided before this proposal is accepted and
   before any implementation change is sent for review.
2. **Speedup of an isolating runner.** The measured runner does not isolate tests, and part of
   its gain comes from state that this proposal requires runners to keep from changing results
   (see [Measured results](#measured-results)). How much faster is a runner that meets the
   requirements? Measuring one needs to cover sandboxed workers, memory per worker, and runs
   after inputs change, and to happen before
   `--experimental_persistent_test_workers` defaults to true (see [Staging](#staging)).

# Appendix: implementation notes

These notes support the design but do not change it.

## Changes required relative to the prototype

| Requirement | Prototype |
| --- | --- |
| Drop `ctx`, which the prototype uses to find the runfiles of a File tool (they now come from the executable attribute), and `worker_tools`, extra tool files in the WorkerKey (the runner's own runfiles replace them); add `supports_cancellation` (and `supports_multiplex_sandboxing` in version 2); make `worker_executable` and `worker_key_mnemonic` required | has `ctx` and `worker_tools` |
| `--experimental_persistent_test_workers` as an on/off execution option; runners chosen with `--experimental_worker_allowlist` and a new `--experimental_worker_denylist` | `--enable_persistent_test_runners` regex as a build option |
| Record the runner's position on the spawn instead of matching `test-setup.sh` by name | matches by name |
| Version 2: persistent test spawns can run in multiplex and multiplex-sandboxed workers | singleplex only |
| Bazel does its request-start duties in the test strategy, through request hooks that the worker strategy calls (the finish hook has no uses in this proposal) | partly in the test strategy |
| Undeclared outputs packaged by a separate spawn in both modes | wrapper packages in single-shot; not packaged in persistent mode |
| Per-worker log directory and `TEST_OUT_PATH` | log returned in `WorkResponse.output` |
| Complete request env, split by origin | name-based list of test variables |
| Coverage and `--run_under` force single-shot | coverage collected in the worker |
| Crash case table | not implemented |
| Timeouts (multiplex timeouts in version 2) | singleplex only |
| `test_args` and `test_inputs` use runfiles paths, and Bazel adds `test_inputs` to the test's runfiles | exec paths |
| The wrapper makes only the runner's `@<paramfile>` argument absolute and does not rewrite the file's contents; same change in `tw.exe` | rewrites path-like entries in the file in place; Unix only |
| A File `worker_executable` that does not come from an executable attribute is an analysis error | falls back to the test's runfiles tree as the worker's tool files, which puts every test-specific file in the WorkerKey |

## JSON worker message readers

On the Bazel side, JSON requests are printed from the proto, so the new field is sent without
further changes. Bazel's JSON response reader, `JsonWorkerProtocol`, reads only `exitCode`, `output`
and `requestId`, so it is updated to read `wasCancelled`. The worker-side JSON request reader,
`JsonWorkerMessageProcessor`, reads only known keys: it does not read `cancel` today, and it will
not read `environment` until it is updated. It exists in two copies: one in Bazel, used by its test
worker `ExampleWorker`, and one published as the
[`bazel_worker_java`](https://github.com/bazelbuild/bazel-worker-api/tree/main/java) module, used by
rule sets such as `rules_android` and `rules_jvm_external`. Both copies are updated to read
`environment` and `cancel`, and a new `bazel_worker_java` is released, in step 3 of
[Staging](#staging), before persistent mode exists. An older `bazel_worker_java` drops both keys, so
a JSON runner built on it does not see the test's environment or cancel requests.
[Requirements for runner authors](#requirements-for-runner-authors) says what a JSON runner has to
read.

## Existing code to reuse

- Streamed output: `StreamedTestOutput`, through `TestStrategy.createStreamedTestOutput`, can
  follow `TEST_OUT_PATH` instead of `test.log`.
- Hardened log directory: `SandboxedWorker.getWritableDirs` fixes the writable paths when the
  worker starts, so Bazel creates the log directory before it starts the worker, as it does for
  the preserved temporary directory in `WorkerExecRoot`.
- Worker-log tail in "test runner exited" messages: `ErrorMessage` with `logFile` and
  `logSizeLimit`, as `WorkerSpawnRunner` uses for build workers.
- Undeclared-outputs spawn: `createXmlGeneratingSpawn`, and `withOutputsAsInputs` as the coverage
  post-processing spawn uses it.
- Lost dynamic-execution races: `WorkerSpawnRunner.finishWorkAsync`, unchanged. It runs only for
  sandboxed workers, which covers every worker under dynamic execution.

## Test log copy

After the response, Bazel copies the per-test log file into `test.log`, then deletes it. The
prepare hook records the file's path for the test strategy. The copy happens before
`StandaloneTestStrategy.writeOutFile` appends `test.err`, which holds `WorkResponse.output`, so
`test.log` holds the test's output before the runner's.

Bazel copies the file instead of renaming it because a rename would move the file the test may
still have open. A test that keeps writing after its timeout, under option A or during option B's
grace period, would then write into `test.log`. With a copy, those writes go to the deleted
per-test file.

# Acknowledgements

Antonio Di Stefano ([@TheGrizzlyDev](https://github.com/TheGrizzlyDev)) built the Bazel prototype
with John Cater, built the `java_test` runner in rules_java, and helped with the measurements in
this document. The two presented the work at BazelCon 2026.
