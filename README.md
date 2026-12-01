# devops-gitops

GitOps-конфигурация приложения https://hw3.novik.tech для ДЗ 7.
Код и CI: https://github.com/EugeneMNS/devops-hometask-01/tree/week7.
Argo CD: https://argocd.hw3.novik.tech.

## Управление ресурсами

- `helm/postgres`: отдельный Helm-релиз `postgres` в namespace `default`.
  StatefulSet сохраняет имя `postgres`, volumeClaimTemplate — `data`;
  используется существующий PVC `data-postgres-0` из week6.
- `helm/myapp`: backend, frontend, ConfigMaps, Secret, Services и Ingress,
  которыми управляет Argo CD Application `myapp` (`main`, prune + selfHeal).
- `argocd-values.yaml`: Argo CD chart 10.2.2 / app v3.4.6,
  helm-secrets 4.7.6, SOPS и age-ключ через Kubernetes Secret.
- `.sops.yaml`: публичный age recipient; оба `helm/*/secrets.yaml` зашифрованы.
- `.github/workflows/gitleaks.yml`: проверка истории на утечки секретов.

Backend работает с UID/GID 1000, read-only корнем, writable `/tmp` и
`allowPrivilegeEscalation: false`. В обоих Deployment по одной реплике.
ServiceMonitor и HPA выключены. Postgres не входит в Argo CD Application.

## Локальная проверка

```bash
export SOPS_AGE_KEY_FILE="$HOME/.config/sops/age/keys.txt"
export HELM_SECRETS_DECRYPT_SECRETS_IN_TMP_DIR=true
helm secrets lint helm/postgres -f helm/postgres/values.yaml -f helm/postgres/secrets.yaml
helm secrets lint helm/myapp -f helm/myapp/values.yaml -f helm/myapp/values-production.yaml -f helm/myapp/secrets.yaml
gitleaks git . --redact --config .gitleaks.toml
```

Приватный ключ хранится вне репозитория, с правами 0600. Не публикуйте его и
не сохраняйте расшифрованные values в git. Секреты в двух чартах используют
существующие одинаковые логин и пароль БД, чтобы сохранить доступ к PVC week6.

## Установка

Нужны работающий k3s, ingress-nginx, cert-manager, ClusterIssuer
`letsencrypt-prod`, Secret `default/dockerhub-cred` и DNS на VPS.
При миграции сначала сделайте дамп БД и резервную копию raw-ресурсов;
затем удалите заменяемые raw-объекты, сохранив PVC и dockerhub-cred.

```bash
helm install postgres ./helm/postgres -n default \
  -f helm/postgres/values.yaml -f secrets://helm/postgres/secrets.yaml
kubectl create namespace argocd
kubectl -n argocd create secret generic helm-secrets-private-keys \
  --from-file=key.txt="$SOPS_AGE_KEY_FILE"
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update argo
helm install argocd argo/argo-cd -n argocd --version 10.2.2 -f argocd-values.yaml
kubectl apply -f application.yaml
```

CI из code-репозитория собирает оба SHA-образа, создаёт PR только с новыми
тегами в `helm/myapp/values-production.yaml`, ждёт проверки, сливает PR,
запускает `argocd app sync` и проверяет приложение. Argo CD аккаунт
`github-actions` имеет `get` и `sync` для `default/myapp`, а также чтение
проекта `default`, необходимое командам CLI.
Его токен и GitHub PAT хранятся в Actions secrets code-репозитория.

После миграции:

```bash
helm list -A
kubectl get sts postgres
kubectl get pvc data-postgres-0
kubectl -n argocd get application myapp
kubectl -n argocd get certificate argocd-server-tls
curl -fsS https://hw3.novik.tech/api/health
```
