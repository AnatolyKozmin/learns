# Шаг 2: Создание main.py с aiogram

## 🎯 Цель шага

Создать основной файл приложения с правильной инициализацией бота, диспетчера и базовыми обработчиками команд.

## 📋 Что мы изучим

1. Инициализация бота и диспетчера в aiogram 3.x
2. Создание и регистрация хендлеров
3. Работа с middleware
4. Правильная структура обработчиков
5. Запуск бота с использованием asyncio

## 🔧 Пошаговая инструкция

### 1. Понимание архитектуры aiogram 3.x

**Ключевые компоненты:**

- **Bot** - объект, представляющий вашего бота, содержит токен и методы для работы с API
- **Dispatcher** - диспетчер, который маршрутизирует обновления к соответствующим хендлерам
- **Router** - роутер для группировки хендлеров по функциональности
- **Handler** - обработчик конкретного типа обновления (команда, сообщение, callback и т.д.)

### 2. Создание базового main.py

```python
import asyncio
import logging
from aiogram import Bot, Dispatcher
from aiogram.client.default import DefaultBotProperties
from aiogram.enums import ParseMode
from config import config

# Настройка логирования
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
logger = logging.getLogger(__name__)


async def main():
    """Основная функция для запуска бота"""
    
    # Валидация конфигурации
    try:
        config.validate()
    except ValueError as e:
        logger.error(f"Ошибка конфигурации: {e}")
        return
    
    # Инициализация бота
    # DefaultBotProperties позволяет задать настройки по умолчанию
    bot = Bot(
        token=config.BOT_TOKEN,
        default=DefaultBotProperties(parse_mode=ParseMode.HTML)
    )
    
    # Создание диспетчера
    dp = Dispatcher()
    
    # Регистрация роутеров (будем добавлять в следующих шагах)
    # dp.include_router(handlers.router)
    
    # Запуск polling (получение обновлений)
    logger.info("Бот запущен и готов к работе!")
    await dp.start_polling(bot)


if __name__ == "__main__":
    try:
        asyncio.run(main())
    except KeyboardInterrupt:
        logger.info("Бот остановлен пользователем")
```

**Объяснение кода:**

1. **DefaultBotProperties** - устанавливает настройки по умолчанию для всех сообщений (например, HTML разметка)
2. **ParseMode.HTML** - позволяет использовать HTML теги в сообщениях (`<b>жирный</b>`, `<i>курсив</i>`)
3. **Dispatcher** - центральный диспетчер, который обрабатывает все входящие обновления
4. **start_polling()** - метод для получения обновлений через long polling (альтернатива - webhook)

### 3. Создание базового обработчика

Создайте файл `handlers/start.py`:

```python
from aiogram import Router
from aiogram.types import Message
from aiogram.filters import Command

# Создаём роутер для группы обработчиков
router = Router()


@router.message(Command("start"))
async def cmd_start(message: Message):
    """
    Обработчик команды /start
    
    Args:
        message: Объект сообщения от пользователя
    """
    await message.answer(
        f"Привет, {message.from_user.first_name}! 👋\n\n"
        "Я бот, созданный для обучения разработке на aiogram.\n"
        "Используй /help для списка команд."
    )


@router.message(Command("help"))
async def cmd_help(message: Message):
    """Обработчик команды /help"""
    help_text = """
<b>Доступные команды:</b>

/start - Начать работу с ботом
/help - Показать это сообщение

<i>Больше команд будет добавлено в следующих шагах!</i>
    """
    await message.answer(help_text)
```

**Ключевые моменты:**

- **Router()** - создаёт роутер для группировки связанных хендлеров
- **@router.message()** - декоратор для обработки текстовых сообщений
- **Command("start")** - фильтр, который срабатывает только на команду /start
- **message.answer()** - метод для отправки ответа в тот же чат

### 4. Подключение роутера в main.py

Обновите `main.py`:

```python
import asyncio
import logging
from aiogram import Bot, Dispatcher
from aiogram.client.default import DefaultBotProperties
from aiogram.enums import ParseMode
from config import config
from handlers import start

# ... (логирование остаётся прежним)

async def main():
    """Основная функция для запуска бота"""
    
    try:
        config.validate()
    except ValueError as e:
        logger.error(f"Ошибка конфигурации: {e}")
        return
    
    bot = Bot(
        token=config.BOT_TOKEN,
        default=DefaultBotProperties(parse_mode=ParseMode.HTML)
    )
    
    dp = Dispatcher()
    
    # Подключаем роутер с обработчиками
    dp.include_router(start.router)
    
    logger.info("Бот запущен и готов к работе!")
    await dp.start_polling(bot)


if __name__ == "__main__":
    try:
        asyncio.run(main())
    except KeyboardInterrupt:
        logger.info("Бот остановлен пользователем")
```

