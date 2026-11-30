---
created: 2026-11-30
last updated: 2026-11-30
status: Draft
reviewers:
title: Package Undeclared Test Outputs in a Separate Spawn
authors:
  - katre
---

# Abstract

After a test exits, the test wrapper packages its undeclared outputs: it writes a manifest,
concatenates annotations and, under `--zip_undeclared_test_outputs`, zips the outputs.
`test-setup.sh` and `tw.exe` each have their own copy of this code, and the copies behave
differently. This proposal moves packaging out of both wrappers into a separate spawn, the
*undeclared-outputs spawn*, which Bazel runs after each test attempt, modeled on the spawn that
generates `test.xml`. The change is behind `--incompatible_test_undeclared_outputs_spawn`.

The immediate reason for the change is
[Persistent Test Runners](2026-11-23-persistent-test-runners.md), which requires it: a test that
runs in a persistent worker does not run inside the wrapper, so nothing would package its
undeclared outputs. The change also leaves one packaging tool per platform, takes packaging out
of the test timeout, and prepares for running tests in remote persistent workers.

# Background

## Packaging today

The [Test Encyclopedia](https://bazel.build/reference/test-encyclopedia) lets a test write
undeclared outputs to `TEST_UNDECLARED_OUTPUTS_DIR`, and annotations to
`TEST_UNDECLARED_OUTPUTS_ANNOTATIONS_DIR`. After the test exits, the wrapper packages them:

- It writes `MANIFEST`, with one line per file giving its path, size and MIME type.
- It concatenates the `*.part` and `*.pb` files in the annotations directory into `ANNOTATIONS`
  and `ANNOTATIONS.pb`.
- Under `--zip_undeclared_test_outputs`, it zips the outputs directory into `outputs.zip` and
  deletes the originals.

Today the packaged files share directories with the test's raw files.
`TEST_UNDECLARED_OUTPUTS_ANNOTATIONS_DIR` names `test.outputs_manifest`, which also holds
`MANIFEST` and `ANNOTATIONS`. `TEST_UNDECLARED_OUTPUTS_DIR` names `test.outputs`, which under
`--zip_undeclared_test_outputs` also holds `outputs.zip`.

`test-setup.sh` and `tw.exe` each have their own copy of the packaging code, and the copies
differ:

- A zip failure fails the test in both.
- A manifest or annotations failure fails the test only in `tw.exe`.
- `tw.exe` writes `MANIFEST` only under `--zip_undeclared_test_outputs`.
- MIME detection differs between the two.

Packaging runs inside the test spawn, so its time counts toward the test timeout.

## Persistent test runners

[Persistent Test Runners](2026-11-23-persistent-test-runners.md) lets a test rule provide a
runner that Bazel keeps alive as a persistent worker and reuses across tests. In persistent mode,
Bazel sends the runner a work request for each test attempt, and the wrapper does not run. Bazel
or the runner has to take over each of the wrapper's duties, including packaging undeclared
outputs.

Bazel builds the test spawn before it knows which strategy runs it, so the spawn's outputs cannot
depend on whether the test runs persistently. Packaging therefore has to happen the same way in
both modes, and outside the wrapper. That proposal depends on this one, and its persistent mode
works only with `--incompatible_test_undeclared_outputs_spawn` on.

## Native POSIX test wrapper

[bazelbuild/bazel#30837](https://github.com/bazelbuild/bazel/pull/30837), which is open, adds a
native C++ test wrapper for Linux and macOS behind `--incompatible_use_native_posix_test_wrapper`.
It extends `tw.cc` to build for POSIX as well as Windows, so both platforms share its packaging
code, and executors no longer need `zip` or `file` to package undeclared outputs.
`test-setup.sh` stays as the fallback. Bazel uses a prebuilt wrapper when the execution platform
matches the host, and otherwise builds the wrapper with the execution platform's C++ toolchain.

This proposal affects that PR: whichever lands second has to move the packaging code that the
native wrapper shares with `tw.cc` into the packaging tool, and make the native wrapper skip
packaging under `--incompatible_test_undeclared_outputs_spawn`, as the other wrappers do. The PR
also shows how to build the packaging tool (see [The spawn](#the-spawn)).

# Proposal

## Incompatible flag

The change is behind `--incompatible_test_undeclared_outputs_spawn`, because it moves files that
existing tests can see (see [Backward-compatibility](#backward-compatibility)):

- With the flag off, the paths, the packaging in the wrappers and the cache keys are as today, and
  Bazel runs no undeclared-outputs spawn.
- With the flag on, Bazel uses the paths below, runs the spawn after every attempt, and sets
  `INCOMPATIBLE_TEST_UNDECLARED_OUTPUTS_SPAWN=1` in the test environment. The wrappers skip
  packaging when it is set, and remove it before they start the test.
- The flag changes the test action's outputs, so it is a build option, and changing it discards
  the analysis cache.
- The flag follows Bazel's usual incompatible-change process. When it is removed, the packaging
  code and `INCOMPATIBLE_TEST_UNDECLARED_OUTPUTS_SPAWN` are removed from both wrappers.

## The spawn

- **Tool.** A script in `tools/test` on Unix, taken from the `test-setup.sh` code, and a binary on
  Windows, taken from the `tw.exe` code, as `xml.exe` is. Test rules get a new implicit attribute
  for it, and `TestActionBuilder` picks the tool for the execution platform, as it picks
  the test.xml generator today (`$xml_generator_script`, which is `generate-xml.sh`, or
  `$xml_writer`, which is `xml.exe`).

  The tool could instead be built the same way as the native POSIX test wrapper in
  [#30837](https://github.com/bazelbuild/bazel/pull/30837): one C++ binary for every platform,
  built from the packaging code `tw.cc` already has, prebuilt when the execution platform matches
  the host and otherwise built with the execution platform's C++ toolchain, with the script as the
  fallback when there is no C++ toolchain. Then all platforms share one copy of the packaging code
  rather than two, and executors need neither `zip` nor `file`.
- **Paths.** The test spawn writes its raw files to directories that hold none of the packaged
  files, so that the undeclared-outputs spawn never writes inside its own inputs:
  - Annotations go to a new `test.outputs_annotations` directory, and
    `TEST_UNDECLARED_OUTPUTS_ANNOTATIONS_DIR` names it.
  - Without `--zip_undeclared_test_outputs`, undeclared outputs go to `test.outputs`, as today.
  - Under `--zip_undeclared_test_outputs`, they go to a new `test.outputs_raw` directory, and
    `TEST_UNDECLARED_OUTPUTS_DIR` names it.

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
- **Raw files.** The raw directories are outputs of the test action, so they stay in
  `bazel-testlogs` and in the action cache and remote cache. Deleting them would make the cached
  action's outputs disagree with the disk. Under `--zip_undeclared_test_outputs`, this means
  `test.outputs_raw` sits next to `test.outputs/outputs.zip`. The BEP reports the same files as
  today, and does not report `test.outputs_raw` or `test.outputs_annotations`.
- **Failure.** If the tool fails to write any packaged file, the attempt fails with the tool's
  error, on every platform.
- **`bazel run`.** There is no test spawn under `bazel run`, so nothing is packaged, as today.
- **Environment.** The test environment keeps `TEST_UNDECLARED_OUTPUTS_MANIFEST`, `_ZIP` and
  `_ANNOTATIONS`, because existing tests might read them, even though the wrapper no longer uses
  them.

## Why every test

The spawn runs for every test, not only for tests that run persistently. If the wrapper packaged
in single-shot mode and the spawn packaged in persistent mode, the two modes would declare
different outputs, and the test spawn is built before the mode is known. The modes would also
have different action keys and remote action keys, and persistent and single-shot runs of the
same test would stop sharing cache entries.

The same design also prepares for remote test workers, which a later proposal can add. A
remote executor that runs a test spawn persistently gets the same command line and outputs as a
single-shot run. Bazel runs the undeclared-outputs spawn after it in either case, and that spawn
can run remotely next to the raw files. Bazel doesn't need to know which mode the executor used,
and the executor doesn't need to package anything. If packaging depended on the mode, the
remote-worker design would need one of those.

## Consequences

- One packaging tool per platform, used in both modes. Bazel does not need a third copy in Java,
  and persistent and single-shot runs produce the same files.
- Packaging time no longer counts toward the test timeout. After a timeout, Bazel still packages
  what the test wrote.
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

## Alternatives considered

- **Run the spawn only in persistent mode,** and keep the wrappers packaging in single-shot mode,
  with the code shared between the wrapper and the tool. Tests that don't run persistently would
  keep today's spawns, timeout behavior and storage. But the two modes would declare different
  outputs, which the spawn cannot do because it is built before the mode is known. The two modes
  would also stop sharing cache entries. And a later remote-test-worker design would need Bazel to
  learn the mode the executor used, or would need the executor to package (see
  [Why every test](#why-every-test)).
- **Move the packaged files into place and delete the raw files after the spawn,** so that
  `bazel-testlogs` and the cache hold only today's files. The raw files are outputs of the cached
  test spawn, so deleting them makes the action cache disagree with the disk. Under Build without
  the Bytes there are no local files to move or delete.
- **Package undeclared outputs in Bazel's Java code after the test, in persistent mode only,**
  and keep packaging in the wrappers for single-shot. This avoids an extra spawn and keeps the
  single-shot cache keys. But it adds a third copy of the packaging code, which would have to
  match the other two, and it runs on the machine that runs Bazel, after the test has finished.

# Implementation

The change lands as one change, behind the flag, and does not depend on any part of
[Persistent Test Runners](2026-11-23-persistent-test-runners.md). It includes the spawn, the
wrappers skipping packaging when the flag is on, and an update to the Test Encyclopedia's
description of undeclared outputs.

Java paths are relative to `src/main/java/com/google/devtools/build/lib/`, and Java test files are
in the matching directory under `src/test/java/`. Other paths are relative to the Bazel repository
root.

- Create: `tools/test/package_undeclared_outputs.sh` and
  `tools/test/windows/package_undeclared_outputs.cc` (the packaging tool; final names are settled
  in code review).
- Modify: `analysis/starlark/StarlarkRuleClassFunctions.java` (the implicit attribute),
  `analysis/test/TestActionBuilder.java` (reads it; the new directories' tree artifacts),
  `analysis/test/TestRunnerAction.java` (the new directories: deleted before execution, declared
  as spawn outputs, and named in the env), `analysis/test/TestConfiguration.java`,
  `exec/StandaloneTestStrategy.java` (the spawn, and `renameOutputs`), `tools/test/BUILD`,
  `tools/test/BUILD.tools`, `tools/test/windows/BUILD`, `tools/test/test-setup.sh`,
  `tools/test/windows/tw.cc`,
  `src/test/java/com/google/devtools/build/lib/analysis/mock/BazelAnalysisMock.java`,
  `docs/reference/test-encyclopedia.mdx`.
- Tests: `StandaloneTestStrategyTest.java`, `src/test/shell/integration/test_test.sh`,
  `tools/test/windows/tw_test.cc`, `src/test/py/bazel/test_wrapper_test.py`.

Code to reuse: `createXmlGeneratingSpawn` for building the spawn, and `withOutputsAsInputs` as the
coverage post-processing spawn uses it.

## Testing

With the flag off and on, with and without `--zip_undeclared_test_outputs`:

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

# Backward-compatibility

With the flag off, nothing changes. Under `--incompatible_test_undeclared_outputs_spawn`,
undeclared outputs are packaged by a separate spawn instead of the wrapper, for every test. The
packaged files keep their paths, and the BEP is the same as today. The effects:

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

The flag lets users migrate before its default flips. The storage and spawn costs are accepted
(see [Consequences](#consequences)).
