# Личный life-management сервис: стек, API, БД и план запуска

Ниже — готовый **практичный план “под ключ”** для вашего проекта: единый сайт с модулями
планировщика, календаря, тренировок, заметок, финансов и психологического дневника с AI-поддержкой.

## 1) Готовый технический стек (конкретные технологии)

> Цель: чтобы вы могли стартовать **одному разработчику с небольшим опытом**, а затем масштабировать проект.

### 1.1 Базовый стек (рекомендуется)

- **Frontend (веб):**
  - `Next.js 14` (App Router)
  - `TypeScript`
  - `Tailwind CSS` (быстрое оформление)
  - `shadcn/ui` (готовые качественные UI-компоненты)
  - `FullCalendar` (календарь)
  - `react-hook-form` + `zod` (формы + валидация)
  - `Recharts` (графики для финансов и прогресса)

- **Backend API:**
  - `NestJS` (TypeScript, модульный и удобный для большого проекта)
  - `Prisma ORM`
  - `PostgreSQL 16`
  - `Redis` (очереди, кэш, сессии/лимиты)
  - `BullMQ` (фоновые задачи)
  - `JWT` + `Refresh Token`

- **AI слой:**
  - отдельный `ai`-модуль в backend
  - провайдер через абстракцию (чтобы потом переключить OpenAI/другой сервис без переписывания приложения)
  - хранение контекста в `ai_interactions`

- **Инфраструктура / деплой (Timeweb VPS):**
  - `Docker` + `docker compose`
  - `Nginx` (reverse proxy + SSL)
  - `Certbot` (HTTPS)
  - `Sentry` (ошибки)
  - `Uptime Kuma` (мониторинг доступности)
  - `pgBackRest` или cron + `pg_dump` (резервные копии)

### 1.2 Почему именно этот стек

- Один язык (`TypeScript`) на фронте и бэке — проще учиться и поддерживать в одиночку.
- NestJS + Prisma дают очень понятную структуру и меньше “магии”.
- PostgreSQL покрывает все ваши домены (задачи, финансы, дневник, тренировки).
- Можно плавно перейти в мобильное приложение:
  - сначала `PWA`,
  - потом упаковка через `Capacitor`.

---

## 2) Архитектура проекта (простая и расширяемая)

### 2.1 Слои

- `apps/web` — интерфейс (Next.js)
- `apps/api` — REST API (NestJS)
- `packages/types` — общие DTO/типы
- `infra/` — docker/nginx/backup скрипты

### 2.2 Модули backend

- `auth` — регистрация, вход, refresh token
- `users` — профиль, настройки
- `planner` — задачи и подзадачи
- `calendar` — события, повторения, связи с задачами
- `notes` — заметки, теги
- `workouts` — планы тренировок, сессии, результаты
- `finance` — счета, категории, транзакции, цели накоплений
- `mindcare` — дневник состояния/настроения
- `ai` — рекомендации по тренировкам и психологическому модулю
- `notifications` — напоминания

---

## 3) Схема API (MVP + расширение)

Ниже REST-структура, которой достаточно для старта.

## 3.1 Auth

- `POST /api/v1/auth/register`
- `POST /api/v1/auth/login`
- `POST /api/v1/auth/refresh`
- `POST /api/v1/auth/logout`
- `GET /api/v1/auth/me`

## 3.2 Planner + Calendar

- `GET /api/v1/tasks?from=&to=&status=&priority=`
- `POST /api/v1/tasks`
- `GET /api/v1/tasks/:id`
- `PATCH /api/v1/tasks/:id`
- `DELETE /api/v1/tasks/:id`
- `POST /api/v1/tasks/:id/complete`

- `GET /api/v1/calendar/events?from=&to=`
- `POST /api/v1/calendar/events`
- `PATCH /api/v1/calendar/events/:id`
- `DELETE /api/v1/calendar/events/:id`

## 3.3 Notes

