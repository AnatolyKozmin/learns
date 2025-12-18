# 🚀 Быстрый старт

Краткое руководство для начала работы с курсом.

## Шаг 1: Подготовка окружения

```bash
# Создайте виртуальное окружение
python -m venv venv

# Активируйте его
# Linux/Mac:
source venv/bin/activate
# Windows:
venv\Scripts\activate

# Установите зависимости
pip install -r requirements.txt
```

## Шаг 2: Настройка конфигурации

1. Скопируйте `env.example` в `.env`:
```bash
cp env.example .env
```

2. Отредактируйте `.env` и укажите:
   - `BOT_TOKEN` - получите у [@BotFather](https://t.me/BotFather) в Telegram
   - Настройки PostgreSQL (если нужно, создайте БД)

## Шаг 3: Создание базы данных

```bash
# Подключитесь к PostgreSQL
psql -U postgres

# Создайте базу данных
CREATE DATABASE telegram_bot_db;

# Выйдите
\q
```

## Шаг 4: Следование шагам обучения

Читайте и следуйте инструкциям в файлах:

1. **[STEP_1_SETUP.md](STEP_1_SETUP.md)** - Настройка проекта
2. **[STEP_2_MAIN.md](STEP_2_MAIN.md)** - Создание main.py
3. **[STEP_3_MODELS.md](STEP_3_MODELS.md)** - Модели БД
4. **[STEP_4_DAO.md](STEP_4_DAO.md)** - DAO слой
5. **[STEP_5_ALEMBIC.md](STEP_5_ALEMBIC.md)** - Миграции

## 📚 Полный план

Смотрите [PLAN.md](PLAN.md) для детального плана обучения.

## ❓ Проблемы?

- Убедитесь, что все зависимости установлены
- Проверьте, что PostgreSQL запущен и доступен
- Убедитесь, что `.env` файл заполнен правильно
- Проверьте логи при запуске бота

## 🎯 Цель курса

После прохождения всех шагов вы будете знать:
- Как создавать Telegram боты на aiogram
- Как работать с базой данных через SQLAlchemy
- Как использовать DAO паттерн
- Как управлять миграциями через Alembic

Удачи! 🚀

