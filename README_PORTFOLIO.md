# 🏢 CRM Business Management System

![Django](https://img.shields.io/badge/Django-4.2.7-green?style=for-the-badge&logo=django)
![Python](https://img.shields.io/badge/Python-3.11+-blue?style=for-the-badge&logo=python)
![SQLite](https://img.shields.io/badge/SQLite-Development-lightgrey?style=for-the-badge&logo=sqlite)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Production-blue?style=for-the-badge&logo=postgresql)

Комплексная CRM-система для управления двумя бизнес-направлениями: посуточной арендой недвижимости и образовательными услугами.

## ✨ Ключевые особенности

- 🏠 **Управление арендой** - полный цикл бронирований и платежей
- 📚 **Образовательная платформа** - учет уроков и учеников
- 💰 **Финансовый контроль** - детальная статистика платежей
- 👥 **Ролевая модель** - гибкая система доступа (ADMIN, MANAGER, TEACHER)
- 📊 **Аналитика и отчеты** - визуализация бизнес-показателей
- 📅 **Календарная интеграция** - синхронизация с внешними календарями

## 🛠 Технологический стек

**Backend:**
- Python 3.11+
- Django 4.2.7 (MVT архитектура)
- Django ORM
- PostgreSQL / SQLite

**Frontend:**
- Bootstrap 5
- Django Templates
- JavaScript (ES6+)

**Интеграции:**
- iCalendar API
- PostgreSQL для продакшена

## 🚀 Быстрый старт

```bash
# Клонирование репозитория
git clone https://github.com/yourusername/crm-business-system.git
cd crm-business-system

# Создание виртуального окружения
python -m venv venv
source venv/bin/activate  # Linux/Mac
# или
venv\Scripts\activate  # Windows

# Установка зависимостей
pip install -r requirements.txt

# Настройка базы данных
python manage.py makemigrations
python manage.py migrate

# Создание администратора
python manage.py createsuperuser

# Запуск сервера
python manage.py runserver
```

Приложение будет доступно по адресу: http://localhost:8000

## 📁 Архитектура проекта

```
crm/
├── accounts/          # Аутентификация и управление пользователями
├── clients/           # CRM: управление клиентами
├── payments/          # Финансовый модуль
├── rent/              # Модуль аренды недвижимости
├── lessons/           # Образовательный модуль
├── reports/           # Аналитика и отчеты
├── core/              # Общая бизнес-логика
├── crm_project/       # Настройки Django проекта
└── templates/         # HTML шаблоны
```

## 👤 Роли пользователей

| Роль | Права доступа |
|------|---------------|
| **ADMIN** | Полный доступ ко всем модулям и настройкам |
| **MANAGER** | Управление арендой, клиентами и платежами |
| **TEACHER** | Работа с учениками и уроками |

## 💡 Основные функции

### 🏠 Модуль аренды
- Управление бронированиями в реальном времени
- Автоматический расчет стоимости проживания
- Отслеживание статусов (Забронировано → Оплачено → Завершено)
- Календарь доступности объекта

### 📚 Образовательный модуль
- Ведение базы учеников
- Учет оплаченных уроков
- Расписание занятий
- Баланс уроков каждого студента

### 💰 Финансовый модуль
- Единый учет всех платежей
- Статистика по способам оплаты
- Фильтрация по периодам и типам бизнеса
- Экспорт финансовых отчетов

### 📊 Аналитика
- Визуализация бизнес-показателей
- Сравнительный анализ направлений
- Графики доходов и расходов
- Отчеты по эффективности

## 🔧 Конфигурация для продакшена

```python
# settings.py
import os

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': os.environ.get('DB_NAME'),
        'USER': os.environ.get('DB_USER'),
        'PASSWORD': os.environ.get('DB_PASSWORD'),
        'HOST': os.environ.get('DB_HOST', 'localhost'),
        'PORT': os.environ.get('DB_PORT', '5432'),
    }
}

SECRET_KEY = os.environ.get('SECRET_KEY')
DEBUG = False
ALLOWED_HOSTS = ['yourdomain.com']
```

## 🌐 Деплоймент

Проект готов к развертыванию на:
- **Heroku** - через Procfile и requirements.txt
- **DigitalOcean** - с Docker контейнером
- **AWS** - через Elastic Beanstalk
- **VDS** - с Nginx + Gunicorn

## 📸 Скриншоты

*[Здесь будут скриншоты интерфейса системы]*

## 🤝 Вклад в проект

Проект разработан как демонстрация навыков Full Stack разработки с использованием Django.

## 📄 Лицензия

Этот проект лицензирован под MIT License - см. файл [LICENSE](LICENSE) для деталей.

## 👨‍💻 Автор

**Ваше Имя** - Full Stack Developer
- GitHub: [your-username](https://github.com/your-username)
- Telegram: [@your-telegram]

---

⭐ Если этот проект был полезен, поставьте звезду!
