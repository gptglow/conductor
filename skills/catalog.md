# Каталог скиллов агента

Этот каталог описывает набор скиллов, доступных расширению Conductor.

## Скиллы Firebase
Скиллы, посвящённые настройке, управлению и использованию различных сервисов Firebase.

### firebase-ai-logic-basics
- **Описание**: Официальный скилл для интеграции Firebase AI Logic (Gemini API) в веб-приложения. Покрывает настройку, мультимодальный инференс, структурированный вывод и безопасность.
- **URL**: https://raw.githubusercontent.com/firebase/agent-skills/main/skills/firebase-ai-logic-basics/
- **Сторона**: 1p
- **Признаки обнаружения**:
    - **Зависимости**: `firebase`, `firebase-admin`
    - **Ключевые слова**: `Firebase`, `AI Logic`, `Gemini API`, `GenAI`

### firebase-app-hosting-basics
- **Описание**: Развёртывание и управление веб-приложениями с помощью Firebase App Hosting. Используйте этот скилл при развёртывании Next.js/Angular-приложений с бэкендами.
- **URL**: https://raw.githubusercontent.com/firebase/agent-skills/main/skills/firebase-app-hosting-basics/
- **Сторона**: 1p
- **Признаки обнаружения**:
    - **Зависимости**: `firebase`, `firebase-admin`
    - **Ключевые слова**: `Firebase App Hosting`, `Next.js`, `Angular`

### firebase-auth-basics
- **Описание**: Руководство по настройке и использованию Firebase Authentication. Используйте этот скилл, когда приложению пользователя нужны вход в систему, управление пользователями или защищённый доступ к данным через правила аутентификации.
- **URL**: https://raw.githubusercontent.com/firebase/agent-skills/main/skills/firebase-auth-basics/
- **Сторона**: 1p
- **Признаки обнаружения**:
    - **Зависимости**: `firebase`, `firebase-admin`
    - **Ключевые слова**: `Firebase Authentication`, `Auth`, `Sign-in`

### firebase-basics
- **Описание**: Руководство по настройке и использованию Firebase. Используйте этот скилл, когда пользователь начинает работу с Firebase — настраивает локальное окружение, использует Firebase впервые или добавляет его в своё приложение.
- **URL**: https://raw.githubusercontent.com/firebase/agent-skills/main/skills/firebase-basics/
- **Сторона**: 1p
- **Признаки обнаружения**:
    - **Зависимости**: `firebase`, `firebase-admin`
    - **Ключевые слова**: `Firebase`, `Setup`

### firebase-data-connect-basics
- **Описание**: Создание и развёртывание бэкендов Firebase Data Connect с PostgreSQL. Применяется для дизайна схем, GraphQL-запросов/мутаций, авторизации и генерации SDK для веб-, Android-, iOS- и Flutter-приложений.
- **URL**: https://raw.githubusercontent.com/firebase/agent-skills/main/skills/firebase-data-connect-basics/
- **Сторона**: 1p
- **Признаки обнаружения**:
    - **Зависимости**: `firebase`, `firebase-admin`
    - **Ключевые слова**: `Firebase Data Connect`, `PostgreSQL`, `GraphQL`

### firebase-firestore-basics
- **Описание**: Полное руководство по основам Firestore: подготовка, правила безопасности и использование SDK. Используйте этот скилл, когда пользователю нужна помощь с настройкой Firestore, написанием правил безопасности или использованием SDK Firestore в приложении.
- **URL**: https://raw.githubusercontent.com/firebase/agent-skills/main/skills/firebase-firestore-basics/
- **Сторона**: 1p
- **Признаки обнаружения**:
    - **Зависимости**: `firebase`, `firebase-admin`
    - **Ключевые слова**: `Firestore`, `Database`, `Security Rules`

### firebase-hosting-basics
- **Описание**: Скилл для работы с Firebase Hosting (Classic). Используйте, когда нужно развернуть статические веб-приложения, SPA или простые микросервисы. НЕ используйте для Firebase App Hosting.
- **URL**: https://raw.githubusercontent.com/firebase/agent-skills/main/skills/firebase-hosting-basics/
- **Сторона**: 1p
- **Признаки обнаружения**:
    - **Зависимости**: `firebase`, `firebase-admin`
    - **Ключевые слова**: `Firebase Hosting`, `Static Hosting`

## Скиллы DevOps
Скиллы для проектирования, построения и управления CI/CD-конвейерами и инфраструктурой на Google Cloud.

### cloud-deploy-pipelines
- **Описание**: Управление полным жизненным циклом Google Cloud Deploy: от проектирования и создания конвейеров доставки до управления релизами и отладки сбоев.
- **URL**: https://raw.githubusercontent.com/gemini-cli-extensions/devops/main/skills/cloud-deploy-pipelines/
- **Сторона**: 1p
- **Признаки обнаружения**:
    - **Зависимости**: `skaffold`
    - **Ключевые слова**: `Cloud Deploy`, `delivery pipeline`, `skaffold.yaml`, `clouddeploy.yaml`

### gcp-cicd-deploy
- **Описание**: Помощник по развёртыванию приложений в Google Cloud с поддержкой статических сайтов (GCS), Cloud Run (Buildpacks или образы) и GKE.
- **URL**: https://raw.githubusercontent.com/gemini-cli-extensions/devops/main/skills/gcp-cicd-deploy/
- **Сторона**: 1p
- **Признаки обнаружения**:
    - **Зависимости**: `gcloud`
    - **Ключевые слова**: `Cloud Run`, `GCS`, `Static Site`, `Deployment`, `Google Cloud`

### gcp-cicd-design
- **Описание**: Помощник по проектированию, построению и управлению CI/CD-конвейерами на Google Cloud, с упором на архитектурный дизайн и план реализации.
- **URL**: https://raw.githubusercontent.com/gemini-cli-extensions/devops/main/skills/gcp-cicd-design/
- **Сторона**: 1p
- **Признаки обнаружения**:
    - **Ключевые слова**: `CI/CD`, `Pipeline Design`, `Google Cloud`, `Architectural Design`

### gcp-cicd-terraform
- **Описание**: Использование Terraform для подготовки ресурсов Google Cloud (GKE, Cloud Run, Cloud SQL) со стандартным управлением состоянием через GCS-бэкенд и принципом наименьших привилегий IAM.
- **URL**: https://raw.githubusercontent.com/gemini-cli-extensions/devops/main/skills/gcp-cicd-terraform/
- **Сторона**: 1p
- **Признаки обнаружения**:
    - **Зависимости**: `terraform`
    - **Ключевые слова**: `Terraform`, `GCP`, `GCS Backend`, `Infrastructure as Code`, `IaC`
