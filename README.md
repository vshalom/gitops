# gitops

GitOps repository for my applications. Jenkins renders each application's Helm chart
and commits the result here; Argo CD deploys it. Nothing is applied to the cluster by hand.

```
systems/<department>/<environment>/<application>.yaml             # plain manifests (helm template output)
systems/<department>/<environment>/<application>-dashboard.yaml   # Grafana dashboard as a ConfigMap
ApplicationSet/systems-manifests.yaml                             # one Argo CD Application per file under systems/*/dev/
```

## Flow

```
app repo push -> Jenkins -> build, test, scan, push image -> helm template -> commit systems/hr/dev/onboardflow.yaml
                                                          -> dashboard      -> commit systems/hr/dev/onboardflow-dashboard.yaml
                                                                                -> Argo CD (ApplicationSet) syncs both to namespace "hr"
```

Apply the ApplicationSet once:

```bash
kubectl apply -n argocd -f ApplicationSet/systems-manifests.yaml
```

## Environments

| Environment | Folder | Deployed by Argo CD |
|---|---|---|
| dev | `systems/hr/dev/` | yes. The ApplicationSet watches `systems/*/dev/*.yaml` and creates an Application per file, for example `hr-dev-onboardflow` |
| qa | `systems/hr/qa/` | not yet. The folder exists so a pipeline run with `ENV=qa` has a place to write |
| prd | `systems/hr/prd/` | not yet. Same as qa |

Git does not keep empty folders, so `qa` and `prd` hold a `.gitkeep` file. The pipeline also creates the
target folder itself (`mkdir -p`), so a new environment or department never breaks a build.

Why only dev is deployed: this lab has a single cluster and one namespace per department, so identical
resource names from dev, qa and prd would overwrite each other. To deploy the other environments, widen the
ApplicationSet path to `systems/*/*/*.yaml` and give every environment its own namespace (or release name).

## Dashboards

The Grafana dashboard is a ConfigMap labeled `grafana_dashboard: "1"`, committed next to the application
(`onboardflow-dashboard.yaml`). The ApplicationSet turns it into its own Application
(`hr-dev-onboardflow-dashboard`), so the dashboard is managed by Argo CD like everything else. A Grafana with the
dashboard sidecar picks the label up; this lab cluster has no Grafana, so here it only proves the flow.
