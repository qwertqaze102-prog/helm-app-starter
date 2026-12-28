# helm-app-starter

[![ci](https://github.com/qwertqaze102-prog/helm-app-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/helm-app-starter/actions/workflows/ci.yml)

Production-oriented Helm v3 chart starter for stateless HTTP services, with JSON Schema validation and sensible security/availability defaults turned on out of the box:

- Rejects `image.tag: latest` via `values.schema.json`
- Non-root UID `10001`, `readOnlyRootFilesystem`, dropped capabilities, `seccompProfile: RuntimeDefault`, `automountServiceAccountToken: false`
- `checksum/config` pod annotation for automatic rollout on ConfigMap changes
- `PodDisruptionBudget`, `HorizontalPodAutoscaler` (`autoscaling/v2`), `topologySpreadConstraints`, `preStop` drain sleep
- `NetworkPolicy`, optional `Ingress` + TLS, optional Prometheus `ServiceMonitor`

## Check locally

```bash
helm lint charts/app -f examples/values-production.yaml
helm template payments charts/app -f examples/values-production.yaml | kubeconform -strict -ignore-missing-schemas -summary
```

## Publish & install via GHCR OCI

Tagging `v*` triggers [`.github/workflows/release-chart.yml`](./.github/workflows/release-chart.yml) to package and push the chart to `oci://ghcr.io/qwertqaze102-prog/charts/app`:

```bash
helm install my-app oci://ghcr.io/qwertqaze102-prog/charts/app --version 1.0.0 -f examples/values-production.yaml
```

## License

MIT