### 5. Создание __init__.py для handlers

Создайте `handlers/__init__.py`:

```python
"""
Пакет с обработчиками команд и сообщений бота
"""

from . import start

# Экспортируем все роутеры для удобного импорта
__all__ = ["start"]
```

### 6. Обработка ошибок и graceful shutdown

Улучшим `main.py` для корректного завершения работы:

```python
import asyncio
import logging
from aiogram import Bot, Dispatcher
from aiogram.client.default import DefaultBotProperties
from aiogram.enums import ParseMode
from config import config
from handlers import start

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
logger = logging.getLogger(__name__)


async def on_startup(bot: Bot):
    """Выполняется при запуске бота"""
    logger.info("Бот успешно запущен!")
    # Здесь можно добавить логику инициализации (например, подключение к БД)


async def on_shutdown(bot: Bot):
    """Выполняется при остановке бота"""
    logger.info("Бот останавливается...")
    # Здесь можно добавить логику очистки (например, закрытие соединений с БД)


async def main():
    """Основная функция для запуска бота"""
    
    try:
        config.validate()
    except ValueError as e:
        logger.error(f"Ошибка конфигурации: {e}")
        return
    
    bot = Bot(
        token=config.BOT_TOKEN,
        default=DefaultBotProperties(parse_mode=ParseMode.HTML)
    )
    
    dp = Dispatcher()
    
    # Подключаем роутеры
    dp.include_router(start.router)
    
    # Регистрируем функции запуска и остановки
    dp.startup.register(on_startup)
    dp.shutdown.register(on_shutdown)
    
    try:
        logger.info("Запуск бота...")
        await dp.start_polling(bot)
    finally:
        # Закрываем сессию бота
        await bot.session.close()
        logger.info("Сессия бота закрыта")


if __name__ == "__main__":
    try:
        asyncio.run(main())
    except KeyboardInterrupt:
        logger.info("Бот остановлен пользователем")
```

## 🎓 Ключевые концепции

### Асинхронное программирование

Aiogram использует `asyncio` для асинхронной работы:
- **async/await** - позволяет выполнять операции без блокировки
- **asyncio.run()** - запускает асинхронную функцию
- Все методы работы с API асинхронные

### Роутеры и модульность

Роутеры позволяют:
- Группировать связанные обработчики
- Легко добавлять/удалять функциональность
- Создавать иерархию обработчиков

### Фильтры

Фильтры определяют, когда должен сработать хендлер:
- `Command("start")` - команда /start
- `Text("привет")` - текст "привет"
- Можно комбинировать несколько фильтров

### Lifecycle hooks

- `startup` - выполняется при запуске
- `shutdown` - выполняется при остановке
- Полезны для инициализации ресурсов

## 🧪 Тестирование

1. Убедитесь, что `.env` файл содержит `BOT_TOKEN`
2. Запустите бота: `python main.py`
3. Откройте Telegram и найдите вашего бота
4. Отправьте команду `/start`
5. Проверьте, что бот отвечает

## 📝 Best Practices

1. **Логирование** - всегда логируйте важные события
2. **Обработка ошибок** - используйте try/except для критических операций
3. **Graceful shutdown** - корректно закрывайте ресурсы при остановке
4. **Модульность** - разделяйте обработчики по файлам/роутерам
5. **Документация** - добавляйте docstrings к функциям

## 🚀 Следующий шаг

После создания базового бота переходите к [Шагу 3: Модели базы данных](STEP_3_MODELS.md)

## ❓ Часто задаваемые вопросы

**Q: В чём разница между polling и webhook?**
A: Polling - бот сам запрашивает обновления. Webhook - Telegram отправляет обновления на ваш сервер. Polling проще для разработки, webhook эффективнее для production.

**Q: Можно ли использовать синхронный код?**
A: Технически да, но это блокирует event loop. Всегда используйте async/await с aiogram.

**Q: Как обрабатывать несколько команд в одном хендлере?**
A: Можно использовать несколько декораторов или фильтр `Command(["start", "begin"])`.

