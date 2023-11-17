---

### YAML Файл: `registry-complete-setup.yaml`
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
    path: /mnt/data/registry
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

### Команда для Создания Secret-a
```bash
kubectl create secret docker-registry my-registry-secret --docker-server=registry-service:5000 --docker-username=<username> --docker-password=<password> --docker-email=<email>
```
Замените `<username>`, `<paassword>` и `<email>` на ваши учетные данные Docker Registry.

### Применение YAML Файла и Создание Secret-a
1. **Примените YAML Файл**: Сохраните вышеуказанное содержимое в файл под названием `registry-complete-setup.yaml` и примените его, используя команду:
   ```bash
   kubectl apply -f registry-complete-setup.yaml
   ```
2. **Создайте Secret**: Используйте предоставленную команду для создания `my-registry-secret`, заменяя содержимое параметров на ваши фактические учетные данные реестра.

Настройка развернет Docker Registry внутри кластера Kubernetes с персистентным волюмом для хранения данных и создаст secret для любых потребностей(аутентификации).