---

# Полное руководство по настройке Docker Registry в Kubernetes с персистентным хранилищем для чайников

## Предварительные требования
- Кластер Kubernetes запущен и работает.
- Инструмент командной строки `kubectl` настроен для связи с вашим кластером.

## Этап 1: Развертывание Docker Registry

### 1.1. Создание развертывания Docker Registry
- **Objective**: Развернуть Docker Registry как под в вашем кластере Kubernetes.
- **Steps**:
  - Создайте файл с именем `registry-deployment.yaml` со следующим содержимым:
    ```yaml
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
    ```
  - Примените развертывание с помощью:
    ```bash
    kubectl apply -f registry-deployment.yaml
    ```
  - **Проверка**: Запустите `kubectl get deployments`, чтобы убедиться, что `registry-deployment` работает.

### 1.2. Публикация Docker Registry внутри кластера
- **Objective**: Сделать Docker Registry доступным для других подов внутри вашего кластера Kubernetes.
- **Steps**:
  - Создайте файл с именем `registry-service.yaml` со следующим содержимым:
    ```yaml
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
  - Примените конфигурацию сервиса с помощью:
    ```bash
    kubectl apply -f registry-service.yaml
    ```
  - **Проверка**: Запустите `kubectl get services` и найдите `registry-service`.

## Этап 2: Настройка персистентного хранилища

### 2.1. Создание персистентного волюма (Persistent Volume)
- **Objective**: Обеспечить персистентное хранилище для Docker Registry.
- **Steps**:
  - Создайте файл с именем `registry-pv.yaml` со следующим содержимым:
    ```yaml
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
    ```
  - Примените персистентный волюм с помощью:
    ```bash
    kubectl apply -f registry-pv.yaml
    ```
  - **Примечание**: Замените `/path/on/your/host` на фактический путь на вашем узле.

### 2.2. Создание запроса на персистентный волюм (Persistent Volume Claim)
- **Objective**: Запросить хранение для Docker Registry.
- **Steps**:
  - Создайте файл с именем `registry-pvc.yaml` со следующим содержимым:
    ```yaml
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
    ```
  - Примените запрос на персистентный волюм с помощью:
    ```bash
    kubectl apply -f registry-pvc.yaml
    ```

### 2.3. Обновление развертывания Docker Registry для использования PVC
- **Objective**: Подключить запрос на персистентный волюм в под Docker Registry.
- **Steps**:
  - Обновите `registry-deployment.yaml`, включив PVC:
    ```yaml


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
    ```
  - Примените обновленное развертывание:
    ```bash
    kubectl apply -f registry-deployment.yaml
    ```
  - **Проверка**: Проверьте, что под registry работает и PVC успешно привязан к PV.

## Этап 3: Использование внутреннего реестра
- **Objective**: Пометить и загрузить Docker-образы в ваш внутренний реестр.
- **Steps и проверка**:
  - Пометьте образ: `docker tag [ваш-образ] registry-service:5000/[ваш-образ]`.
  - Загрузите образ: `docker push registry-service:5000/[ваш-образ]`.
  - Вытяните образ из реестра внутри кластера для проверки: `docker pull registry-service:5000/[ваш-образ]`.

## Этап 4: Использование Kubernetes Secrets для Docker Registry (При Необходимости)

### 4.1. Создание Secrets для аутентификации в Docker Registry
- **Objective**: Сохранить учетные данные Docker Registry в Kubernetes secrets для обеспечения безопасности.
- **Steps**:
  - Если вы настроили аутентификацию в вашем Docker Registry, вам нужно создать secret в Kubernetes для хранения этих учетных данных.
  - **Команда**:
    ```bash
    kubectl create secret docker-registry my-registry-secret --docker-server=registry-service:5000 --docker-username=<имя_пользователя> --docker-password=<пароль> --docker-email=<email>
    ```
    - Замените `<имя_пользователя>`, `<пароль>` и `<email>` на фактические учетные данные для вашего Docker Registry.
  - **Проверка**: Попробуйте загрузить образ из реестра, используя учетные данные, чтобы убедиться в настройке.

### 4.2. Использование Secrets при развертывании приложения
- **Objective**: Использовать образы из защищенного внутреннего реестра в развертке приложений.
- **Steps**:
  - В конфигурации развертке вашего приложения укажите secret для загрузки образа:
    ```yaml
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: my-app
    spec:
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
    - Поле `imagePullSecrets` указывает Kubernetes использовать `my-registry-secret` для загрузки образа.
  - **Проверка**: После применения развертывания проверьте статус пода с помощью `kubectl get pods`. Убедитесь, что под работает и не застрял в ошибке загрузки образа.

## Дополнительные ВОЗМОЖНЫЕ соображения
- **Внешний доступ**: При необходимости настройте Ingress или LoadBalancer для внешнего доступа к реестру.
- **Security**: Для производственных сред обеспечьте безопасность вашего реестра с помощью TLS и аутентификации.