kube-tower connects to all your Kubernetes clusters, inventories every container image and every Helm
chart (with its subcharts), and shows their versions, their lifecycle and their vulnerabilities in one
dashboard: which ones have a newer version, what is urgent, where each one runs. With krr, it also shows
the CPU and memory each container reserves next to what it really uses.

![Overview](images/overview.png)

## Where to start

| I want to | Read |
| --- | --- |
| Try it in a few minutes | [Quick start](Quick-start) |
| Know how it differs from Renovate, watchtower, version-checker... | [Comparison](Comparison) |
| Size the cluster, check what is needed | [Prerequisites](Prerequisites) |
| Install it for real (ingress, ArgoCD) | [Installation](Installation) |
| Scan other clusters, private registries, add single sign-on | [Configure](#configure) |
| Understand a page or a status | [Usage](Usage) and one page per screen, [Statuses and versions](Statuses-and-versions) |
| Look up a setting, a chart value, an endpoint, a metric | [Reference](#reference) |
| Fix an error | [Troubleshooting](Troubleshooting) |

## Getting started

| Page | Content |
| --- | --- |
| [Quick start](Quick-start) | install, first login, first scan, next steps |
| [Prerequisites](Prerequisites) | Kubernetes, tools, optional components, network, hardware guidelines by size of inventory |
| [Installation](Installation) | Helm, ArgoCD (complete example, distributed mode), uninstalling |
| [Upgrading](Upgrading) | upgrade commands and what changes between versions |
| [Comparison](Comparison) | kube-tower next to watchtower, Renovate, version-checker, Nova, Argo CD Image Updater, Trivy Operator |

## Configure

| Page | Content |
| --- | --- |
| [Clusters](Clusters) | registering remote clusters, reusing ArgoCD clusters, EKS, GKE and AKS |
| [Registries](Registries) | Docker Hub, ECR, Artifact Registry, ACR, Harbor, Artifactory...: credentials, cloud identities, private CAs |
| [Chart sources](Chart-sources) | Helm charts of ArgoCD Applications, Flux HelmReleases and the helm command: what is read, permissions, repositories |
| [Authentication](Authentication) | admin account, local accounts, single sign-on with OIDC (Authentik, Dex, Keycloak) |
| [RBAC](RBAC) | roles, permissions per action, clusters each role sees, roles from OIDC groups |
| [Vulnerabilities](Vulnerabilities) | CVEs from Trivy Operator reports or Trivy, the Trivy setups |
| [Security](Security) | Trivy Operator config audit, exposed secrets, RBAC, infrastructure and compliance reports |
| [Resources](Resources) | CPU and memory recommendations of krr from Prometheus: enabling, Prometheus, permissions |
| [Scaling](Scaling) | distributed mode: UI, controller, worker and Trivy pods, Valkey, sizing |
| [Metrics and Grafana](Metrics-and-Grafana) | Prometheus metrics, PromQL examples, alerts, Grafana dashboard |
| [Homepage and dashboards](Homepage-and-dashboards) | a kube-tower widget on Homepage, Dashy, Glance or Homarr, from `GET /api/summary` |
| [Notifications](Notifications) | one ntfy message per scan with what is new: unreachable clusters, critical CVEs, major updates; the ntfy of the chart |
| [Muting](Muting) | accept an update or a vulnerability for now: rules with a reason and an end date |

## Use the UI

| Page | Content |
| --- | --- |
| [Usage](Usage) | what all pages share: sidebar, top bar, lists, detail panels, About |
| [Overview page](Overview-page) | tiles, the to do list, charts |
| [Images page](Images-page) | versions and vulnerabilities of every image, detail panel |
| [Helm charts page](Helm-charts-page) | charts and subcharts, detail panel |
| [Security page](Security-page) | Trivy Operator reports: tiles, list, failed checks |
| [Clusters page](Clusters-page) | nodes by role and node group, their versions, what differs |
| [Resources page](Resources-page) | requests and limits next to the recommendations of krr, detail panel |
| [Administration page](Administration-page) | scans, clusters, pods, settings, API, logs |
| [Statuses and versions](Statuses-and-versions) | statuses, how tags are compared, versioning schemes, floating tags, tags pushed again, charts |

## Reference

| Page | Content |
| --- | --- |
| [Configuration](Configuration) | every setting of `config.yaml` |
| [Chart values](Chart-values) | every value of the Helm chart |
| [API](API) | JSON endpoints, authentication, examples |
| [Permissions](Permissions) | every Kubernetes permission, and the options that widen them |
| [Network and ports](Network-and-ports) | ports, endpoints, outbound connections, network policies |
| [Signed images and SBOM](Signed-images-and-SBOM) | verify the cosign signature of the image and the chart, read their SBOM |

## Help and internals

| Page | Content |
| --- | --- |
| [Troubleshooting](Troubleshooting) | common errors and how to fix them, by topic |
| [Architecture](Architecture) | the roles, single and distributed modes, a scan step by step, design choices |
| [Development](Development) | run locally, tests, project layout, documentation, releases |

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
