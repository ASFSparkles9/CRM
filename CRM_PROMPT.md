# Промт для создания CRM системы управления арендой недвижимости

## 🎯 Основной промт

Создай полнофункциональную CRM систему для управления арендой недвижимости с интеграцией внешних календарных платформ. Система должна включать управление объектами, клиентами, бронированиями, платежами и синхронизацию с популярными платформами.

---

## 🏗️ Архитектура и структура

### 📂 Структура проекта
```
rental_crm/
├── accounts/              # Управление пользователями и ролями
├── properties/            # Управление объектами недвижимости
├── bookings/              # Управление бронированиями
├── clients/               # Управление клиентами
├── payments/              # Управление платежами
├── calendar_sync/         # Синхронизация календарей
├── analytics/             # Аналитика и отчеты
├── notifications/         # Уведомления
├── core/                  # Базовые модели и утилиты
├── templates/             # Шаблоны интерфейса
├── static/               # Статические файлы
├── media/                # Медиа файлы
└── config/               # Настройки проекта
```

### 🗄️ База данных
- **PostgreSQL** - основная база данных
- **Redis** - кэширование и сессии
- **Elasticsearch** - поиск и аналитика
- **Модели Django** - ORM для работы с данными

---

## 🎯 Основные модули

### 🏠 Properties (Объекты недвижимости)
```python
# Модели
class Property:
    - name: CharField (название объекта)
    - address: TextField (адрес)
    - property_type: ChoiceField (квартира, дом, апартаменты)
    - bedrooms: IntegerField (количество спален)
    - bathrooms: IntegerField (количество ванных)
    - area: DecimalField (площадь)
    - price_per_night: DecimalField (цена за ночь)
    - price_per_month: DecimalField (цена за месяц)
    - description: TextField (описание)
    - amenities: ManyToMany (удобства)
    - photos: ManyToMany (фотографии)
    - location: PointField (геолокация)
    - is_active: BooleanField (статус активности)
    - owner: ForeignKey (владелец)
    - created_at: DateTimeField
    - updated_at: DateTimeField

class Amenity:
    - name: CharField (название удобства)
    - icon: CharField (иконка)
    - category: CharField (категория)

class PropertyPhoto:
    - property: ForeignKey (объект)
    - image: ImageField (изображение)
    - is_main: BooleanField (главное фото)
    - order: IntegerField (порядок)
```

### 📅 Bookings (Бронирования)
```python
class Booking:
    - property: ForeignKey (объект)
    - client: ForeignKey (клиент)
    - check_in: DateField (дата заезда)
    - check_out: DateField (дата выезда)
    - guests: IntegerField (количество гостей)
    - total_price: DecimalField (общая стоимость)
    - status: ChoiceField (ожидает, подтверждено, отменено, завершено)
    - payment_status: ChoiceField (не оплачено, частично, оплачено)
    - notes: TextField (заметки)
    - source: CharField (источник бронирования)
    - external_id: CharField (ID во внешней системе)
    - created_at: DateTimeField
    - updated_at: DateTimeField

class BookingStatus:
    PENDING = 'pending'
    CONFIRMED = 'confirmed'
    CANCELLED = 'cancelled'
    COMPLETED = 'completed'
```

### 👥 Clients (Клиенты)
```python
class Client:
    - first_name: CharField (имя)
    - last_name: CharField (фамилия)
    - email: EmailField (email)
    - phone: CharField (телефон)
    - date_of_birth: DateField (дата рождения)
    - passport_data: TextField (паспортные данные)
    - preferred_language: CharField (предпочитаемый язык)
    - notes: TextField (заметки)
    - total_bookings: IntegerField (всего бронирований)
    - total_spent: DecimalField (всего потрачено)
    - loyalty_status: CharField (статус лояльности)
    - created_at: DateTimeField
    - updated_at: DateTimeField

class ClientDocument:
    - client: ForeignKey (клиент)
    - document_type: CharField (тип документа)
    - file: FileField (файл)
    - expires_at: DateField (срок действия)
```

