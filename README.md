# gitops

GitOps repository for my applications. Jenkins renders each application's Helm chart
and commits the result here; Argo CD deploys it.

```
systems/<department>/<environment>/<application>.yaml   # plain manifests (helm template output)
dashboards/<user>-<application>.json                    # Grafana dashboards
ApplicationSet/systems-manifests.yaml                   # one Argo CD Application per file under systems/*/dev/
```

Flow:

```
app repo push -> Jenkins -> build + push image -> helm template -> commit systems/hr/dev/onboardflow.yaml
                                                                   -> Argo CD (ApplicationSet) syncs it to namespace "hr"
```

Apply the ApplicationSet once:

```bash
kubectl apply -n argocd -f ApplicationSet/systems-manifests.yaml
```