- `GET /api/v1/notes?query=&tag=`
- `POST /api/v1/notes`
- `GET /api/v1/notes/:id`
- `PATCH /api/v1/notes/:id`
- `DELETE /api/v1/notes/:id`

## 3.4 Workouts

- `GET /api/v1/workouts/plans`
- `POST /api/v1/workouts/plans`
- `GET /api/v1/workouts/plans/:id`
- `PATCH /api/v1/workouts/plans/:id`
- `DELETE /api/v1/workouts/plans/:id`

- `POST /api/v1/workouts/sessions`
- `GET /api/v1/workouts/sessions?from=&to=`
- `POST /api/v1/workouts/sessions/:id/exercises`

## 3.5 Finance

- `GET /api/v1/finance/accounts`
- `POST /api/v1/finance/accounts`
- `GET /api/v1/finance/transactions?from=&to=&type=&category=`
- `POST /api/v1/finance/transactions`
- `PATCH /api/v1/finance/transactions/:id`
- `DELETE /api/v1/finance/transactions/:id`

- `GET /api/v1/finance/summary?from=&to=`
- `GET /api/v1/finance/budgets`
- `POST /api/v1/finance/budgets`
- `GET /api/v1/finance/savings-goals`
- `POST /api/v1/finance/savings-goals`

## 3.6 Mindcare (психологический модуль)

- `POST /api/v1/mindcare/mood-entries`
- `GET /api/v1/mindcare/mood-entries?from=&to=`
- `POST /api/v1/mindcare/journal-entries`
- `GET /api/v1/mindcare/journal-entries?from=&to=`

## 3.7 AI

- `POST /api/v1/ai/workout/recommendation`
- `POST /api/v1/ai/mindcare/support`
- `GET /api/v1/ai/interactions?module=&from=&to=`

**Важно по безопасности:** AI-ответы в психологическом модуле должны содержать дисклеймер, что это не медицинская диагностика.

---

## 4) SQL-структура первых таблиц (PostgreSQL)

Ниже стартовый SQL-каркас. Его можно применить как первый этап схемы.

```sql
-- users
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email TEXT UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  display_name TEXT NOT NULL,
  timezone TEXT NOT NULL DEFAULT 'Europe/Moscow',
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- tasks
CREATE TABLE tasks (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  description TEXT,
  status TEXT NOT NULL DEFAULT 'todo',
  priority SMALLINT NOT NULL DEFAULT 3,
  due_at TIMESTAMPTZ,
  completed_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_tasks_user_due ON tasks(user_id, due_at);

-- calendar_events
CREATE TABLE calendar_events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  task_id UUID REFERENCES tasks(id) ON DELETE SET NULL,
  title TEXT NOT NULL,
  starts_at TIMESTAMPTZ NOT NULL,
  ends_at TIMESTAMPTZ NOT NULL,
  is_all_day BOOLEAN NOT NULL DEFAULT false,
  recurrence_rule TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_calendar_events_user_starts_at ON calendar_events(user_id, starts_at);

-- notes
CREATE TABLE notes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  content TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- finance_accounts
CREATE TABLE finance_accounts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  currency CHAR(3) NOT NULL DEFAULT 'RUB',
  current_balance NUMERIC(14,2) NOT NULL DEFAULT 0,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- finance_transactions
CREATE TABLE finance_transactions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  account_id UUID NOT NULL REFERENCES finance_accounts(id) ON DELETE CASCADE,
  type TEXT NOT NULL CHECK (type IN ('income', 'expense', 'transfer')),
  category TEXT NOT NULL,
  amount NUMERIC(14,2) NOT NULL CHECK (amount > 0),
  occurred_at TIMESTAMPTZ NOT NULL,
  note TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_finance_transactions_user_occurred_at ON finance_transactions(user_id, occurred_at);

-- workout_plans
CREATE TABLE workout_plans (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  goal TEXT,
  level TEXT,
  is_active BOOLEAN NOT NULL DEFAULT true,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- workout_sessions
CREATE TABLE workout_sessions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  plan_id UUID REFERENCES workout_plans(id) ON DELETE SET NULL,
  started_at TIMESTAMPTZ NOT NULL,
  ended_at TIMESTAMPTZ,
  feeling_score SMALLINT CHECK (feeling_score BETWEEN 1 AND 10),
  notes TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- mood_entries
CREATE TABLE mood_entries (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  mood_score SMALLINT NOT NULL CHECK (mood_score BETWEEN 1 AND 10),
  stress_score SMALLINT CHECK (stress_score BETWEEN 1 AND 10),
  energy_score SMALLINT CHECK (energy_score BETWEEN 1 AND 10),
  note TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ai_interactions
CREATE TABLE ai_interactions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  module TEXT NOT NULL, -- workout | mindcare | planning
  prompt TEXT NOT NULL,
  response TEXT NOT NULL,
  model_name TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_ai_interactions_user_module_created ON ai_interactions(user_id, module, created_at DESC);
```