### 💳 Payments (Платежи)
```python
class Payment:
    - booking: ForeignKey (бронирование)
    - client: ForeignKey (клиент)
    - amount: DecimalField (сумма)
    - currency: CharField (валюта)
    - payment_method: CharField (способ оплаты)
    - status: CharField (статус)
    - transaction_id: CharField (ID транзакции)
    - external_payment_id: CharField (ID во внешней системе)
    - created_at: DateTimeField
    - updated_at: DateTimeField

class PaymentMethod:
    - name: CharField (название)
    - is_active: BooleanField
    - provider: CharField (провайдер)
```

### 🔄 Calendar Sync (Синхронизация календарей)
```python
class CalendarSync:
    - property: ForeignKey (объект)
    - platform: CharField (платформа)
    - external_calendar_id: CharField (ID внешнего календаря)
    - sync_direction: CharField (направление синхронизации)
    - is_active: BooleanField (статус)
    - last_sync: DateTimeField (последняя синхронизация)
    - sync_interval: IntegerField (инвал синхронизации)
    - access_token: TextField (токен доступа)
    - refresh_token: TextField (токен обновления)
    - created_at: DateTimeField
    - updated_at: DateTimeField

class SyncLog:
    - calendar_sync: ForeignKey (настройка синхронизации)
    - action: CharField (действие)
    - status: CharField (статус)
    - message: TextField (сообщение)
    - external_data: JSONField (внешние данные)
    - created_at: DateTimeField
```

---

## 🔐 Система безопасности

### 👤 Пользователи и роли
```python
class User(AbstractUser):
    - role: CharField (роль)
    - phone: CharField (телефон)
    - avatar: ImageField (аватар)
    - is_verified: BooleanField (верификация)
    - business_types: ManyToMany (доступные бизнесы)
    - properties: ManyToMany (доступные объекты)
    - created_at: DateTimeField
    - updated_at: DateTimeField

class UserRole:
    ADMIN = 'admin'
    MANAGER = 'manager'
    AGENT = 'agent'
    OWNER = 'owner'
    GUEST = 'guest'

class BusinessType:
    RENT = 'rent'
    SALES = 'sales'
    MANAGEMENT = 'management'
```

### 🛡️ Права доступа
- **RoleRequiredMixin** - проверка ролей
- **PropertyAccessMixin** - проверка доступа к объектам
- **BusinessAccessMixin** - проверка доступа к бизнесам
- **OwnerAccessMixin** - проверка прав владельца

---

## 🎨 Пользовательский интерфейс

### 🌙 Темы оформления
- **Светлая тема** - классический дизайн
- **Темная тема** - современный интерфейс
- **Автоматическое переключение** - системные настройки
- **Сохранение выбора** - localStorage

### 📱 Адаптивный дизайн
- **Bootstrap 5** - CSS фреймворк
- **Tailwind CSS** - утилитарные классы
- **Inter** - современный шрифт
- **Framer Motion** - анимации
- **React** - интерактивность

### 🎯 Ключевые страницы
- **Дашборд** - статистика и быстрые действия
- **Объекты** - каталог и управление
- **Календарь** - визуальное планирование
- **Бронирования** - список и детализация
- **Клиенты** - база данных клиентов
- **Платежи** - финансовые операции
- **Синхронизация** - настройка интеграций
- **Аналитика** - отчеты и графики

---

## 🔄 Синхронизация календарей

### 📅 Внешние платформы
```python
class SyncPlatform:
    AIRBNB = 'airbnb'
    BOOKINGCOM = 'booking.com'
    VRBO = 'vrbo'
    TRIPADVISOR = 'tripadvisor'
    GOOGLE_CALENDAR = 'google_calendar'
    ICAL = 'ical'
    OYO = 'oyo'
    EXPEDIA = 'expedia'
```

### ⚙️ Настройки синхронизации
- **Двусторонняя** - полный обмен данными
- **Односторонняя** - направленная синхронизация
- **Автоматическая** - по расписанию
- **Ручная** - по требованию
- **Конфликт resolution** - правила разрешения конфликтов

