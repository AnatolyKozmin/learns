# Шаг 5: Настройка Alembic и миграции

## 🎯 Цель шага

Настроить Alembic для управления миграциями базы данных, научиться создавать и применять миграции для изменения схемы БД.

## 📋 Что мы изучим

1. Инициализация Alembic в проекте
2. Настройка Alembic для работы с асинхронным SQLAlchemy
3. Создание первой миграции
4. Применение и откат миграций
5. Создание миграций на основе изменений моделей
6. Best practices для работы с миграциями

## 🔧 Пошаговая инструкция

### 1. Понимание Alembic

**Alembic** - инструмент для миграций базы данных, который:
- Отслеживает изменения в схеме БД
- Создаёт версионированные миграции
- Позволяет применять и откатывать изменения
- Работает с SQLAlchemy моделями

**Зачем нужны миграции:**
- Версионирование схемы БД
- Синхронизация БД между окружениями (dev/prod)
- Откат изменений при проблемах
- История изменений

### 2. Инициализация Alembic

Выполните команду в корне проекта:

```bash
alembic init alembic
```

Это создаст структуру:
```
alembic/
├── env.py              # Конфигурация окружения Alembic
├── script.py.mako      # Шаблон для новых миграций
└── versions/           # Папка с миграциями
    └── (пусто)
alembic.ini             # Конфигурационный файл Alembic
```

### 3. Настройка alembic.ini

Откройте `alembic.ini` и найдите секцию `[alembic]`. Измените:

```ini
# Путь к скриптам миграций (по умолчанию уже правильный)
script_location = alembic

# URL базы данных (будем брать из переменных окружения)
# sqlalchemy.url = driver://user:pass@localhost/dbname
```

**Важно:** Мы не будем указывать URL напрямую, а загрузим из конфигурации.

### 4. Настройка env.py для асинхронной работы

Откройте `alembic/env.py` и замените содержимое:

```python
from logging.config import fileConfig
from sqlalchemy import pool
from sqlalchemy.engine import Connection
from sqlalchemy.ext.asyncio import async_engine_from_config
from alembic import context

# Импортируем нашу конфигурацию и модели
import sys
from pathlib import Path

# Добавляем корневую директорию в путь
sys.path.insert(0, str(Path(__file__).resolve().parents[1]))

from config import config
from database.base import Base
from database.models import User  # Импортируем все модели

# this is the Alembic Config object
alembic_cfg = context.config

# Интерпретируем файл конфигурации для логирования
if alembic_cfg.config_file_name is not None:
    fileConfig(alembic_cfg.config_file_name)

# Устанавливаем URL базы данных из нашей конфигурации
# Заменяем postgresql+asyncpg на postgresql для Alembic (он использует синхронный драйвер)
database_url = config.database_url.replace("+asyncpg", "")
alembic_cfg.set_main_option("sqlalchemy.url", database_url)

# Добавляем метаданные для автогенерации миграций
target_metadata = Base.metadata


def run_migrations_offline() -> None:
    """
    Запуск миграций в 'offline' режиме.
    
    Это конфигурирует контекст только с URL
    и не использует Engine, хотя Engine здесь допустим.
    """
    url = alembic_cfg.get_main_option("sqlalchemy.url")
    context.configure(
        url=url,
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
    )

    with context.begin_transaction():
        context.run_migrations()


def run_migrations_online() -> None:
    """
    Запуск миграций в 'online' режиме.
    
    В этом сценарии нам нужно создать Engine
    и связать соединение с контекстом.
    """
    # Для Alembic используем синхронный драйвер
    configuration = alembic_cfg.get_section(alembic_cfg.config_ini_section)
    configuration["sqlalchemy.url"] = database_url
    
    connectable = async_engine_from_config(
        configuration,
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,
    )

    async def run_async_migrations():
        async with connectable.connect() as connection:
            await connection.run_sync(do_run_migrations)
            await connection.commit()

    def do_run_migrations(connection: Connection):
        context.configure(connection=connection, target_metadata=target_metadata)
        with context.begin_transaction():
            context.run_migrations()

    import asyncio
    asyncio.run(run_async_migrations())


if context.is_offline_mode():
    run_migrations_offline()
else:
    run_migrations_online()
```

**Объяснение:**

1. **Импорт моделей** - важно импортировать все модели, чтобы Alembic видел их метаданные
2. **Замена драйвера** - Alembic работает с синхронным драйвером, поэтому заменяем `+asyncpg` на обычный `postgresql`
3. **target_metadata** - метаданные всех моделей для автогенерации
4. **Асинхронная поддержка** - используем `async_engine_from_config` для асинхронной работы

### 5. Создание первой миграции

Создайте миграцию на основе текущих моделей:

```bash
alembic revision --autogenerate -m "Initial migration: create users table"
```

**Что произошло:**
- Alembic проанализировал ваши модели
- Создал файл миграции в `alembic/versions/`
- Файл содержит SQL для создания таблиц

Откройте созданный файл миграции (например, `alembic/versions/xxxx_initial_migration.py`):

