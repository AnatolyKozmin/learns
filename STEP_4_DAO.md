# Шаг 4: DAO слой для работы с БД

## 🎯 Цель шага

Создать слой Data Access Object (DAO) для абстракции работы с базой данных, обеспечив гибкость, переиспользуемость и легкость тестирования.

## 📋 Что мы изучим

1. Принципы работы с DAO паттерном
2. Создание базового DAO класса
3. Реализация CRUD операций
4. Создание специфичных DAO для моделей
5. Использование типизации для безопасности
6. Best practices для DAO слоя

## 🔧 Пошаговая инструкция

### 1. Понимание DAO паттерна

**DAO (Data Access Object)** - паттерн проектирования, который:
- Инкапсулирует логику работы с БД
- Предоставляет простой интерфейс для операций с данными
- Абстрагирует детали реализации БД
- Упрощает тестирование (можно мокировать DAO)

**Преимущества:**
- Разделение ответственности (бизнес-логика отделена от работы с БД)
- Легко менять реализацию БД
- Переиспользование кода
- Централизованная обработка ошибок

### 2. Создание базового DAO класса

Создайте файл `database/dao/base.py`:

```python
from typing import Generic, TypeVar, Optional, List, Type
from sqlalchemy import select, update, delete
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy.orm import selectinload
from database.base import Base

# Generic тип для модели
ModelType = TypeVar("ModelType", bound=Base)


class BaseDAO(Generic[ModelType]):
    """
    Базовый DAO класс с общими CRUD операциями.
    
    Все специфичные DAO должны наследоваться от этого класса.
    
    Пример использования:
        class UserDAO(BaseDAO[User]):
            model = User
    """
    
    model: Type[ModelType] = None  # Должно быть переопределено в дочерних классах
    
    def __init__(self, session: AsyncSession):
        """
        Инициализация DAO с сессией БД.
        
        Args:
            session: Асинхронная сессия SQLAlchemy
        """
        self.session = session
    
    async def create(self, **kwargs) -> ModelType:
        """
        Создание новой записи в БД.
        
        Args:
            **kwargs: Поля для создания объекта
            
        Returns:
            ModelType: Созданный объект
        """
        if self.model is None:
            raise ValueError("Модель не определена. Установите атрибут 'model' в дочернем классе.")
        
        instance = self.model(**kwargs)
        self.session.add(instance)
        await self.session.flush()  # Получаем ID без commit
        await self.session.refresh(instance)  # Обновляем объект из БД
        return instance
    
    async def get_by_id(self, id: int) -> Optional[ModelType]:
        """
        Получение записи по ID.
        
        Args:
            id: ID записи
            
        Returns:
            Optional[ModelType]: Найденный объект или None
        """
        if self.model is None:
            raise ValueError("Модель не определена.")
        
        result = await self.session.execute(
            select(self.model).where(self.model.id == id)
        )
        return result.scalar_one_or_none()
    
    async def get_all(
        self,
        limit: Optional[int] = None,
        offset: Optional[int] = None
    ) -> List[ModelType]:
        """
        Получение всех записей с опциональной пагинацией.
        
        Args:
            limit: Максимальное количество записей
            offset: Смещение для пагинации
            
        Returns:
            List[ModelType]: Список объектов
        """
        if self.model is None:
            raise ValueError("Модель не определена.")
        
        query = select(self.model)
        
        if offset:
            query = query.offset(offset)
        if limit:
            query = query.limit(limit)
        
        result = await self.session.execute(query)
        return list(result.scalars().all())
    
    async def update(self, id: int, **kwargs) -> Optional[ModelType]:
        """
        Обновление записи по ID.
        
        Args:
            id: ID записи для обновления
            **kwargs: Поля для обновления
            
        Returns:
            Optional[ModelType]: Обновленный объект или None, если не найден
        """
        if self.model is None:
            raise ValueError("Модель не определена.")
        
        # Проверяем существование записи
        instance = await self.get_by_id(id)
        if instance is None:
            return None
        
        # Обновляем поля
        for key, value in kwargs.items():
            if hasattr(instance, key):
                setattr(instance, key, value)
        
        await self.session.flush()
        await self.session.refresh(instance)
        return instance
    
    async def delete(self, id: int) -> bool:
        """
        Удаление записи по ID.
        
        Args:
            id: ID записи для удаления
            
        Returns:
            bool: True если запись удалена, False если не найдена
        """
        if self.model is None:
            raise ValueError("Модель не определена.")
        
        instance = await self.get_by_id(id)
        if instance is None:
            return False
        
        await self.session.delete(instance)
        await self.session.flush()
        return True
    
    async def count(self) -> int:
        """
        Подсчёт общего количества записей.
        
        Returns:
            int: Количество записей
        """
        if self.model is None:
            raise ValueError("Модель не определена.")
        
        from sqlalchemy import func
        result = await self.session.execute(
            select(func.count()).select_from(self.model)
        )
        return result.scalar() or 0
```

