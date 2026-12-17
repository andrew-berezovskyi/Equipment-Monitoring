# EquipmentMonitoring

[English](README.md) · Українською

[![CI](https://github.com/andrew-berezovskyi/EquipmentMonitoring/actions/workflows/ci.yml/badge.svg)](https://github.com/andrew-berezovskyi/EquipmentMonitoring/actions/workflows/ci.yml)

EquipmentMonitoring — командний університетський проєкт для реєстрації обладнання, запису вимірювань, сповіщення про порушення порогів і планування технічного обслуговування. ASP.NET Core Web API використовує PostgreSQL під час роботи й надає Swagger UI для ознайомлення з HTTP-інтерфейсом.

## Можливості

- Реєстрація обладнання, перегляд переліку та окремого запису.
- Додавання вимірювань і перегляд їхньої історії.
- Керування загальними й індивідуальними порогами, перегляд чинних порогів, пошук і підтвердження попереджень.
- Створення й перегляд планів технічного обслуговування та оновлення їхнього статусу.
- Перевірки стану, демонстрація резервного копіювання і відновлення в Docker Compose та візуалізація вимірювань у Grafana за потреби.

## Технології й архітектура

Рішення використовує .NET 10, ASP.NET Core, EF Core 10, PostgreSQL 17.2 у Docker Compose і xUnit. Тести PostgreSQL використовують Testcontainers. Частина автоматизованих тестів працює на SQLite.

| Проєкт | Відповідальність |
| --- | --- |
| [API](EquipmentMonitoring.API/) | HTTP-контролери, ін’єкція залежностей, перевірки стану, OpenAPI та Swagger UI |
| [Application](EquipmentMonitoring.Application/) | DTO, валідація та прикладні сценарії |
| [Domain](EquipmentMonitoring.Domain/) | Сутності та переліки значень |
| [Infrastructure](EquipmentMonitoring.Infrastructure/) | Контексти EF Core, репозиторії та міграції |
| [Tests](EquipmentMonitoring.Tests/) | Модульні тести й перевірки HTTP-інтеграції, OpenAPI та збереження даних |

## ЛР3 · Запуск у Docker Compose

Потрібні Git, Docker із Compose v2 і PowerShell для лабораторних сценаріїв. На Windows для лабораторної використовується Docker Desktop із WSL 2. Виконуйте команди з кореня репозиторію.

```powershell
git clone https://github.com/andrew-berezovskyi/EquipmentMonitoring.git
Set-Location .\EquipmentMonitoring
git switch master
Copy-Item .env.example .env
```

Заповніть `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `PGADMIN_DEFAULT_EMAIL`, `PGADMIN_DEFAULT_PASSWORD`, `API_PORT` і `PGADMIN_PORT` у локальному `.env`. Встановіть різні паролі для PostgreSQL і pgAdmin, а для входу в pgAdmin використайте дійсну адресу електронної пошти, наприклад `admin@example.com`.

```powershell
docker compose up -d --build
docker compose ps
```

- Swagger UI: `http://localhost:<API_PORT>/swagger/index.html`
- OpenAPI JSON: `http://localhost:<API_PORT>/openapi/v1.json`
- pgAdmin: `http://localhost:<PGADMIN_PORT>`

У вікні **Create Server** у pgAdmin виберіть довільну локальну назву, укажіть хост `db` і порт `5432`. Назву бази, користувача та пароль візьміть із параметрів `POSTGRES_*`. Якщо порт зайнятий, змініть його в `.env` і виконайте `docker compose up -d`.

Під час старту контейнера API застосовує міграції PostgreSQL. Якщо міграція завершується помилкою, API зупиняється. Docker збирає API, тому .NET SDK на хості потрібен лише для локальної збірки та тестів. Дані PostgreSQL і pgAdmin зберігаються у томах `postgres_data` і `pgadmin_data`. Для керування службами використовуйте `docker compose stop`, `start`, `restart` або `down`. Збережіть іменовані томи, щоб зберегти дані. Прапорець `-v` у команді `down` видаляє вміст томів.

Виконайте перевірки ЛР3 у такому порядку в тимчасовому тестовому середовищі.

```powershell
.\scripts\lab3-functional-check.ps1
.\scripts\lab3-persistence-check.ps1
.\scripts\lab3-postgres-check.ps1
```

Перша перевірка створює файл `%TEMP%\equipmentmonitoring-lab3-state.json`, який використовують наступні дві. Тестові дані та локальні файли стану не зберігаються в Git. Див. [результати перевірок ЛР3](docs/lab3-docker-verification.md).

## Збірка та тести

Встановіть .NET 10 SDK. Для тестів PostgreSQL потрібен Docker.

```powershell
dotnet build EquipmentMonitoring.slnx
dotnet test EquipmentMonitoring.slnx
```

Без Docker виконайте `dotnet test EquipmentMonitoring.slnx --filter "Category!=PostgreSQL"`. Для локального процесу API задайте рядок підключення до тестової PostgreSQL у `ConnectionStrings__EquipmentDatabase`. Для профілю Development у Visual Studio запустіть лише базу даних із додатковою конфігурацією відкритого порту.

```powershell
docker compose -f docker-compose.yaml -f docker-compose.dev.yaml up -d db
```

CI збирає рішення, запускає тести SQLite і PostgreSQL, збирає й сканує образ API та виконує наскрізну перевірку Docker-стеку.

## Конфігурація Compose для відпрацювання розгортання

Для лабораторних перевірок використовуйте тимчасовий проєкт Compose. Якщо локальний стек розробки вже запущено, виконайте `down` з того самого каталогу, з його початковою назвою проєкту й файлами Compose. Пропустіть `-v`, щоб зберегти томи з даними. Зупинений контейнер усе ще резервує свою фіксовану назву. Після видалення контейнерів розробки створіть локальні файли секретів і запустіть окремий проєкт, як показано нижче.

```powershell
docker compose down
./scripts/new-secrets.ps1
docker compose -p equipment-check -f docker-compose.yaml -f docker-compose.prod.yaml up -d --build --wait
```

Конфігурація використовує Docker secrets, ізолює PostgreSQL у внутрішній мережі й задає перевірки стану та обмеження ресурсів. PostgreSQL установлює облікові дані під час першої ініціалізації тому. Збережіть наявні томи й створіть резервні копії потрібних даних.

Для входу в pgAdmin використовуйте `PGADMIN_DEFAULT_EMAIL` і пароль із `secrets/pgadmin_password.txt`. Сервер EquipmentMonitoring у цьому режимі налаштований заздалегідь. Підключіть Grafana й необов’язковий симулятор датчиків додатковим файлом Compose.

```powershell
docker compose -p equipment-check -f docker-compose.yaml -f docker-compose.prod.yaml -f docker-compose.monitoring.yaml --profile demo up -d --wait
```

Типовий порт Grafana — 3000 (`GRAFANA_PORT`). Увійдіть як `admin` із паролем із `secrets/grafana_admin_password.txt`. Налаштована панель обладнання читає БД під роллю з доступом лише для читання. Симулятор надсилає вимірювання через API.

За типової конфігурації сервіс резервного копіювання щодня записує копію в `postgres_backups` і зберігає копії за сім днів. Щоб створити додаткову копію в локальному тестовому стеку, виконайте команду.

```powershell
docker compose -p equipment-check -f docker-compose.yaml -f docker-compose.prod.yaml exec backup /bin/sh /scripts/backup.sh --once
```

Для відновлення скористайтеся [інструкцією з експлуатації](docs/operations.md). Вона описує зупинку API, вибір і відновлення копії та повторний запуск стеку. Див. також [схему розгортання й топологію](docs/deployment.md) та [архітектурні рішення](docs/adr/).

Наскрізний сценарій перевіряє доступність, роботу функцій, використання секретів, ізоляцію БД, збереження та відновлення даних. Сценарій перезапускає стек, тому виконуйте його лише в тимчасовому тестовому середовищі.

```powershell
./scripts/verify-stack.ps1 -ProjectName equipment-check
./scripts/verify-stack.ps1 -ProjectName equipment-check -ComposeFile docker-compose.yaml,docker-compose.prod.yaml,docker-compose.monitoring.yaml -Profile demo
```

## ЛР4 · Навчальний процес і контейнерний образ

Це робота університетської команди `ta43-2026-team-1-kpi`. Завдання EPC-35 пройшло реєстрацію в Jira, реалізацію й тестування за допомогою Copilot, pull request, рев’ю, CI, ручне злиття, публікацію в GHCR і завершальний коментар у Jira. Початковий [репозиторій команди](https://github.com/ta43-2026-team-1-kpi/EquipmentMonitoring) перенаправляє сюди. Перебіг роботи зафіксовано у [PR №12](https://github.com/andrew-berezovskyi/EquipmentMonitoring/pull/12), [успішному запуску CI](https://github.com/andrew-berezovskyi/EquipmentMonitoring/actions/runs/47128118458) і [звіті ЛР4](docs/lab4-equipment-by-id.md).

CI публікує перевірений образ у просторі команди після успішних перевірок для пушу в `master`. Для pull request виконуються перевірки без публікації образу.

```powershell
docker pull ghcr.io/ta43-2026-team-1-kpi/equipmentmonitoring:latest
docker pull ghcr.io/ta43-2026-team-1-kpi/equipmentmonitoring:f4946b086b3a74970f95518c2eabee933d2c971d
```

## Кінцеві точки API

### EPC-4 · Обладнання
- `POST /api/equipment`
- `GET /api/equipment`

### EPC-35 · Обладнання за ідентифікатором
- `GET /api/equipment/{id}`

### EPC-5 · Вимірювання
- `POST /api/equipment/{equipmentId}/measurements`
- `GET /api/equipment/{equipmentId}/measurements`

### EPC-6 · Пороги та попередження
- `GET /api/thresholds`
- `GET /api/thresholds/{measurementType}`
- `PUT /api/thresholds/{measurementType}`
- `DELETE /api/thresholds/{measurementType}`
- `GET /api/equipment/{equipmentId}/thresholds`
- `GET /api/equipment/{equipmentId}/thresholds/effective`
- `GET /api/equipment/{equipmentId}/thresholds/{measurementType}`
- `PUT /api/equipment/{equipmentId}/thresholds/{measurementType}`
- `DELETE /api/equipment/{equipmentId}/thresholds/{measurementType}`
- `GET /api/warnings`
- `GET /api/warnings/summary`
- `GET /api/warnings/{warningId}`
- `POST /api/warnings/{warningId}/acknowledge`

### EPC-7 · Плани технічного обслуговування
- `POST /api/maintenance-plans`
- `GET /api/maintenance-plans`
- `PATCH /api/maintenance-plans/{maintenancePlanId}/status`

### Стан сервісу

- `GET /health/live` перевіряє, чи працює процес API.
- `GET /health/ready` перевіряє підключення до БД і повертає HTTP 503, якщо база недоступна.

## Типові проблеми

- Якщо контейнери перезапускаються або Swagger UI недоступний, перевірте `docker compose ps`, налаштований порт і журнали `docker compose logs api` або `docker compose logs pgadmin`.
- У нових тестах планів технічного обслуговування обчислюйте майбутні дати від поточного часу, щоб тести надалі перевіряли потрібне правило валідації.
