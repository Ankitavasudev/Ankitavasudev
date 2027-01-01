<div align="center">
<img src="https://raw.githubusercontent.com/Ankitavasudev/Ankitavasudev/main/banner-loop.gif" width="880" alt="Ankita Salaria - terminal"/>
</div>

<div align="center">
<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=32&duration=3000&pause=1200&color=4A90D9&center=true&vCenter=true&width=760&lines=Ankita+Salaria;Go+%26+Python+%C2%B7+Kubernetes+Tooling;Open+Source+%C2%B7+Developer+Tooling" alt="Ankita Salaria"/>

<sub>CS undergraduate · India · building Kubernetes tooling in Go &amp; Python</sub>

</div>

---

## About

I'm a CS undergraduate at the University of Jammu. I build Kubernetes controllers
in Go and linting / observability tooling in Python. The common thread is making
cluster behaviour visible *before* it turns into an incident or a surprise bill.

**Currently:** contributing to software supply chain projects — [`konflux-ci`](https://github.com/konflux-ci/konflux-ci)
(SLSA, Sigstore, SBOM; 4 merged PRs) and OpenSSF BOMHort (SBOM enrichment) — plus
Meshery's server and `mesheryctl`.

**Open to:** paid open-source mentorship (LFX / GSoC 2027) and platform-engineering
internships.

---

## Notes

<div align="center">
  <img src="https://raw.githubusercontent.com/Ankitavasudev/Ankitavasudev/main/assets/notes-pinned.gif" width="920" alt="Pinned notes: building (quota-guard, container-lint, errtop/podsize), contributing (Meshery, konflux-ci, Grafana, OpenTelemetry), open to (LFX/GSoC 2027, platform-engineering internships), note to self (ship small, make failures visible early)."/>
</div>

---

## Selected work

Every project below ships tagged releases, a CI matrix, and tests. Each one
started from a gap I hit while working with Kubernetes day to day.

| Project | What it does | Signals |
| :--- | :--- | :--- |
| **[quota-guard](https://github.com/Ankitavasudev/quota-guard)** | Kubernetes operator for per-namespace CPU/memory request budgets. One `ResourceBudget` CRD, reconciled against pod requests, writes status conditions + events and exports Prometheus gauges. | Go · controller-runtime · CRD · envtest · Prometheus · Helm · GoReleaser |
| **[container-lint](https://github.com/Ankitavasudev/container-lint)** | Lints Dockerfiles and compose files **without a Docker daemon**: 11 hadolint-style rules plus compose checks, JSON/SARIF output, CI-safe exit codes, composite GitHub Action, pre-commit hook. | Python · PyYAML · SARIF · GitHub Action · wheel + sdist releases · [live demo](https://ankitavasudev.github.io/container-lint/) |
| **[errtop](https://github.com/Ankitavasudev/errtop)** | Ranks container log errors by frequency and buckets them per minute. Reads a file, stdin, or `kubectl logs`, and writes a self-contained HTML report for incident tickets. | Go · Cobra · `kubectl` · HTML report · [interactive demo](https://ankitavasudev.github.io/errtop) |
| **[k8s-health-monitor](https://github.com/Ankitavasudev/k8s-health-monitor)** | Terminal and browser cluster health dashboard: node capacity, pod/deployment health, security findings, resource accounting. Reports `UNKNOWN` instead of `HEALTHY` when it cannot reach the cluster. | Python · Rich · `kubectl` · Prometheus endpoint · [live demo](https://ankitavasudev.github.io/k8s-health-monitor/) |

Also in the toolbox: [podsize](https://github.com/Ankitavasudev/podsize) (request
sizing verdicts), [drydock](https://github.com/Ankitavasudev/drydock) (simulate
scheduler placement from a capture), [jobpulse](https://github.com/Ankitavasudev/jobpulse)
(Jobs/CronJobs status), [gpuscope](https://github.com/Ankitavasudev/gpuscope)
(GPU allocation), [godo](https://github.com/Ankitavasudev/godo) (terminal task
manager).

---

## Research

**[airmath-study](https://github.com/Ankitavasudev/airmath-study)** — a
reproducibility study of the digit recogniser behind
[AirMath](https://github.com/Ankitavasudev/airmath). Six seeded distortion
levels, a four-condition preprocessing ablation, a distortion-component
ablation, four recognisers, and accuracy / ECE / risk-coverage measured on
identical inputs. 95.8% clean on the full MNIST test split, 64.2% at the
hardest distortion; deskew is the only preprocessing stage that helps accuracy,
stroke-width change accounts for most of the drop (17 points), and at a 2% error
budget the pipeline accepts 92.5% of clean input but 19.4% at L5. Every number in
the report and the figures is generated from `results/summary.json`, so
`make repro` rebuilds the whole artifact.
[Report](https://github.com/Ankitavasudev/airmath-study/blob/main/report/report.md) ·
[One-page summary](https://github.com/Ankitavasudev/airmath-study/blob/main/docs/SUMMARY.md)

---

## Open source contributions

Merged work in projects I use:

| Project | What it does | My PRs |
| :--- | :--- | :--- |
| [konflux-ci](https://github.com/konflux-ci/konflux-ci) | Trusted builds / software factory (Tekton, SLSA, Sigstore) | [#9959](https://github.com/konflux-ci/konflux-ci/pull/9959) trusted-ca namespace fix · [#9960](https://github.com/konflux-ci/konflux-ci/pull/9960) duplicate SA/RoleBinding removed · [#10091](https://github.com/konflux-ci/konflux-ci/pull/10091) controller lifecycle docs · [#10510](https://github.com/konflux-ci/konflux-ci/pull/10510) dead test helpers removed |
| [OpenTelemetry-Go](https://github.com/open-telemetry/opentelemetry-go) | Observability SDK for Go | [#9677](https://github.com/open-telemetry/opentelemetry-go/pull/9677) · [#9724](https://github.com/open-telemetry/opentelemetry-go/pull/9724) · [#9725](https://github.com/open-telemetry/opentelemetry-go/pull/9725) — merged |
| [Meshery](https://github.com/meshery/meshery) | Cloud native manager | [#22777](https://github.com/meshery/meshery/pull/22777) · [#22893](https://github.com/meshery/meshery/pull/22893) — merged |
| [Grafana InfluxDB datasource](https://github.com/grafana/grafana-influxdb-datasource) | InfluxDB datasource plugin | [#162](https://github.com/grafana/grafana-influxdb-datasource/pull/162) non-JSON error reporting · [#179](https://github.com/grafana/grafana-influxdb-datasource/pull/179) legacy $interval in ALIAS BY — merged |
| [KubeArmor](https://github.com/kubearmor/KubeArmor) | Runtime security (LSM/eBPF, AppArmor) | [PRs](https://github.com/kubearmor/KubeArmor/pulls?q=is%3Apr+author%3AAnkitavasudev) |
| [gofr](https://github.com/gofr-dev/gofr) | Go microservice framework | [#4701](https://github.com/gofr-dev/gofr/pull/4701) — in review |

---

## Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=go,python,js,kubernetes,docker,linux,githubactions,fastapi,react,threejs,prometheus" alt="skills"/>
</p>

Every line below points at code you can open in this account, not a logo wall.

| Skill | Where it actually is |
| :--- | :--- |
| **Go** | A controller-runtime operator ([quota-guard](https://github.com/Ankitavasudev/quota-guard)) and six CLIs: [errtop](https://github.com/Ankitavasudev/errtop), [podsize](https://github.com/Ankitavasudev/podsize), [drydock](https://github.com/Ankitavasudev/drydock), [jobpulse](https://github.com/Ankitavasudev/jobpulse), [gpuscope](https://github.com/Ankitavasudev/gpuscope), [godo](https://github.com/Ankitavasudev/godo), plus [fiber-api-starter](https://github.com/Ankitavasudev/fiber-api-starter) |
| **Python** | [container-lint](https://github.com/Ankitavasudev/container-lint) (11 rules, wheel + sdist + Docker), [k8s-health-monitor](https://github.com/Ankitavasudev/k8s-health-monitor), [airmath](https://github.com/Ankitavasudev/airmath), [airjam](https://github.com/Ankitavasudev/airjam) |
| **JavaScript** | [NexusBoard](https://github.com/Ankitavasudev/NexusBoard) canvas whiteboard, [SolarSystem](https://github.com/Ankitavasudev/SolarSystem) Three.js orrery, [VoxNote](https://github.com/Ankitavasudev/VoxNote), [DevPulse](https://github.com/Ankitavasudev/DevPulse) |
| **Kubernetes** | quota-guard: CRD, status subresource, reconcile loop, and an envtest suite that runs against a real kube-apiserver; k8s-health-monitor and drydock work off live clusters and captured snapshots |
| **Docker** | container-lint's own image is built and linted in CI; quota-guard ships a multi-stage image and a Helm chart |
| **Prometheus** | quota-guard exports 7 gauges with a ServiceMonitor and a Grafana dashboard; k8s-health-monitor has a `/metrics` exporter |
| **GitHub Actions** | CI in every active repo, plus release pipelines that publish wheels, sdists and 6-platform binaries |
| **FastAPI** | [CodeLens-AI](https://github.com/Ankitavasudev/CodeLens-AI) and [emotion-sense](https://github.com/Ankitavasudev/emotion-sense) backends |
| **React** | CodeLens-AI and emotion-sense frontends |
| **Three.js / WebGL** | SolarSystem: real planet textures, Kepler-correct orbits, orbit controls |
| **Canvas 2D** | NexusBoard: curve smoothing, geometry hit-testing, PNG and JSON export |
| **MediaPipe / OpenCV** | airmath (hand tracking + MNIST recognition) and airjam (pinch-gesture drum synth) hand tracking |
| **Testing** | 61 pytest tests in k8s-health-monitor, 33 node tests in NexusBoard, Go unit plus envtest integration in quota-guard |

---

## Experience

| Role | Organization | Notes |
| :--- | :--- | :--- |
| Open Source Contributor | konflux-ci, Meshery, Grafana, OpenTelemetry, KubeArmor | Merged PRs across Kubernetes, supply-chain, and observability projects (Go/Python/docs) |
| Research Assistant | Moonshot (YC S26) | Remote applied research with an early-stage YC team |
| Product Apprentice | DoraDAO · GWY Fellowship 2.0 | AI product building sessions with a shipping-first cohort |
| Scholar | SheFi · Season 17 | Selected SheFi Scholar, 2026 |

---

## Education

**University of Jammu** · Computer Science undergraduate

Coursework alongside hands-on work in Kubernetes, distributed systems and developer tooling.

<div align="center">
<img src="https://raw.githubusercontent.com/Ankitavasudev/Ankitavasudev/main/assets/coffee-cup.gif?v=1" width="120" alt="animated baby-pink coffee cup"/>
</div>

---

## GitHub Analytics

<p align="center">
  <img src="https://raw.githubusercontent.com/Ankitavasudev/Ankitavasudev/main/assets/divider.gif" width="100%" alt=""/>
</p>

<div align="center">

<img width="96%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Ankitavasudev&theme=tokyonight&v=20261209" alt="profile summary"/>

<br>

<img width="48%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Ankitavasudev&theme=tokyonight&v=20261209" alt="stats"/>

<img width="48%" src="https://streak-stats.demolab.com?user=Ankitavasudev&theme=tokyonight&hide_border=true&v=20261209" alt="streak"/>

</div>

---

## Contact

<div align="center">

<a href="https://linkedin.com/in/ankitasalaria21">
<img src="https://img.shields.io/badge/LinkedIn-Ankita_Salaria-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
<a href="mailto:ankitasalaria21@gmail.com">
<img src="https://img.shields.io/badge/Email-ankitasalaria21@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
</a>
<a href="https://github.com/Ankitavasudev">
<img src="https://img.shields.io/badge/GitHub-Ankitavasudev-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</a>
<a href="https://ankitavasudev.github.io">
<img src="https://img.shields.io/badge/Portfolio-ankitavasudev.github.io-181717?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"/>
</a>

</div>
