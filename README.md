# Lab 6 — Kubernetes avec Minikube

Ce dépôt contient le déploiement Kubernetes de l’API de prédiction du churn. Le pipeline génère les données synthétiques utilisées pour entraîner le modèle.

## Préparer les données

Prérequis pour Windows : Python 3.12, Docker, Minikube et kubectl. À la racine du dépôt, exécuter les commandes suivantes dans PowerShell.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe src/generate_data.py
.\.venv\Scripts\python.exe src/prepare_data.py
minikube start --driver=docker --kubernetes-version=v1.28.3 --cni=calico
```

## Déployer sur Kubernetes

Les [manifestes Kubernetes](k8s/) déploient deux réplicas, un Service NodePort, une ConfigMap et une NetworkPolicy. Le Job entraîne et valide le modèle sur un PVC de 5 Gi partagé avec l’API. Les sondes vérifient `/startup`, `/ready` et `/health`.

La cible Docker par défaut utilise Python 3.12 et [scikit-learn 1.7.2](requirements.txt). Elle nécessite `data/processed.csv` généré par le pipeline ci-dessous. Depuis la racine du dépôt, avec un profil Minikube actif prenant en charge les NetworkPolicies, exécuter ces commandes sur un namespace neuf.

```powershell
docker build -t churn-api:v1 .
minikube image load churn-api:v1
kubectl create namespace churn-mlops
kubectl config set-context --current --namespace=churn-mlops
(Get-Content -Raw k8s/secret.yaml.example).Replace('__TOKEN__', [guid]::NewGuid().ToString('N')) | kubectl apply -f -
kubectl apply -f k8s/pvc.yaml -f k8s/configmap.yaml -f k8s/job-train.yaml
kubectl wait --for=condition=complete job/churn-train --timeout=180s
kubectl apply -f k8s/deployment.yaml -f k8s/service.yaml -f k8s/networkpolicy.yaml
kubectl rollout status deployment/churn-api
kubectl port-forward svc/churn-api-service 30080:80
```

Le [modèle de Secret](k8s/secret.yaml.example) ne contient aucune valeur réelle. Après quelques prédictions via [Swagger](http://127.0.0.1:30080/docs), lancer `kubectl exec deployment/churn-api -- python src/monitor_drift.py` dans un second terminal.
