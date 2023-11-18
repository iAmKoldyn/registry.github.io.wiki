---

## Полное Руководство по Развертыванию Docker Registry в Kubernetes с Использованием Sealed Secrets

### Обзор

Это руководство описывает:
1. Установку контроллера Sealed Secrets в Kubernetes.
2. Автоматическую генерацию, шифрование и применение Sealed Secret для учетных данных Docker Registry.
3. Развертывание защищенного Docker Registry в Kubernetes.

### Предварительные требования

- Работающий кластер Kubernetes.
- Установленный и настроенный `kubectl`.
- Установленный `kubeseal` и контроллер Sealed Secrets.

### Пошаговая инструкция

#### Шаг 1: Установка контроллера Sealed Secrets

1. **Установите контроллер Sealed Secrets**:
   ```bash
   kubectl apply -f https://github.com/bitnami-labs/sealed-secrets/releases/download/v0.16.0/controller.yaml
   ```

#### Шаг 2: Автоматическая генерация и шифрование учетных данных

2. **Автоматическая генерация учетных данных**:
   Создайте скрипт для генерации имени пользователя и пароля, например, с использованием `openssl`.

3. **Создание и шифрование секрета Kubernetes**:
   Автоматически создайте секрет Kubernetes из сгенерированных данных и зашифруйте его с помощью `kubeseal`.

4. **Примените Sealed Secret в вашем кластере**:
   ```bash
   kubectl apply -f sealed-htpasswd-secret.yaml
   ```

#### Шаг 3: Развертывание Docker Registry в Kubernetes

5. **Создание и применение конфигурации Docker Registry**:

   `registry-deployment.yaml`:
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
           - name: htpasswd-volume
             mountPath: /auth
             readOnly: true
           env:
           - name: REGISTRY_AUTH
             value: "htpasswd"
           - name: REGISTRY_AUTH_HTPASSWD_REALM
             value: "Registry Realm"
           - name: REGISTRY_AUTH_HTPASSWD_PATH
             value: "/auth/htpasswd"
         volumes:
         - name: registry-storage
           persistentVolumeClaim:
             claimName: registry-pvc
         - name: htpasswd-volume
           secret:
             secretName: htpasswd-secret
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

   Примените эту конфигурацию с помощью:
   ```bash
   kubectl apply -f registry-deployment.yaml
   ```

### Заключение

Следуя этим шагам, вы успешно развернули Docker Registry в вашем кластере Kubernetes. Реестр защищен учетными данными, которые генерируются и шифруются автоматически, исключая возможность их просмотра даже администраторами Kubernetes. Это повышает безопасность установки и обеспечивает конфиденциальность важных данных.