# Шаг 1: Настройка проекта и окружения

## 🎯 Цель шага

Настроить рабочее окружение для разработки Telegram бота, установить все необходимые зависимости и создать базовую структуру проекта.

## 📋 Что мы изучим

1. Создание виртуального окружения Python
2. Установка и управление зависимостями
3. Настройка конфигурации через переменные окружения
4. Создание правильной структуры проекта

## 🔧 Пошаговая инструкция

### 1. Создание виртуального окружения

Виртуальное окружение изолирует зависимости вашего проекта от системных пакетов Python.

```bash
# Создание виртуального окружения
python -m venv venv

# Активация (Linux/Mac)
source venv/bin/activate

# Активация (Windows)
venv\Scripts\activate
```

**Почему это важно?**
- Изоляция зависимостей от других проектов
- Контроль версий пакетов
- Легкое развёртывание на сервере

### 2. Установка зависимостей

Создайте файл `requirements.txt` со следующим содержимым:

```txt
aiogram==3.13.1
sqlalchemy==2.0.35
alembic==1.13.2
asyncpg==0.29.0
python-dotenv==1.0.1
```

**Объяснение зависимостей:**
- `aiogram` - асинхронный фреймворк для Telegram Bot API
- `sqlalchemy` - ORM для работы с базой данных
- `alembic` - инструмент для миграций БД
- `asyncpg` - асинхронный драйвер для PostgreSQL
- `python-dotenv` - загрузка переменных окружения из .env файла

Установите зависимости:
```bash
pip install -r requirements.txt
```

### 3. Настройка переменных окружения

Создайте файл `.env` (не коммитьте его в git!):

```env
# Telegram Bot Token (получите у @BotFather)
BOT_TOKEN=your_bot_token_here

# PostgreSQL настройки
DB_HOST=localhost
DB_PORT=5432
DB_NAME=telegram_bot_db
DB_USER=postgres
DB_PASSWORD=your_password_here

# Дополнительные настройки
DEBUG=True
```

Создайте `.env.example` для примера (этот файл можно коммитить):
```env
BOT_TOKEN=
DB_HOST=localhost
DB_PORT=5432
DB_NAME=telegram_bot_db
DB_USER=postgres
DB_PASSWORD=
DEBUG=True
```

**Почему .env файл?**
- Безопасность: токены и пароли не попадают в код
- Гибкость: разные настройки для dev/prod
- Удобство: легко менять конфигурацию без правки кода

### 4. Создание структуры проекта

Создайте следующую структуру директорий:

```
nso_for_me/
├── .env                    # Переменные окружения (не коммитить!)
├── .env.example            # Пример переменных окружения
├── .gitignore             # Игнорируемые файлы
├── requirements.txt       # Зависимости
├── main.py                # Точка входа
├── config.py              # Конфигурация
├── database/
│   ├── __init__.py
│   ├── base.py
│   ├── models/
│   │   └── __init__.py
│   └── dao/
│       └── __init__.py
├── handlers/
│   └── __init__.py
└── middlewares/
    └── __init__.py
```

### 5. Создание config.py

Файл `config.py` будет загружать и валидировать настройки:

```python
import os
from dotenv import load_dotenv

# Загружаем переменные окружения из .env файла
load_dotenv()

class Config:
    """Класс для хранения конфигурации приложения"""
    
    # Telegram Bot настройки
    BOT_TOKEN: str = os.getenv("BOT_TOKEN", "")
    
    # PostgreSQL настройки
    DB_HOST: str = os.getenv("DB_HOST", "localhost")
    DB_PORT: int = int(os.getenv("DB_PORT", "5432"))
    DB_NAME: str = os.getenv("DB_NAME", "telegram_bot_db")
    DB_USER: str = os.getenv("DB_USER", "postgres")
    DB_PASSWORD: str = os.getenv("DB_PASSWORD", "")
    
    # Дополнительные настройки
    DEBUG: bool = os.getenv("DEBUG", "False").lower() == "true"
    
    @property
    def database_url(self) -> str:
        """Формирует URL для подключения к PostgreSQL"""
        return f"postgresql+asyncpg://{self.DB_USER}:{self.DB_PASSWORD}@{self.DB_HOST}:{self.DB_PORT}/{self.DB_NAME}"
    
    def validate(self) -> None:
        """Проверяет, что все необходимые настройки заполнены"""
        if not self.BOT_TOKEN:
            raise ValueError("BOT_TOKEN не установлен в .env файле")
        if not self.DB_PASSWORD:
            raise ValueError("DB_PASSWORD не установлен в .env файле")

# Создаём глобальный экземпляр конфигурации
config = Config()
```

**Ключевые моменты:**
- Используем `python-dotenv` для загрузки переменных
- Предоставляем значения по умолчанию
- Создаём метод `database_url` для удобства
- Добавляем валидацию конфигурации

### 6. Создание .gitignore

Файл `.gitignore` предотвращает коммит ненужных файлов:

```gitignore
# Виртуальное окружение
venv/
env/
ENV/

# Переменные окружения
.env

# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python

# IDE
.vscode/
.idea/
*.swp
*.swo

# База данных
*.db
*.sqlite

# Логи
*.log
```

## ✅ Проверка настройки

Создайте простой тестовый скрипт `test_config.py`:

```python
from config import config

try:
    config.validate()
    print("✅ Конфигурация загружена успешно!")
    print(f"DB URL: {config.database_url}")
except ValueError as e:
    print(f"❌ Ошибка конфигурации: {e}")
```

Запустите:
```bash
python test_config.py
```

## 🎓 Ключевые концепции

### Виртуальное окружение
Изолированная среда Python для проекта, которая позволяет:
- Управлять версиями пакетов независимо от системы
- Избегать конфликтов между проектами
- Легко воспроизводить окружение на других машинах

### Переменные окружения
Способ хранения конфиденциальной информации:
- Токены API
- Пароли от БД
- Настройки окружения (dev/prod)

### Структура проекта
Правильная организация файлов:
- Упрощает навигацию
- Облегчает поддержку кода
- Следует принципам разделения ответственности

## 🚀 Следующий шаг

После завершения настройки переходите к [Шагу 2: Создание main.py с aiogram](STEP_2_MAIN.md)

## ❓ Часто задаваемые вопросы

**Q: Можно ли использовать другие базы данных?**
A: Да, но для этого курса мы используем PostgreSQL. SQLAlchemy поддерживает множество БД.

**Q: Нужно ли создавать базу данных сейчас?**
A: Нет, мы создадим её в следующих шагах при настройке Alembic.

**Q: Что делать, если нет доступа к PostgreSQL?**
A: Можно использовать Docker: `docker run -d -p 5432:5432 -e POSTGRES_PASSWORD=password postgres`

