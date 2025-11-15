# KnowNet — Backend Documentation

Документация серверной части проекта **KnowNet**, построенной на NestJS.  
Здесь собрана краткая сводка по архитектуре, структуре директорий, конфигурации, использованию Swagger и внешних сервисов.

---
# 🚀 Запуск бекенда

## 1️⃣ Наличие Node.js и npm

Проверка на наличие Node ≥ 18 версии и npm ≥ 11 версии:

```
node -v
npm -v
```

## 2️⃣ Установка зависимостей

```
cd backend
npm install
```

### 3️⃣ Переменные окружения

Перед запуском убедись, что файл `.env` создан и содержит минимальный конфиг:

```
# BACKEND Settings
BACKEND_PORT = '2468'
BACKEND_HOST = ''

# FRONTEND Settings
FRONTEND_HOST = 'localhost'
FRONTEND_PORT = '3000'

NODE_MODE = 'DEV'

# CORS Settings
CORS_ENABLED = 'true'
CORS_METHODS = 'GET,POST,PUT,DELETE,OPTIONS'
CORS_ALLOWED_HEADERS = 'Content-Type,Authorization,Accept,Access-Control-Allow-Origin'
CORS_CREDENTIALS = 'true'
```

## 3️⃣ Запуск приложения

### В режиме dev

```
npm run start или
npm run start:dev
```

### В режиме prod

```
npm run build
npm run start:prod
```

---

# 📁 Стэк технологий

- **NestJS 11**
- **Swagger**
- **Axios**
- **SWC** (быстрая сборка)
- **Express** (платформа Nest)

---

# 📁 Структура проекта (кратко)

```
src/
├── api/                     — публичные API-модули
│   ├── geolocation/         — модуль геолокации
│   └── speed/               — модуль speed-тестов
│
├── common/                  — переиспользуемые части
│   ├── filter/              — обработчики ошибок
│   ├── scripts/             — фабрики, utils, html helpers
│   └── types/               — общие типы
│
├── core/                    — ядро проекта
│   ├── config/              — конфигурации и Swagger
│   └── lib/                 — общие библиотеки
│
├── swagger/                 — модули Swagger
├── websocket/               — ws-модуль (будущий)
├── app.module.ts
├── main.ts
```

---

# 🏗 Архитектура 

## 1.Ядро ('/core')

## 1. API Layer (`/api`)

Этот слой содержит все публичные endpoints.  
Каждая функциональная зона выделена в отдельный модуль.

## 2. Common Layer (`/common`)

Содержит общие инструменты, которые используются по всему приложению.

## 3. Swagger System (`/swagger`)

На основе nest js/swagger.

## 4. Внешние сервисы

### [IP-API](https://ip-api.com/)
Используется для определения:
- страны  
- города  
- региона  
- ISP  
- координат  
- timezone  

URL собирается фабрикой `createUrlGeolocation.fabric.ts`.

---

# 🧱 Модуль конфигурации (core/config)

Файлы:
```
core/config/config.module.ts
core/config/configs/main.config.ts
core/config/configs/swagger.config.ts
core/config/configs/apiGeolocationUrl.ts
```

Назначение:
- загрузка env
- настройка CORS
- настройка Swagger
- передача конфигураций в Nest модули


