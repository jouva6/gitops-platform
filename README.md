# GitOps Platform with k3s + Argo CD

Projet portfolio Junior DevOps.

Plateforme GitOps complète avec :
- Cluster Kubernetes léger (k3s)
- Argo CD en pattern App of Apps
- Environnements séparés dev et prod
- Applications frontend (Nginx) et API
- Synchronisation automatique depuis GitHub
- Gestion des replicas par environnement avec Kustomize

## Architecture

GitHub (gitops-platform)
        ↓
   Argo CD (App of Apps)
        ├── root-app
        ├── dev-apps  → namespace dev
        └── prod-apps → namespace prod
                ↓
           Cluster k3s

## Structure du dépôt

gitops-platform/
├── apps/
│   ├── frontend/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   └── kustomization.yaml
│   └── api/
│       ├── deployment.yaml
│       ├── service.yaml
│       └── kustomization.yaml
├── envs/
│   ├── dev/
│   │   └── kustomization.yaml
│   └── prod/
│       └── kustomization.yaml
└── argocd/
    ├── root-app.yaml
    ├── dev-apps.yaml
    └── prod-apps.yaml

## Objectif du projet

Montrer la capacité à :
- Installer et utiliser Kubernetes (k3s)
- Mettre en place Argo CD
- Utiliser le pattern App of Apps
- Gérer plusieurs environnements (dev / prod)
- Appliquer des changements via Git (GitOps)
- Utiliser Kustomize pour personnaliser les déploiements

## Prérequis

- Vagrant + VirtualBox
- Ubuntu 22.04

## Installation du cluster

vagrant up
vagrant ssh

curl -sfL https://get.k3s.io | sh -

mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER:$USER ~/.kube/config
export KUBECONFIG=~/.kube/config

## Installation d'Argo CD

kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

kubectl patch svc argocd-server -n argocd -p '{"spec":{"type":"NodePort"}}'
kubectl get svc -n argocd argocd-server

kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
echo

## Déploiement de la plateforme

kubectl apply -f https://raw.githubusercontent.com/jouva6/gitops-platform/main/argocd/root-app.yaml

## Vérification

kubectl get applications -n argocd
kubectl get pods -n dev
kubectl get pods -n prod

## Test GitOps

Modifier le nombre de replicas dans envs/prod/kustomization.yaml, puis :

git add .
git commit -m "Scale application"
git push

Argo CD synchronise automatiquement le cluster.

## Accès aux applications (NodePort)

kubectl patch svc frontend -n dev -p '{"spec":{"type":"NodePort"}}'
kubectl patch svc api -n dev -p '{"spec":{"type":"NodePort"}}'
kubectl get svc -n dev

Puis accéder via :
http://192.168.56.60:PORT

## Compétences démontrées

- Kubernetes / k3s
- Argo CD
- GitOps
- App of Apps
- Kustomize
- Gestion multi-environnements
- Infrastructure as Code

## Auteur

[Juba / YAHIAOUI]
AWS Cloud Practitioner