### 🔌 API интеграции
```python
# Пример интеграции с Airbnb
class AirbnbSyncService:
    def sync_calendar(self, property_id):
        # Получение календаря Airbnb
        pass
    
    def create_booking(self, booking_data):
        # Создание бронирования в Airbnb
        pass
    
    def update_availability(self, property_id, dates):
        # Обновление доступности
        pass
```

---

## 🚀 Технологический стек

### 🐍 Backend
- **Django 4.2+** - веб-фреймворк
- **Django REST Framework** - API
- **Celery** - фоновые задачи
- **Redis** - брокер сообщений
- **PostgreSQL** - основная БД
- **Elasticsearch** - поиск
- **Nginx** - веб-сервер
- **Gunicorn** - WSGI сервер

### 🎨 Frontend
- **React 18** - UI библиотека
- **TypeScript** - типизация
- **Tailwind CSS** - стили
- **Framer Motion** - анимации
- **React Query** - управление данными
- **React Router** - маршрутизация
- **React Hook Form** - формы
- **Zustand** - управление состоянием

### 🔧 Инструменты
- **Docker** - контейнеризация
- **Docker Compose** - оркестрация
- **GitHub Actions** - CI/CD
- **Poetry** - управление зависимостями
- **Black** - форматирование кода
- **Flake8** - линтинг
- **pytest** - тестирование

---

## 📈 Функциональность

### 🏠 Управление объектами
- **Каталог объектов** - полный список с фильтрацией
- **Фотогалерея** - загрузка и управление фото
- **Удобства** - настраиваемый список удобств
- **Геолокация** - карта и интеграция с картами
- **Ценообразование** - гибкая система цен
- **Доступность** - календарь доступности
- **Отзывы** - система отзывов и рейтингов

### 📅 Управление бронированиями
- **Календарь** - визуальное планирование
- **Список бронирований** - с фильтрацией и поиском
- **Статусы** - отслеживание статусов
- **Автоматические уведомления** - email и SMS
- **Модификации** - изменение дат и гостей
- **Отмены** - политика отмен и возвратов
- **Чек-ин/чек-аут** - управление процессом

### 👥 Управление клиентами
- **База клиентов** - полная контактная информация
- **История** - все бронирования и взаимодействия
- **Сегментация** - группы клиентов
- **Лояльность** - программа лояльности
- **Коммуникации** - email и SMS рассылки
- **Документы** - хранение документов
- **Аналитика** - поведение клиентов

### 💳 Финансовый учет
- **Платежи** - учет всех финансовых операций
- **Инвойсы** - автоматическое создание счетов
- **Отчеты** - финансовые отчеты
- **Интеграции** - платежные системы
- **Валюты** - мультивалютная поддержка
- **Комиссии** - расчет комиссий
- **Налоги** - учет налогов

### 📊 Аналитика и отчеты
- **Дашборд** - ключевые метрики
- **Загрузка** - статистика загрузки объектов
- **Доходы** - анализ доходов
- **Конверсии** - воронка продаж
- **Сравнения** - сравнение периодов
- **Прогнозы** - прогнозирование
- **Экспорт** - выгрузка в Excel/PDF

---

## 🔧 Конфигурация

### ⚙️ Настройки Django
```python
# settings.py
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'rest_framework',
    'corsheaders',
    'django_filters',
    'accounts',
    'properties',
    'bookings',
    'clients',
    'payments',
    'calendar_sync',
    'analytics',
    'notifications',
    'core',
]

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'rental_crm',
        'USER': 'postgres',
        'PASSWORD': 'password',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}

REDIS_URL = 'redis://localhost:6379/0'
CELERY_BROKER_URL = REDIS_URL
CELERY_RESULT_BACKEND = REDIS_URL
```

### 🌍 Локализация
- **Языки**: русский, английский, немецкий, испанский
- **Валюты**: RUB, USD, EUR, GBP
- **Часовые пояса**: автоматическое определение
- **Форматы дат**: локализованные форматы

---

## 🚀 Развертывание

### 📋 Требования
- **Python 3.11+** - язык программирования
- **PostgreSQL 14+** - база данных
- **Redis 6+** - кэширование
- **Node.js 18+** - фронтенд сборка
- **Docker** - контейнеризация

