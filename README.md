# HIP-0025 black-box tests

This repository tests the three pull requests that implement
[HIP-0025](https://github.com/helm/community/blob/main/hips/hip-0025.md), the sequencing of Helm resources.
The tests install charts with real `helm` binaries on a kind cluster. Every result comes from the cluster.

**Dashboard:** <https://caretak3r.github.io/helm-hip-0025-e2e/>

| Tier | Code under test | Pull request |
|---|---|---|
| PR1 | Subchart sequencing and `--wait=ordered` | [helm/helm#32923](https://github.com/helm/helm/pull/32923) |
| PR2 | Resource-group sequencing (contains PR1) | [helm/helm#32925](https://github.com/helm/helm/pull/32925) |
| PR3 | Custom readiness | [helm/helm#32924](https://github.com/helm/helm/pull/32924) |
| Combined | PR2 merged with PR3, so all three pull requests | — |

The three pull requests replace the umbrella pull request
[helm/helm#32314](https://github.com/helm/helm/pull/32314), as the maintainers asked. The dashboard pages of runs
before 2026-11-18 link to the same commits in the earlier fork pull requests
([caretak3r/helm#4](https://github.com/caretak3r/helm/pull/4), [#5](https://github.com/caretak3r/helm/pull/5),
[#3](https://github.com/caretak3r/helm/pull/3)).

## How a run works

`make run` does these steps:

1. It creates a new evidence directory and records the selected tiers before any fetch or cluster operation.
2. It collects the full pytest suite without filters and saves the expected test IDs in `run.json`.
3. It fetches the commits that `tiers.yaml` pins from github.com/caretak3r/helm and github.com/helm/helm.
4. It creates a kind cluster with kube-apiserver audit logging (`scripts/cluster-up.sh`).
5. It packs each chart in `charts/` into `runs/<stamp>/charts/`, a Helm chart repository.
6. It runs each pull request's Go tests without wiring. In parallel, it builds the tier binaries with wiring.
7. It runs the tests in `e2e/tests/` for all selected tiers. Each test uses its own namespace.
8. It grades the evidence against `requirements.yaml` and writes `REPORT.md`, including incomplete runs.

Each test runs the real `helm` command and then reads the result from the cluster. The order of the requests and
the readiness of the objects come from the kube-apiserver audit log. Thus all timestamps in the evidence come from
one clock, the clock of the API server.

A test declares the HIP requirements that it proves and the features that it needs. A tier without these features
reports the test as N/A. The `combined` tier has all features, so it runs every test.

### Why each tier contains wiring patches

Upstream Helm cannot install a chart-v3 release yet. For a chart v3, `helm install` and `helm template` stop with
`invalid chart apiVersion`, and `helm lint` accepts only `v1` and `v2`. HIP-0025 applies only to chart v3. Upstream
tracks chart-v3 support in [helm/helm#31738](https://github.com/helm/helm/issues/31738).

For this reason, each tier contains the test-only patches in [`wiring/`](wiring/README.md). The patches add a plain
chart-v3 lifecycle and connect the `helm` commands to the code of each pull request. They do not decide the order
or the readiness of resources. The patches are not part of a pull request.

## Results

The [dashboard](https://caretak3r.github.io/helm-hip-0025-e2e/) shows each run in `runs/`. For each run, it shows:

- the verdict per pull request,
- a grid of requirements × tiers and a grid of tests × tiers,
- before-and-after pairs (the same operation without and with the feature),
- the commands, observations and audit records of each test,
- the charts that the tests read: one page for each chart with all of its files, and the chart archives as a Helm
  chart repository,
- the commits, patch checksums, source tree IDs and binary checksums of each build,
- the Go unit tests of each pull request.

`runs/<stamp>/REPORT.md` contains the same verdicts as Markdown.

### Run 20261214-000857-715899

This run tests the pull request commits after the rebase onto the upstream `main` commit `3d66be15b`
(2026-12-12). The rebase did not change the content of a pull request commit. On this `main`, `runInstall` in
`pkg/cmd/install.go` has one more parameter, so the wiring patch `0001` was rebased onto it and `0004` was made
again on top of the new `0001`. The content of `0004` did not change. The run used the harness commit
`352db0839d99`, the kind cluster of run 20261116-145035-876615 (Kubernetes v1.37.0) and new builds. The run status
is PASS. The results are the same as in run 20261116-145035-876615.
[Dashboard page](https://caretak3r.github.io/helm-hip-0025-e2e/20261214-000857-715899/index.html),
[REPORT.md](runs/20261214-000857-715899/REPORT.md),
[charts](https://caretak3r.github.io/helm-hip-0025-e2e/20261214-000857-715899/charts/index.html).

| Tier | Commit | HIP requirements | Tests | Go unit tests |
|---|---|---|---|---|
| PR1 | `9782c4182` | 16 graded: 15 met, 1 deviation (R15) | 21 pass, 28 n/a | 10/10 packages pass, 1 compile only |
| PR2 | `dce6468a3` | 9 graded: 9 met | 30 pass, 19 n/a | 4/4 packages pass, 1 compile only |
| PR3 | `0c0592348` | 8 graded: 7 met, 1 extension (R31) | 21 pass, 28 n/a | 3/3 packages pass |
| Combined | PR2 + PR3 | 32 graded: 30 met, 1 extension, 1 deviation | 49 pass | — |

### Run 20261116-145035-876615

This run tests the pull request commits after the rebase onto the upstream `main` commit `3c2635de4`
(2026-11-15). The rebase did not change the content of a pull request commit. It used the harness commit
`1477cd6a66a1`, a new kind cluster (Kubernetes v1.37.0) and new builds. The run status is PASS. The results are
the same as in run 20261102-032210-779502.
[Dashboard page](https://caretak3r.github.io/helm-hip-0025-e2e/20261116-145035-876615/index.html),
[REPORT.md](runs/20261116-145035-876615/REPORT.md),
[charts](https://caretak3r.github.io/helm-hip-0025-e2e/20261116-145035-876615/charts/index.html).

| Tier | Commit | HIP requirements | Tests | Go unit tests |
|---|---|---|---|---|
| PR1 | `04319f194` | 16 graded: 15 met, 1 deviation (R15) | 21 pass, 28 n/a | 10/10 packages pass, 1 compile only |
| PR2 | `b697bdd95` | 9 graded: 9 met | 30 pass, 19 n/a | 4/4 packages pass, 1 compile only |
| PR3 | `8ae5bce2b` | 8 graded: 7 met, 1 extension (R31) | 21 pass, 28 n/a | 3/3 packages pass |
| Combined | PR2 + PR3 | 32 graded: 30 met, 1 extension, 1 deviation | 49 pass | — |

### Run 20261102-032210-779502

This run uses the new requirement IDs R01-R32. It tests the `helm template` delimiters of PR2 (R24), the rejection
of object comparisons in PR3 (R30) and the new requirement R23. It used the harness commit `365b51cbcbfe`, a new
kind cluster (Kubernetes v1.37.0) and new builds. The run status is PASS. No requirement is "not implemented".
[Dashboard page](https://caretak3r.github.io/helm-hip-0025-e2e/20261102-032210-779502/index.html),
[REPORT.md](runs/20261102-032210-779502/REPORT.md),
[charts](https://caretak3r.github.io/helm-hip-0025-e2e/20261102-032210-779502/charts/index.html).

| Tier | Commit | HIP requirements | Tests | Go unit tests |
|---|---|---|---|---|
| PR1 | `588ef3bf8` | 16 graded: 15 met, 1 deviation (R15) | 21 pass, 28 n/a | 10/10 packages pass, 1 compile only |
| PR2 | `d655709ee` | 9 graded: 9 met | 30 pass, 19 n/a | 4/4 packages pass, 1 compile only |
| PR3 | `82aba7eee` | 8 graded: 7 met, 1 extension (R31) | 21 pass, 28 n/a | 3/3 packages pass |
| Combined | PR2 + PR3 | 32 graded: 30 met, 1 extension, 1 deviation | 49 pass | — |

### Run 20261102-014745-815201

This run fetched the rebased pull request commits from GitHub after the push. It used the harness commit
`d6465d96fc89`, a new kind cluster (Kubernetes v1.37.0) and new builds. The run status is PASS. The results and
the builds are the same as in run 20261102-005819-128778.
[Dashboard page](https://caretak3r.github.io/helm-hip-0025-e2e/20261102-014745-815201/index.html),
[REPORT.md](runs/20261102-014745-815201/REPORT.md),
[charts](https://caretak3r.github.io/helm-hip-0025-e2e/20261102-014745-815201/charts/index.html).

| Tier | Commit | HIP requirements | Tests | Go unit tests |
|---|---|---|---|---|
| PR1 | `588ef3bf8` | 16 graded: 15 met, 1 deviation (R15) | 21 pass, 25 n/a | 10/10 packages pass, 1 compile only |
| PR2 | `5960aa3ee` | 8 graded: 7 met, 1 not implemented (R24) | 28 pass, 1 xfail (R24), 17 n/a | 4/4 packages pass, 1 compile only |
| PR3 | `176b059b0` | 7 graded: 6 met, 1 extension (R31) | 19 pass, 27 n/a | 3/3 packages pass |
| Combined | PR2 + PR3 | 30 graded: 27 met, 1 extension, 1 deviation, 1 not implemented | 45 pass, 1 xfail (R24) | — |

### Run 20261102-005819-128778

This run tests the three pull requests after their rebase onto the upstream commit `bc232c531`. It used the harness
commit `7bfc18b56e47`, a new kind cluster (Kubernetes v1.37.0) and new builds. The run status is PASS. The tests,
the requirement verdicts and the Go unit tests give the same results as run 20261008-084220.
[Dashboard page](https://caretak3r.github.io/helm-hip-0025-e2e/20261102-005819-128778/index.html),
[REPORT.md](runs/20261102-005819-128778/REPORT.md),
[charts](https://caretak3r.github.io/helm-hip-0025-e2e/20261102-005819-128778/charts/index.html).

| Tier | Commit | HIP requirements | Tests | Go unit tests |
|---|---|---|---|---|
| PR1 | `588ef3bf8` | 16 graded: 15 met, 1 deviation (R15) | 21 pass, 25 n/a | 10/10 packages pass, 1 compile only |
| PR2 | `5960aa3ee` | 8 graded: 7 met, 1 not implemented (R24) | 28 pass, 1 xfail (R24), 17 n/a | 4/4 packages pass, 1 compile only |
| PR3 | `176b059b0` | 7 graded: 6 met, 1 extension (R31) | 19 pass, 27 n/a | 3/3 packages pass |
| Combined | PR2 + PR3 | 30 graded: 27 met, 1 extension, 1 deviation, 1 not implemented | 45 pass, 1 xfail (R24) | — |

The builds of this run use the macOS 26.5 SDK, because the linker of Command Line Tools 27.2 cannot read the macOS
27.2 SDK.

### Run 20261008-084220

This run used the harness commit `768299181667`, a new kind cluster (Kubernetes v1.37.0) and new builds. The builds
are byte-identical to the builds of run 20261005-184055. The original report recorded all tiers as green.
[Dashboard page](https://caretak3r.github.io/helm-hip-0025-e2e/20261008-084220/index.html),
[REPORT.md](runs/20261008-084220/REPORT.md),
[charts](https://caretak3r.github.io/helm-hip-0025-e2e/20261008-084220/charts/index.html).

| Tier | Commit | HIP requirements | Tests | Go unit tests |
|---|---|---|---|---|
| PR1 | `c7c762a4c` | 16 graded: 15 met, 1 deviation (R15) | 21 pass, 25 n/a | 11/11 packages pass |
| PR2 | `453cda84c` | 8 graded: 7 met, 1 not implemented (R24) | 28 pass, 1 xfail (R24), 17 n/a | 5/5 packages pass |
| PR3 | `b57469035` | 7 graded: 6 met, 1 extension (R31) | 19 pass, 27 n/a | 3/3 packages pass |
| Combined | PR2 + PR3 | 30 graded: 27 met, 1 extension, 1 deviation, 1 not implemented | 45 pass, 1 xfail (R24) | — |

These recorded outcomes remain unchanged. The current dashboard labels this run **LEGACY**, because it predates
the full-suite collection, exit-code and phase records. This label describes the evidence format, not a newly
observed feature failure. The historical files and original report remain unchanged.

### Verdicts

| Verdict | Meaning |
|---|---|
| PASS | The tests for the requirement passed on this tier. |
| FAIL | A test for the requirement failed on this tier. |
| XFAIL | No pull request implements the requirement. The test fails, as expected. |
| XPASS | A test that is marked XFAIL passed. The catalog must change. |
| N/A | The tier does not contain the feature. |

A tier of one pull request is graded on the requirements that this pull request owns. The `combined` tier is graded
on all requirements.

### Run completeness

The overall run status is separate from each requirement verdict:

| Run status | Meaning |
|---|---|
| PASS | Every expected tier, test and required Go unit stage has complete, successful evidence. |
| FAILED | A stage, pytest phase, worker or Go test failed, or an expected-failure contract was violated. |
| INCOMPLETE | Required evidence is missing, inconsistent or unfinished. A skip cannot replace required test coverage. |
| PARTIAL | A diagnostic run selected fewer tiers or tests, skipped Go tests, or ran without runner metadata. |
| LEGACY | Recorded historical outcomes remain available, but the evidence format cannot prove full-run completeness. |

Failures take precedence over missing evidence and partial selection. Only **PASS** returns exit code zero from
the runner. A successful filtered run is **PARTIAL** and returns nonzero, not a full-suite pass.

`run.json` keeps stage status and errors from the start. Fetch and kind failures therefore have a report even
without cluster metadata. Each tier's `results.json` records collection errors, pytest's exit code, the expected,
selected and executed test IDs, and setup/call/teardown outcomes. Counts include legitimate feature-based N/A
records. The expected suite comes from a separate unfiltered collection, without `PYTEST_ADDOPTS` or configured
pytest `addopts`. Diagnostic selection cannot redefine the full suite.
Long failure messages wrap in the dashboard. Artifact links appear only for files that the run produced.
Downloaded evidence keeps the original bytes.

Full PASS also requires completed grading and report stages, a zero terminal exit, and the published report's
recorded SHA-256. The runner prepares `REPORT.md.tmp` before publication. The dashboard does not copy this preview.
Interrupted finalization cannot pass, even if metadata already records completion. The default report command
does not bypass these checks or silently repair an interrupted publication.

N/A requires a feature missing from that tier. XFAIL requires a strict marker and a `not-implemented` catalog
entry, currently R24. Other skips and xfails do not establish required coverage. A teardown failure overrides
a passing test body.

Go records contain selected, started, completed and skipped test names, plus exit codes. A separate selected-package
manifest must match the package records exactly, without duplicates. An unfiltered package with no tests is
**compile only**, not a test pass. A named selection with no matches, or a required unit stage with no successfully
completed tests, cannot pass. An entirely skipped package is allowed alongside a package with successful tests.
Existing Go skips remain visible in the unit record.


### Requirement renumbering on 2026-11-02

The requirement IDs were renumbered on 2026-11-02 to insert two new requirements (R23 and R30) and to order all IDs ascending R01–R32. Historical runs before this date use the old IDs. This table maps old to new:

| Old | New | Old | New | Old | New | Old | New |
|-----|-----|-----|-----|-----|-----|-----|-----|
| R01 | R01 | R05 | R06 | R13 | R14 | R21 | R18 |
| R02 | R02 | R06 | R07 | R14 | R16 | R22 | R19 |
| R03 | R03 | R07 | R08 | R15 | R05 | R23 | R20 |
| R04 | R04 | R08 | R09 | R20 | R17 | R24 | R21 |
| — | — | R09 | R10 | — | — | R25 | R22 |
| — | — | R10 | R11 | — | — | — | **R23** |
| — | — | R11 | R12 | — | — | R26 | R24 |
| — | — | R12 | R13 | — | — | — | — |
| — | — | — | — | — | — | R30 | R25 |
| R35 | R15 | — | — | — | — | R31 | R26 |
| — | — | — | — | — | — | R32 | R27 |
| — | — | — | — | — | — | R33 | R28 |
| — | — | — | — | — | — | R34 | R29 |
| — | — | — | — | — | — | — | **R30** |
| — | — | — | — | — | — | R37 | R31 |
| — | — | — | — | — | — | R36 | R32 |

New requirements: R23 (a resource belongs to one resource group only), R30 (comparison values are scalars; object comparisons are rejected).

### Differences from the HIP

`requirements.yaml` quotes the HIP for each requirement. These entries are not plain "implemented":

| Req | Status | Description |
|---|---|---|
| R15 | deviation | Helm also waits for resources that nothing depends on. Thus a successful install means that every sequenced resource became ready. |
| R24 | implemented | `helm template` prints deploy order with `## START`/`## END` resource-group delimiters. The HIP example (line 241) uses `## END resource-group:` with `##`. The chart-v3 template path is test wiring patch 0004; upstream `helm template` rejects chart v3. |
| R30 | implemented | Comparison values are scalars. Object comparisons are rejected at lint and evaluation time with the exact text "object comparisons are not supported". |
| R31 | extension | Custom readiness also applies to a plain `--wait`, not only to `--wait=ordered`. |
| R22 | implemented | The annotation key `helm.sh/depends-on/resource-groups` is used as the HIP spells it. The API server rejects a key with two `/` characters, so Helm removes the key before it applies an object. |

## Run the tests yourself

You need:

- Docker. The published run used Docker Engine 29.8 in Docker Desktop on macOS (arm64), with 24 CPUs and 32 GB of memory.
- [kind](https://kind.sigs.k8s.io/) and `kubectl`
- Go 1.26 or later
- [uv](https://docs.astral.sh/uv/)
- `git`, `make` and `bash`

Do these steps:

```bash
git clone https://github.com/caretak3r/helm-hip-0025-e2e
cd helm-hip-0025-e2e
make run            # about 10 minutes; the result is in runs/<stamp>/
make serve          # the dashboard on http://127.0.0.1:8000
make cluster-down   # delete the kind cluster
```

`make run` creates the kind cluster `hip0025-e2e`. It does not change your current `kubectl` context.

| Command | Result |
|---|---|
| `make run TIERS=pr1,combined` | Test only these tiers |
| `make run ARGS='-k groups'` | Give more arguments to pytest |
| `make build` | Build the binaries only |
| `make report RUN=runs/<stamp>` | Write `REPORT.md` again |
| `make site` | Build the dashboard into `site/` |

The build is reproducible. The same commits and patches give the same source tree ID, the same commit IDs and
the same `helm version` string. Compare the `tree` value in `.bin/helm-<tier>.json` with the value in
`runs/<stamp>/<tier>/build.json`.

### Check the evidence tools without Kubernetes

Run these commands from the repository root:

```bash
uv run python -m pytest testgrid/tests -q
make lint
```

These isolated regressions use temporary evidence directories, real pytest subprocesses and the Markdown/HTML
consumers. They do not install charts or contact Kubernetes. No separate type-checker is configured.
`make run` remains the full real-cluster check.

For an interrupted or failed new run, read `runs/<stamp>/run.json` and `runs/<stamp>/REPORT.md`.
The collection log is `runs/<stamp>/collection/pytest.log`. Tier logs remain under `runs/<stamp>/<tier>/`.
Do not regenerate or backfill historical run evidence to add the new metadata.

### Try the feature by hand

These commands show the difference between `--wait` and `--wait=ordered` without the test suite:

```bash
make build TIERS=combined
make cluster
export HELM_EXPERIMENTAL_CHART_V3=1
helm=.bin/helm-combined
ctx=kind-hip0025-e2e

# Before: --wait applies all four Deployments at the same time.
$helm install plain charts/hip-subcharts --wait --kube-context $ctx -n demo-plain --create-namespace
# After: --wait=ordered applies nginx and rabbitmq, then bar, then foo.
# Each step starts after the step before it is ready.
$helm install ordered charts/hip-subcharts --wait=ordered --kube-context $ctx -n demo-ordered --create-namespace

for ns in demo-plain demo-ordered; do
  kubectl --context $ctx get deployments -n $ns --sort-by=.metadata.creationTimestamp \
    -o custom-columns=NAME:.metadata.name,CREATED:.metadata.creationTimestamp
done

# The order that Helm uses
$helm dag charts/hip-subcharts
```

Each Deployment needs about 3 seconds to become ready. The output looks like this:

```text
NAME       CREATED
bar        2026-10-05T18:36:34Z
foo        2026-10-05T18:36:34Z
nginx      2026-10-05T18:36:34Z
rabbitmq   2026-10-05T18:36:34Z
NAME       CREATED
nginx      2026-10-05T18:36:38Z
rabbitmq   2026-10-05T18:36:38Z
bar        2026-10-05T18:36:41Z
foo        2026-10-05T18:36:44Z
```

`charts/README.md` describes the other charts.

### Inspect or install the charts of a run

Each run keeps the charts that its tests read in `runs/<stamp>/charts/`. This folder is a Helm chart repository:
`index.yaml` and one archive for each chart directory. An archive holds the files that helm loads from the chart
directory, byte for byte. On the dashboard, the run page links to a page for each chart with all of its files and
the tests that read it.

The charts use apiVersion v3, so use a `helm` binary of a tier:

```bash
make build TIERS=combined
make cluster
export HELM_EXPERIMENTAL_CHART_V3=1
helm=.bin/helm-combined
ctx=kind-hip0025-e2e
stamp=$(ls runs | tail -n 1)   # the newest run

# From the dashboard
$helm repo add hip0025-$stamp https://caretak3r.github.io/helm-hip-0025-e2e/$stamp/charts
$helm search repo hip0025-$stamp
$helm show all hip0025-$stamp/hip-groups
$helm install r hip0025-$stamp/hip-groups --wait=ordered --kube-context $ctx -n demo-repo --create-namespace

# Or from the archive in this repository
$helm install r runs/$stamp/charts/hip-groups-0.1.0.tgz --wait=ordered --kube-context $ctx -n demo-archive --create-namespace
```

The run does not use `helm package`. The tier binaries stop with `invalid chart apiVersion` for a chart v3, and for
a chart v2 they write `Chart.yaml` again without the `depends-on` key.

## Repository layout

| Path | Content |
|---|---|
| `tiers.yaml` | The pinned commits, the wiring and the features of each tier |
| `requirements.yaml` | The HIP-0025 requirements, with quotes from the HIP |
| `charts/`, `crds/` | The test charts ([charts/README.md](charts/README.md)) and the `Probe` CRD of the readiness tests |
| `e2e/run.py` | The runner: fetch, unit tests, build, cluster tests, report |
| `e2e/tests/`, `e2e/conftest.py`, `e2e/lib/` | The tests, the pytest fixtures and the audit-log timeline |
| `e2e/grade.py`, `e2e/report.py` | The grading and `REPORT.md` |
| `wiring/` | The test-only patches ([wiring/README.md](wiring/README.md)) |
| `kind/`, `scripts/` | The kind cluster, the audit policy and the helper scripts |
| `testgrid/` | The dashboard generator |
| `runs/` | The evidence of each published run, with the charts of the run in `runs/<stamp>/charts/` |
| `.github/workflows/pages.yml` | Builds the dashboard from `runs/` and publishes it on GitHub Pages |

## License

[Apache License 2.0](LICENSE), the same license as Helm. The patches in `wiring/` change Helm source code.
