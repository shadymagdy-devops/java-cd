# java-cd

This repo has the Kubernetes files for my java app. ArgoCD deploys from here.

The shady-magdy folder has the app itself:

- deployment.yaml runs the app with 2 replicas
- service.yaml is a NodePort service on port 30090

The argocd folder has the ArgoCD setup:

- project.yaml is the project. It only allows the shady-magdy namespace.
- application.yaml is the app. It watches the shady-magdy folder with auto sync and self heal on.

I don't change the image tag by hand. The pipeline in my java repo builds a new image
and updates the tag in deployment.yaml. Then ArgoCD syncs it to the cluster.
