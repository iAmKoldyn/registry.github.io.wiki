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