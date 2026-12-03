The home page: what to act on first. It follows the **Cluster** and **Running only** filters of the
top bar (see [usage](Usage)).

![Overview](images/overview.png)

## Tiles

| Tile | Shows | Opens |
| --- | --- | --- |
| Images | Up to date out of all, how many are outdated and how many to check (`unknown` or `error`) | the Images page |
| Helm charts | Up to date, and the ones outdated only because of a subchart | the Helm charts page |
| Critical CVEs with a fix | Their number, on how many images | the Images page, filtered |
| Clusters | Reachable out of all, with the error of the first unreachable one | the [Clusters page](Clusters-page) |

## To do

The urgent items, most urgent first:

1. unreachable clusters (they open the [Clusters page](Clusters-page));
2. images with critical CVEs that have a fix;
3. image checks in error;
4. major updates of images and of Helm charts;
5. tags pushed again with a newer image: floating tags (`latest`…) and version tags rebuilt under the same name (`new digest`);
6. images on an end of life OS.

A few of each kind are shown, so one kind does not hide the others. Click a line for its details
(images) or its list (charts, clusters).

## Charts and cards

- **Images by status**: click a segment or a status for the filtered list.
- **Pending updates by type** (major, minor, patch, newer, new digest): click a type for the Images
  page filtered on it (`images?update=major`).
- **Minor/patch or major**: how many images and Helm charts have a newer release in their own major
  version (*minor/patch*, the safe update) and how many a newer major version. One can count in both
  columns. Click a number for the Images or Helm charts page filtered on it (`charts?available=major`).
- **Security** (with Trivy Operator): findings per severity and the most exposed namespaces, see
  [Security](Security).

---

_This page is generated from [docs/ui-overview.md](https://github.com/Arcanexus/kube-tower/blob/main/docs/ui-overview.md): edit it there._
