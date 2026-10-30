kube-tower connects to all your Kubernetes clusters, inventories every container image and every Helm
chart (with its subcharts), and tells you which ones have a newer version available, as a read-only
dashboard: it never updates anything.

![Overview](images/overview.png)

New here? Install it with the [quick start](https://github.com/Arcanexus/kube-tower/blob/main/README.md#quick-start), then follow the guides below.

## Getting started

| Guide | Content |
| --- | --- |
| [Installation](Installation) | Helm, ArgoCD, ingress, upgrades, requirements |
| [Configuration](Configuration) | every setting, registry authentication, secrets |
| [Authentication](Authentication) | login, admin password, local accounts, SSO with OIDC (Authentik, Dex, Keycloak), readonly and admin roles, API with Basic auth |
| [Clusters](Clusters) | registering remote clusters, reusing ArgoCD clusters |
| [Registries](Registries) | Docker Hub, ECR, Artifact Registry, ACR, Harbor, Artifactory...: authentication, private CAs |

## Using kube-tower

| Guide | Content |
| --- | --- |
| [Usage](Usage) | the pages, filters and sorting, rescans, administration, statuses, JSON API |
| [Vulnerabilities](Vulnerabilities) | CVE detection with Trivy Operator reports or Trivy |
| [Security](Security) | Trivy Operator config audit, exposed secrets, RBAC, infrastructure and compliance reports |
| [Metrics and Grafana](Metrics-and-Grafana) | Prometheus exporter, PromQL examples, alerts, Grafana dashboard |
| [Troubleshooting](Troubleshooting) | common errors and how to fix them |

## Inside kube-tower

| Guide | Content |
| --- | --- |
| [Architecture](Architecture) | diagrams of the roles, the single and distributed modes, a scan step by step |
| [Scaling](Scaling) | distributed mode: UI, controller, worker and Trivy pods, standby controller, Redis / Valkey |
| [Development](Development) | run locally, tests and coverage, project layout, releases |
| [ADR 0001](ADR-0001-kube-tower-architecture) | architecture decisions |
| [ADR 0002](ADR-0002-horizontal-scaling-with-roles) | horizontal scaling with roles |
| [ADR 0003](ADR-0003-the-processes-talk-through-Valkey) | the processes talk through Valkey |

The [changelog](https://github.com/Arcanexus/kube-tower/blob/main/CHANGELOG.md) lists what changed in each version.

## Where to read it

This documentation lives in the `docs/` directory of the repository, next to the code: every change
of kube-tower updates it in the same pull request. It is published to the
[wiki](https://github.com/Arcanexus/kube-tower/wiki) after every merge to `main` (by
`.github/workflows/wiki.yml`), so the wiki always shows the documentation of the `main` branch. To
fix or improve a page, edit the file in `docs/` and open a pull request: edits made in the wiki are
overwritten by the next publication.

---

_This page is generated from [docs/README.md](https://github.com/Arcanexus/kube-tower/blob/main/docs/README.md): edit it there._
