# Шаг 3: Модели базы данных (SQLAlchemy)

## 🎯 Цель шага

Создать модели базы данных с использованием SQLAlchemy ORM, научиться определять связи между таблицами и использовать типы данных.

## 📋 Что мы изучим

1. Настройка SQLAlchemy для работы с PostgreSQL
2. Создание базовой модели
3. Определение полей и типов данных
4. Создание связей между моделями (relationships)
5. Использование миксинов для общих полей
6. Best practices для моделей

## 🔧 Пошаговая инструкция

### 1. Понимание SQLAlchemy ORM

**ORM (Object-Relational Mapping)** - техника, которая позволяет работать с базой данных как с объектами Python.

**Преимущества:**
- Не нужно писать SQL вручную
- Типобезопасность
- Автоматическая валидация
- Легко тестировать

### 2. Настройка базы данных

Создайте файл `database/base.py`:

```python
from sqlalchemy.ext.asyncio import (
    AsyncSession,
    create_async_engine,
    async_sessionmaker
)
from sqlalchemy.orm import DeclarativeBase
from config import config

# Создаём асинхронный движок для подключения к БД
engine = create_async_engine(
    config.database_url,
    echo=config.DEBUG,  # Показывать SQL запросы в логах (только для отладки)
    future=True
)

# Создаём фабрику сессий
async_session_maker = async_sessionmaker(
    engine,
    class_=AsyncSession,
    expire_on_commit=False  # Объекты остаются доступными после commit
)


class Base(DeclarativeBase):
    """
    Базовый класс для всех моделей.
    Все модели должны наследоваться от этого класса.
    """
    pass


async def get_session() -> AsyncSession:
    """
    Dependency для получения сессии БД.
    Используется в хендлерах для работы с базой данных.
    
    Yields:
        AsyncSession: Сессия базы данных
    """
    async with async_session_maker() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
        finally:
            await session.close()
```

**Объяснение:**

- **create_async_engine()** - создаёт асинхронное подключение к БД
- **async_sessionmaker()** - фабрика для создания сессий
- **DeclarativeBase** - базовый класс для моделей (SQLAlchemy 2.0 стиль)
- **get_session()** - генератор для dependency injection (будет использоваться в хендлерах)

### 3. Создание базовой модели User

Создайте файл `database/models/user.py`:

```python
from datetime import datetime
from sqlalchemy import BigInteger, String, DateTime, Boolean
from sqlalchemy.orm import Mapped, mapped_column
from database.base import Base


class User(Base):
    """
    Модель пользователя Telegram бота.
    
    Хранит информацию о пользователях, которые взаимодействовали с ботом.
    """
    
    __tablename__ = "users"
    
    # Primary Key - ID пользователя из Telegram
    # BigInteger используется, т.к. Telegram ID может быть очень большим
    id: Mapped[int] = mapped_column(
        BigInteger,
        primary_key=True,
        comment="Telegram User ID"
    )
    
    # Имя пользователя
    username: Mapped[str | None] = mapped_column(
        String(255),
        nullable=True,
        comment="Telegram username (может быть None)"
    )
    
    # Имя
    first_name: Mapped[str] = mapped_column(
        String(255),
        nullable=False,
        comment="Имя пользователя"
    )
    
    # Фамилия (опционально)
    last_name: Mapped[str | None] = mapped_column(
        String(255),
        nullable=True,
        comment="Фамилия пользователя"
    )
    
    # Язык пользователя
    language_code: Mapped[str | None] = mapped_column(
        String(10),
        nullable=True,
        comment="Код языка (например, 'ru', 'en')"
    )
    
    # Активен ли пользователь
    is_active: Mapped[bool] = mapped_column(
        Boolean,
        default=True,
        nullable=False,
        comment="Активен ли пользователь"
    )
    
    # Дата первого взаимодействия
    created_at: Mapped[datetime] = mapped_column(
        DateTime,
        default=datetime.utcnow,
        nullable=False,
        comment="Дата первого взаимодействия с ботом"
    )
    
    # Дата последнего обновления
    updated_at: Mapped[datetime] = mapped_column(
        DateTime,
        default=datetime.utcnow,
        onupdate=datetime.utcnow,
        nullable=False,
        comment="Дата последнего обновления записи"
    )
    
    def __repr__(self) -> str:
        """Строковое представление объекта для отладки"""
        return f"<User(id={self.id}, username={self.username}, first_name={self.first_name})>"
```

**Ключевые моменты:**

1. **Mapped[type]** - аннотация типа для полей (SQLAlchemy 2.0)
2. **mapped_column()** - определение колонки с параметрами
3. **BigInteger** - для больших чисел (Telegram ID)
4. **nullable** - может ли поле быть NULL
5. **default** - значение по умолчанию
6. **onupdate** - значение при обновлении записи

### 4. Создание миксина для общих полей

Если у вас будет несколько моделей с полями `created_at` и `updated_at`, создайте миксин:

Создайте файл `database/models/mixins.py`:

```python
from datetime import datetime
from sqlalchemy import DateTime
from sqlalchemy.orm import Mapped, mapped_column


class TimestampMixin:
    """
    Миксин для добавления полей created_at и updated_at.
    
    Использование:
        class MyModel(Base, TimestampMixin):
            ...
    """
    
    created_at: Mapped[datetime] = mapped_column(
        DateTime,
        default=datetime.utcnow,
        nullable=False
    )
    
    updated_at: Mapped[datetime] = mapped_column(
        DateTime,
        default=datetime.utcnow,
        onupdate=datetime.utcnow,
        nullable=False
    )
```

Теперь можно упростить модель User:

```python
from database.models.mixins import TimestampMixin

class User(Base, TimestampMixin):
    # ... остальные поля
    # created_at и updated_at уже включены через миксин
```

### 5. Пример модели со связями

Создайте пример модели для хранения сообщений (опционально, для демонстрации связей):

```python
from sqlalchemy import BigInteger, ForeignKey, Text
from sqlalchemy.orm import Mapped, mapped_column, relationship
from database.base import Base
from database.models.mixins import TimestampMixin


class Message(Base, TimestampMixin):
    """
    Модель для хранения сообщений пользователей.
    Демонстрирует использование Foreign Key и relationships.
    """
    
    __tablename__ = "messages"
    
    id: Mapped[int] = mapped_column(
        BigInteger,
        primary_key=True,
        autoincrement=True
    )
    
    # Foreign Key - связь с таблицей users
    user_id: Mapped[int] = mapped_column(
        BigInteger,
        ForeignKey("users.id", ondelete="CASCADE"),
        nullable=False,
        comment="ID пользователя, отправившего сообщение"
    )
    
    # Текст сообщения
    text: Mapped[str | None] = mapped_column(
        Text,
        nullable=True,
        comment="Текст сообщения"
    )
    
    # Relationship - позволяет обращаться к пользователю через message.user
    user: Mapped["User"] = relationship(
        "User",
        back_populates="messages"
    )
```

И обновите модель User, добавив обратную связь:

```python
from sqlalchemy.orm import Mapped, relationship

class User(Base, TimestampMixin):
    # ... существующие поля
    
    # Relationship - позволяет обращаться к сообщениям через user.messages
    messages: Mapped[list["Message"]] = relationship(
        "Message",
        back_populates="user",
        cascade="all, delete-orphan"  # При удалении пользователя удаляются его сообщения
    )
```

**Объяснение связей:**

- **ForeignKey** - внешний ключ, связывает таблицы на уровне БД
- **relationship()** - связь на уровне ORM, позволяет обращаться к связанным объектам
- **back_populates** - двусторонняя связь (можно идти в обе стороны)
- **ondelete="CASCADE"** - при удалении пользователя удаляются его сообщения
- **cascade** - каскадные операции на уровне ORM

### 6. Создание __init__.py для моделей

Создайте `database/models/__init__.py`:

```python
"""
Пакет с моделями базы данных
"""

from database.base import Base
from database.models.user import User
from database.models.mixins import TimestampMixin

# Импортируем все модели для удобного доступа
__all__ = ["Base", "User", "TimestampMixin"]
```

### 7. Типы данных SQLAlchemy

**Основные типы:**

- **String(n)** - строка с максимальной длиной
- **Text** - текст неограниченной длины
- **Integer** - целое число
- **BigInteger** - большое целое число
- **Boolean** - булево значение
- **DateTime** - дата и время
- **Date** - дата
- **Float** - число с плавающей точкой
- **Numeric** - точное десятичное число

**Специальные типы:**

- **JSON** - JSON данные
- **ARRAY** - массив (PostgreSQL)
- **Enum** - перечисление

## 🎓 Ключевые концепции

### Declarative Style (SQLAlchemy 2.0)

Современный стиль определения моделей:
- Использует `Mapped[type]` для аннотаций
- `mapped_column()` вместо `Column()`
- Более явная типизация

### Relationships

Связи между моделями:
- **One-to-Many** - один пользователь, много сообщений
- **Many-to-One** - много сообщений, один пользователь
- **One-to-One** - один к одному
- **Many-to-Many** - многие ко многим (через промежуточную таблицу)

### Миграции

Модели определяют структуру, но для создания таблиц в БД нужны миграции (Alembic) - об этом в следующем шаге.

## 📝 Best Practices

1. **Именование** - используйте понятные имена таблиц и полей
2. **Комментарии** - добавляйте комментарии к полям для документации
3. **Типы данных** - выбирайте подходящие типы (BigInteger для Telegram ID)
4. **Nullable** - явно указывайте, может ли поле быть NULL
5. **Миксины** - выносите общую логику в миксины
6. **__repr__** - добавляйте для удобной отладки

## 🚀 Следующий шаг

После создания моделей переходите к [Шагу 4: DAO слой для работы с БД](STEP_4_DAO.md)

## ❓ Часто задаваемые вопросы

**Q: В чём разница между Mapped и mapped_column?**
A: `Mapped[type]` - аннотация типа для IDE и type checkers. `mapped_column()` - фактическое определение колонки в БД.

**Q: Нужно ли создавать таблицы вручную?**
A: Нет, таблицы создаются через миграции Alembic (следующий шаг).

**Q: Можно ли использовать синхронный SQLAlchemy?**
A: Технически да, но для aiogram лучше использовать асинхронный вариант для производительности.