### 🔧 Установка
```bash
# Клонирование репозитория
git clone <repository-url>
cd rental_crm

# Backend настройка
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# База данных
createdb rental_crm
python manage.py migrate
python manage.py createsuperuser

# Frontend настройка
cd frontend
npm install
npm run build

# Запуск
docker-compose up -d
```

### 🌐 Production развертывание
```yaml
# docker-compose.prod.yml
version: '3.8'
services:
  web:
    build: .
    ports:
      - "80:8000"
    environment:
      - DEBUG=False
      - DATABASE_URL=postgresql://user:pass@db:5432/rental_crm
    depends_on:
      - db
      - redis
  
  db:
    image: postgres:14
    environment:
      - POSTGRES_DB=rental_crm
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
    volumes:
      - postgres_data:/var/lib/postgresql/data
  
  redis:
    image: redis:6-alpine
    ports:
      - "6379:6379"
  
  celery:
    build: .
    command: celery -A config worker -l info
    depends_on:
      - db
      - redis
```

---

## 📚 API документация

### 📖 REST API
```python
# Пример эндпоинтов
/api/v1/properties/           # CRUD объектов
/api/v1/bookings/            # CRUD бронирований
/api/v1/clients/             # CRUD клиентов
/api/v1/payments/            # CRUD платежей
/api/v1/calendar-sync/       # Синхронизация
/api/v1/analytics/           # Аналитика
/api/v1/notifications/       # Уведомления
```

### 🔐 Аутентификация
- **JWT токены** - доступ к API
- **OAuth2** - интеграции
- **API ключи** - внешние сервисы
- **Rate limiting** - ограничения запросов

---

## 🧪 Тестирование

### 📋 Тесты
```python
# Пример тестов
class PropertyModelTest(TestCase):
    def test_property_creation(self):
        property = Property.objects.create(
            name="Test Property",
            address="Test Address",
            price_per_night=100
        )
        self.assertEqual(property.name, "Test Property")

class BookingAPITest(APITestCase):
    def test_create_booking(self):
        # Тест создания бронирования
        pass
```

### 📊 Покрытие
- **Unit тесты** - модели и утилиты
- **Integration тесты** - API эндпоинты
- **E2E тесты** - пользовательские сценарии
- **Performance тесты** - нагрузочное тестирование

---

## 🔮 Будущее развитие

### 🚀 Планируемые функции
- **Мобильное приложение** - React Native
- **AI рекомендации** - машинное обучение
- **Voice assistant** - голосовое управление
- **Blockchain** - смарт-контракты
- **IoT интеграция** - умные устройства

### 🎯 Улучшения
- **Microservices** - микросервисная архитектура
- **GraphQL** - гибкий API
- **WebSocket** - real-time обновления
- **PWA** - прогрессивное веб-приложение

---

## 📞 Поддержка

### 🐛 Мониторинг
- **Sentry** - отслеживание ошибок
- **Prometheus** - метрики
- **Grafana** - дашборды
- **ELK Stack** - логирование

### 📧 Контакты
- **Техническая поддержка** - 24/7
- **Документация** - онлайн-справка
- **Сообщество** - форум и чат
- **Обучение** - видеоуроки и вебинары

---

## 💡 Дополнительные требования

### 🎨 Дизайн
- **Современный UI/UX** - интуитивный интерфейс
- **Accessibility** - доступность для всех
- **Performance** - быстрая загрузка
- **SEO оптимизация** - для поисковых систем

### 🔒 Безопасность
- **GDPR соответствие** - защита данных
- **Шифрование** - защита информации
- **Резервное копирование** - автоматическое
- **Аудит** - логирование действий

### 📈 Масштабируемость
- **Горизонтальное масштабирование** - нагрузка
- **Кэширование** - оптимизация
- **CDN** - распределение контента
- **Load balancing** - балансировка нагрузки

---

**Этот промт содержит все необходимые детали для создания современной CRM системы управления арендой недвижимости с полным функционалом, интеграциями и масштабируемостью.**