**Объяснение:**

1. **Generic[ModelType]** - позволяет типизировать DAO для конкретной модели
2. **TypeVar** - переменная типа, ограниченная базовым классом
3. **flush()** - отправляет изменения в БД без commit (полезно для получения ID)
4. **refresh()** - обновляет объект из БД (получает значения по умолчанию)
5. **scalar_one_or_none()** - возвращает один объект или None

### 3. Создание специфичного DAO для User

Создайте файл `database/dao/user_dao.py`:

```python
from typing import Optional, List
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession
from database.dao.base import BaseDAO
from database.models.user import User


class UserDAO(BaseDAO[User]):
    """
    DAO для работы с пользователями.
    
    Наследует все базовые CRUD операции и добавляет специфичные методы.
    """
    
    model = User
    
    def __init__(self, session: AsyncSession):
        super().__init__(session)
    
    async def get_by_telegram_id(self, telegram_id: int) -> Optional[User]:
        """
        Получение пользователя по Telegram ID.
        
        Args:
            telegram_id: Telegram User ID
            
        Returns:
            Optional[User]: Найденный пользователь или None
        """
        result = await self.session.execute(
            select(User).where(User.id == telegram_id)
        )
        return result.scalar_one_or_none()
    
    async def get_by_username(self, username: str) -> Optional[User]:
        """
        Получение пользователя по username.
        
        Args:
            username: Telegram username (без @)
            
        Returns:
            Optional[User]: Найденный пользователь или None
        """
        result = await self.session.execute(
            select(User).where(User.username == username)
        )
        return result.scalar_one_or_none()
    
    async def get_active_users(self) -> List[User]:
        """
        Получение всех активных пользователей.
        
        Returns:
            List[User]: Список активных пользователей
        """
        result = await self.session.execute(
            select(User).where(User.is_active == True)
        )
        return list(result.scalars().all())
    
    async def create_or_update(
        self,
        telegram_id: int,
        first_name: str,
        username: Optional[str] = None,
        last_name: Optional[str] = None,
        language_code: Optional[str] = None
    ) -> User:
        """
        Создание нового пользователя или обновление существующего.
        
        Полезно для обработки команды /start, когда нужно
        либо создать нового пользователя, либо обновить данные существующего.
        
        Args:
            telegram_id: Telegram User ID
            first_name: Имя пользователя
            username: Username (опционально)
            last_name: Фамилия (опционально)
            language_code: Код языка (опционально)
            
        Returns:
            User: Созданный или обновленный пользователь
        """
        user = await self.get_by_telegram_id(telegram_id)
        
        if user is None:
            # Создаём нового пользователя
            user = await self.create(
                id=telegram_id,
                first_name=first_name,
                username=username,
                last_name=last_name,
                language_code=language_code
            )
        else:
            # Обновляем существующего пользователя
            user = await self.update(
                telegram_id,
                first_name=first_name,
                username=username,
                last_name=last_name,
                language_code=language_code,
                is_active=True  # Активируем пользователя при обновлении
            )
        
        return user
```

**Ключевые моменты:**

1. **Наследование** - наследуем все базовые методы
2. **Специфичные методы** - добавляем методы, специфичные для User
3. **create_or_update** - полезный паттерн для upsert операций
4. **Типизация** - все методы типизированы для IDE и type checkers

### 4. Создание __init__.py для DAO

Создайте `database/dao/__init__.py`:

```python
"""
Пакет с DAO классами для работы с базой данных
"""

from database.dao.base import BaseDAO
from database.dao.user_dao import UserDAO

__all__ = ["BaseDAO", "UserDAO"]
```

### 5. Использование DAO в хендлерах

Обновите `handlers/start.py` для использования DAO:

