## Synchronization Status

<!-- DO NOT CHANGE BELOW THIS LINE -->

<!-- BEGIN SYNCTABLE -->

  | Application  | Environment | Status |
  | --- | --- | --- |
  | common | aks-sophie-dev | [![App Status](https://argocd.sophieagent.com/api/badge?name=-common-aks-sophie-dev&revision=true)](https://argocd.sophieagent.com/applications/-common-aks-sophie-dev) |
| example | aks-sophie-dev | [![App Status](https://argocd.sophieagent.com/api/badge?name=-example-aks-sophie-dev&revision=true)](https://argocd.sophieagent.com/applications/-example-aks-sophie-dev) |

<!-- END -->
# Application Manifests for ArgoCD

This repository intents to provide a template for easily deploy Sophie Services against Kubernetes using ArgoCD and Github Actions, for a more complete documentation you can access this documentation [documentation](https://stefaninisophiedelivery.atlassian.net/wiki/spaces/DevOps1/pages/1661141116/Argocd).

## Directory Structure

```
├── .github
│   └── workflows
│       ├── generate_sync_table.yaml
│       ├── release.yml
│       ├── resources.yaml
│       └── validate.yml
├── apps
│   ├── kustomize-example
│   │   ├── aks-sophie-dev
│   │   │   └── kustomization.yaml
│   │   ├── aks-sophie-qa
│   │   │   ├── deploymentexample.yaml
│   │   │   └── kustomization.yaml
│   │   └── base
│   │       ├── deploymentexample.yaml
│   │       └── kustomization.yaml
│   ├── manifests-example
│   │   └── aks-sophie-dev
│   │       └── deployment.yaml
│   ├── helm-example
│   │   └── aks-sophie-dev
│   │       ├── Chart.yaml
│   │       └── values.yaml
│   └── azure-identity
│       └── aks-sophie-dev
│           ├── Chart.yaml
│           └── values.yaml
├── CODEOWNERS
├── README.MD
├── argocd.yaml
└── resources.yaml  
```