```python
"""Initial migration: create users table

Revision ID: xxxx
Revises: 
Create Date: 2024-01-01 12:00:00.000000

"""
from alembic import op
import sqlalchemy as sa


# revision identifiers
revision = 'xxxx'
down_revision = None
branch_labels = None
depends_on = None


def upgrade() -> None:
    # ### commands auto generated by Alembic - please adjust! ###
    op.create_table(
        'users',
        sa.Column('id', sa.BigInteger(), nullable=False),
        sa.Column('username', sa.String(length=255), nullable=True),
        sa.Column('first_name', sa.String(length=255), nullable=False),
        sa.Column('last_name', sa.String(length=255), nullable=True),
        sa.Column('language_code', sa.String(length=10), nullable=True),
        sa.Column('is_active', sa.Boolean(), nullable=False),
        sa.Column('created_at', sa.DateTime(), nullable=False),
        sa.Column('updated_at', sa.DateTime(), nullable=False),
        sa.PrimaryKeyConstraint('id'),
        comment='users'
    )
    # ### end Alembic commands ###


def downgrade() -> None:
    # ### commands auto generated by Alembic - please adjust! ###
    op.drop_table('users')
    # ### end Alembic commands ###
```

**Структура миграции:**

- **revision** - уникальный ID миграции
- **down_revision** - ID предыдущей миграции (None для первой)
- **upgrade()** - применяет изменения
- **downgrade()** - откатывает изменения

### 6. Применение миграций

**Важно:** Убедитесь, что база данных создана:

```bash
# Подключитесь к PostgreSQL и создайте БД
psql -U postgres
CREATE DATABASE telegram_bot_db;
\q
```

Примените миграции:

```bash
# Применить все миграции до последней
alembic upgrade head

# Или применить конкретную миграцию
alembic upgrade <revision_id>
```

**Проверка:**

```bash
# Посмотреть текущую версию
alembic current

# Посмотреть историю миграций
alembic history

# Посмотреть незавершённые миграции
alembic heads
```

### 7. Откат миграций

Если нужно откатить изменения:

```bash
# Откатить одну миграцию
alembic downgrade -1

# Откатить до конкретной версии
alembic downgrade <revision_id>

# Откатить все миграции
alembic downgrade base
```

### 8. Создание новой миграции при изменении моделей

Пример: добавим поле `email` в модель User:

```python
# database/models/user.py
email: Mapped[str | None] = mapped_column(
    String(255),
    nullable=True,
    comment="Email пользователя"
)
```

Создайте миграцию:

```bash
alembic revision --autogenerate -m "Add email field to users"
```

Проверьте созданную миграцию и примените:

```bash
alembic upgrade head
```

### 9. Ручное редактирование миграций

Иногда нужно вручную отредактировать миграцию. Например, для массового обновления данных:

```python
def upgrade() -> None:
    # Добавляем колонку
    op.add_column('users', sa.Column('email', sa.String(255), nullable=True))
    
    # Массовое обновление данных (пример)
    # op.execute("UPDATE users SET email = 'default@example.com' WHERE email IS NULL")
    
    # Делаем поле обязательным (после заполнения данных)
    # op.alter_column('users', 'email', nullable=False)


def downgrade() -> None:
    op.drop_column('users', 'email')
```

## 🎓 Ключевые концепции

### Версионирование схемы

Каждая миграция имеет:
- Уникальный ID (revision)
- Связь с предыдущей миграцией (down_revision)
- Функции upgrade и downgrade

### Автогенерация vs Ручное создание

- **--autogenerate** - автоматически создаёт миграцию на основе моделей
- **Без --autogenerate** - создаёт пустую миграцию для ручного заполнения

### Миграции в разных окружениях

- **Dev** - можно часто применять/откатывать
- **Prod** - только применение, откат только в критических случаях

## 📝 Best Practices

1. **Всегда проверяйте автогенерацию** - Alembic может не заметить некоторые изменения
2. **Именуйте миграции понятно** - описание должно ясно объяснять изменения
3. **Тестируйте downgrade** - убедитесь, что откат работает
4. **Не редактируйте применённые миграции** - создавайте новые
5. **Резервное копирование** - делайте бэкап перед применением в prod
6. **Импортируйте все модели** - в env.py должны быть импортированы все модели

## 🚀 Интеграция с проектом

Добавьте скрипты в `main.py` для автоматического применения миграций при запуске (опционально):

```python
import subprocess
import sys

async def run_migrations():
    """Применяет миграции при запуске (опционально)"""
    try:
        subprocess.run([sys.executable, "-m", "alembic", "upgrade", "head"], check=True)
        logger.info("Миграции применены успешно")
    except subprocess.CalledProcessError as e:
        logger.error(f"Ошибка при применении миграций: {e}")
```

## ✅ Чеклист для работы с миграциями

- [ ] Alembic инициализирован
- [ ] env.py настроен для асинхронной работы
- [ ] Все модели импортированы в env.py
- [ ] Первая миграция создана и применена
- [ ] База данных создана и доступна
- [ ] Миграции применяются без ошибок

## ❓ Часто задаваемые вопросы

**Q: Можно ли использовать миграции с синхронным SQLAlchemy?**
A: Да, настройка будет проще - не нужно заменять драйвер.

**Q: Что делать, если миграция не применилась?**
A: Проверьте логи, убедитесь что БД доступна, проверьте права доступа.

**Q: Нужно ли коммитить файлы миграций в git?**
A: Да, обязательно! Миграции - часть кода проекта.

**Q: Как работать с миграциями в команде?**
A: Создавайте миграции локально, коммитьте в git, коллеги применяют через `alembic upgrade head`.

## 🎉 Поздравляем!

Вы завершили все основные шаги обучения! Теперь у вас есть:
- ✅ Настроенное окружение
- ✅ Работающий бот на aiogram
- ✅ Модели базы данных
- ✅ DAO слой для работы с БД
- ✅ Система миграций

Можете продолжать разработку, добавляя новые функции и модели!

