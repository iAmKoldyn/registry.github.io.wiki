### Инструкция по эксплуатации:

1. **Замените Host Path**: Измените путь в разделе `hostPath` персистентного хранилища (Persistent Volume) на соответствующее место на вашем узле.

2. **Запустите YAML-Файл**: Сохраните содержимое в файл (например, `registry-setup.yaml`) и запустите, используя команду `kubectl apply -f registry-setup.yaml`.

3. **Проверка**: Убедитесь, что все компоненты корректно развернулись, используя команду `kubectl get pv,pvc,deployments,services`.

Этот YAML-файл деплоит Docker Registry, делает его доступным внутри вашего кластера и обеспечивает сохранение данных через персистентное хранилище. 
ВАЖНО: Не забыть настроить хранилище и path в соответствии с конфигурацией и требованиями вашего кластера.
```yaml
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: registry-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /path/on/your/host
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: registry-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: registry-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: registry
  template:
    metadata:
      labels:
        app: registry
    spec:
      containers:
      - name: registry
        image: registry:2
        ports:
        - containerPort: 5000
        volumeMounts:
        - name: registry-storage
          mountPath: /var/lib/registry
      volumes:
      - name: registry-storage
        persistentVolumeClaim:
          claimName: registry-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: registry-service
spec:
  selector:
    app: registry
  ports:
    - protocol: TCP
      port: 5000
      targetPort: 5000
```

---

`my-registry-secret` не включен в предоставленный YAML-файл, потому что secret Kubernetes должны создаваться отдельно. Обычно они не включаются напрямую в YAML-файл вместе с развертываниями и сервисами по соображениям безопасности. Вместо этого они создаются с использованием команды `kubectl create secret`.

Вот как вы можете создать `my-registry-secret` и затем использовать его в вашем деплое:

### Создание `my-registry-secret`

Вы можете создать `my-registry-secret`, используя следующую команду:

```bash
kubectl create secret docker-registry my-registry-secret --docker-server=registry-service:5000 --docker-username=<имя_пользователя> --docker-password=<пароль> --docker-email=<email>
```

Замените `<имя_пользователя>`, `<пароль>` и `<email>` на фактические учетные данные вашего Docker Registry.

### Использование `my-registry-secret` в развертывании

После создания secret-a, вы можете использовать его в файле YAML вашего деплоймента. Пример фрагмента, показывающего, как использовать этот secret в деплое:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 1
  ...
  template:
    ...
    spec:
      containers:
      - name: my-app
        image: registry-service:5000/my-app-image
      imagePullSecrets:
      - name: my-registry-secret
```

В этом примере `imagePullSecrets` используется для указания Kubernetes, какой secret использовать при загрузке приватного образа из вашего Docker Registry.

Метод гарантирует, что конфиденциальные данные (например, учетные данные Docker Registry) обрабатываются безопасно и не раскрываются в тексте YAML-файлов.