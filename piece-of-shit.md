---

## Шаг 1: Создание Secret-a для Docker Registry

Перед развертыванием Docker Registry, необходимо создать secret для безопасного хранения учетных данных. Это обеспечит конфиденциальность важной информации и позволит использовать ее в процессе работы реестра.

### Команда для Создания Secret-a
```bash
kubectl create secret docker-registry my-registry-secret --docker-server=registry-service:5000 --docker-username=<username> --docker-password=<password> --docker-email=<email>
```
- Замените `<username>`, `<password>` и `<email>` на ваши учетные данные Docker Registry.
- Выполнение этой команды создаст secret с именем `my-registry-secret`, который будет использоваться для аутентификации в Docker Registry.

## Шаг 2: Применение YAML Файла для Развертывания Docker Registry

После создания secret-a, можно перейти к развертыванию Docker Registry в кластере Kubernetes. Это включает настройку постоянного хранилища (Persistent Storage), развертывание самого реестра и создание сервиса для доступа к нему.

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
- Сохраните содержимое в файл `registry-complete-setup.yaml`.

### Применение YAML Файла
```bash
kubectl apply -f registry-complete-setup.yaml
```
- Эта команда применит конфигурацию, описанную в YAML-файле, создав необходимые ресурсы в вашем кластере Kubernetes.