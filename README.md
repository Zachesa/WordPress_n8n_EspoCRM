Интеграция WordPress + n8n + EspoCRM

## Описание
Docker Compose для полнофункциональной интеграции обработки заявок с сайта на WordPress в EspoCRM через n8n.

## Стек технологий
- WordPress 6.3+ с PHP 8.2
- n8n (автоматизация workflows)
- EspoCRM (CRM система)
- MySQL 8.0 (для WordPress и EspoCRM)

## Быстрый старт

1. Клонируйте репозиторий:
```bash
git clone <repository-url>
cd test-assignment
Настройте переменные окружения:

bash
cp .env.example .env
# Отредактируйте .env файл при необходимости
Запустите контейнеры:

bash
docker-compose up -d
Откройте в браузере:

WordPress: http://localhost:8080

n8n: http://localhost:5678

EspoCRM: http://localhost:8082

Настройка WordPress
Завершите установку WordPress через веб-интерфейс

Активируйте плагин "Lead Capture Form"

Добавьте шорткод на страницу: [lead_capture_form]

Настройка n8n
Войдите в n8n (логин/пароль из .env)

Импортируйте workflows из папки n8n/workflows/

Настройте вебхуки и API соединения

Настройка EspoCRM
Завершите установку EspoCRM

Создайте необходимые поля в сущности Lead:

Источник (source)

IP адрес

Временная метка

Настройте API доступ

Workflows n8n
Основной workflow:
Прием данных из WordPress

Валидация email и телефона

Обогащение данных

Создание Lead в EspoCRM

Обработка ошибок

Workflow уведомлений:
Отслеживание изменения статуса Lead

Отправка email при статусе "Qualified"

Дополнительные функции
Валидация формы на стороне клиента и сервера

Обработка дубликатов

Логирование ошибок

Retry механизм для API вызовов

## Email Тестирование с MailHog

Система включает MailHog для тестирования email уведомлений:

- **Web интерфейс**: http://localhost:8025
- **SMTP сервер**: localhost:1025

### Как тестировать email:

1. **Отправка тестового email из n8n**:
   - Откройте n8n: http://localhost:5678
   - Импортируйте workflow `email-test-workflow.json`
   - Отправьте POST запрос на `http://localhost:5678/webhook/test-email-webhook`

2. **Просмотр отправленных email**:
   - Откройте MailHog: http://localhost:8025
   - Все отправленные email будут отображаться в интерфейсе

3. **Тестирование из WordPress**:
   - Используйте функцию "Забыли пароль" в WordPress
   - Email будет перехвачен MailHog

4. **Тестирование из EspoCRM**:
   - Настройте уведомления в EspoCRM
   - Все исходящие email будут доступны в MailHog

Структура проекта
text
test-assignment/
├── docker-compose.yml
├── .env
├── wordpress/
├── n8n/
├── espocrm/
└── mysql/
Переменные окружения
См. файл .env.example для полного списка переменных.

text

## Запуск системы

```bash
# Создайте необходимые директории
mkdir -p wordpress/plugins/lead-capture-form/assets
mkdir -p n8n/data espocrm/data mysql/data

# Запустите контейнеры
docker-compose up -d

# Просмотр логов
docker-compose logs -f