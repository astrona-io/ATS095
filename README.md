<p align="center">
  <a href="https://astrona.io/courses/fluxcd">
    <img src="https://astrona.io/courses/fluxcd/domains/ATS095.svg" alt="ATS095: Source Controller & Repository Management, part of the FluxCD course on Astrona" width="100%">
  </a>
</p>

# ATS095 — Source Controller & Repository Management (FluxCD)

Course material for the **Source Controller & Repository Management** domain
of the Astrona FluxCD training path ([ATP019](https://github.com/astrona-io/ATP019)),
which is **20% of the path**. Written for **Flux v2.9.6**.

> **Status: draft, not yet run.** Every page, playground and lab was written
> from the Flux v2.9 documentation. None has been started on a cluster, and
> no lab has passed `astrona test` yet. See `CLAUDE.md` for the open risks,
> in the order to check them.

The course opens with an Introduction in `sections/intro/` (welcome, machine setup,
how the course is made). Everything else lives under `sections/`. Each section
contains:

- **A module** — a reading chapter split into a short landing page, ordered
  deep-dive parts and a summary page, a throwaway **playground** to explore in,
  and a graded **lab** placed right after the part it tests.
- **A capstone** — one larger graded lab with several independent faults.

---

## Sections

| Section | Title | Modules | Labs | Topic |
| --- | --- | --- | --- | --- |
| [010](sections/section-010) | GitRepository In Depth | 3 | 4 + capstone | Git sources, authentication, verification, include and fetch size |
| [020](sections/section-020) | OCIRepository And Flux OCI Artifacts | 3 | 4 + capstone | OCI sources, registry authentication, the flux artifact commands |
| [030](sections/section-030) | HelmRepository And HelmChart | 2 | 3 + capstone | Helm sources |
| [040](sections/section-040) | Bucket Sources, Triggers And Artifacts | 2 | 3 + capstone | Bucket sources, triggers, receivers, notifications, artifacts |
| [050](sections/section-050) | Operate source-controller | 4 | 4 + capstone | Artifact storage, tuning, troubleshooting, multi-tenant access |

The order follows the kinds of source, from the one learners know best (Git)
to the ones that are new. Sections 040 and 050 also cover what applies to every
source: reconciliation triggers, the artifacts source-controller stores, tuning,
troubleshooting and tenant access.

---

## Modules

| Module | Reader | Parts | Labs |
| --- | --- | --- | --- |
| 010-01 | [Control What source-controller Fetches From Git](sections/section-010/module-01/course.md) | 5 | [lab-01](sections/section-010/module-01/labs/lab-01), [lab-02](sections/section-010/module-01/labs/lab-02) |
| 010-02 | [Secure Git Connections And Git Providers](sections/section-010/module-02/course.md) | 4 | [lab-01](sections/section-010/module-02/labs/lab-01) |
| 010-03 | [Verify Commits, Include Repositories And Fetch Less](sections/section-010/module-03/course.md) | 4 | [lab-01](sections/section-010/module-03/labs/lab-01) |
| 020-01 | [Deliver Manifests As OCI Artifacts](sections/section-020/module-01/course.md) | 4 | [lab-01](sections/section-020/module-01/labs/lab-01), [lab-02](sections/section-020/module-01/labs/lab-02) |
| 020-02 | [Authenticate To Registries And Verify OCI Artifacts](sections/section-020/module-02/course.md) | 4 | [lab-01](sections/section-020/module-02/labs/lab-01) |
| 020-03 | [Work With Flux Artifacts From The Command Line](sections/section-020/module-03/course.md) | 4 | [lab-01](sections/section-020/module-03/labs/lab-01) |
| 030-01 | [Fetch Helm Charts With source-controller](sections/section-030/module-01/course.md) | 4 | [lab-01](sections/section-030/module-01/labs/lab-01), [lab-02](sections/section-030/module-01/labs/lab-02) |
| 030-02 | [Private Helm Repositories, Chart Sources And Chart Verification](sections/section-030/module-02/course.md) | 4 | [lab-01](sections/section-030/module-02/labs/lab-01) |
| 040-01 | [Sync From A Bucket And Control When Flux Fetches](sections/section-040/module-01/course.md) | 4 | [lab-01](sections/section-040/module-01/labs/lab-01), [lab-02](sections/section-040/module-01/labs/lab-02) |
| 040-02 | [Receivers And Source Notifications](sections/section-040/module-02/course.md) | 4 | [lab-01](sections/section-040/module-02/labs/lab-01) |
| 050-01 | [How source-controller Stores And Serves Artifacts](sections/section-050/module-01/course.md) | 4 | [lab-01](sections/section-050/module-01/labs/lab-01) |
| 050-02 | [Tune And Size source-controller](sections/section-050/module-02/course.md) | 4 | [lab-01](sections/section-050/module-02/labs/lab-01) |
| 050-03 | [Troubleshoot Failing Sources](sections/section-050/module-03/course.md) | 4 | [lab-01](sections/section-050/module-03/labs/lab-01) |
| 050-04 | [Control Access To Sources In A Multi-Tenant Cluster](sections/section-050/module-04/course.md) | 4 | [lab-01](sections/section-050/module-04/labs/lab-01) |

---

## Capstones

| Capstone | Scenario | Faults |
| --- | --- | --- |
| [010](sections/section-010/capstone/labs/lab-01) | Pin A Release Line And Trim The Artifact | an open semver range that picks a broken `v2.0.0`, a `docs` folder in the artifact |
| [020](sections/section-020/capstone/labs/lab-01) | Repair An OCI Delivery | a tag in the `url`, no `insecure` for an HTTP registry, no `ref`, a Flux Kustomization that names a `GitRepository` |
| [030](sections/section-030/capstone/labs/lab-01) | Make A HelmRelease's Chart Resolve | a wrong repository address, a source name that does not exist, a version range with no match |
| [040](sections/section-040/capstone/labs/lab-01) | Repair A Bucket Source | wrong Secret key names, a wrong bucket name, no `insecure`, a wrong path |
| [050](sections/section-050/capstone/labs/lab-01) | Operate source-controller | `--concurrent=1`, a branch that does not exist, a suspended source, a blocked cross-namespace reference |

---

## The lab environments

| Section | Services in the cluster | Reached from the machine at |
| --- | --- | --- |
| 010 | Gitea (HTTP and SSH) | `http://gitea.localtest.me:3000`, `gitea.localtest.me:2222` |
| 020 | Gitea, an OCI registry (`registry:3.1.2`) | the above, plus `registry.localtest.me:5001` |
| 030 | none; the podinfo chart comes from the internet | — |
| 040 | versitygw (S3-compatible) and an `aws` client pod | — (used through `kubectl exec`) |
| 050 | Gitea and a `tester` pod; an `artifact-reader` pod in `flux-system` in module 01 | `http://gitea.localtest.me:3000` (used through `kubectl exec`) |

The `*.localtest.me` names resolve to `127.0.0.1`, so a port-forward on the
machine answers them; inside the cluster a CoreDNS `rewrite stop` block sends
each name to its Service and rewrites the answer back. Every environment's
plumbing (manifests, bootstrap, testing, solution and validation scripts,
`config.yaml`, author READMEs, prerequisites) shares the same building blocks,
so a change to a shared piece must be made in every environment.

## Running a playground

```bash
astrona run --git ssh://git@github.com/astrona-io/ATS095.git -c sections/<section>/<module>/playground
astrona destroy <name>
```

## Running a lab

Labs and capstones are graded. Read `question.md`, do the work, and submit:

```bash
astrona run --git ssh://git@github.com/astrona-io/ATS095.git -c sections/<section>/<module>/labs/lab-01
astrona submit -c sections/<section>/<module>/labs/lab-01
astrona destroy <name>
```

Each lab grades the **final state** with independent checks, and several of
them deliberately reject the plausible-but-wrong fix (pinning a commit or a
digest instead of fixing a range, keeping a password next to an SSH key,
shortening an interval instead of requesting a reconciliation, deleting and
recreating a source).
