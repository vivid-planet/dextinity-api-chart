# dextinity-api

## 1.1.1

### Patch Changes

- e461f26: Add the chart repository as the chart's source, so that Renovate links pull requests for chart updates to the repository and shows the changelog

## 1.1.0

### Minor Changes

- afff322: Add the value `lifecycle`, which sets the lifecycle hooks of the API container, such as a `preStop` pause.

## 1.0.0

### Major Changes

- Initial release, rebranded from `comet-api` 3.3.0 in the `comet-charts`
  repository. The chart name, the template helper prefix and the label and annotation keys
  moved from `comet`/`comet-dxp.com` to `dextinity`/`dextinity.com`. Charts are published
  as OCI artifacts under `oci://ghcr.io/vivid-planet/charts` instead of a Helm repository.