```python
from aiogram import Router
from aiogram.types import Message
from aiogram.filters import Command
from sqlalchemy.ext.asyncio import AsyncSession
from database.dao.user_dao import UserDAO

router = Router()


@router.message(Command("start"))
async def cmd_start(message: Message, session: AsyncSession):
    """
    Обработчик команды /start.
    Создаёт или обновляет пользователя в БД.
    """
    # Создаём DAO с сессией
    user_dao = UserDAO(session)
    
    # Создаём или обновляем пользователя
    user = await user_dao.create_or_update(
        telegram_id=message.from_user.id,
        first_name=message.from_user.first_name or "Неизвестно",
        username=message.from_user.username,
        last_name=message.from_user.last_name,
        language_code=message.from_user.language_code
    )
    
    await message.answer(
        f"Привет, {user.first_name}! 👋\n\n"
        f"Твой ID: {user.id}\n"
        f"Username: @{user.username if user.username else 'не указан'}\n\n"
        "Я бот, созданный для обучения разработке на aiogram.\n"
        "Используй /help для списка команд."
    )
```

### 6. Настройка dependency injection для сессии

Обновите `main.py` для автоматической передачи сессии в хендлеры:

```python
from aiogram import Bot, Dispatcher
from aiogram.fsm.storage.memory import MemoryStorage
from database.base import get_session

# ... остальной код ...

async def main():
    # ... инициализация бота ...
    
    dp = Dispatcher(storage=MemoryStorage())
    
    # Регистрируем dependency для сессии БД
    dp["session"] = get_session
    
    # Подключаем роутеры
    dp.include_router(start.router)
    
    # ... остальной код ...
```

Или используйте middleware (более правильный подход):

Создайте `middlewares/database.py`:

```python
from typing import Callable, Dict, Any, Awaitable
from aiogram import BaseMiddleware
from aiogram.types import TelegramObject
from database.base import async_session_maker


class DatabaseMiddleware(BaseMiddleware):
    """
    Middleware для автоматического создания сессии БД для каждого обновления.
    """
    
    async def __call__(
        self,
        handler: Callable[[TelegramObject, Dict[str, Any]], Awaitable[Any]],
        event: TelegramObject,
        data: Dict[str, Any]
    ) -> Any:
        """
        Создаёт сессию БД и передаёт её в хендлер.
        """
        async with async_session_maker() as session:
            data["session"] = session
            try:
                result = await handler(event, data)
                await session.commit()
                return result
            except Exception:
                await session.rollback()
                raise
            finally:
                await session.close()
```

И зарегистрируйте в `main.py`:

```python
from middlewares.database import DatabaseMiddleware

dp = Dispatcher()
dp.message.middleware(DatabaseMiddleware())
```

## 🎓 Ключевые концепции

### Generic Types

Позволяют создавать переиспользуемые классы с типизацией:
```python
class BaseDAO(Generic[ModelType]):
    # Может работать с любой моделью
```

### Dependency Injection

Передача зависимостей (сессия БД) через параметры функции:
- Упрощает тестирование
- Делает зависимости явными
- Следует принципу инверсии зависимостей

### CRUD операции

Базовые операции с данными:
- **Create** - создание
- **Read** - чтение
- **Update** - обновление
- **Delete** - удаление

## 📝 Best Practices

1. **Абстракция** - базовый DAO содержит общую логику
2. **Специализация** - дочерние DAO добавляют специфичные методы
3. **Типизация** - используйте типы для безопасности
4. **Обработка ошибок** - обрабатывайте исключения на уровне DAO
5. **Документация** - документируйте все методы
6. **Тестируемость** - проектируйте для легкого тестирования

## 🚀 Следующий шаг

После создания DAO слоя переходите к [Шагу 5: Настройка Alembic и миграции](STEP_5_ALEMBIC.md)

## ❓ Часто задаваемые вопросы

**Q: Нужен ли DAO, если можно использовать модели напрямую?**
A: DAO обеспечивает абстракцию, упрощает тестирование и позволяет легко менять реализацию БД.

**Q: Можно ли использовать один DAO для нескольких моделей?**
A: Технически да, но лучше создавать отдельный DAO для каждой модели для ясности.

**Q: Как обрабатывать ошибки в DAO?**
A: Можно либо пробрасывать исключения наверх, либо обрабатывать их в DAO и возвращать None/False.

