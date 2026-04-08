## Synchronization Status

<!-- DO NOT CHANGE BELOW THIS LINE -->

<!-- BEGIN SYNCTABLE -->

  | Application  | Environment | Status |
  | --- | --- | --- |
  | example | aks-sophie-dev | [![App Status](https://argocd.sophieagent.com/api/badge?name=-example-aks-sophie-dev&revision=true)](https://argocd.sophieagent.com/applications/-example-aks-sophie-dev) |
| identity | aks-sophie-dev | [![App Status](https://argocd.sophieagent.com/api/badge?name=-identity-aks-sophie-dev&revision=true)](https://argocd.sophieagent.com/applications/-identity-aks-sophie-dev) |

<!-- END -->
# Application Manifests for ArgoCD

This repository intents to provide a template for easily deploy Sophie Services against Kubernetes using ArgoCD and Github Actions.

## Directory Structure

```text

├── README.md  
├── apps  
│   ├── chatter  
│   │   ├── aks-sophie-dev  
│   │   │   ├── Chart.yaml  
│   │   │   └── values.yaml  
│   │   └── base  
│   │       ├── azureidentity.yaml  
│   │       ├── azureidentitybinding.yaml  
│   │       └── kustomization.yaml  
│   └── core  
│       ├── aks-sophie-dev  
│       │   ├── Chart.yaml  
│       │   └── values.yaml  
│       └── base  
│           ├── azureidentity.yaml  
│           ├── azureidentitybinding.yaml  
│           └── kustomization.yaml  
├── base  
│   ├── kustomization.yaml  
│   └── namespace.yaml  
└── config.yaml  
```

* `apps/`:
Holds applications to be deployed, the name matters! Keep it as clear as possible.

* `apps/<appname>`:
Defines the application name

* `apps/<appname>/base`:
Base manifests to be reused between environments. See more details [here](https://kubectl.docs.kubernetes.io/guides/introduction/kustomize/).

* `apps/<appname>/<envionment>`:
This is where you define which environments your service will be deployed, at current date we have:

  * aks-sophie-dev
  * aks-sophie-qa
  * aks-sophie-prod

  At this point, you can customize any aspect of your service like docker image, number of replicas, SSL endpoints, secrets and much more.

* `apps/<appname>/<envionment>/Chart.yaml`:
Chart declaration for you application, this will automatically install a complete sophie webservice based on your image and configuration.
At moment, you just need to put the name at the second line.

* `apps/<appname>/<envionment>/values.yaml`:
Declaration of your service to be deployed against <environment> and <appname>.

  * If you wanna change the TAG image of your app, change the folling block at the file, commit and push. Changes will be automatically detected and applied.

    ```yaml
    deploy:
      image: acrsophiedev.azurecr.io/argocd/helloworld
    ```

  * You can also set the hostname and port of you webservice:

    ```yaml
    loadbalancer:
    externalTraffic:
      domain: "yourservice.sophieagent.com"
    ```

  * If you want to set parameters or secrets stored on keyvault. First, set them into the keyvault before changing the file, otherwise deploy will fail.

    For environment variables (parameters):

    ```yaml
    config:
      parameters: 
        enabled: true
        Tenant: mytenant
    ```

    For secrets:

    ```yaml
    config:
      secrets:
        enabled: true
      - key: MongoPath
        objectName: dev-mongoconnstring
    ```
