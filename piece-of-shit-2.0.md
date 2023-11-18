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

#### Шаг 2: Автоматическая генерация и шифрование учетных данных без возможности просмотра

2. **Скрипт для автоматической генерации и применения Sealed Secrets**:

   Создайте скрипт `create-and-apply-sealed-secret.sh`, который выполнит следующие действия:

   - Автоматически сгенерирует имя пользователя и пароль.
   - Создаст `htpasswd` файл с этими учетными данными.
   - Создаст Kubernetes secret из файла `htpasswd`.
   - Зашифрует этот секрет с помощью `kubeseal`.
   - Применит зашифрованный секрет в Kubernetes кластере.
   - Убедится, что ни в одном из этих шагов учетные данные не будут отображены или сохранены.

   ```bash
   #!/bin/bash

   # Генерация учетных данных
   USERNAME=$(openssl rand -hex 6)
   PASSWORD=$(openssl rand -base64 12)

   # Создание htpasswd файла
   htpasswd -cbB htpasswd $USERNAME $PASSWORD 2> /dev/null

   # Создание Kubernetes secret
   kubectl create secret generic htpasswd-secret --from-file=htpasswd=./htpasswd --dry-run=client -o yaml > htpasswd-secret.yaml

   # Шифрование секрета
   kubeseal --format=yaml < htpasswd-secret.yaml > sealed-htpasswd-secret.yaml

   # Применение зашифрованного секрета
   kubectl apply -f sealed-htpasswd-secret.yaml

   # Удаление временных файлов
   rm htpasswd htpasswd-secret.yaml sealed-htpasswd-secret.yaml
   ```

#### Шаг 3: Развертывание Docker Registry в Kubernetes

3. **Создание и применение конфигурации Docker Registry**:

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
#### Шаг 4: Настройка `imagePullSecrets` для доступа к образам Docker Registry

4. **Добавление `imagePullSecrets` в конфигурации развертываний**:

   Для каждого развертывания, которому требуется доступ к образам из защищенного Docker Registry, добавьте поле `imagePullSecrets`, ссылающееся на созданный секрет.

   Пример `deployment.yaml` для приложения:
   ```yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: my-app-deployment
   spec:
     replicas: 1
     selector:
       matchLabels:
         app: my-app
     template:
       metadata:
         labels:
           app: my-app
       spec:
         containers:
         - name: my-app
           image: your-registry-url.com/your-image:tag
         imagePullSecrets:
         - name: htpasswd-secret
   ```

   Замените `your-registry-url.com/your-image:tag` на фактический путь к вашему образу.

### Как Kubernetes узнает о учетных данных и Docker Registry:

1. Скрипт генерирует учетные данные и запечатывает их в Sealed Secret.
2. Sealed Secret применяется в Kubernetes, где контроллер Sealed Secrets расшифровывает его в обычный Kubernetes Secret.
3. Развертывание Docker Registry в Kubernetes настроено на использование этого секрета для аутентификации, как определено в файле `registry-deployment.yaml`.

Этот процесс происходит благодаря скрипту `create-and-apply-sealed-secret.sh` для генерации учетных данных, использованию Kubernetes Secrets для хранения и конфигурации деплоя, которая указывает Kubernetes, как настроить и получить доступ к Docker Registry.

Следуя этим шагам, вы полностью автоматизируете процесс развертывания Docker Registry в Kubernetes. Учетные данные генерируются, шифруются и применяются без возможности их просмотра или доступа, даже для того, кто выполняет скрипт. Это обеспечивает высокий уровень безопасности и конфиденциальности важных данных.

### Дополнительные замечания

- Перед использованием убедитесь, что `openssl`, `kubectl` и `kubeseal` установлены и правильно настроены в вашей среде.
- Важно регулярно обновлять и проверять безопасность используемых инструментов и скриптов.

---