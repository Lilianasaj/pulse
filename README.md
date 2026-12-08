Шайхайдарова Лилиана Айратовна
# Pulse Chat

Кроссплатформенный учебный мессенджер для общения в общих каналах. Веб-, настольный и мобильный клиенты работают с одним сервером.

**Возможности:** регистрация и вход, редактирование профиля, создание каналов, обмен сообщениями в реальном времени, история и поиск сообщений. Личные чаты, звонки и передача файлов не реализованы.

**Стек:** React, Vite, Node.js, Express, WebSocket, SQLite/PostgreSQL, Redis, опциональный Elasticsearch, Electron, Capacitor, Docker.

## Структура проекта

| Каталог | Назначение |
|---|---|
| `web/` | Веб-интерфейс на React |
| `server/` | API, авторизация, БД, WebSocket и поиск |
| `desktop/` | Настольное приложение Electron |
| `android/`, `ios/` | Мобильные проекты Capacitor |
| `scripts/` | Запуск, настройка и нагрузочные тесты |
| `tests/` | Автоматические тесты |
| `docs/` | Архитектура и документация |
| `compose.yaml` | Конфигурация Docker Compose |

## Запуск веб-версии

Требуется Node.js 24+ и npm. Команды выполняются из корня проекта.

```bash
git clone https://github.com/Lilianasaj/pulse.git
cd pulse
npm ci
npm run build
npm start
```

Открыть http://localhost:3000. Локальная база SQLite создаётся автоматически. Для режима разработки — `npm run dev` (порт 5173).

## Desktop

При запущенном сервере выполнить в другом терминале:

```powershell
$env:CHAT_URL='http://localhost:3000'; npm run desktop
```

Linux/macOS: `CHAT_URL=http://localhost:3000 npm run desktop`.
Для сборки установщика указать адрес сервера в `desktop/config.json` и выполнить `npm run desktop:pack`. Результат — в `release/`.

## Android / iOS

Для Android нужны Android Studio, SDK 36 и JDK 21+; для iOS — macOS и Xcode.

```bash
node scripts/mobile-config.js http://192.168.1.50:3000
npm run mobile:sync
npm run mobile:android
```

Заменить IP на адрес работающего сервера, доступный телефону. Для iOS указать HTTPS-адрес, повторить синхронизацию и выполнить `npm run mobile:ios`.

## Docker на Linux

```bash
chmod +x scripts/deploy.sh
./scripts/deploy.sh http://192.168.1.50:3000
docker compose ps
```

Указать реальный адрес VM. Скрипт создаёт `.env` при его отсутствии и запускает приложение с PostgreSQL и Redis. Для публичного размещения использовать HTTPS.

## Проверка

```bash
npm test
npm run load:local -- --users=5 --messages=100 --rps=40
```

Проверка сервера: http://localhost:3000/api/health. Для демонстрации открыть чат в двух клиентах под разными аккаунтами и обменяться сообщениями.

Подробнее: [архитектура](docs/ARCHITECTURE.md), [результаты тестирования](docs/VERIFICATION.md).