---

## 5) План по неделям (1 разработчик, beginner-friendly)

### Бюджетные допущения

- Timeweb VPS: ~1000–3000 ₽/мес (зависит от тарифа)
- Домен: ~200–1500 ₽/год
- AI API: от 0 до нескольких тысяч ₽/мес (по нагрузке)
- Итого старт: обычно 1500–7000 ₽/мес

### Срок MVP: 12 недель (реалистично для 1 человека)

#### Недели 1–2: фундамент
- Поднять Git-репозиторий и monorepo-структуру.
- Настроить Docker (web/api/postgres/redis).
- Реализовать auth (регистрация/вход/refresh).
- Базовый UI каркас (layout, sidebar, routes).

#### Недели 3–4: планировщик + календарь
- CRUD задач.
- Связь задач с событиями календаря.
- Повторяющиеся события (минимально).
- Фильтры по статусу/приоритету/диапазону дат.

#### Недели 5–6: заметки
- CRUD заметок.
- Теги и поиск.
- Быстрое создание заметки из любой страницы.

#### Недели 7–8: финансы (первая версия)
- Счета и транзакции (доход/расход).
- Категории.
- Сводка по месяцу, графики и таблица.

#### Недели 9–10: тренировки + психологический дневник
- Планы тренировок, сессии, базовый прогресс.
- Ежедневный mood-tracker и journal.
- Дашборд “состояние за неделю”.

#### Недели 11–12: AI + стабилизация + релиз
- AI-рекомендации по тренировкам.
- AI-поддержка в mindcare (с дисклеймерами).
- Логирование, обработка ошибок, резервное копирование.
- Деплой на Timeweb, SSL, мониторинг.

---

## 6) Что делать вам прямо сейчас (пошагово)

1. Купить VPS + домен на Timeweb.
2. Создать репозиторий и сразу настроить Docker Compose.
3. Сделать auth + users + healthcheck.
4. Сразу включить ежедневный backup Postgres.
5. После этого идти модульно: planner → calendar → notes → finance → workouts → mindcare → ai.

---

## 7) Полноценная поддержка для вас (как организовать)

Чтобы вам было проще как solo-разработчику, используйте такой режим:

- Работать короткими итерациями по 1 неделе.
- На каждую неделю иметь:
  - 1 список задач (до 10 пунктов),
  - 1 конкретный результат (например, “работает CRUD задач”),
  - 1 чеклист готовности (definition of done).
- Не переходить к следующему модулю, пока текущий не покрыт базовыми тестами и не задеплоен.

Если хотите, следующим шагом можно собрать для вас:
- готовый `docker-compose.yml`,
- стартовый `schema.prisma`,
- шаблон NestJS модулей,
- шаблон страниц Next.js,
- и “дорожную карту задач” по дням на первые 14 дней.
