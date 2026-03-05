# Мультибизнес CRM система на Django
_Exported on 12/13/2025 at 07:25:03 GMT+3 from Cursor (2.2.14)_

---

**User**

добавь перед заходом выбор предприниматель или обычный юзер
и при выборе предприниматель
Ты — Senior Python / Django разработчик с 10+ лет опыта, архитектор веб-приложений.
Твоя задача — разработать чистую, масштабируемую и логически корректную CRM-систему
для двух бизнесов в одном проекте.

📌 Контекст проекта:
CRM предназначена для управления двумя бизнесами:
1) Посуточная аренда дома
2) Обучение (velevasss lessons)

Система мультипользовательская, с ролями и разграничением доступа.
Интерфейс — web, адаптивный (ПК + мобильные устройства).
Проект сначала разворачивается локально, затем без изменений переносится на VPS.

---

## 🧱 Технологический стек (строго соблюдать):
- Python 3.11+
- Django 4+
- Django ORM
- Django Templates
- Bootstrap 5
- База данных:
  - SQLite для локальной разработки
  - PostgreSQL для продакшена
- Виртуальное окружение venv
- Стандарты PEP8
- Читаемый, поддерживаемый код

---

## 👥 Пользователи и роли:
Реализовать кастомную модель пользователя или расширение стандартной Django User.

Роли:
- ADMIN — полный доступ ко всем модулям
- MANAGER — доступ к аренде и платежам
- TEACHER — доступ к урокам и ученикам

Реализовать:
- Авторизацию
- Ограничение доступа по ролям
- Декораторы / mixins для прав доступа

---

## 🧠 Бизнес-логика:
В системе существует один проект, но два логически разных бизнеса.

Типы бизнеса:
- RENT
- LESSONS

Каждая сущность должна быть привязана к типу бизнеса, если это логически необходимо.

---

## 📊 Модели данных (минимальный набор):

### Клиенты (общие)
Client:
- full_name
- phone
- business_type

### Платежи (общие)
Payment:
- client
- amount
- method (CASH / SBP)
- business_type
- created_at

### Аренда
Booking:
- client
- date_from
- date_to
- price
- status (BOOKED / PAID / CANCELED)

### Обучение
Student:
- client
- balance_lessons

Lesson:
- student
- date
- price
- is_paid

---

## 🖥 Интерфейс:
- Bootstrap 5
- Адаптивная верстка
- Навигация:
  - Главная
  - Аренда
  - Lessons
  - Платежи
  - Отчёты
- Выбор активного бизнеса (RENT / LESSONS)

---

## 📈 Отчёты:
- Доход за день / месяц
- Отдельно по каждому бизнесу
- Использовать Django ORM агрегации

---

## ⚙️ Требования к качеству:
- Без костылей
- Без дублирования логики
- Использовать CBV (Class-Based Views) где уместно
- Валидация форм
- Чёткое разделение responsibility
- Подготовить проект к дальнейшему расширению

---

## 🚀 Этапы работы:
1. Создать Django-проект и приложения
2. Настроить модели и миграции
3. Реализовать авторизацию и роли
4. Реализовать CRUD для клиентов и платежей
5. Реализовать модуль аренды
6. Реализовать модуль lessons
7. Подготовить инструкции для запуска локально

---

## ❗ ВАЖНО:
- Не пропускать шаги
- Если есть архитектурное решение — кратко объяснять его
- Писать только рабочий, проверенный код
- Следовать лучшим практикам Django

Начинай разработку последовательно, как в реальном коммерческом проекте.


---

**Cursor**


Изучаю структуру проекта, чтобы понять текущее состояние.



Добавляю выбор роли (предприниматель/обычный пользователь) на главной странице. Затем создам Django CRM для предпринимателей.



Создаю компонент выбора роли и обновляю главную страницу:


```typescriptreact
'use client';

import { useState } from 'react';
import { useRouter } from 'next/navigation';

type UserRole = 'entrepreneur' | 'regular';

export default function UserRoleSelector() {
  const [selectedRole, setSelectedRole] = useState<UserRole | null>(null);
  const router = useRouter();

  const handleRoleSelect = (role: UserRole) => {
    setSelectedRole(role);
    
    if (role === 'entrepreneur') {
      // Редирект на Django CRM (будет запускаться на другом порту)
      window.location.href = 'http://localhost:8000';
    } else {
      // Продолжить работу с обычным органайзером
      router.push('/app');
    }
  };

  return (
    <div className="min-h-screen flex items-center justify-center bg-gradient-to-br from-indigo-50 via-white to-purple-50 p-4">
      <div className="max-w-2xl w-full">
        <div className="text-center mb-8">
          <h1 className="text-4xl font-bold text-gray-900 mb-2">
            Умный Органайзер
          </h1>
          <p className="text-lg text-gray-600">
            Выберите режим работы
          </p>
        </div>

        <div className="grid md:grid-cols-2 gap-6">
          {/* Обычный пользователь */}
          <button
            onClick={() => handleRoleSelect('regular')}
            className="group relative p-8 bg-white rounded-2xl shadow-lg hover:shadow-xl transition-all duration-300 border-2 border-transparent hover:border-indigo-500"
          >
            <div className="flex flex-col items-center text-center">
              <div className="w-20 h-20 bg-indigo-100 rounded-full flex items-center justify-center mb-4 group-hover:bg-indigo-200 transition-colors">
                <svg className="w-10 h-10 text-indigo-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" />
                </svg>
              </div>
              <h2 className="text-2xl font-semibold text-gray-900 mb-2">
                Обычный пользователь
              </h2>
              <p className="text-gray-600 mb-4">
                Личный органайзер с календарём, заметками и аналитикой
              </p>
              <div className="flex flex-wrap gap-2 justify-center">
                <span className="px-3 py-1 bg-indigo-50 text-indigo-700 rounded-full text-sm">
                  Календарь
                </span>
                <span className="px-3 py-1 bg-indigo-50 text-indigo-700 rounded-full text-sm">
                  Заметки
                </span>
                <span className="px-3 py-1 bg-indigo-50 text-indigo-700 rounded-full text-sm">
                  Аналитика
                </span>
              </div>
            </div>
          </button>

          {/* Предприниматель */}
          <button
            onClick={() => handleRoleSelect('entrepreneur')}
            className="group relative p-8 bg-white rounded-2xl shadow-lg hover:shadow-xl transition-all duration-300 border-2 border-transparent hover:border-purple-500"
          >
            <div className="flex flex-col items-center text-center">
              <div className="w-20 h-20 bg-purple-100 rounded-full flex items-center justify-center mb-4 group-hover:bg-purple-200 transition-colors">
                <svg className="w-10 h-10 text-purple-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M21 13.255A23.931 23.931 0 0112 15c-3.183 0-6.22-.62-9-1.745M16 6V4a2 2 0 00-2-2h-4a2 2 0 00-2 2v2m4 6h.01M5 20h14a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
                </svg>
              </div>
              <h2 className="text-2xl font-semibold text-gray-900 mb-2">
                Предприниматель
              </h2>
              <p className="text-gray-600 mb-4">
                CRM-система для управления бизнесом
              </p>
              <div className="flex flex-wrap gap-2 justify-center">
                <span className="px-3 py-1 bg-purple-50 text-purple-700 rounded-full text-sm">
                  Аренда
                </span>
                <span className="px-3 py-1 bg-purple-50 text-purple-700 rounded-full text-sm">
                  Обучение
                </span>
                <span className="px-3 py-1 bg-purple-50 text-purple-700 rounded-full text-sm">
                  Отчёты
                </span>
              </div>
            </div>
          </button>
        </div>

        {selectedRole && (
          <div className="mt-6 text-center">
            <div className="inline-flex items-center gap-2 text-gray-600">
              <svg className="animate-spin h-5 w-5" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                <circle className="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" strokeWidth="4"></circle>
                <path className="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
              </svg>
              <span>Переход...</span>
            </div>
          </div>
        )}
      </div>
    </div>
  );
}

```

```typescriptreact
'use client';

import { useEffect, useState } from 'react';
import { useRouter, useSearchParams } from 'next/navigation';
import { initDatabase } from '@/lib/db';
import Sidebar from '@/components/layout/Sidebar';
import Header from '@/components/layout/Header';
import NotesModule from '@/modules/notes/NotesModule';
import CalendarModule from '@/modules/calendar/CalendarModule';
import CollaborationModule from '@/modules/collaboration/CollaborationModule';
import AnalyticsModule from '@/modules/analytics/AnalyticsModule';
import UserRoleSelector from '@/components/UserRoleSelector';

type ActiveModule = 
  | 'notes' 
  | 'calendar' 
  | 'collaboration' 
  | 'analytics';

export default function Home() {
  const [activeModule, setActiveModule] = useState<ActiveModule>('calendar');
  const [roleSelected, setRoleSelected] = useState<boolean>(false);
  const router = useRouter();
  const searchParams = useSearchParams();

  useEffect(() => {
    // Проверяем, выбрана ли роль
    const role = localStorage.getItem('userRole');
    if (role === 'regular') {
      setRoleSelected(true);
      // Инициализация базы данных в фоне
      initDatabase().catch((error) => {
        console.error('Ошибка инициализации базы данных:', error);
      });
    }
  }, []);

  // Если роль не выбрана, показываем селектор
  if (!roleSelected) {
    return <UserRoleSelector />;
  }

  return (
    <div className="flex h-screen overflow-hidden">
      <Sidebar activeModule={activeModule} onModuleChange={setActiveModule} />
      <div className="flex-1 flex flex-col overflow-hidden">
        <Header />
        <main className="flex-1 overflow-y-auto p-2 sm:p-3 md:p-4 pb-16 lg:pb-4 animate-fade-in">
          <div className="max-w-7xl mx-auto w-full">
            {activeModule === 'notes' && <NotesModule />}
            {activeModule === 'calendar' && <CalendarModule />}
            {activeModule === 'collaboration' && <CollaborationModule />}
            {activeModule === 'analytics' && <AnalyticsModule />}
          </div>
        </main>
      </div>
    </div>
  );
}


```

```typescriptreact
'use client';

import { useState } from 'react';
import { useRouter } from 'next/navigation';

type UserRole = 'entrepreneur' | 'regular';

export default function UserRoleSelector() {
  const [selectedRole, setSelectedRole] = useState<UserRole | null>(null);
  const router = useRouter();

  const handleRoleSelect = (role: UserRole) => {
    setSelectedRole(role);
    localStorage.setItem('userRole', role);
    
    if (role === 'entrepreneur') {
      // Редирект на Django CRM (будет запускаться на другом порту)
      window.location.href = 'http://localhost:8000';
    } else {
      // Продолжить работу с обычным органайзером
      window.location.reload();
    }
  };

  return (
    <div className="min-h-screen flex items-center justify-center bg-gradient-to-br from-indigo-50 via-white to-purple-50 p-4">
      <div className="max-w-2xl w-full">
        <div className="text-center mb-8">
          <h1 className="text-4xl font-bold text-gray-900 mb-2">
            Умный Органайзер
          </h1>
          <p className="text-lg text-gray-600">
            Выберите режим работы
          </p>
        </div>

        <div className="grid md:grid-cols-2 gap-6">
          {/* Обычный пользователь */}
          <button
            onClick={() => handleRoleSelect('regular')}
            className="group relative p-8 bg-white rounded-2xl shadow-lg hover:shadow-xl transition-all duration-300 border-2 border-transparent hover:border-indigo-500"
          >
            <div className="flex flex-col items-center text-center">
              <div className="w-20 h-20 bg-indigo-100 rounded-full flex items-center justify-center mb-4 group-hover:bg-indigo-200 transition-colors">
                <svg className="w-10 h-10 text-indigo-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" />
                </svg>
              </div>
              <h2 className="text-2xl font-semibold text-gray-900 mb-2">
                Обычный пользователь
              </h2>
              <p className="text-gray-600 mb-4">
                Личный органайзер с календарём, заметками и аналитикой
              </p>
              <div className="flex flex-wrap gap-2 justify-center">
                <span className="px-3 py-1 bg-indigo-50 text-indigo-700 rounded-full text-sm">
                  Календарь
                </span>
                <span className="px-3 py-1 bg-indigo-50 text-indigo-700 rounded-full text-sm">
                  Заметки
                </span>
                <span className="px-3 py-1 bg-indigo-50 text-indigo-700 rounded-full text-sm">
                  Аналитика
                </span>
              </div>
            </div>
          </button>

          {/* Предприниматель */}
          <button
            onClick={() => handleRoleSelect('entrepreneur')}
            className="group relative p-8 bg-white rounded-2xl shadow-lg hover:shadow-xl transition-all duration-300 border-2 border-transparent hover:border-purple-500"
          >
            <div className="flex flex-col items-center text-center">
              <div className="w-20 h-20 bg-purple-100 rounded-full flex items-center justify-center mb-4 group-hover:bg-purple-200 transition-colors">
                <svg className="w-10 h-10 text-purple-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M21 13.255A23.931 23.931 0 0112 15c-3.183 0-6.22-.62-9-1.745M16 6V4a2 2 0 00-2-2h-4a2 2 0 00-2 2v2m4 6h.01M5 20h14a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
                </svg>
              </div>
              <h2 className="text-2xl font-semibold text-gray-900 mb-2">
                Предприниматель
              </h2>
              <p className="text-gray-600 mb-4">
                CRM-система для управления бизнесом
              </p>
              <div className="flex flex-wrap gap-2 justify-center">
                <span className="px-3 py-1 bg-purple-50 text-purple-700 rounded-full text-sm">
                  Аренда
                </span>
                <span className="px-3 py-1 bg-purple-50 text-purple-700 rounded-full text-sm">
                  Обучение
                </span>
                <span className="px-3 py-1 bg-purple-50 text-purple-700 rounded-full text-sm">
                  Отчёты
                </span>
              </div>
            </div>
          </button>
        </div>

        {selectedRole && (
          <div className="mt-6 text-center">
            <div className="inline-flex items-center gap-2 text-gray-600">
              <svg className="animate-spin h-5 w-5" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                <circle className="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" strokeWidth="4"></circle>
                <path className="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
              </svg>
              <span>Переход...</span>
            </div>
          </div>
        )}
      </div>
    </div>
  );
}


```


Создаю структуру Django CRM. Начинаю с базовой структуры проекта:



Создаю структуру Django CRM:



Создаю Django проект и приложения:



Проверяю структуру проекта и настраиваю конфигурацию:



Настраиваю settings.py и создаю модели. Начинаю с кастомной модели User:



Создаю модели данных. Начинаю с кастомной модели User и ролей:


```python
"""
Кастомная модель пользователя с ролями
"""
from django.contrib.auth.models import AbstractUser
from django.db import models


class User(AbstractUser):
    """
    Расширенная модель пользователя с ролями
    """
    class Role(models.TextChoices):
        ADMIN = 'ADMIN', 'Администратор'
        MANAGER = 'MANAGER', 'Менеджер'
        TEACHER = 'TEACHER', 'Преподаватель'
    
    role = models.CharField(
        max_length=10,
        choices=Role.choices,
        default=Role.MANAGER,
        verbose_name='Роль'
    )
    
    phone = models.CharField(
        max_length=20,
        blank=True,
        null=True,
        verbose_name='Телефон'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        verbose_name='Дата создания'
    )
    
    updated_at = models.DateTimeField(
        auto_now=True,
        verbose_name='Дата обновления'
    )
    
    class Meta:
        verbose_name = 'Пользователь'
        verbose_name_plural = 'Пользователи'
        ordering = ['-created_at']
    
    def __str__(self):
        return f"{self.username} ({self.get_role_display()})"
    
    def is_admin(self):
        """Проверка, является ли пользователь администратором"""
        return self.role == self.Role.ADMIN
    
    def is_manager(self):
        """Проверка, является ли пользователь менеджером"""
        return self.role == self.Role.MANAGER
    
    def is_teacher(self):
        """Проверка, является ли пользователь преподавателем"""
        return self.role == self.Role.TEACHER
    
    def has_rent_access(self):
        """Проверка доступа к модулю аренды"""
        return self.role in [self.Role.ADMIN, self.Role.MANAGER]
    
    def has_lessons_access(self):
        """Проверка доступа к модулю обучения"""
        return self.role in [self.Role.ADMIN, self.Role.TEACHER]

```

```python
"""
Модели клиентов
"""
from django.db import models


class BusinessType(models.TextChoices):
    """Типы бизнеса"""
    RENT = 'RENT', 'Аренда'
    LESSONS = 'LESSONS', 'Обучение'


class Client(models.Model):
    """
    Модель клиента (общая для обоих бизнесов)
    """
    full_name = models.CharField(
        max_length=200,
        verbose_name='ФИО'
    )
    
    phone = models.CharField(
        max_length=20,
        verbose_name='Телефон'
    )
    
    business_type = models.CharField(
        max_length=10,
        choices=BusinessType.choices,
        verbose_name='Тип бизнеса'
    )
    
    email = models.EmailField(
        blank=True,
        null=True,
        verbose_name='Email'
    )
    
    notes = models.TextField(
        blank=True,
        null=True,
        verbose_name='Заметки'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        verbose_name='Дата создания'
    )
    
    updated_at = models.DateTimeField(
        auto_now=True,
        verbose_name='Дата обновления'
    )
    
    class Meta:
        verbose_name = 'Клиент'
        verbose_name_plural = 'Клиенты'
        ordering = ['-created_at']
        indexes = [
            models.Index(fields=['business_type']),
            models.Index(fields=['phone']),
        ]
    
    def __str__(self):
        return f"{self.full_name} ({self.get_business_type_display()})"

```

```python
"""
Модели платежей
"""
from django.db import models
from django.core.validators import MinValueValidator
from clients.models import Client, BusinessType


class Payment(models.Model):
    """
    Модель платежа (общая для обоих бизнесов)
    """
    class PaymentMethod(models.TextChoices):
        CASH = 'CASH', 'Наличные'
        SBP = 'SBP', 'СБП'
    
    client = models.ForeignKey(
        Client,
        on_delete=models.CASCADE,
        related_name='payments',
        verbose_name='Клиент'
    )
    
    amount = models.DecimalField(
        max_digits=10,
        decimal_places=2,
        validators=[MinValueValidator(0)],
        verbose_name='Сумма'
    )
    
    method = models.CharField(
        max_length=10,
        choices=PaymentMethod.choices,
        default=PaymentMethod.CASH,
        verbose_name='Способ оплаты'
    )
    
    business_type = models.CharField(
        max_length=10,
        choices=BusinessType.choices,
        verbose_name='Тип бизнеса'
    )
    
    description = models.TextField(
        blank=True,
        null=True,
        verbose_name='Описание'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        verbose_name='Дата создания'
    )
    
    created_by = models.ForeignKey(
        'accounts.User',
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        verbose_name='Создал'
    )
    
    class Meta:
        verbose_name = 'Платеж'
        verbose_name_plural = 'Платежи'
        ordering = ['-created_at']
        indexes = [
            models.Index(fields=['business_type', 'created_at']),
            models.Index(fields=['client']),
        ]
    
    def __str__(self):
        return f"{self.client.full_name} - {self.amount} руб. ({self.get_method_display()})"

```

```python
"""
Модели аренды
"""
from django.db import models
from django.core.validators import MinValueValidator
from django.utils import timezone
from clients.models import Client


class Booking(models.Model):
    """
    Модель бронирования (аренда дома)
    """
    class BookingStatus(models.TextChoices):
        BOOKED = 'BOOKED', 'Забронировано'
        PAID = 'PAID', 'Оплачено'
        CANCELED = 'CANCELED', 'Отменено'
        COMPLETED = 'COMPLETED', 'Завершено'
    
    client = models.ForeignKey(
        Client,
        on_delete=models.CASCADE,
        related_name='bookings',
        verbose_name='Клиент'
    )
    
    date_from = models.DateField(
        verbose_name='Дата заезда'
    )
    
    date_to = models.DateField(
        verbose_name='Дата выезда'
    )
    
    price = models.DecimalField(
        max_digits=10,
        decimal_places=2,
        validators=[MinValueValidator(0)],
        verbose_name='Цена'
    )
    
    status = models.CharField(
        max_length=10,
        choices=BookingStatus.choices,
        default=BookingStatus.BOOKED,
        verbose_name='Статус'
    )
    
    guests_count = models.PositiveIntegerField(
        default=1,
        verbose_name='Количество гостей'
    )
    
    notes = models.TextField(
        blank=True,
        null=True,
        verbose_name='Заметки'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        verbose_name='Дата создания'
    )
    
    updated_at = models.DateTimeField(
        auto_now=True,
        verbose_name='Дата обновления'
    )
    
    created_by = models.ForeignKey(
        'accounts.User',
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        verbose_name='Создал'
    )
    
    class Meta:
        verbose_name = 'Бронирование'
        verbose_name_plural = 'Бронирования'
        ordering = ['-date_from', '-created_at']
        indexes = [
            models.Index(fields=['date_from', 'date_to']),
            models.Index(fields=['status']),
        ]
    
    def __str__(self):
        return f"{self.client.full_name} - {self.date_from} / {self.date_to}"
    
    def get_nights_count(self):
        """Получить количество ночей"""
        return (self.date_to - self.date_from).days
    
    def is_active(self):
        """Проверка, является ли бронирование активным"""
        today = timezone.now().date()
        return (
            self.status in [self.BookingStatus.BOOKED, self.BookingStatus.PAID] and
            self.date_to >= today
        )
    
    def clean(self):
        """Валидация дат"""
        from django.core.exceptions import ValidationError
        if self.date_from and self.date_to:
            if self.date_to <= self.date_from:
                raise ValidationError('Дата выезда должна быть позже даты заезда')

```

```python
"""
Модели обучения
"""
from django.db import models
from django.core.validators import MinValueValidator
from clients.models import Client


class Student(models.Model):
    """
    Модель ученика (привязана к клиенту)
    """
    client = models.OneToOneField(
        Client,
        on_delete=models.CASCADE,
        related_name='student',
        verbose_name='Клиент'
    )
    
    balance_lessons = models.PositiveIntegerField(
        default=0,
        verbose_name='Баланс уроков'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        verbose_name='Дата создания'
    )
    
    updated_at = models.DateTimeField(
        auto_now=True,
        verbose_name='Дата обновления'
    )
    
    class Meta:
        verbose_name = 'Ученик'
        verbose_name_plural = 'Ученики'
        ordering = ['-created_at']
    
    def __str__(self):
        return f"{self.client.full_name} (уроков: {self.balance_lessons})"
    
    def add_lessons(self, count):
        """Добавить уроки к балансу"""
        self.balance_lessons += count
        self.save()
    
    def use_lesson(self):
        """Использовать один урок"""
        if self.balance_lessons > 0:
            self.balance_lessons -= 1
            self.save()
            return True
        return False


class Lesson(models.Model):
    """
    Модель урока
    """
    student = models.ForeignKey(
        Student,
        on_delete=models.CASCADE,
        related_name='lessons',
        verbose_name='Ученик'
    )
    
    date = models.DateTimeField(
        verbose_name='Дата и время урока'
    )
    
    price = models.DecimalField(
        max_digits=10,
        decimal_places=2,
        validators=[MinValueValidator(0)],
        verbose_name='Цена'
    )
    
    is_paid = models.BooleanField(
        default=False,
        verbose_name='Оплачено'
    )
    
    topic = models.CharField(
        max_length=200,
        blank=True,
        null=True,
        verbose_name='Тема урока'
    )
    
    notes = models.TextField(
        blank=True,
        null=True,
        verbose_name='Заметки'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        verbose_name='Дата создания'
    )
    
    updated_at = models.DateTimeField(
        auto_now=True,
        verbose_name='Дата обновления'
    )
    
    created_by = models.ForeignKey(
        'accounts.User',
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        verbose_name='Создал'
    )
    
    class Meta:
        verbose_name = 'Урок'
        verbose_name_plural = 'Уроки'
        ordering = ['-date']
        indexes = [
            models.Index(fields=['date']),
            models.Index(fields=['is_paid']),
        ]
    
    def __str__(self):
        return f"{self.student.client.full_name} - {self.date.strftime('%d.%m.%Y %H:%M')}"

```


Настраиваю settings.py и добавляю декораторы для контроля доступа:


```python
"""
Django settings for crm_project project.

Generated by 'django-admin startproject' using Django 4.2.7.

For more information on this file, see
https://docs.djangoproject.com/en/4.2/topics/settings/

For the full list of settings and their values, see
https://docs.djangoproject.com/en/4.2/ref/settings/
"""

from pathlib import Path

# Build paths inside the project like this: BASE_DIR / 'subdir'.
BASE_DIR = Path(__file__).resolve().parent.parent


# Quick-start development settings - unsuitable for production
# See https://docs.djangoproject.com/en/4.2/howto/deployment/checklist/

# SECURITY WARNING: keep the secret key used in production secret!
SECRET_KEY = 'django-insecure-&t@8p5h!=2o&5qeixgv%i1sx#e)nuuz(gqj&c+42#-ueoo4sz!'

# SECURITY WARNING: don't run with debug turned on in production!
DEBUG = True

ALLOWED_HOSTS = []


# Application definition

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    # Локальные приложения
    'accounts',
    'clients',
    'payments',
    'rent',
    'lessons',
    'reports',
]

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]

ROOT_URLCONF = 'crm_project.urls'

TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]

WSGI_APPLICATION = 'crm_project.wsgi.application'


# Database
# https://docs.djangoproject.com/en/4.2/ref/settings/#databases

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}


# Password validation
# https://docs.djangoproject.com/en/4.2/ref/settings/#auth-password-validators

AUTH_PASSWORD_VALIDATORS = [
    {
        'NAME': 'django.contrib.auth.password_validation.UserAttributeSimilarityValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.MinimumLengthValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.CommonPasswordValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.NumericPasswordValidator',
    },
]


# Internationalization
# https://docs.djangoproject.com/en/4.2/topics/i18n/

LANGUAGE_CODE = 'en-us'

TIME_ZONE = 'UTC'

USE_I18N = True

USE_TZ = True


# Static files (CSS, JavaScript, Images)
# https://docs.djangoproject.com/en/4.2/howto/static-files/

STATIC_URL = 'static/'

# Default primary key field type
# https://docs.djangoproject.com/en/4.2/ref/settings/#default-auto-field

DEFAULT_AUTO_FIELD = 'django.db.models.BigAutoField'

```

```python
"""
Django settings for crm_project project.

Generated by 'django-admin startproject' using Django 4.2.7.

For more information on this file, see
https://docs.djangoproject.com/en/4.2/topics/settings/

For the full list of settings and their values, see
https://docs.djangoproject.com/en/4.2/ref/settings/
"""

from pathlib import Path

# Build paths inside the project like this: BASE_DIR / 'subdir'.
BASE_DIR = Path(__file__).resolve().parent.parent


# Quick-start development settings - unsuitable for production
# See https://docs.djangoproject.com/en/4.2/howto/deployment/checklist/

# SECURITY WARNING: keep the secret key used in production secret!
SECRET_KEY = 'django-insecure-&t@8p5h!=2o&5qeixgv%i1sx#e)nuuz(gqj&c+42#-ueoo4sz!'

# SECURITY WARNING: don't run with debug turned on in production!
DEBUG = True

ALLOWED_HOSTS = []


# Application definition

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    # Локальные приложения
    'accounts',
    'clients',
    'payments',
    'rent',
    'lessons',
    'reports',
]

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]

ROOT_URLCONF = 'crm_project.urls'

TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]

WSGI_APPLICATION = 'crm_project.wsgi.application'


# Database
# https://docs.djangoproject.com/en/4.2/ref/settings/#databases

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}


# Password validation
# https://docs.djangoproject.com/en/4.2/ref/settings/#auth-password-validators

AUTH_PASSWORD_VALIDATORS = [
    {
        'NAME': 'django.contrib.auth.password_validation.UserAttributeSimilarityValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.MinimumLengthValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.CommonPasswordValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.NumericPasswordValidator',
    },
]


# Internationalization
# https://docs.djangoproject.com/en/4.2/topics/i18n/

LANGUAGE_CODE = 'en-us'

TIME_ZONE = 'UTC'

USE_I18N = True

USE_TZ = True


# Static files (CSS, JavaScript, Images)
# https://docs.djangoproject.com/en/4.2/howto/static-files/

STATIC_URL = 'static/'

# Default primary key field type
# https://docs.djangoproject.com/en/4.2/ref/settings/#default-auto-field

DEFAULT_AUTO_FIELD = 'django.db.models.BigAutoField'

# Кастомная модель пользователя
AUTH_USER_MODEL = 'accounts.User'

# Язык и время
LANGUAGE_CODE = 'ru-ru'
TIME_ZONE = 'Europe/Moscow'

# Статические файлы
STATIC_URL = 'static/'
STATIC_ROOT = BASE_DIR / 'staticfiles'

# Медиа файлы
MEDIA_URL = 'media/'
MEDIA_ROOT = BASE_DIR / 'media'

# URL для логина/логаута
LOGIN_URL = 'accounts:login'
LOGIN_REDIRECT_URL = 'dashboard'
LOGOUT_REDIRECT_URL = 'accounts:login'

```

```python
"""
Декораторы для контроля доступа
"""
from functools import wraps
from django.shortcuts import redirect
from django.contrib import messages
from django.core.exceptions import PermissionDenied


def role_required(*allowed_roles):
    """
    Декоратор для проверки роли пользователя
    
    Использование:
    @role_required('ADMIN', 'MANAGER')
    def my_view(request):
        ...
    """
    def decorator(view_func):
        @wraps(view_func)
        def wrapper(request, *args, **kwargs):
            if not request.user.is_authenticated:
                messages.error(request, 'Необходима авторизация')
                return redirect('accounts:login')
            
            if request.user.role not in allowed_roles:
                messages.error(request, 'У вас нет доступа к этой странице')
                raise PermissionDenied
            
            return view_func(request, *args, **kwargs)
        return wrapper
    return decorator


def rent_access_required(view_func):
    """
    Декоратор для проверки доступа к модулю аренды
    """
    @wraps(view_func)
    def wrapper(request, *args, **kwargs):
        if not request.user.is_authenticated:
            messages.error(request, 'Необходима авторизация')
            return redirect('accounts:login')
        
        if not request.user.has_rent_access():
            messages.error(request, 'У вас нет доступа к модулю аренды')
            raise PermissionDenied
        
        return view_func(request, *args, **kwargs)
    return wrapper


def lessons_access_required(view_func):
    """
    Декоратор для проверки доступа к модулю обучения
    """
    @wraps(view_func)
    def wrapper(request, *args, **kwargs):
        if not request.user.is_authenticated:
            messages.error(request, 'Необходима авторизация')
            return redirect('accounts:login')
        
        if not request.user.has_lessons_access():
            messages.error(request, 'У вас нет доступа к модулю обучения')
            raise PermissionDenied
        
        return view_func(request, *args, **kwargs)
    return wrapper

```

```python
"""
Mixins для контроля доступа в Class-Based Views
"""
from django.core.exceptions import PermissionDenied
from django.contrib import messages


class RoleRequiredMixin:
    """
    Mixin для проверки роли пользователя
    
    Использование:
    class MyView(RoleRequiredMixin, ListView):
        allowed_roles = ['ADMIN', 'MANAGER']
    """
    allowed_roles = []
    
    def dispatch(self, request, *args, **kwargs):
        if not request.user.is_authenticated:
            messages.error(request, 'Необходима авторизация')
            from django.shortcuts import redirect
            from django.urls import reverse
            return redirect('accounts:login')
        
        if self.allowed_roles and request.user.role not in self.allowed_roles:
            messages.error(request, 'У вас нет доступа к этой странице')
            raise PermissionDenied
        
        return super().dispatch(request, *args, **kwargs)


class RentAccessMixin:
    """
    Mixin для проверки доступа к модулю аренды
    """
    def dispatch(self, request, *args, **kwargs):
        if not request.user.is_authenticated:
            messages.error(request, 'Необходима авторизация')
            from django.shortcuts import redirect
            from django.urls import reverse
            return redirect('accounts:login')
        
        if not request.user.has_rent_access():
            messages.error(request, 'У вас нет доступа к модулю аренды')
            raise PermissionDenied
        
        return super().dispatch(request, *args, **kwargs)


class LessonsAccessMixin:
    """
    Mixin для проверки доступа к модулю обучения
    """
    def dispatch(self, request, *args, **kwargs):
        if not request.user.is_authenticated:
            messages.error(request, 'Необходима авторизация')
            from django.shortcuts import redirect
            from django.urls import reverse
            return redirect('accounts:login')
        
        if not request.user.has_lessons_access():
            messages.error(request, 'У вас нет доступа к модулю обучения')
            raise PermissionDenied
        
        return super().dispatch(request, *args, **kwargs)

```


Создаю views для авторизации и главной страницы:


```python
"""
Views для авторизации и управления пользователями
"""
from django.shortcuts import render, redirect
from django.contrib.auth import login, authenticate
from django.contrib.auth.views import LoginView, LogoutView
from django.contrib import messages
from django.views.generic import TemplateView
from django.urls import reverse_lazy
from .forms import LoginForm


class CustomLoginView(LoginView):
    """
    Кастомная страница входа
    """
    template_name = 'accounts/login.html'
    form_class = LoginForm
    redirect_authenticated_user = True
    
    def get_success_url(self):
        return reverse_lazy('dashboard')


class CustomLogoutView(LogoutView):
    """
    Кастомный выход
    """
    next_page = reverse_lazy('accounts:login')


class DashboardView(TemplateView):
    """
    Главная страница (дашборд)
    """
    template_name = 'dashboard.html'
    
    def dispatch(self, request, *args, **kwargs):
        if not request.user.is_authenticated:
            return redirect('accounts:login')
        return super().dispatch(request, *args, **kwargs)
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['user'] = self.request.user
        
        # Статистика для дашборда
        from clients.models import Client
        from payments.models import Payment
        from rent.models import Booking
        from lessons.models import Lesson, Student
        from django.utils import timezone
        from django.db.models import Sum, Count
        from datetime import timedelta
        
        today = timezone.now().date()
        month_start = today.replace(day=1)
        
        # Общая статистика
        context['total_clients'] = Client.objects.count()
        context['total_clients_rent'] = Client.objects.filter(business_type='RENT').count()
        context['total_clients_lessons'] = Client.objects.filter(business_type='LESSONS').count()
        
        # Платежи за сегодня
        context['payments_today'] = Payment.objects.filter(
            created_at__date=today
        ).aggregate(total=Sum('amount'))['total'] or 0
        
        # Платежи за месяц
        context['payments_month'] = Payment.objects.filter(
            created_at__date__gte=month_start
        ).aggregate(total=Sum('amount'))['total'] or 0
        
        # Активные бронирования
        context['active_bookings'] = Booking.objects.filter(
            status__in=['BOOKED', 'PAID'],
            date_to__gte=today
        ).count()
        
        # Ученики
        context['total_students'] = Student.objects.count()
        
        # Ближайшие уроки
        context['upcoming_lessons'] = Lesson.objects.filter(
            date__gte=timezone.now()
        ).order_by('date')[:5]
        
        return context

```

```python
"""
Формы для авторизации
"""
from django import forms
from django.contrib.auth.forms import AuthenticationForm


class LoginForm(AuthenticationForm):
    """
    Форма входа
    """
    username = forms.CharField(
        label='Логин',
        widget=forms.TextInput(attrs={
            'class': 'form-control',
            'placeholder': 'Введите логин'
        })
    )
    
    password = forms.CharField(
        label='Пароль',
        widget=forms.PasswordInput(attrs={
            'class': 'form-control',
            'placeholder': 'Введите пароль'
        })
    )

```


Создаю URL-конфигурацию и базовые шаблоны:


```python
"""
URLs для приложения accounts
"""
from django.urls import path
from . import views

app_name = 'accounts'

urlpatterns = [
    path('login/', views.CustomLoginView.as_view(), name='login'),
    path('logout/', views.CustomLogoutView.as_view(), name='logout'),
]

```

```python
"""
URL configuration for crm_project project.

The `urlpatterns` list routes URLs to views. For more information please see:
    https://docs.djangoproject.com/en/4.2/topics/http/urls/
Examples:
Function views
    1. Add an import:  from my_app import views
    2. Add a URL to urlpatterns:  path('', views.home, name='home')
Class-based views
    1. Add an import:  from other_app.views import Home
    2. Add a URL to urlpatterns:  path('', Home.as_view(), name='home')
Including another URLconf
    1. Import the include() function: from django.urls import include, path
    2. Add a URL to urlpatterns:  path('blog/', include('blog.urls'))
"""
from django.contrib import admin
from django.urls import path, include
from accounts.views import DashboardView

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', DashboardView.as_view(), name='dashboard'),
    path('accounts/', include('accounts.urls')),
    path('clients/', include('clients.urls')),
    path('payments/', include('payments.urls')),
    path('rent/', include('rent.urls')),
    path('lessons/', include('lessons.urls')),
    path('reports/', include('reports.urls')),
]

```

```python
"""
Django settings for crm_project project.

Generated by 'django-admin startproject' using Django 4.2.7.

For more information on this file, see
https://docs.djangoproject.com/en/4.2/topics/settings/

For the full list of settings and their values, see
https://docs.djangoproject.com/en/4.2/ref/settings/
"""

from pathlib import Path

# Build paths inside the project like this: BASE_DIR / 'subdir'.
BASE_DIR = Path(__file__).resolve().parent.parent


# Quick-start development settings - unsuitable for production
# See https://docs.djangoproject.com/en/4.2/howto/deployment/checklist/

# SECURITY WARNING: keep the secret key used in production secret!
SECRET_KEY = 'django-insecure-&t@8p5h!=2o&5qeixgv%i1sx#e)nuuz(gqj&c+42#-ueoo4sz!'

# SECURITY WARNING: don't run with debug turned on in production!
DEBUG = True

ALLOWED_HOSTS = []


# Application definition

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    # Локальные приложения
    'accounts',
    'clients',
    'payments',
    'rent',
    'lessons',
    'reports',
]

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]

ROOT_URLCONF = 'crm_project.urls'

TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [BASE_DIR / 'templates'],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]

WSGI_APPLICATION = 'crm_project.wsgi.application'


# Database
# https://docs.djangoproject.com/en/4.2/ref/settings/#databases

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}


# Password validation
# https://docs.djangoproject.com/en/4.2/ref/settings/#auth-password-validators

AUTH_PASSWORD_VALIDATORS = [
    {
        'NAME': 'django.contrib.auth.password_validation.UserAttributeSimilarityValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.MinimumLengthValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.CommonPasswordValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.NumericPasswordValidator',
    },
]


# Internationalization
# https://docs.djangoproject.com/en/4.2/topics/i18n/

LANGUAGE_CODE = 'en-us'

TIME_ZONE = 'UTC'

USE_I18N = True

USE_TZ = True


# Static files (CSS, JavaScript, Images)
# https://docs.djangoproject.com/en/4.2/howto/static-files/

STATIC_URL = 'static/'

# Default primary key field type
# https://docs.djangoproject.com/en/4.2/ref/settings/#default-auto-field

DEFAULT_AUTO_FIELD = 'django.db.models.BigAutoField'

# Кастомная модель пользователя
AUTH_USER_MODEL = 'accounts.User'

# Язык и время
LANGUAGE_CODE = 'ru-ru'
TIME_ZONE = 'Europe/Moscow'

# Статические файлы
STATIC_URL = 'static/'
STATIC_ROOT = BASE_DIR / 'staticfiles'

# Медиа файлы
MEDIA_URL = 'media/'
MEDIA_ROOT = BASE_DIR / 'media'

# URL для логина/логаута
LOGIN_URL = 'accounts:login'
LOGIN_REDIRECT_URL = 'dashboard'
LOGOUT_REDIRECT_URL = 'accounts:login'

```


Создаю базовые шаблоны с Bootstrap 5:


```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{% block title %}CRM Система{% endblock %}</title>
    
    <!-- Bootstrap 5 CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
    <!-- Bootstrap Icons -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.1/font/bootstrap-icons.css">
    
    <style>
        .sidebar {
            min-height: 100vh;
            background: linear-gradient(180deg, #4f46e5 0%, #7c3aed 100%);
        }
        .sidebar .nav-link {
            color: rgba(255, 255, 255, 0.8);
            padding: 0.75rem 1rem;
            margin: 0.25rem 0;
            border-radius: 0.5rem;
        }
        .sidebar .nav-link:hover,
        .sidebar .nav-link.active {
            color: white;
            background-color: rgba(255, 255, 255, 0.1);
        }
        .main-content {
            background-color: #f8f9fa;
            min-height: 100vh;
        }
        .card {
            border: none;
            box-shadow: 0 0.125rem 0.25rem rgba(0, 0, 0, 0.075);
            margin-bottom: 1.5rem;
        }
        .stat-card {
            border-left: 4px solid #4f46e5;
        }
        .stat-card.rent {
            border-left-color: #10b981;
        }
        .stat-card.lessons {
            border-left-color: #f59e0b;
        }
    </style>
    
    {% block extra_css %}{% endblock %}
</head>
<body>
    <div class="container-fluid">
        <div class="row">
            <!-- Sidebar -->
            <nav class="col-md-3 col-lg-2 sidebar px-0">
                <div class="p-3">
                    <h4 class="text-white mb-4">
                        <i class="bi bi-briefcase"></i> CRM Система
                    </h4>
                    
                    <ul class="nav flex-column">
                        <li class="nav-item">
                            <a class="nav-link {% if request.resolver_match.url_name == 'dashboard' %}active{% endif %}" href="{% url 'dashboard' %}">
                                <i class="bi bi-speedometer2"></i> Главная
                            </a>
                        </li>
                        
                        {% if user.has_rent_access %}
                        <li class="nav-item">
                            <a class="nav-link {% if 'rent' in request.path %}active{% endif %}" href="{% url 'rent:booking_list' %}">
                                <i class="bi bi-house-door"></i> Аренда
                            </a>
                        </li>
                        {% endif %}
                        
                        {% if user.has_lessons_access %}
                        <li class="nav-item">
                            <a class="nav-link {% if 'lessons' in request.path %}active{% endif %}" href="{% url 'lessons:lesson_list' %}">
                                <i class="bi bi-book"></i> Обучение
                            </a>
                        </li>
                        {% endif %}
                        
                        <li class="nav-item">
                            <a class="nav-link {% if 'clients' in request.path %}active{% endif %}" href="{% url 'clients:client_list' %}">
                                <i class="bi bi-people"></i> Клиенты
                            </a>
                        </li>
                        
                        <li class="nav-item">
                            <a class="nav-link {% if 'payments' in request.path %}active{% endif %}" href="{% url 'payments:payment_list' %}">
                                <i class="bi bi-cash-coin"></i> Платежи
                            </a>
                        </li>
                        
                        <li class="nav-item">
                            <a class="nav-link {% if 'reports' in request.path %}active{% endif %}" href="{% url 'reports:dashboard' %}">
                                <i class="bi bi-graph-up"></i> Отчёты
                            </a>
                        </li>
                        
                        {% if user.is_admin %}
                        <li class="nav-item">
                            <a class="nav-link" href="{% url 'admin:index' %}" target="_blank">
                                <i class="bi bi-gear"></i> Админ-панель
                            </a>
                        </li>
                        {% endif %}
                    </ul>
                </div>
                
                <div class="px-3 pb-3 mt-auto">
                    <div class="text-white-50 small mb-2">
                        <i class="bi bi-person-circle"></i> {{ user.get_full_name|default:user.username }}
                    </div>
                    <div class="text-white-50 small mb-3">
                        <span class="badge bg-light text-dark">{{ user.get_role_display }}</span>
                    </div>
                    <a href="{% url 'accounts:logout' %}" class="btn btn-outline-light btn-sm w-100">
                        <i class="bi bi-box-arrow-right"></i> Выход
                    </a>
                </div>
            </nav>
            
            <!-- Main content -->
            <main class="col-md-9 col-lg-10 ms-sm-auto main-content">
                <div class="container-fluid py-4">
                    {% if messages %}
                        {% for message in messages %}
                            <div class="alert alert-{{ message.tags }} alert-dismissible fade show" role="alert">
                                {{ message }}
                                <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
                            </div>
                        {% endfor %}
                    {% endif %}
                    
                    {% block content %}{% endblock %}
                </div>
            </main>
        </div>
    </div>
    
    <!-- Bootstrap 5 JS -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
    {% block extra_js %}{% endblock %}
</body>
</html>

```

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Вход в систему</title>
    
    <!-- Bootstrap 5 CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
    <!-- Bootstrap Icons -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.1/font/bootstrap-icons.css">
    
    <style>
        body {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        .login-card {
            max-width: 400px;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="row justify-content-center">
            <div class="col-md-6">
                <div class="card login-card">
                    <div class="card-body p-5">
                        <div class="text-center mb-4">
                            <i class="bi bi-briefcase" style="font-size: 3rem; color: #667eea;"></i>
                            <h2 class="mt-3">CRM Система</h2>
                            <p class="text-muted">Войдите в систему</p>
                        </div>
                        
                        {% if form.errors %}
                            <div class="alert alert-danger">
                                <strong>Ошибка!</strong> Неверный логин или пароль.
                            </div>
                        {% endif %}
                        
                        <form method="post">
                            {% csrf_token %}
                            
                            <div class="mb-3">
                                <label for="{{ form.username.id_for_label }}" class="form-label">
                                    {{ form.username.label }}
                                </label>
                                {{ form.username }}
                                {% if form.username.errors %}
                                    <div class="text-danger small">{{ form.username.errors }}</div>
                                {% endif %}
                            </div>
                            
                            <div class="mb-3">
                                <label for="{{ form.password.id_for_label }}" class="form-label">
                                    {{ form.password.label }}
                                </label>
                                {{ form.password }}
                                {% if form.password.errors %}
                                    <div class="text-danger small">{{ form.password.errors }}</div>
                                {% endif %}
                            </div>
                            
                            <button type="submit" class="btn btn-primary w-100 mb-3">
                                <i class="bi bi-box-arrow-in-right"></i> Войти
                            </button>
                        </form>
                        
                        <div class="text-center text-muted small">
                            <p>Система управления бизнесом</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
    
    <!-- Bootstrap 5 JS -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>

```

```html
{% extends 'base.html' %}

{% block title %}Главная - CRM Система{% endblock %}

{% block content %}
<div class="d-flex justify-content-between align-items-center mb-4">
    <h1><i class="bi bi-speedometer2"></i> Главная</h1>
    <div>
        <span class="badge bg-primary">{{ user.get_role_display }}</span>
    </div>
</div>

<!-- Статистика -->
<div class="row mb-4">
    <div class="col-md-3">
        <div class="card stat-card">
            <div class="card-body">
                <h5 class="card-title text-muted">Всего клиентов</h5>
                <h2 class="mb-0">{{ total_clients }}</h2>
                <small class="text-muted">
                    Аренда: {{ total_clients_rent }} | Обучение: {{ total_clients_lessons }}
                </small>
            </div>
        </div>
    </div>
    
    <div class="col-md-3">
        <div class="card stat-card rent">
            <div class="card-body">
                <h5 class="card-title text-muted">Платежи сегодня</h5>
                <h2 class="mb-0">{{ payments_today|floatformat:0 }} ₽</h2>
            </div>
        </div>
    </div>
    
    <div class="col-md-3">
        <div class="card stat-card lessons">
            <div class="card-body">
                <h5 class="card-title text-muted">Платежи за месяц</h5>
                <h2 class="mb-0">{{ payments_month|floatformat:0 }} ₽</h2>
            </div>
        </div>
    </div>
    
    <div class="col-md-3">
        <div class="card stat-card">
            <div class="card-body">
                <h5 class="card-title text-muted">Активные бронирования</h5>
                <h2 class="mb-0">{{ active_bookings }}</h2>
            </div>
        </div>
    </div>
</div>

<div class="row">
    <!-- Ближайшие уроки -->
    {% if user.has_lessons_access %}
    <div class="col-md-6">
        <div class="card">
            <div class="card-header">
                <h5 class="mb-0"><i class="bi bi-book"></i> Ближайшие уроки</h5>
            </div>
            <div class="card-body">
                {% if upcoming_lessons %}
                    <div class="list-group list-group-flush">
                        {% for lesson in upcoming_lessons %}
                        <div class="list-group-item">
                            <div class="d-flex justify-content-between">
                                <div>
                                    <strong>{{ lesson.student.client.full_name }}</strong><br>
                                    <small class="text-muted">{{ lesson.date|date:"d.m.Y H:i" }}</small>
                                </div>
                                <div class="text-end">
                                    <span class="badge {% if lesson.is_paid %}bg-success{% else %}bg-warning{% endif %}">
                                        {% if lesson.is_paid %}Оплачено{% else %}Не оплачено{% endif %}
                                    </span>
                                </div>
                            </div>
                        </div>
                        {% endfor %}
                    </div>
                {% else %}
                    <p class="text-muted">Нет предстоящих уроков</p>
                {% endif %}
            </div>
        </div>
    </div>
    {% endif %}
    
    <!-- Быстрые действия -->
    <div class="col-md-6">
        <div class="card">
            <div class="card-header">
                <h5 class="mb-0"><i class="bi bi-lightning"></i> Быстрые действия</h5>
            </div>
            <div class="card-body">
                <div class="d-grid gap-2">
                    {% if user.has_rent_access %}
                    <a href="{% url 'rent:booking_create' %}" class="btn btn-outline-primary">
                        <i class="bi bi-plus-circle"></i> Новое бронирование
                    </a>
                    {% endif %}
                    
                    {% if user.has_lessons_access %}
                    <a href="{% url 'lessons:lesson_create' %}" class="btn btn-outline-primary">
                        <i class="bi bi-plus-circle"></i> Новый урок
                    </a>
                    {% endif %}
                    
                    <a href="{% url 'clients:client_create' %}" class="btn btn-outline-primary">
                        <i class="bi bi-person-plus"></i> Новый клиент
                    </a>
                    
                    <a href="{% url 'payments:payment_create' %}" class="btn btn-outline-primary">
                        <i class="bi bi-cash-coin"></i> Новый платёж
                    </a>
                </div>
            </div>
        </div>
    </div>
</div>
{% endblock %}

```


Создаю views и templates для модулей. Начинаю с клиентов:


```python
"""
Views для управления клиентами
"""
from django.views.generic import ListView, CreateView, UpdateView, DeleteView, DetailView
from django.urls import reverse_lazy
from django.contrib import messages
from django.db.models import Q
from .models import Client
from .forms import ClientForm
from accounts.mixins import RoleRequiredMixin


class ClientListView(RoleRequiredMixin, ListView):
    """
    Список клиентов
    """
    model = Client
    template_name = 'clients/client_list.html'
    context_object_name = 'clients'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Client.objects.all()
        search = self.request.GET.get('search')
        business_type = self.request.GET.get('business_type')
        
        if search:
            queryset = queryset.filter(
                Q(full_name__icontains=search) |
                Q(phone__icontains=search) |
                Q(email__icontains=search)
            )
        
        if business_type:
            queryset = queryset.filter(business_type=business_type)
        
        return queryset.order_by('-created_at')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        context['business_type'] = self.request.GET.get('business_type', '')
        return context


class ClientDetailView(RoleRequiredMixin, DetailView):
    """
    Детальная информация о клиенте
    """
    model = Client
    template_name = 'clients/client_detail.html'
    context_object_name = 'client'


class ClientCreateView(RoleRequiredMixin, CreateView):
    """
    Создание клиента
    """
    model = Client
    form_class = ClientForm
    template_name = 'clients/client_form.html'
    success_url = reverse_lazy('clients:client_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Клиент успешно создан')
        return super().form_valid(form)


class ClientUpdateView(RoleRequiredMixin, UpdateView):
    """
    Редактирование клиента
    """
    model = Client
    form_class = ClientForm
    template_name = 'clients/client_form.html'
    success_url = reverse_lazy('clients:client_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Клиент успешно обновлён')
        return super().form_valid(form)


class ClientDeleteView(RoleRequiredMixin, DeleteView):
    """
    Удаление клиента
    """
    model = Client
    template_name = 'clients/client_confirm_delete.html'
    success_url = reverse_lazy('clients:client_list')
    
    def delete(self, request, *args, **kwargs):
        messages.success(self.request, 'Клиент успешно удалён')
        return super().delete(request, *args, **kwargs)

```

```python
"""
Формы для клиентов
"""
from django import forms
from .models import Client, BusinessType


class ClientForm(forms.ModelForm):
    """
    Форма для создания/редактирования клиента
    """
    class Meta:
        model = Client
        fields = ['full_name', 'phone', 'email', 'business_type', 'notes']
        widgets = {
            'full_name': forms.TextInput(attrs={
                'class': 'form-control',
                'placeholder': 'Введите ФИО'
            }),
            'phone': forms.TextInput(attrs={
                'class': 'form-control',
                'placeholder': '+7 (999) 123-45-67'
            }),
            'email': forms.EmailInput(attrs={
                'class': 'form-control',
                'placeholder': 'email@example.com'
            }),
            'business_type': forms.Select(attrs={
                'class': 'form-select'
            }),
            'notes': forms.Textarea(attrs={
                'class': 'form-control',
                'rows': 3,
                'placeholder': 'Дополнительная информация'
            }),
        }
        labels = {
            'full_name': 'ФИО',
            'phone': 'Телефон',
            'email': 'Email',
            'business_type': 'Тип бизнеса',
            'notes': 'Заметки',
        }

```

```python
"""
URLs для приложения clients
"""
from django.urls import path
from . import views

app_name = 'clients'

urlpatterns = [
    path('', views.ClientListView.as_view(), name='client_list'),
    path('create/', views.ClientCreateView.as_view(), name='client_create'),
    path('<int:pk>/', views.ClientDetailView.as_view(), name='client_detail'),
    path('<int:pk>/edit/', views.ClientUpdateView.as_view(), name='client_update'),
    path('<int:pk>/delete/', views.ClientDeleteView.as_view(), name='client_delete'),
]

```


Создаю templates для клиентов и остальные модули. Продолжаю с платежами, арендой и обучением:


```html
{% extends 'base.html' %}

{% block title %}Клиенты - CRM Система{% endblock %}

{% block content %}
<div class="d-flex justify-content-between align-items-center mb-4">
    <h1><i class="bi bi-people"></i> Клиенты</h1>
    <a href="{% url 'clients:client_create' %}" class="btn btn-primary">
        <i class="bi bi-plus-circle"></i> Новый клиент
    </a>
</div>

<!-- Фильтры -->
<div class="card mb-4">
    <div class="card-body">
        <form method="get" class="row g-3">
            <div class="col-md-4">
                <input type="text" name="search" class="form-control" placeholder="Поиск по имени, телефону, email..." value="{{ search }}">
            </div>
            <div class="col-md-3">
                <select name="business_type" class="form-select">
                    <option value="">Все типы бизнеса</option>
                    <option value="RENT" {% if business_type == 'RENT' %}selected{% endif %}>Аренда</option>
                    <option value="LESSONS" {% if business_type == 'LESSONS' %}selected{% endif %}>Обучение</option>
                </select>
            </div>
            <div class="col-md-2">
                <button type="submit" class="btn btn-outline-primary w-100">
                    <i class="bi bi-search"></i> Поиск
                </button>
            </div>
            <div class="col-md-2">
                <a href="{% url 'clients:client_list' %}" class="btn btn-outline-secondary w-100">
                    <i class="bi bi-x-circle"></i> Сброс
                </a>
            </div>
        </form>
    </div>
</div>

<!-- Список клиентов -->
<div class="card">
    <div class="card-body">
        {% if clients %}
            <div class="table-responsive">
                <table class="table table-hover">
                    <thead>
                        <tr>
                            <th>ФИО</th>
                            <th>Телефон</th>
                            <th>Email</th>
                            <th>Тип бизнеса</th>
                            <th>Дата создания</th>
                            <th>Действия</th>
                        </tr>
                    </thead>
                    <tbody>
                        {% for client in clients %}
                        <tr>
                            <td><strong>{{ client.full_name }}</strong></td>
                            <td>{{ client.phone }}</td>
                            <td>{{ client.email|default:"—" }}</td>
                            <td>
                                <span class="badge {% if client.business_type == 'RENT' %}bg-success{% else %}bg-warning{% endif %}">
                                    {{ client.get_business_type_display }}
                                </span>
                            </td>
                            <td>{{ client.created_at|date:"d.m.Y" }}</td>
                            <td>
                                <a href="{% url 'clients:client_detail' client.pk %}" class="btn btn-sm btn-outline-primary">
                                    <i class="bi bi-eye"></i>
                                </a>
                                <a href="{% url 'clients:client_update' client.pk %}" class="btn btn-sm btn-outline-secondary">
                                    <i class="bi bi-pencil"></i>
                                </a>
                                <a href="{% url 'clients:client_delete' client.pk %}" class="btn btn-sm btn-outline-danger">
                                    <i class="bi bi-trash"></i>
                                </a>
                            </td>
                        </tr>
                        {% endfor %}
                    </tbody>
                </table>
            </div>
            
            <!-- Пагинация -->
            {% if is_paginated %}
            <nav aria-label="Page navigation">
                <ul class="pagination justify-content-center">
                    {% if page_obj.has_previous %}
                    <li class="page-item">
                        <a class="page-link" href="?page={{ page_obj.previous_page_number }}">Предыдущая</a>
                    </li>
                    {% endif %}
                    
                    <li class="page-item active">
                        <span class="page-link">Страница {{ page_obj.number }} из {{ page_obj.paginator.num_pages }}</span>
                    </li>
                    
                    {% if page_obj.has_next %}
                    <li class="page-item">
                        <a class="page-link" href="?page={{ page_obj.next_page_number }}">Следующая</a>
                    </li>
                    {% endif %}
                </ul>
            </nav>
            {% endif %}
        {% else %}
            <div class="text-center py-5">
                <i class="bi bi-inbox" style="font-size: 3rem; color: #ccc;"></i>
                <p class="text-muted mt-3">Клиенты не найдены</p>
            </div>
        {% endif %}
    </div>
</div>
{% endblock %}

```

```html
{% extends 'base.html' %}

{% block title %}{% if object %}Редактирование{% else %}Создание{% endif %} клиента - CRM Система{% endblock %}

{% block content %}
<div class="d-flex justify-content-between align-items-center mb-4">
    <h1>
        <i class="bi bi-{% if object %}pencil{% else %}plus-circle{% endif %}"></i>
        {% if object %}Редактирование{% else %}Создание{% endif %} клиента
    </h1>
    <a href="{% url 'clients:client_list' %}" class="btn btn-outline-secondary">
        <i class="bi bi-arrow-left"></i> Назад
    </a>
</div>

<div class="card">
    <div class="card-body">
        <form method="post">
            {% csrf_token %}
            
            <div class="row mb-3">
                <div class="col-md-6">
                    <label for="{{ form.full_name.id_for_label }}" class="form-label">
                        {{ form.full_name.label }} <span class="text-danger">*</span>
                    </label>
                    {{ form.full_name }}
                    {% if form.full_name.errors %}
                        <div class="text-danger small">{{ form.full_name.errors }}</div>
                    {% endif %}
                </div>
                
                <div class="col-md-6">
                    <label for="{{ form.phone.id_for_label }}" class="form-label">
                        {{ form.phone.label }} <span class="text-danger">*</span>
                    </label>
                    {{ form.phone }}
                    {% if form.phone.errors %}
                        <div class="text-danger small">{{ form.phone.errors }}</div>
                    {% endif %}
                </div>
            </div>
            
            <div class="row mb-3">
                <div class="col-md-6">
                    <label for="{{ form.email.id_for_label }}" class="form-label">
                        {{ form.email.label }}
                    </label>
                    {{ form.email }}
                    {% if form.email.errors %}
                        <div class="text-danger small">{{ form.email.errors }}</div>
                    {% endif %}
                </div>
                
                <div class="col-md-6">
                    <label for="{{ form.business_type.id_for_label }}" class="form-label">
                        {{ form.business_type.label }} <span class="text-danger">*</span>
                    </label>
                    {{ form.business_type }}
                    {% if form.business_type.errors %}
                        <div class="text-danger small">{{ form.business_type.errors }}</div>
                    {% endif %}
                </div>
            </div>
            
            <div class="mb-3">
                <label for="{{ form.notes.id_for_label }}" class="form-label">
                    {{ form.notes.label }}
                </label>
                    {{ form.notes }}
                {% if form.notes.errors %}
                    <div class="text-danger small">{{ form.notes.errors }}</div>
                {% endif %}
            </div>
            
            <div class="d-flex justify-content-end gap-2">
                <a href="{% url 'clients:client_list' %}" class="btn btn-secondary">Отмена</a>
                <button type="submit" class="btn btn-primary">
                    <i class="bi bi-check-circle"></i> Сохранить
                </button>
            </div>
        </form>
    </div>
</div>
{% endblock %}

```

```html
{% extends 'base.html' %}

{% block title %}{{ client.full_name }} - CRM Система{% endblock %}

{% block content %}
<div class="d-flex justify-content-between align-items-center mb-4">
    <h1><i class="bi bi-person"></i> {{ client.full_name }}</h1>
    <div>
        <a href="{% url 'clients:client_update' client.pk %}" class="btn btn-outline-primary">
            <i class="bi bi-pencil"></i> Редактировать
        </a>
        <a href="{% url 'clients:client_list' %}" class="btn btn-outline-secondary">
            <i class="bi bi-arrow-left"></i> Назад
        </a>
    </div>
</div>

<div class="row">
    <div class="col-md-8">
        <div class="card mb-4">
            <div class="card-header">
                <h5 class="mb-0">Информация о клиенте</h5>
            </div>
            <div class="card-body">
                <table class="table">
                    <tr>
                        <th width="200">ФИО:</th>
                        <td>{{ client.full_name }}</td>
                    </tr>
                    <tr>
                        <th>Телефон:</th>
                        <td>{{ client.phone }}</td>
                    </tr>
                    <tr>
                        <th>Email:</th>
                        <td>{{ client.email|default:"—" }}</td>
                    </tr>
                    <tr>
                        <th>Тип бизнеса:</th>
                        <td>
                            <span class="badge {% if client.business_type == 'RENT' %}bg-success{% else %}bg-warning{% endif %}">
                                {{ client.get_business_type_display }}
                            </span>
                        </td>
                    </tr>
                    <tr>
                        <th>Дата создания:</th>
                        <td>{{ client.created_at|date:"d.m.Y H:i" }}</td>
                    </tr>
                    {% if client.notes %}
                    <tr>
                        <th>Заметки:</th>
                        <td>{{ client.notes }}</td>
                    </tr>
                    {% endif %}
                </table>
            </div>
        </div>
    </div>
</div>
{% endblock %}

```

```html
{% extends 'base.html' %}

{% block title %}Удаление клиента - CRM Система{% endblock %}

{% block content %}
<div class="card">
    <div class="card-body">
        <h3 class="mb-4">Вы уверены, что хотите удалить клиента?</h3>
        <p><strong>{{ object.full_name }}</strong></p>
        
        <form method="post">
            {% csrf_token %}
            <div class="d-flex justify-content-end gap-2">
                <a href="{% url 'clients:client_list' %}" class="btn btn-secondary">Отмена</a>
                <button type="submit" class="btn btn-danger">
                    <i class="bi bi-trash"></i> Удалить
                </button>
            </div>
        </form>
    </div>
</div>
{% endblock %}

```


Создаю модули платежей, аренды, обучения и отчётов. Начинаю с платежей:


```python
"""
Views для управления платежами
"""
from django.views.generic import ListView, CreateView, UpdateView, DeleteView
from django.urls import reverse_lazy
from django.contrib import messages
from django.db.models import Q, Sum
from django.utils import timezone
from datetime import timedelta
from .models import Payment
from .forms import PaymentForm
from accounts.mixins import RoleRequiredMixin


class PaymentListView(RoleRequiredMixin, ListView):
    """
    Список платежей
    """
    model = Payment
    template_name = 'payments/payment_list.html'
    context_object_name = 'payments'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Payment.objects.select_related('client', 'created_by').all()
        search = self.request.GET.get('search')
        business_type = self.request.GET.get('business_type')
        date_from = self.request.GET.get('date_from')
        date_to = self.request.GET.get('date_to')
        
        if search:
            queryset = queryset.filter(
                Q(client__full_name__icontains=search) |
                Q(client__phone__icontains=search)
            )
        
        if business_type:
            queryset = queryset.filter(business_type=business_type)
        
        if date_from:
            queryset = queryset.filter(created_at__date__gte=date_from)
        
        if date_to:
            queryset = queryset.filter(created_at__date__lte=date_to)
        
        return queryset.order_by('-created_at')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        context['business_type'] = self.request.GET.get('business_type', '')
        context['date_from'] = self.request.GET.get('date_from', '')
        context['date_to'] = self.request.GET.get('date_to', '')
        
        # Общая сумма
        context['total_amount'] = self.get_queryset().aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        return context


class PaymentCreateView(RoleRequiredMixin, CreateView):
    """
    Создание платежа
    """
    model = Payment
    form_class = PaymentForm
    template_name = 'payments/payment_form.html'
    success_url = reverse_lazy('payments:payment_list')
    
    def form_valid(self, form):
        form.instance.created_by = self.request.user
        messages.success(self.request, 'Платёж успешно создан')
        return super().form_valid(form)


class PaymentUpdateView(RoleRequiredMixin, UpdateView):
    """
    Редактирование платежа
    """
    model = Payment
    form_class = PaymentForm
    template_name = 'payments/payment_form.html'
    success_url = reverse_lazy('payments:payment_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Платёж успешно обновлён')
        return super().form_valid(form)


class PaymentDeleteView(RoleRequiredMixin, DeleteView):
    """
    Удаление платежа
    """
    model = Payment
    template_name = 'payments/payment_confirm_delete.html'
    success_url = reverse_lazy('payments:payment_list')
    
    def delete(self, request, *args, **kwargs):
        messages.success(self.request, 'Платёж успешно удалён')
        return super().delete(request, *args, **kwargs)

```

```python
"""
Формы для платежей
"""
from django import forms
from .models import Payment
from clients.models import Client, BusinessType


class PaymentForm(forms.ModelForm):
    """
    Форма для создания/редактирования платежа
    """
    class Meta:
        model = Payment
        fields = ['client', 'amount', 'method', 'business_type', 'description']
        widgets = {
            'client': forms.Select(attrs={
                'class': 'form-select'
            }),
            'amount': forms.NumberInput(attrs={
                'class': 'form-control',
                'step': '0.01',
                'min': '0'
            }),
            'method': forms.Select(attrs={
                'class': 'form-select'
            }),
            'business_type': forms.Select(attrs={
                'class': 'form-select'
            }),
            'description': forms.Textarea(attrs={
                'class': 'form-control',
                'rows': 3,
                'placeholder': 'Описание платежа'
            }),
        }
        labels = {
            'client': 'Клиент',
            'amount': 'Сумма',
            'method': 'Способ оплаты',
            'business_type': 'Тип бизнеса',
            'description': 'Описание',
        }
    
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.fields['client'].queryset = Client.objects.all().order_by('full_name')

```

```python
"""
URLs для приложения payments
"""
from django.urls import path
from . import views

app_name = 'payments'

urlpatterns = [
    path('', views.PaymentListView.as_view(), name='payment_list'),
    path('create/', views.PaymentCreateView.as_view(), name='payment_create'),
    path('<int:pk>/edit/', views.PaymentUpdateView.as_view(), name='payment_update'),
    path('<int:pk>/delete/', views.PaymentDeleteView.as_view(), name='payment_delete'),
]

```


Создаю templates для платежей, затем модули аренды и обучения:


```html
{% extends 'base.html' %}

{% block title %}Платежи - CRM Система{% endblock %}

{% block content %}
<div class="d-flex justify-content-between align-items-center mb-4">
    <h1><i class="bi bi-cash-coin"></i> Платежи</h1>
    <a href="{% url 'payments:payment_create' %}" class="btn btn-primary">
        <i class="bi bi-plus-circle"></i> Новый платёж
    </a>
</div>

<!-- Фильтры -->
<div class="card mb-4">
    <div class="card-body">
        <form method="get" class="row g-3">
            <div class="col-md-3">
                <input type="text" name="search" class="form-control" placeholder="Поиск по клиенту..." value="{{ search }}">
            </div>
            <div class="col-md-2">
                <select name="business_type" class="form-select">
                    <option value="">Все типы</option>
                    <option value="RENT" {% if business_type == 'RENT' %}selected{% endif %}>Аренда</option>
                    <option value="LESSONS" {% if business_type == 'LESSONS' %}selected{% endif %}>Обучение</option>
                </select>
            </div>
            <div class="col-md-2">
                <input type="date" name="date_from" class="form-control" value="{{ date_from }}" placeholder="С даты">
            </div>
            <div class="col-md-2">
                <input type="date" name="date_to" class="form-control" value="{{ date_to }}" placeholder="По дату">
            </div>
            <div class="col-md-1">
                <button type="submit" class="btn btn-outline-primary w-100">
                    <i class="bi bi-search"></i>
                </button>
            </div>
            <div class="col-md-2">
                <a href="{% url 'payments:payment_list' %}" class="btn btn-outline-secondary w-100">
                    <i class="bi bi-x-circle"></i> Сброс
                </a>
            </div>
        </form>
    </div>
</div>

<!-- Общая сумма -->
{% if total_amount %}
<div class="alert alert-info">
    <strong>Общая сумма:</strong> {{ total_amount|floatformat:2 }} ₽
</div>
{% endif %}

<!-- Список платежей -->
<div class="card">
    <div class="card-body">
        {% if payments %}
            <div class="table-responsive">
                <table class="table table-hover">
                    <thead>
                        <tr>
                            <th>Дата</th>
                            <th>Клиент</th>
                            <th>Сумма</th>
                            <th>Способ оплаты</th>
                            <th>Тип бизнеса</th>
                            <th>Создал</th>
                            <th>Действия</th>
                        </tr>
                    </thead>
                    <tbody>
                        {% for payment in payments %}
                        <tr>
                            <td>{{ payment.created_at|date:"d.m.Y H:i" }}</td>
                            <td><strong>{{ payment.client.full_name }}</strong></td>
                            <td><strong>{{ payment.amount|floatformat:2 }} ₽</strong></td>
                            <td>{{ payment.get_method_display }}</td>
                            <td>
                                <span class="badge {% if payment.business_type == 'RENT' %}bg-success{% else %}bg-warning{% endif %}">
                                    {{ payment.get_business_type_display }}
                                </span>
                            </td>
                            <td>{{ payment.created_by|default:"—" }}</td>
                            <td>
                                <a href="{% url 'payments:payment_update' payment.pk %}" class="btn btn-sm btn-outline-secondary">
                                    <i class="bi bi-pencil"></i>
                                </a>
                                <a href="{% url 'payments:payment_delete' payment.pk %}" class="btn btn-sm btn-outline-danger">
                                    <i class="bi bi-trash"></i>
                                </a>
                            </td>
                        </tr>
                        {% endfor %}
                    </tbody>
                </table>
            </div>
            
            <!-- Пагинация -->
            {% if is_paginated %}
            <nav aria-label="Page navigation">
                <ul class="pagination justify-content-center">
                    {% if page_obj.has_previous %}
                    <li class="page-item">
                        <a class="page-link" href="?page={{ page_obj.previous_page_number }}">Предыдущая</a>
                    </li>
                    {% endif %}
                    
                    <li class="page-item active">
                        <span class="page-link">Страница {{ page_obj.number }} из {{ page_obj.paginator.num_pages }}</span>
                    </li>
                    
                    {% if page_obj.has_next %}
                    <li class="page-item">
                        <a class="page-link" href="?page={{ page_obj.next_page_number }}">Следующая</a>
                    </li>
                    {% endif %}
                </ul>
            </nav>
            {% endif %}
        {% else %}
            <div class="text-center py-5">
                <i class="bi bi-inbox" style="font-size: 3rem; color: #ccc;"></i>
                <p class="text-muted mt-3">Платежи не найдены</p>
            </div>
        {% endif %}
    </div>
</div>
{% endblock %}

```

```html
{% extends 'base.html' %}

{% block title %}{% if object %}Редактирование{% else %}Создание{% endif %} платежа - CRM Система{% endblock %}

{% block content %}
<div class="d-flex justify-content-between align-items-center mb-4">
    <h1>
        <i class="bi bi-{% if object %}pencil{% else %}plus-circle{% endif %}"></i>
        {% if object %}Редактирование{% else %}Создание{% endif %} платежа
    </h1>
    <a href="{% url 'payments:payment_list' %}" class="btn btn-outline-secondary">
        <i class="bi bi-arrow-left"></i> Назад
    </a>
</div>

<div class="card">
    <div class="card-body">
        <form method="post">
            {% csrf_token %}
            
            <div class="row mb-3">
                <div class="col-md-6">
                    <label for="{{ form.client.id_for_label }}" class="form-label">
                        {{ form.client.label }} <span class="text-danger">*</span>
                    </label>
                    {{ form.client }}
                    {% if form.client.errors %}
                        <div class="text-danger small">{{ form.client.errors }}</div>
                    {% endif %}
                </div>
                
                <div class="col-md-6">
                    <label for="{{ form.amount.id_for_label }}" class="form-label">
                        {{ form.amount.label }} <span class="text-danger">*</span>
                    </label>
                    {{ form.amount }}
                    {% if form.amount.errors %}
                        <div class="text-danger small">{{ form.amount.errors }}</div>
                    {% endif %}
                </div>
            </div>
            
            <div class="row mb-3">
                <div class="col-md-6">
                    <label for="{{ form.method.id_for_label }}" class="form-label">
                        {{ form.method.label }} <span class="text-danger">*</span>
                    </label>
                    {{ form.method }}
                    {% if form.method.errors %}
                        <div class="text-danger small">{{ form.method.errors }}</div>
                    {% endif %}
                </div>
                
                <div class="col-md-6">
                    <label for="{{ form.business_type.id_for_label }}" class="form-label">
                        {{ form.business_type.label }} <span class="text-danger">*</span>
                    </label>
                    {{ form.business_type }}
                    {% if form.business_type.errors %}
                        <div class="text-danger small">{{ form.business_type.errors }}</div>
                    {% endif %}
                </div>
            </div>
            
            <div class="mb-3">
                <label for="{{ form.description.id_for_label }}" class="form-label">
                    {{ form.description.label }}
                </label>
                {{ form.description }}
                {% if form.description.errors %}
                    <div class="text-danger small">{{ form.description.errors }}</div>
                {% endif %}
            </div>
            
            <div class="d-flex justify-content-end gap-2">
                <a href="{% url 'payments:payment_list' %}" class="btn btn-secondary">Отмена</a>
                <button type="submit" class="btn btn-primary">
                    <i class="bi bi-check-circle"></i> Сохранить
                </button>
            </div>
        </form>
    </div>
</div>
{% endblock %}

```

```html
{% extends 'base.html' %}

{% block title %}Удаление платежа - CRM Система{% endblock %}

{% block content %}
<div class="card">
    <div class="card-body">
        <h3 class="mb-4">Вы уверены, что хотите удалить платёж?</h3>
        <p><strong>{{ object.client.full_name }}</strong> - {{ object.amount|floatformat:2 }} ₽</p>
        
        <form method="post">
            {% csrf_token %}
            <div class="d-flex justify-content-end gap-2">
                <a href="{% url 'payments:payment_list' %}" class="btn btn-secondary">Отмена</a>
                <button type="submit" class="btn btn-danger">
                    <i class="bi bi-trash"></i> Удалить
                </button>
            </div>
        </form>
    </div>
</div>
{% endblock %}

```


Создаю модули аренды и обучения:


```python
"""
Views для управления арендой
"""
from django.views.generic import ListView, CreateView, UpdateView, DeleteView, DetailView
from django.urls import reverse_lazy
from django.contrib import messages
from django.db.models import Q
from django.utils import timezone
from .models import Booking
from .forms import BookingForm
from accounts.mixins import RentAccessMixin


class BookingListView(RentAccessMixin, ListView):
    """
    Список бронирований
    """
    model = Booking
    template_name = 'rent/booking_list.html'
    context_object_name = 'bookings'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Booking.objects.select_related('client', 'created_by').all()
        search = self.request.GET.get('search')
        status = self.request.GET.get('status')
        date_from = self.request.GET.get('date_from')
        date_to = self.request.GET.get('date_to')
        
        if search:
            queryset = queryset.filter(
                Q(client__full_name__icontains=search) |
                Q(client__phone__icontains=search)
            )
        
        if status:
            queryset = queryset.filter(status=status)
        
        if date_from:
            queryset = queryset.filter(date_from__gte=date_from)
        
        if date_to:
            queryset = queryset.filter(date_to__lte=date_to)
        
        return queryset.order_by('-date_from', '-created_at')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        context['status'] = self.request.GET.get('status', '')
        context['date_from'] = self.request.GET.get('date_from', '')
        context['date_to'] = self.request.GET.get('date_to', '')
        return context


class BookingDetailView(RentAccessMixin, DetailView):
    """
    Детальная информация о бронировании
    """
    model = Booking
    template_name = 'rent/booking_detail.html'
    context_object_name = 'booking'


class BookingCreateView(RentAccessMixin, CreateView):
    """
    Создание бронирования
    """
    model = Booking
    form_class = BookingForm
    template_name = 'rent/booking_form.html'
    success_url = reverse_lazy('rent:booking_list')
    
    def form_valid(self, form):
        form.instance.created_by = self.request.user
        messages.success(self.request, 'Бронирование успешно создано')
        return super().form_valid(form)


class BookingUpdateView(RentAccessMixin, UpdateView):
    """
    Редактирование бронирования
    """
    model = Booking
    form_class = BookingForm
    template_name = 'rent/booking_form.html'
    success_url = reverse_lazy('rent:booking_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Бронирование успешно обновлено')
        return super().form_valid(form)


class BookingDeleteView(RentAccessMixin, DeleteView):
    """
    Удаление бронирования
    """
    model = Booking
    template_name = 'rent/booking_confirm_delete.html'
    success_url = reverse_lazy('rent:booking_list')
    
    def delete(self, request, *args, **kwargs):
        messages.success(self.request, 'Бронирование успешно удалено')
        return super().delete(request, *args, **kwargs)

```

```python
"""
Формы для аренды
"""
from django import forms
from .models import Booking
from clients.models import Client


class BookingForm(forms.ModelForm):
    """
    Форма для создания/редактирования бронирования
    """
    class Meta:
        model = Booking
        fields = ['client', 'date_from', 'date_to', 'price', 'status', 'guests_count', 'notes']
        widgets = {
            'client': forms.Select(attrs={
                'class': 'form-select'
            }),
            'date_from': forms.DateInput(attrs={
                'class': 'form-control',
                'type': 'date'
            }),
            'date_to': forms.DateInput(attrs={
                'class': 'form-control',
                'type': 'date'
            }),
            'price': forms.NumberInput(attrs={
                'class': 'form-control',
                'step': '0.01',
                'min': '0'
            }),
            'status': forms.Select(attrs={
                'class': 'form-select'
            }),
            'guests_count': forms.NumberInput(attrs={
                'class': 'form-control',
                'min': '1'
            }),
            'notes': forms.Textarea(attrs={
                'class': 'form-control',
                'rows': 3,
                'placeholder': 'Дополнительная информация'
            }),
        }
        labels = {
            'client': 'Клиент',
            'date_from': 'Дата заезда',
            'date_to': 'Дата выезда',
            'price': 'Цена',
            'status': 'Статус',
            'guests_count': 'Количество гостей',
            'notes': 'Заметки',
        }
    
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.fields['client'].queryset = Client.objects.filter(business_type='RENT').order_by('full_name')
    
    def clean(self):
        cleaned_data = super().clean()
        date_from = cleaned_data.get('date_from')
        date_to = cleaned_data.get('date_to')
        
        if date_from and date_to:
            if date_to <= date_from:
                raise forms.ValidationError('Дата выезда должна быть позже даты заезда')
        
        return cleaned_data

```

```python
"""
URLs для приложения rent
"""
from django.urls import path
from . import views

app_name = 'rent'

urlpatterns = [
    path('', views.BookingListView.as_view(), name='booking_list'),
    path('create/', views.BookingCreateView.as_view(), name='booking_create'),
    path('<int:pk>/', views.BookingDetailView.as_view(), name='booking_detail'),
    path('<int:pk>/edit/', views.BookingUpdateView.as_view(), name='booking_update'),
    path('<int:pk>/delete/', views.BookingDeleteView.as_view(), name='booking_delete'),
]

```


Создаю templates для аренды, затем модуль обучения:


```html
{% extends 'base.html' %}

{% block title %}Аренда - CRM Система{% endblock %}

{% block content %}
<div class="d-flex justify-content-between align-items-center mb-4">
    <h1><i class="bi bi-house-door"></i> Аренда</h1>
    <a href="{% url 'rent:booking_create' %}" class="btn btn-primary">
        <i class="bi bi-plus-circle"></i> Новое бронирование
    </a>
</div>

<!-- Фильтры -->
<div class="card mb-4">
    <div class="card-body">
        <form method="get" class="row g-3">
            <div class="col-md-3">
                <input type="text" name="search" class="form-control" placeholder="Поиск по клиенту..." value="{{ search }}">
            </div>
            <div class="col-md-2">
                <select name="status" class="form-select">
                    <option value="">Все статусы</option>
                    <option value="BOOKED" {% if status == 'BOOKED' %}selected{% endif %}>Забронировано</option>
                    <option value="PAID" {% if status == 'PAID' %}selected{% endif %}>Оплачено</option>
                    <option value="CANCELED" {% if status == 'CANCELED' %}selected{% endif %}>Отменено</option>
                    <option value="COMPLETED" {% if status == 'COMPLETED' %}selected{% endif %}>Завершено</option>
                </select>
            </div>
            <div class="col-md-2">
                <input type="date" name="date_from" class="form-control" value="{{ date_from }}" placeholder="С даты">
            </div>
            <div class="col-md-2">
                <input type="date" name="date_to" class="form-control" value="{{ date_to }}" placeholder="По дату">
            </div>
            <div class="col-md-1">
                <button type="submit" class="btn btn-outline-primary w-100">
                    <i class="bi bi-search"></i>
                </button>
            </div>
            <div class="col-md-2">
                <a href="{% url 'rent:booking_list' %}" class="btn btn-outline-secondary w-100">
                    <i class="bi bi-x-circle"></i> Сброс
                </a>
            </div>
        </form>
    </div>
</div>

<!-- Список бронирований -->
<div class="card">
    <div class="card-body">
        {% if bookings %}
            <div class="table-responsive">
                <table class="table table-hover">
                    <thead>
                        <tr>
                            <th>Клиент</th>
                            <th>Дата заезда</th>
                            <th>Дата выезда</th>
                            <th>Ночей</th>
                            <th>Цена</th>
                            <th>Гостей</th>
                            <th>Статус</th>
                            <th>Действия</th>
                        </tr>
                    </thead>
                    <tbody>
                        {% for booking in bookings %}
                        <tr>
                            <td><strong>{{ booking.client.full_name }}</strong></td>
                            <td>{{ booking.date_from|date:"d.m.Y" }}</td>
                            <td>{{ booking.date_to|date:"d.m.Y" }}</td>
                            <td>{{ booking.get_nights_count }}</td>
                            <td><strong>{{ booking.price|floatformat:2 }} ₽</strong></td>
                            <td>{{ booking.guests_count }}</td>
                            <td>
                                <span class="badge 
                                    {% if booking.status == 'PAID' %}bg-success
                                    {% elif booking.status == 'BOOKED' %}bg-primary
                                    {% elif booking.status == 'CANCELED' %}bg-danger
                                    {% else %}bg-secondary{% endif %}">
                                    {{ booking.get_status_display }}
                                </span>
                            </td>
                            <td>
                                <a href="{% url 'rent:booking_detail' booking.pk %}" class="btn btn-sm btn-outline-primary">
                                    <i class="bi bi-eye"></i>
                                </a>
                                <a href="{% url 'rent:booking_update' booking.pk %}" class="btn btn-sm btn-outline-secondary">
                                    <i class="bi bi-pencil"></i>
                                </a>
                                <a href="{% url 'rent:booking_delete' booking.pk %}" class="btn btn-sm btn-outline-danger">
                                    <i class="bi bi-trash"></i>
                                </a>
                            </td>
                        </tr>
                        {% endfor %}
                    </tbody>
                </table>
            </div>
            
            <!-- Пагинация -->
            {% if is_paginated %}
            <nav aria-label="Page navigation">
                <ul class="pagination justify-content-center">
                    {% if page_obj.has_previous %}
                    <li class="page-item">
                        <a class="page-link" href="?page={{ page_obj.previous_page_number }}">Предыдущая</a>
                    </li>
                    {% endif %}
                    
                    <li class="page-item active">
                        <span class="page-link">Страница {{ page_obj.number }} из {{ page_obj.paginator.num_pages }}</span>
                    </li>
                    
                    {% if page_obj.has_next %}
                    <li class="page-item">
                        <a class="page-link" href="?page={{ page_obj.next_page_number }}">Следующая</a>
                    </li>
                    {% endif %}
                </ul>
            </nav>
            {% endif %}
        {% else %}
            <div class="text-center py-5">
                <i class="bi bi-inbox" style="font-size: 3rem; color: #ccc;"></i>
                <p class="text-muted mt-3">Бронирования не найдены</p>
            </div>
        {% endif %}
    </div>
</div>
{% endblock %}

```

```html
{% extends 'base.html' %}

{% block title %}{% if object %}Редактирование{% else %}Создание{% endif %} бронирования - CRM Система{% endblock %}

{% block content %}
<div class="d-flex justify-content-between align-items-center mb-4">
    <h1>
        <i class="bi bi-{% if object %}pencil{% else %}plus-circle{% endif %}"></i>
        {% if object %}Редактирование{% else %}Создание{% endif %} бронирования
    </h1>
    <a href="{% url 'rent:booking_list' %}" class="btn btn-outline-secondary">
        <i class="bi bi-arrow-left"></i> Назад
    </a>
</div>

<div class="card">
    <div class="card-body">
        <form method="post">
            {% csrf_token %}
            
            <div class="row mb-3">
                <div class="col-md-6">
                    <label for="{{ form.client.id_for_label }}" class="form-label">
                        {{ form.client.label }} <span class="text-danger">*</span>
                    </label>
                    {{ form.client }}
                    {% if form.client.errors %}
                        <div class="text-danger small">{{ form.client.errors }}</div>
                    {% endif %}
                </div>
                
                <div class="col-md-3">
                    <label for="{{ form.guests_count.id_for_label }}" class="form-label">
                        {{ form.guests_count.label }} <span class="text-danger">*</span>
                    </label>
                    {{ form.guests_count }}
                    {% if form.guests_count.errors %}
                        <div class="text-danger small">{{ form.guests_count.errors }}</div>
                    {% endif %}
                </div>
                
                <div class="col-md-3">
                    <label for="{{ form.status.id_for_label }}" class="form-label">
                        {{ form.status.label }} <span class="text-danger">*</span>
                    </label>
                    {{ form.status }}
                    {% if form.status.errors %}
                        <div class="text-danger small">{{ form.status.errors }}</div>
                    {% endif %}
                </div>
            </div>
            
            <div class="row mb-3">
                <div class="col-md-4">
                    <label for="{{ form.date_from.id_for_label }}" class="form-label">
                        {{ form.date_from.label }} <span class="text-danger">*</span>
                    </label>
                    {{ form.date_from }}
                    {% if form.date_from.errors %}
                        <div class="text-danger small">{{ form.date_from.errors }}</div>
                    {% endif %}
                </div>
                
                <div class="col-md-4">
                    <label for="{{ form.date_to.id_for_label }}" class="form-label">
                        {{ form.date_to.label }} <span class="text-danger">*</span>
                    </label>
                    {{ form.date_to }}
                    {% if form.date_to.errors %}
                        <div class="text-danger small">{{ form.date_to.errors }}</div>
                    {% endif %}
                </div>
                
                <div class="col-md-4">
                    <label for="{{ form.price.id_for_label }}" class="form-label">
                        {{ form.price.label }} <span class="text-danger">*</span>
                    </label>
                    {{ form.price }}
                    {% if form.price.errors %}
                        <div class="text-danger small">{{ form.price.errors }}</div>
                    {% endif %}
                </div>
            </div>
            
            <div class="mb-3">
                <label for="{{ form.notes.id_for_label }}" class="form-label">
                    {{ form.notes.label }}
                </label>
                {{ form.notes }}
                {% if form.notes.errors %}
                    <div class="text-danger small">{{ form.notes.errors }}</div>
                {% endif %}
            </div>
            
            {% if form.non_field_errors %}
                <div class="alert alert-danger">
                    {{ form.non_field_errors }}
                </div>
            {% endif %}
            
            <div class="d-flex justify-content-end gap-2">
                <a href="{% url 'rent:booking_list' %}" class="btn btn-secondary">Отмена</a>
                <button type="submit" class="btn btn-primary">
                    <i class="bi bi-check-circle"></i> Сохранить
                </button>
            </div>
        </form>
    </div>
</div>
{% endblock %}

```

```html
{% extends 'base.html' %}

{% block title %}Бронирование #{{ booking.pk }} - CRM Система{% endblock %}

{% block content %}
<div class="d-flex justify-content-between align-items-center mb-4">
    <h1><i class="bi bi-house-door"></i> Бронирование #{{ booking.pk }}</h1>
    <div>
        <a href="{% url 'rent:booking_update' booking.pk %}" class="btn btn-outline-primary">
            <i class="bi bi-pencil"></i> Редактировать
        </a>
        <a href="{% url 'rent:booking_list' %}" class="btn btn-outline-secondary">
            <i class="bi bi-arrow-left"></i> Назад
        </a>
    </div>
</div>

<div class="row">
    <div class="col-md-8">
        <div class="card mb-4">
            <div class="card-header">
                <h5 class="mb-0">Информация о бронировании</h5>
            </div>
            <div class="card-body">
                <table class="table">
                    <tr>
                        <th width="200">Клиент:</th>
                        <td><strong>{{ booking.client.full_name }}</strong></td>
                    </tr>
                    <tr>
                        <th>Телефон:</th>
                        <td>{{ booking.client.phone }}</td>
                    </tr>
                    <tr>
                        <th>Дата заезда:</th>
                        <td>{{ booking.date_from|date:"d.m.Y" }}</td>
                    </tr>
                    <tr>
                        <th>Дата выезда:</th>
                        <td>{{ booking.date_to|date:"d.m.Y" }}</td>
                    </tr>
                    <tr>
                        <th>Количество ночей:</th>
                        <td>{{ booking.get_nights_count }}</td>
                    </tr>
                    <tr>
                        <th>Количество гостей:</th>
                        <td>{{ booking.guests_count }}</td>
                    </tr>
                    <tr>
                        <th>Цена:</th>
                        <td><strong>{{ booking.price|floatformat:2 }} ₽</strong></td>
                    </tr>
                    <tr>
                        <th>Статус:</th>
                        <td>
                            <span class="badge 
                                {% if booking.status == 'PAID' %}bg-success
                                {% elif booking.status == 'BOOKED' %}bg-primary
                                {% elif booking.status == 'CANCELED' %}bg-danger
                                {% else %}bg-secondary{% endif %}">
                                {{ booking.get_status_display }}
                            </span>
                        </td>
                    </tr>
                    {% if booking.notes %}
                    <tr>
                        <th>Заметки:</th>
                        <td>{{ booking.notes }}</td>
                    </tr>
                    {% endif %}
                    <tr>
                        <th>Создано:</th>
                        <td>{{ booking.created_at|date:"d.m.Y H:i" }}</td>
                    </tr>
                </table>
            </div>
        </div>
    </div>
</div>
{% endblock %}

```

```html
{% extends 'base.html' %}

{% block title %}Удаление бронирования - CRM Система{% endblock %}

{% block content %}
<div class="card">
    <div class="card-body">
        <h3 class="mb-4">Вы уверены, что хотите удалить бронирование?</h3>
        <p><strong>{{ object.client.full_name }}</strong></p>
        <p>{{ object.date_from|date:"d.m.Y" }} - {{ object.date_to|date:"d.m.Y" }}</p>
        
        <form method="post">
            {% csrf_token %}
            <div class="d-flex justify-content-end gap-2">
                <a href="{% url 'rent:booking_list' %}" class="btn btn-secondary">Отмена</a>
                <button type="submit" class="btn btn-danger">
                    <i class="bi bi-trash"></i> Удалить
                </button>
            </div>
        </form>
    </div>
</div>
{% endblock %}

```


Создаю модуль обучения (lessons):


```python
"""
Views для управления обучением
"""
from django.views.generic import ListView, CreateView, UpdateView, DeleteView, DetailView
from django.urls import reverse_lazy
from django.contrib import messages
from django.db.models import Q
from django.utils import timezone
from .models import Lesson, Student
from .forms import LessonForm, StudentForm
from accounts.mixins import LessonsAccessMixin


class LessonListView(LessonsAccessMixin, ListView):
    """
    Список уроков
    """
    model = Lesson
    template_name = 'lessons/lesson_list.html'
    context_object_name = 'lessons'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Lesson.objects.select_related('student__client', 'created_by').all()
        search = self.request.GET.get('search')
        is_paid = self.request.GET.get('is_paid')
        date_from = self.request.GET.get('date_from')
        date_to = self.request.GET.get('date_to')
        
        if search:
            queryset = queryset.filter(
                Q(student__client__full_name__icontains=search) |
                Q(student__client__phone__icontains=search)
            )
        
        if is_paid is not None and is_paid != '':
            queryset = queryset.filter(is_paid=is_paid == '1')
        
        if date_from:
            queryset = queryset.filter(date__date__gte=date_from)
        
        if date_to:
            queryset = queryset.filter(date__date__lte=date_to)
        
        return queryset.order_by('-date')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        context['is_paid'] = self.request.GET.get('is_paid', '')
        context['date_from'] = self.request.GET.get('date_from', '')
        context['date_to'] = self.request.GET.get('date_to', '')
        return context


class LessonDetailView(LessonsAccessMixin, DetailView):
    """
    Детальная информация об уроке
    """
    model = Lesson
    template_name = 'lessons/lesson_detail.html'
    context_object_name = 'lesson'


class LessonCreateView(LessonsAccessMixin, CreateView):
    """
    Создание урока
    """
    model = Lesson
    form_class = LessonForm
    template_name = 'lessons/lesson_form.html'
    success_url = reverse_lazy('lessons:lesson_list')
    
    def form_valid(self, form):
        form.instance.created_by = self.request.user
        messages.success(self.request, 'Урок успешно создан')
        return super().form_valid(form)


class LessonUpdateView(LessonsAccessMixin, UpdateView):
    """
    Редактирование урока
    """
    model = Lesson
    form_class = LessonForm
    template_name = 'lessons/lesson_form.html'
    success_url = reverse_lazy('lessons:lesson_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Урок успешно обновлён')
        return super().form_valid(form)


class LessonDeleteView(LessonsAccessMixin, DeleteView):
    """
    Удаление урока
    """
    model = Lesson
    template_name = 'lessons/lesson_confirm_delete.html'
    success_url = reverse_lazy('lessons:lesson_list')
    
    def delete(self, request, *args, **kwargs):
        messages.success(self.request, 'Урок успешно удалён')
        return super().delete(request, *args, **kwargs)


class StudentListView(LessonsAccessMixin, ListView):
    """
    Список учеников
    """
    model = Student
    template_name = 'lessons/student_list.html'
    context_object_name = 'students'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Student.objects.select_related('client').all()
        search = self.request.GET.get('search')
        
        if search:
            queryset = queryset.filter(
                Q(client__full_name__icontains=search) |
                Q(client__phone__icontains=search)
            )
        
        return queryset.order_by('-created_at')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        return context


class StudentCreateView(LessonsAccessMixin, CreateView):
    """
    Создание ученика
    """
    model = Student
    form_class = StudentForm
    template_name = 'lessons/student_form.html'
    success_url = reverse_lazy('lessons:student_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Ученик успешно создан')
        return super().form_valid(form)


class StudentUpdateView(LessonsAccessMixin, UpdateView):
    """
    Редактирование ученика
    """
    model = Student
    form_class = StudentForm
    template_name = 'lessons/student_form.html'
    success_url = reverse_lazy('lessons:student_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Ученик успешно обновлён')
        return super().form_valid(form)

```

```python
"""
Формы для обучения
"""
from django import forms
from .models import Lesson, Student
from clients.models import Client


class LessonForm(forms.ModelForm):
    """
    Форма для создания/редактирования урока
    """
    class Meta:
        model = Lesson
        fields = ['student', 'date', 'price', 'is_paid', 'topic', 'notes']
        widgets = {
            'student': forms.Select(attrs={
                'class': 'form-select'
            }),
            'date': forms.DateTimeInput(attrs={
                'class': 'form-control',
                'type': 'datetime-local'
            }),
            'price': forms.NumberInput(attrs={
                'class': 'form-control',
                'step': '0.01',
                'min': '0'
            }),
            'is_paid': forms.CheckboxInput(attrs={
                'class': 'form-check-input'
            }),
            'topic': forms.TextInput(attrs={
                'class': 'form-control',
                'placeholder': 'Тема урока'
            }),
            'notes': forms.Textarea(attrs={
                'class': 'form-control',
                'rows': 3,
                'placeholder': 'Заметки об уроке'
            }),
        }
        labels = {
            'student': 'Ученик',
            'date': 'Дата и время',
            'price': 'Цена',
            'is_paid': 'Оплачено',
            'topic': 'Тема урока',
            'notes': 'Заметки',
        }
    
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.fields['student'].queryset = Student.objects.all().order_by('client__full_name')


class StudentForm(forms.ModelForm):
    """
    Форма для создания/редактирования ученика
    """
    class Meta:
        model = Student
        fields = ['client', 'balance_lessons']
        widgets = {
            'client': forms.Select(attrs={
                'class': 'form-select'
            }),
            'balance_lessons': forms.NumberInput(attrs={
                'class': 'form-control',
                'min': '0'
            }),
        }
        labels = {
            'client': 'Клиент',
            'balance_lessons': 'Баланс уроков',
        }
    
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        # Показываем только клиентов с типом LESSONS, которые ещё не являются учениками
        existing_students = Student.objects.values_list('client_id', flat=True)
        self.fields['client'].queryset = Client.objects.filter(
            business_type='LESSONS'
        ).exclude(id__in=existing_students).order_by('full_name')
        
        # При редактировании показываем текущего клиента
        if self.instance and self.instance.pk:
            self.fields['client'].queryset = Client.objects.filter(
                business_type='LESSONS'
            ).order_by('full_name')

```

```python
"""
URLs для приложения lessons
"""
from django.urls import path
from . import views

app_name = 'lessons'

urlpatterns = [
    path('', views.LessonListView.as_view(), name='lesson_list'),
    path('create/', views.LessonCreateView.as_view(), name='lesson_create'),
    path('<int:pk>/', views.LessonDetailView.as_view(), name='lesson_detail'),
    path('<int:pk>/edit/', views.LessonUpdateView.as_view(), name='lesson_update'),
    path('<int:pk>/delete/', views.LessonDeleteView.as_view(), name='lesson_delete'),
    path('students/', views.StudentListView.as_view(), name='student_list'),
    path('students/create/', views.StudentCreateView.as_view(), name='student_create'),
    path('students/<int:pk>/edit/', views.StudentUpdateView.as_view(), name='student_update'),
]

```


Создаю templates для обучения и модуль отчётов. Затем настрою админку и создам инструкции:


```html
{% extends 'base.html' %}

{% block title %}Уроки - CRM Система{% endblock %}

{% block content %}
<div class="d-flex justify-content-between align-items-center mb-4">
    <h1><i class="bi bi-book"></i> Уроки</h1>
    <div>
        <a href="{% url 'lessons:student_list' %}" class="btn btn-outline-primary me-2">
            <i class="bi bi-people"></i> Ученики
        </a>
        <a href="{% url 'lessons:lesson_create' %}" class="btn btn-primary">
            <i class="bi bi-plus-circle"></i> Новый урок
        </a>
    </div>
</div>

<!-- Фильтры -->
<div class="card mb-4">
    <div class="card-body">
        <form method="get" class="row g-3">
            <div class="col-md-3">
                <input type="text" name="search" class="form-control" placeholder="Поиск по ученику..." value="{{ search }}">
            </div>
            <div class="col-md-2">
                <select name="is_paid" class="form-select">
                    <option value="">Все</option>
                    <option value="1" {% if is_paid == '1' %}selected{% endif %}>Оплачено</option>
                    <option value="0" {% if is_paid == '0' %}selected{% endif %}>Не оплачено</option>
                </select>
            </div>
            <div class="col-md-2">
                <input type="date" name="date_from" class="form-control" value="{{ date_from }}" placeholder="С даты">
            </div>
            <div class="col-md-2">
                <input type="date" name="date_to" class="form-control" value="{{ date_to }}" placeholder="По дату">
            </div>
            <div class="col-md-1">
                <button type="submit" class="btn btn-outline-primary w-100">
                    <i class="bi bi-search"></i>
                </button>
            </div>
            <div class="col-md-2">
                <a href="{% url 'lessons:lesson_list' %}" class="btn btn-outline-secondary w-100">
                    <i class="bi bi-x-circle"></i> Сброс
                </a>
            </div>
        </form>
    </div>
</div>

<!-- Список уроков -->
<div class="card">
    <div class="card-body">
        {% if lessons %}
            <div class="table-responsive">
                <table class="table table-hover">
                    <thead>
                        <tr>
                            <th>Дата и время</th>
                            <th>Ученик</th>
                            <th>Тема</th>
                            <th>Цена</th>
                            <th>Статус оплаты</th>
                            <th>Действия</th>
                        </tr>
                    </thead>
                    <tbody>
                        {% for lesson in lessons %}
                        <tr>
                            <td>{{ lesson.date|date:"d.m.Y H:i" }}</td>
                            <td><strong>{{ lesson.student.client.full_name }}</strong></td>
                            <td>{{ lesson.topic|default:"—" }}</td>
                            <td><strong>{{ lesson.price|floatformat:2 }} ₽</strong></td>
                            <td>
                                <span class="badge {% if lesson.is_paid %}bg-success{% else %}bg-warning{% endif %}">
                                    {% if lesson.is_paid %}Оплачено{% else %}Не оплачено{% endif %}
                                </span>
                            </td>
                            <td>
                                <a href="{% url 'lessons:lesson_detail' lesson.pk %}" class="btn btn-sm btn-outline-primary">
                                    <i class="bi bi-eye"></i>
                                </a>
                                <a href="{% url 'lessons:lesson_update' lesson.pk %}" class="btn btn-sm btn-outline-secondary">
                                    <i class="bi bi-pencil"></i>
                                </a>
                                <a href="{% url 'lessons:lesson_delete' lesson.pk %}" class="btn btn-sm btn-outline-danger">
                                    <i class="bi bi-trash"></i>
                                </a>
                            </td>
                        </tr>
                        {% endfor %}
                    </tbody>
                </table>
            </div>
            
            <!-- Пагинация -->
            {% if is_paginated %}
            <nav aria-label="Page navigation">
                <ul class="pagination justify-content-center">
                    {% if page_obj.has_previous %}
                    <li class="page-item">
                        <a class="page-link" href="?page={{ page_obj.previous_page_number }}">Предыдущая</a>
                    </li>
                    {% endif %}
                    
                    <li class="page-item active">
                        <span class="page-link">Страница {{ page_obj.number }} из {{ page_obj.paginator.num_pages }}</span>
                    </li>
                    
                    {% if page_obj.has_next %}
                    <li class="page-item">
                        <a class="page-link" href="?page={{ page_obj.next_page_number }}">Следующая</a>
                    </li>
                    {% endif %}
                </ul>
            </nav>
            {% endif %}
        {% else %}
            <div class="text-center py-5">
                <i class="bi bi-inbox" style="font-size: 3rem; color: #ccc;"></i>
                <p class="text-muted mt-3">Уроки не найдены</p>
            </div>
        {% endif %}
    </div>
</div>
{% endblock %}

```

```html
{% extends 'base.html' %}

{% block title %}{% if object %}Редактирование{% else %}Создание{% endif %} урока - CRM Система{% endblock %}

{% block content %}
<div class="d-flex justify-content-between align-items-center mb-4">
    <h1>
        <i class="bi bi-{% if object %}pencil{% else %}plus-circle{% endif %}"></i>
        {% if object %}Редактирование{% else %}Создание{% endif %} урока
    </h1>
    <a href="{% url 'lessons:lesson_list' %}" class="btn btn-outline-secondary">
        <i class="bi bi-arrow-left"></i> Назад
    </a>
</div>

<div class="card">
    <div class="card-body">
        <form method="post">
            {% csrf_token %}
            
            <div class="row mb-3">
                <div class="col-md-6">
                    <label for="{{ form.student.id_for_label }}" class="form-label">
                        {{ form.student.label }} <span class="text-danger">*</span>
                    </label>
                    {{ form.student }}
                    {% if form.student.errors %}
                        <div class="text-danger small">{{ form.student.errors }}</div>
                    {% endif %}
                </div>
                
                <div class="col-md-6">
                    <label for="{{ form.date.id_for_label }}" class="form-label">
                        {{ form.date.label }} <span class="text-danger">*</span>
                    </label>
                    {{ form.date }}
                    {% if form.date.errors %}
                        <div class="text-danger small">{{ form.date.errors }}</div>
                    {% endif %}
                </div>
            </div>
            
            <div class="row mb-3">
                <div class="col-md-6">
                    <label for="{{ form.price.id_for_label }}" class="form-label">
                        {{ form.price.label }} <span class="text-danger">*</span>
                    </label>
                    {{ form.price }}
                    {% if form.price.errors %}
                        <div class="text-danger small">{{ form.price.errors }}</div>
                    {% endif %}
                </div>
                
                <div class="col-md-6">
                    <div class="form-check mt-4">
                        {{ form.is_paid }}
                        <label class="form-check-label" for="{{ form.is_paid.id_for_label }}">
                            {{ form.is_paid.label }}
                        </label>
                    </div>
                    {% if form.is_paid.errors %}
                        <div class="text-danger small">{{ form.is_paid.errors }}</div>
                    {% endif %}
                </div>
            </div>
            
            <div class="mb-3">
                <label for="{{ form.topic.id_for_label }}" class="form-label">
                    {{ form.topic.label }}
                </label>
                {{ form.topic }}
                {% if form.topic.errors %}
                    <div class="text-danger small">{{ form.topic.errors }}</div>
                {% endif %}
            </div>
            
            <div class="mb-3">
                <label for="{{ form.notes.id_for_label }}" class="form-label">
                    {{ form.notes.label }}
                </label>
                {{ form.notes }}
                {% if form.notes.errors %}
                    <div class="text-danger small">{{ form.notes.errors }}</div>
                {% endif %}
            </div>
            
            <div class="d-flex justify-content-end gap-2">
                <a href="{% url 'lessons:lesson_list' %}" class="btn btn-secondary">Отмена</a>
                <button type="submit" class="btn btn-primary">
                    <i class="bi bi-check-circle"></i> Сохранить
                </button>
            </div>
        </form>
    </div>
</div>
{% endblock %}

```

```html
{% extends 'base.html' %}

{% block title %}Урок #{{ lesson.pk }} - CRM Система{% endblock %}

{% block content %}
<div class="d-flex justify-content-between align-items-center mb-4">
    <h1><i class="bi bi-book"></i> Урок #{{ lesson.pk }}</h1>
    <div>
        <a href="{% url 'lessons:lesson_update' lesson.pk %}" class="btn btn-outline-primary">
            <i class="bi bi-pencil"></i> Редактировать
        </a>
        <a href="{% url 'lessons:lesson_list' %}" class="btn btn-outline-secondary">
            <i class="bi bi-arrow-left"></i> Назад
        </a>
    </div>
</div>

<div class="row">
    <div class="col-md-8">
        <div class="card mb-4">
            <div class="card-header">
                <h5 class="mb-0">Информация об уроке</h5>
            </div>
            <div class="card-body">
                <table class="table">
                    <tr>
                        <th width="200">Ученик:</th>
                        <td><strong>{{ lesson.student.client.full_name }}</strong></td>
                    </tr>
                    <tr>
                        <th>Телефон:</th>
                        <td>{{ lesson.student.client.phone }}</td>
                    </tr>
                    <tr>
                        <th>Баланс уроков:</th>
                        <td><span class="badge bg-info">{{ lesson.student.balance_lessons }}</span></td>
                    </tr>
                    <tr>
                        <th>Дата и время:</th>
                        <td>{{ lesson.date|date:"d.m.Y H:i" }}</td>
                    </tr>
                    <tr>
                        <th>Тема:</th>
                        <td>{{ lesson.topic|default:"—" }}</td>
                    </tr>
                    <tr>
                        <th>Цена:</th>
                        <td><strong>{{ lesson.price|floatformat:2 }} ₽</strong></td>
                    </tr>
                    <tr>
                        <th>Статус оплаты:</th>
                        <td>
                            <span class="badge {% if lesson.is_paid %}bg-success{% else %}bg-warning{% endif %}">
                                {% if lesson.is_paid %}Оплачено{% else %}Не оплачено{% endif %}
                            </span>
                        </td>
                    </tr>
                    {% if lesson.notes %}
                    <tr>
                        <th>Заметки:</th>
                        <td>{{ lesson.notes }}</td>
                    </tr>
                    {% endif %}
                    <tr>
                        <th>Создано:</th>
                        <td>{{ lesson.created_at|date:"d.m.Y H:i" }}</td>
                    </tr>
                </table>
            </div>
        </div>
    </div>
</div>
{% endblock %}

```

```html
{% extends 'base.html' %}

{% block title %}Удаление урока - CRM Система{% endblock %}

{% block content %}
<div class="card">
    <div class="card-body">
        <h3 class="mb-4">Вы уверены, что хотите удалить урок?</h3>
        <p><strong>{{ object.student.client.full_name }}</strong></p>
        <p>{{ object.date|date:"d.m.Y H:i" }}</p>
        
        <form method="post">
            {% csrf_token %}
            <div class="d-flex justify-content-end gap-2">
                <a href="{% url 'lessons:lesson_list' %}" class="btn btn-secondary">Отмена</a>
                <button type="submit" class="btn btn-danger">
                    <i class="bi bi-trash"></i> Удалить
                </button>
            </div>
        </form>
    </div>
</div>
{% endblock %}

```

```html
{% extends 'base.html' %}

{% block title %}Ученики - CRM Система{% endblock %}

{% block content %}
<div class="d-flex justify-content-between align-items-center mb-4">
    <h1><i class="bi bi-people"></i> Ученики</h1>
    <a href="{% url 'lessons:student_create' %}" class="btn btn-primary">
        <i class="bi bi-plus-circle"></i> Новый ученик
    </a>
</div>

<!-- Фильтры -->
<div class="card mb-4">
    <div class="card-body">
        <form method="get" class="row g-3">
            <div class="col-md-8">
                <input type="text" name="search" class="form-control" placeholder="Поиск по имени, телефону..." value="{{ search }}">
            </div>
            <div class="col-md-2">
                <button type="submit" class="btn btn-outline-primary w-100">
                    <i class="bi bi-search"></i> Поиск
                </button>
            </div>
            <div class="col-md-2">
                <a href="{% url 'lessons:student_list' %}" class="btn btn-outline-secondary w-100">
                    <i class="bi bi-x-circle"></i> Сброс
                </a>
            </div>
        </form>
    </div>
</div>

<!-- Список учеников -->
<div class="card">
    <div class="card-body">
        {% if students %}
            <div class="table-responsive">
                <table class="table table-hover">
                    <thead>
                        <tr>
                            <th>Имя</th>
                            <th>Телефон</th>
                            <th>Email</th>
                            <th>Баланс уроков</th>
                            <th>Дата создания</th>
                            <th>Действия</th>
                        </tr>
                    </thead>
                    <tbody>
                        {% for student in students %}
                        <tr>
                            <td><strong>{{ student.client.full_name }}</strong></td>
                            <td>{{ student.client.phone }}</td>
                            <td>{{ student.client.email|default:"—" }}</td>
                            <td>
                                <span class="badge {% if student.balance_lessons > 0 %}bg-success{% else %}bg-warning{% endif %}">
                                    {{ student.balance_lessons }}
                                </span>
                            </td>
                            <td>{{ student.created_at|date:"d.m.Y" }}</td>
                            <td>
                                <a href="{% url 'lessons:student_update' student.pk %}" class="btn btn-sm btn-outline-secondary">
                                    <i class="bi bi-pencil"></i>
                                </a>
                            </td>
                        </tr>
                        {% endfor %}
                    </tbody>
                </table>
            </div>
            
            <!-- Пагинация -->
            {% if is_paginated %}
            <nav aria-label="Page navigation">
                <ul class="pagination justify-content-center">
                    {% if page_obj.has_previous %}
                    <li class="page-item">
                        <a class="page-link" href="?page={{ page_obj.previous_page_number }}">Предыдущая</a>
                    </li>
                    {% endif %}
                    
                    <li class="page-item active">
                        <span class="page-link">Страница {{ page_obj.number }} из {{ page_obj.paginator.num_pages }}</span>
                    </li>
                    
                    {% if page_obj.has_next %}
                    <li class="page-item">
                        <a class="page-link" href="?page={{ page_obj.next_page_number }}">Следующая</a>
                    </li>
                    {% endif %}
                </ul>
            </nav>
            {% endif %}
        {% else %}
            <div class="text-center py-5">
                <i class="bi bi-inbox" style="font-size: 3rem; color: #ccc;"></i>
                <p class="text-muted mt-3">Ученики не найдены</p>
            </div>
        {% endif %}
    </div>
</div>
{% endblock %}

```

```html
{% extends 'base.html' %}

{% block title %}{% if object %}Редактирование{% else %}Создание{% endif %} ученика - CRM Система{% endblock %}

{% block content %}
<div class="d-flex justify-content-between align-items-center mb-4">
    <h1>
        <i class="bi bi-{% if object %}pencil{% else %}plus-circle{% endif %}"></i>
        {% if object %}Редактирование{% else %}Создание{% endif %} ученика
    </h1>
    <a href="{% url 'lessons:student_list' %}" class="btn btn-outline-secondary">
        <i class="bi bi-arrow-left"></i> Назад
    </a>
</div>

<div class="card">
    <div class="card-body">
        <form method="post">
            {% csrf_token %}
            
            <div class="row mb-3">
                <div class="col-md-6">
                    <label for="{{ form.client.id_for_label }}" class="form-label">
                        {{ form.client.label }} <span class="text-danger">*</span>
                    </label>
                    {{ form.client }}
                    {% if form.client.errors %}
                        <div class="text-danger small">{{ form.client.errors }}</div>
                    {% endif %}
                </div>
                
                <div class="col-md-6">
                    <label for="{{ form.balance_lessons.id_for_label }}" class="form-label">
                        {{ form.balance_lessons.label }} <span class="text-danger">*</span>
                    </label>
                    {{ form.balance_lessons }}
                    {% if form.balance_lessons.errors %}
                        <div class="text-danger small">{{ form.balance_lessons.errors }}</div>
                    {% endif %}
                </div>
            </div>
            
            <div class="d-flex justify-content-end gap-2">
                <a href="{% url 'lessons:student_list' %}" class="btn btn-secondary">Отмена</a>
                <button type="submit" class="btn btn-primary">
                    <i class="bi bi-check-circle"></i> Сохранить
                </button>
            </div>
        </form>
    </div>
</div>
{% endblock %}

```


Создаю модуль отчётов и настраиваю админку:


```python
"""
Views для отчётов
"""
from django.views.generic import TemplateView
from django.db.models import Sum, Count, Q
from django.utils import timezone
from datetime import timedelta
from payments.models import Payment
from rent.models import Booking
from lessons.models import Lesson
from accounts.mixins import RoleRequiredMixin


class ReportsDashboardView(RoleRequiredMixin, TemplateView):
    """
    Главная страница отчётов
    """
    template_name = 'reports/dashboard.html'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        
        # Параметры фильтрации
        business_type = self.request.GET.get('business_type', '')
        period = self.request.GET.get('period', 'month')  # day, week, month, year
        
        today = timezone.now().date()
        
        # Определяем период
        if period == 'day':
            date_from = today
            date_to = today
        elif period == 'week':
            date_from = today - timedelta(days=7)
            date_to = today
        elif period == 'month':
            date_from = today.replace(day=1)
            date_to = today
        elif period == 'year':
            date_from = today.replace(month=1, day=1)
            date_to = today
        else:
            date_from = today.replace(day=1)
            date_to = today
        
        # Платежи
        payments_qs = Payment.objects.filter(
            created_at__date__gte=date_from,
            created_at__date__lte=date_to
        )
        
        if business_type:
            payments_qs = payments_qs.filter(business_type=business_type)
        
        # Статистика по платежам
        context['payments_total'] = payments_qs.aggregate(total=Sum('amount'))['total'] or 0
        context['payments_count'] = payments_qs.count()
        
        # По типам бизнеса
        context['payments_rent'] = payments_qs.filter(business_type='RENT').aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        context['payments_lessons'] = payments_qs.filter(business_type='LESSONS').aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        # По способам оплаты
        context['payments_cash'] = payments_qs.filter(method='CASH').aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        context['payments_sbp'] = payments_qs.filter(method='SBP').aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        # Статистика по аренде
        if business_type == '' or business_type == 'RENT':
            bookings_qs = Booking.objects.filter(
                date_from__lte=date_to,
                date_to__gte=date_from
            )
            context['bookings_count'] = bookings_qs.count()
            context['bookings_revenue'] = bookings_qs.filter(
                status__in=['PAID', 'COMPLETED']
            ).aggregate(total=Sum('price'))['total'] or 0
        
        # Статистика по обучению
        if business_type == '' or business_type == 'LESSONS':
            lessons_qs = Lesson.objects.filter(
                date__date__gte=date_from,
                date__date__lte=date_to
            )
            context['lessons_count'] = lessons_qs.count()
            context['lessons_revenue'] = lessons_qs.filter(
                is_paid=True
            ).aggregate(total=Sum('price'))['total'] or 0
        
        # Параметры фильтра
        context['business_type'] = business_type
        context['period'] = period
        context['date_from'] = date_from
        context['date_to'] = date_to
        
        return context

```

```python
"""
URLs для приложения reports
"""
from django.urls import path
from . import views

app_name = 'reports'

urlpatterns = [
    path('', views.ReportsDashboardView.as_view(), name='dashboard'),
]

```

```html
{% extends 'base.html' %}

{% block title %}Отчёты - CRM Система{% endblock %}

{% block content %}
<div class="d-flex justify-content-between align-items-center mb-4">
    <h1><i class="bi bi-graph-up"></i> Отчёты</h1>
</div>

<!-- Фильтры -->
<div class="card mb-4">
    <div class="card-body">
        <form method="get" class="row g-3">
            <div class="col-md-4">
                <select name="business_type" class="form-select">
                    <option value="">Все типы бизнеса</option>
                    <option value="RENT" {% if business_type == 'RENT' %}selected{% endif %}>Аренда</option>
                    <option value="LESSONS" {% if business_type == 'LESSONS' %}selected{% endif %}>Обучение</option>
                </select>
            </div>
            <div class="col-md-4">
                <select name="period" class="form-select">
                    <option value="day" {% if period == 'day' %}selected{% endif %}>День</option>
                    <option value="week" {% if period == 'week' %}selected{% endif %}>Неделя</option>
                    <option value="month" {% if period == 'month' %}selected{% endif %}>Месяц</option>
                    <option value="year" {% if period == 'year' %}selected{% endif %}>Год</option>
                </select>
            </div>
            <div class="col-md-2">
                <button type="submit" class="btn btn-primary w-100">
                    <i class="bi bi-search"></i> Применить
                </button>
            </div>
            <div class="col-md-2">
                <a href="{% url 'reports:dashboard' %}" class="btn btn-outline-secondary w-100">
                    <i class="bi bi-x-circle"></i> Сброс
                </a>
            </div>
        </form>
    </div>
</div>

<!-- Период -->
<div class="alert alert-info">
    <strong>Период:</strong> {{ date_from|date:"d.m.Y" }} - {{ date_to|date:"d.m.Y" }}
</div>

<!-- Общая статистика -->
<div class="row mb-4">
    <div class="col-md-3">
        <div class="card stat-card">
            <div class="card-body">
                <h5 class="card-title text-muted">Всего платежей</h5>
                <h2 class="mb-0">{{ payments_total|floatformat:0 }} ₽</h2>
                <small class="text-muted">Количество: {{ payments_count }}</small>
            </div>
        </div>
    </div>
    
    <div class="col-md-3">
        <div class="card stat-card rent">
            <div class="card-body">
                <h5 class="card-title text-muted">Аренда</h5>
                <h2 class="mb-0">{{ payments_rent|floatformat:0 }} ₽</h2>
                {% if bookings_count is not None %}
                <small class="text-muted">Бронирований: {{ bookings_count }}</small>
                {% endif %}
            </div>
        </div>
    </div>
    
    <div class="col-md-3">
        <div class="card stat-card lessons">
            <div class="card-body">
                <h5 class="card-title text-muted">Обучение</h5>
                <h2 class="mb-0">{{ payments_lessons|floatformat:0 }} ₽</h2>
                {% if lessons_count is not None %}
                <small class="text-muted">Уроков: {{ lessons_count }}</small>
                {% endif %}
            </div>
        </div>
    </div>
    
    <div class="col-md-3">
        <div class="card stat-card">
            <div class="card-body">
                <h5 class="card-title text-muted">Наличные</h5>
                <h2 class="mb-0">{{ payments_cash|floatformat:0 }} ₽</h2>
                <small class="text-muted">СБП: {{ payments_sbp|floatformat:0 }} ₽</small>
            </div>
        </div>
    </div>
</div>

<!-- Детальная статистика -->
<div class="row">
    <div class="col-md-6">
        <div class="card">
            <div class="card-header">
                <h5 class="mb-0">Статистика по аренде</h5>
            </div>
            <div class="card-body">
                {% if bookings_count is not None %}
                    <p><strong>Бронирований:</strong> {{ bookings_count }}</p>
                    <p><strong>Доход:</strong> {{ bookings_revenue|floatformat:2 }} ₽</p>
                {% else %}
                    <p class="text-muted">Выберите тип бизнеса "Аренда" для просмотра статистики</p>
                {% endif %}
            </div>
        </div>
    </div>
    
    <div class="col-md-6">
        <div class="card">
            <div class="card-header">
                <h5 class="mb-0">Статистика по обучению</h5>
            </div>
            <div class="card-body">
                {% if lessons_count is not None %}
                    <p><strong>Уроков:</strong> {{ lessons_count }}</p>
                    <p><strong>Доход:</strong> {{ lessons_revenue|floatformat:2 }} ₽</p>
                {% else %}
                    <p class="text-muted">Выберите тип бизнеса "Обучение" для просмотра статистики</p>
                {% endif %}
            </div>
        </div>
    </div>
</div>
{% endblock %}

```

```python
"""
Админка для accounts
"""
from django.contrib import admin
from django.contrib.auth.admin import UserAdmin as BaseUserAdmin
from .models import User


@admin.register(User)
class UserAdmin(BaseUserAdmin):
    """
    Админка для кастомной модели пользователя
    """
    list_display = ['username', 'email', 'full_name', 'role', 'phone', 'is_staff', 'is_active', 'date_joined']
    list_filter = ['role', 'is_staff', 'is_active', 'date_joined']
    search_fields = ['username', 'email', 'first_name', 'last_name', 'phone']
    
    fieldsets = BaseUserAdmin.fieldsets + (
        ('Дополнительная информация', {
            'fields': ('role', 'phone')
        }),
    )
    
    add_fieldsets = BaseUserAdmin.add_fieldsets + (
        ('Дополнительная информация', {
            'fields': ('role', 'phone', 'email', 'first_name', 'last_name')
        }),
    )
    
    def full_name(self, obj):
        return f"{obj.first_name} {obj.last_name}".strip() or obj.username
    full_name.short_description = 'Имя'

```

```python
"""
Админка для clients
"""
from django.contrib import admin
from .models import Client


@admin.register(Client)
class ClientAdmin(admin.ModelAdmin):
    list_display = ['full_name', 'phone', 'email', 'business_type', 'created_at']
    list_filter = ['business_type', 'created_at']
    search_fields = ['full_name', 'phone', 'email']
    readonly_fields = ['created_at', 'updated_at']

```

```python
"""
Админка для payments
"""
from django.contrib import admin
from .models import Payment


@admin.register(Payment)
class PaymentAdmin(admin.ModelAdmin):
    list_display = ['client', 'amount', 'method', 'business_type', 'created_at', 'created_by']
    list_filter = ['method', 'business_type', 'created_at']
    search_fields = ['client__full_name', 'client__phone']
    readonly_fields = ['created_at']

```

```python
"""
Админка для rent
"""
from django.contrib import admin
from .models import Booking


@admin.register(Booking)
class BookingAdmin(admin.ModelAdmin):
    list_display = ['client', 'date_from', 'date_to', 'price', 'status', 'guests_count', 'created_at']
    list_filter = ['status', 'date_from', 'created_at']
    search_fields = ['client__full_name', 'client__phone']
    readonly_fields = ['created_at', 'updated_at']

```

```python
"""
Админка для lessons
"""
from django.contrib import admin
from .models import Student, Lesson


@admin.register(Student)
class StudentAdmin(admin.ModelAdmin):
    list_display = ['client', 'balance_lessons', 'created_at']
    search_fields = ['client__full_name', 'client__phone']
    readonly_fields = ['created_at', 'updated_at']


@admin.register(Lesson)
class LessonAdmin(admin.ModelAdmin):
    list_display = ['student', 'date', 'price', 'is_paid', 'topic', 'created_at']
    list_filter = ['is_paid', 'date', 'created_at']
    search_fields = ['student__client__full_name', 'student__client__phone', 'topic']
    readonly_fields = ['created_at', 'updated_at']

```


Создаю инструкции для запуска и requirements.txt:


```pip-requirements
Django==4.2.7
psycopg2-binary==2.9.11

```

```markdown
# CRM Система для управления бизнесом

CRM-система для управления двумя бизнесами:
1. Посуточная аренда дома
2. Обучение (velevasss lessons)

## Технологический стек

- Python 3.11+
- Django 4.2.7
- Django ORM
- Django Templates
- Bootstrap 5
- SQLite (для разработки)
- PostgreSQL (для продакшена)

## Установка и запуск

### 1. Активация виртуального окружения

```bash
cd crm
.\venv\Scripts\Activate.ps1  # Windows PowerShell
# или
source venv/bin/activate  # Linux/Mac
```

### 2. Установка зависимостей

```bash
pip install -r requirements.txt
```

### 3. Применение миграций

```bash
python manage.py makemigrations
python manage.py migrate
```

### 4. Создание суперпользователя

```bash
python manage.py createsuperuser
```

При создании суперпользователя укажите:
- Username: admin
- Email: (опционально)
- Password: (укажите пароль)
- Role: ADMIN (можно выбрать в админке после создания)

### 5. Запуск сервера разработки

```bash
python manage.py runserver
```

Система будет доступна по адресу: http://localhost:8000

## Структура проекта

```
crm/
├── accounts/          # Управление пользователями и авторизация
├── clients/           # Управление клиентами
├── payments/          # Управление платежами
├── rent/             # Модуль аренды
├── lessons/          # Модуль обучения
├── reports/          # Отчёты
└── crm_project/      # Настройки проекта
```

## Роли пользователей

- **ADMIN** — полный доступ ко всем модулям
- **MANAGER** — доступ к аренде и платежам
- **TEACHER** — доступ к урокам и ученикам

## Основные функции

### Клиенты
- Создание, редактирование, удаление клиентов
- Фильтрация по типу бизнеса
- Поиск по имени, телефону, email

### Платежи
- Учёт всех платежей
- Фильтрация по типу бизнеса, дате, способу оплаты
- Статистика по платежам

### Аренда
- Управление бронированиями
- Отслеживание статусов (Забронировано, Оплачено, Отменено, Завершено)
- Расчёт количества ночей

### Обучение
- Управление учениками
- Учёт баланса уроков
- Создание и отслеживание уроков
- Отметка оплаты уроков

### Отчёты
- Доходы за день/неделю/месяц/год
- Разделение по типам бизнеса
- Статистика по способам оплаты

## Настройка для продакшена

### 1. Изменить настройки базы данных в `crm_project/settings.py`:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'crm_db',
        'USER': 'your_user',
        'PASSWORD': 'your_password',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

### 2. Изменить SECRET_KEY:

```python
SECRET_KEY = 'your-secret-key-here'
```

### 3. Установить DEBUG = False:

```python
DEBUG = False
ALLOWED_HOSTS = ['your-domain.com']
```

### 4. Собрать статические файлы:

```bash
python manage.py collectstatic
```

## Доступ к админ-панели

Админ-панель доступна по адресу: http://localhost:8000/admin/

Используйте учётные данные суперпользователя для входа.

## Разработка

Проект следует стандартам PEP8 и лучшим практикам Django:
- Использование Class-Based Views
- Разделение ответственности (models, views, forms, templates)
- Валидация форм
- Контроль доступа через декораторы и mixins

## Поддержка

При возникновении проблем проверьте:
1. Правильность активации виртуального окружения
2. Применение всех миграций
3. Наличие всех зависимостей в requirements.txt

```


Применяю миграции и проверяю ошибки:



Исправляю небольшие проблемы в шаблонах и обновляю компонент выбора роли:


```html
{% extends 'base.html' %}

{% block title %}Главная - CRM Система{% endblock %}

{% block content %}
<div class="d-flex justify-content-between align-items-center mb-4">
    <h1><i class="bi bi-speedometer2"></i> Главная</h1>
    <div>
        <span class="badge bg-primary">{{ user.get_role_display }}</span>
    </div>
</div>

<!-- Статистика -->
<div class="row mb-4">
    <div class="col-md-3">
        <div class="card stat-card">
            <div class="card-body">
                <h5 class="card-title text-muted">Всего клиентов</h5>
                <h2 class="mb-0">{{ total_clients }}</h2>
                <small class="text-muted">
                    Аренда: {{ total_clients_rent }} | Обучение: {{ total_clients_lessons }}
                </small>
            </div>
        </div>
    </div>
    
    <div class="col-md-3">
        <div class="card stat-card rent">
            <div class="card-body">
                <h5 class="card-title text-muted">Платежи сегодня</h5>
                <h2 class="mb-0">{{ payments_today|default:0|floatformat:0 }} ₽</h2>
            </div>
        </div>
    </div>
    
    <div class="col-md-3">
        <div class="card stat-card lessons">
            <div class="card-body">
                <h5 class="card-title text-muted">Платежи за месяц</h5>
                <h2 class="mb-0">{{ payments_month|floatformat:0 }} ₽</h2>
            </div>
        </div>
    </div>
    
    <div class="col-md-3">
        <div class="card stat-card">
            <div class="card-body">
                <h5 class="card-title text-muted">Активные бронирования</h5>
                <h2 class="mb-0">{{ active_bookings }}</h2>
            </div>
        </div>
    </div>
</div>

<div class="row">
    <!-- Ближайшие уроки -->
    {% if user.has_lessons_access %}
    <div class="col-md-6">
        <div class="card">
            <div class="card-header">
                <h5 class="mb-0"><i class="bi bi-book"></i> Ближайшие уроки</h5>
            </div>
            <div class="card-body">
                {% if upcoming_lessons %}
                    <div class="list-group list-group-flush">
                        {% for lesson in upcoming_lessons %}
                        <div class="list-group-item">
                            <div class="d-flex justify-content-between">
                                <div>
                                    <strong>{{ lesson.student.client.full_name }}</strong><br>
                                    <small class="text-muted">{{ lesson.date|date:"d.m.Y H:i" }}</small>
                                </div>
                                <div class="text-end">
                                    <span class="badge {% if lesson.is_paid %}bg-success{% else %}bg-warning{% endif %}">
                                        {% if lesson.is_paid %}Оплачено{% else %}Не оплачено{% endif %}
                                    </span>
                                </div>
                            </div>
                        </div>
                        {% endfor %}
                    </div>
                {% else %}
                    <p class="text-muted">Нет предстоящих уроков</p>
                {% endif %}
            </div>
        </div>
    </div>
    {% endif %}
    
    <!-- Быстрые действия -->
    <div class="col-md-6">
        <div class="card">
            <div class="card-header">
                <h5 class="mb-0"><i class="bi bi-lightning"></i> Быстрые действия</h5>
            </div>
            <div class="card-body">
                <div class="d-grid gap-2">
                    {% if user.has_rent_access %}
                    <a href="{% url 'rent:booking_create' %}" class="btn btn-outline-primary">
                        <i class="bi bi-plus-circle"></i> Новое бронирование
                    </a>
                    {% endif %}
                    
                    {% if user.has_lessons_access %}
                    <a href="{% url 'lessons:lesson_create' %}" class="btn btn-outline-primary">
                        <i class="bi bi-plus-circle"></i> Новый урок
                    </a>
                    {% endif %}
                    
                    <a href="{% url 'clients:client_create' %}" class="btn btn-outline-primary">
                        <i class="bi bi-person-plus"></i> Новый клиент
                    </a>
                    
                    <a href="{% url 'payments:payment_create' %}" class="btn btn-outline-primary">
                        <i class="bi bi-cash-coin"></i> Новый платёж
                    </a>
                </div>
            </div>
        </div>
    </div>
</div>
{% endblock %}


```

```html
{% extends 'base.html' %}

{% block title %}Главная - CRM Система{% endblock %}

{% block content %}
<div class="d-flex justify-content-between align-items-center mb-4">
    <h1><i class="bi bi-speedometer2"></i> Главная</h1>
    <div>
        <span class="badge bg-primary">{{ user.get_role_display }}</span>
    </div>
</div>

<!-- Статистика -->
<div class="row mb-4">
    <div class="col-md-3">
        <div class="card stat-card">
            <div class="card-body">
                <h5 class="card-title text-muted">Всего клиентов</h5>
                <h2 class="mb-0">{{ total_clients }}</h2>
                <small class="text-muted">
                    Аренда: {{ total_clients_rent }} | Обучение: {{ total_clients_lessons }}
                </small>
            </div>
        </div>
    </div>
    
    <div class="col-md-3">
        <div class="card stat-card rent">
            <div class="card-body">
                <h5 class="card-title text-muted">Платежи сегодня</h5>
                <h2 class="mb-0">{{ payments_today|default:0|floatformat:0 }} ₽</h2>
            </div>
        </div>
    </div>
    
    <div class="col-md-3">
        <div class="card stat-card lessons">
            <div class="card-body">
                <h5 class="card-title text-muted">Платежи за месяц</h5>
                <h2 class="mb-0">{{ payments_month|default:0|floatformat:0 }} ₽</h2>
            </div>
        </div>
    </div>
    
    <div class="col-md-3">
        <div class="card stat-card">
            <div class="card-body">
                <h5 class="card-title text-muted">Активные бронирования</h5>
                <h2 class="mb-0">{{ active_bookings }}</h2>
            </div>
        </div>
    </div>
</div>

<div class="row">
    <!-- Ближайшие уроки -->
    {% if user.has_lessons_access %}
    <div class="col-md-6">
        <div class="card">
            <div class="card-header">
                <h5 class="mb-0"><i class="bi bi-book"></i> Ближайшие уроки</h5>
            </div>
            <div class="card-body">
                {% if upcoming_lessons %}
                    <div class="list-group list-group-flush">
                        {% for lesson in upcoming_lessons %}
                        <div class="list-group-item">
                            <div class="d-flex justify-content-between">
                                <div>
                                    <strong>{{ lesson.student.client.full_name }}</strong><br>
                                    <small class="text-muted">{{ lesson.date|date:"d.m.Y H:i" }}</small>
                                </div>
                                <div class="text-end">
                                    <span class="badge {% if lesson.is_paid %}bg-success{% else %}bg-warning{% endif %}">
                                        {% if lesson.is_paid %}Оплачено{% else %}Не оплачено{% endif %}
                                    </span>
                                </div>
                            </div>
                        </div>
                        {% endfor %}
                    </div>
                {% else %}
                    <p class="text-muted">Нет предстоящих уроков</p>
                {% endif %}
            </div>
        </div>
    </div>
    {% endif %}
    
    <!-- Быстрые действия -->
    <div class="col-md-6">
        <div class="card">
            <div class="card-header">
                <h5 class="mb-0"><i class="bi bi-lightning"></i> Быстрые действия</h5>
            </div>
            <div class="card-body">
                <div class="d-grid gap-2">
                    {% if user.has_rent_access %}
                    <a href="{% url 'rent:booking_create' %}" class="btn btn-outline-primary">
                        <i class="bi bi-plus-circle"></i> Новое бронирование
                    </a>
                    {% endif %}
                    
                    {% if user.has_lessons_access %}
                    <a href="{% url 'lessons:lesson_create' %}" class="btn btn-outline-primary">
                        <i class="bi bi-plus-circle"></i> Новый урок
                    </a>
                    {% endif %}
                    
                    <a href="{% url 'clients:client_create' %}" class="btn btn-outline-primary">
                        <i class="bi bi-person-plus"></i> Новый клиент
                    </a>
                    
                    <a href="{% url 'payments:payment_create' %}" class="btn btn-outline-primary">
                        <i class="bi bi-cash-coin"></i> Новый платёж
                    </a>
                </div>
            </div>
        </div>
    </div>
</div>
{% endblock %}


```


Создаю файл с инструкциями по быстрому старту:


```markdown
# Быстрый старт CRM системы

## Шаг 1: Активация виртуального окружения

```bash
cd crm
.\venv\Scripts\Activate.ps1  # Windows
```

## Шаг 2: Применение миграций (уже выполнено)

```bash
python manage.py migrate
```

## Шаг 3: Создание суперпользователя

```bash
python manage.py createsuperuser
```

Введите:
- Username: `admin`
- Password: (любой пароль)
- Email: (опционально)

После создания зайдите в админку (http://localhost:8000/admin/) и измените роль пользователя на `ADMIN`.

## Шаг 4: Запуск сервера

```bash
python manage.py runserver
```

## Шаг 5: Доступ к системе

1. Откройте браузер: http://localhost:8000
2. Войдите с учётными данными суперпользователя
3. Начните работу!

## Создание тестовых пользователей

В админ-панели (http://localhost:8000/admin/) можно создать пользователей с разными ролями:

- **ADMIN** - полный доступ
- **MANAGER** - доступ к аренде и платежам
- **TEACHER** - доступ к обучению

## Тестовые данные

После входа в систему:
1. Создайте клиентов (Клиенты → Новый клиент)
2. Создайте бронирования (Аренда → Новое бронирование)
3. Создайте учеников (Обучение → Ученики → Новый ученик)
4. Создайте уроки (Обучение → Новый урок)
5. Добавьте платежи (Платежи → Новый платёж)
6. Просмотрите отчёты (Отчёты)

## Важно

- Для работы модуля аренды нужны клиенты с типом бизнеса "RENT"
- Для работы модуля обучения нужны клиенты с типом бизнеса "LESSONS"
- Ученик создаётся на основе клиента с типом "LESSONS"

```


Проверяю финальное состояние проекта:



## Выполнено

### 1. Выбор роли на главной странице
- Добавлен компонент `UserRoleSelector` для выбора между "Обычный пользователь" и "Предприниматель"
- При выборе "Предприниматель" происходит редирект на Django CRM (http://localhost:8000)

### 2. Django CRM система

**Структура проекта:**
- 6 приложений: `accounts`, `clients`, `payments`, `rent`, `lessons`, `reports`
- Кастомная модель User с ролями (ADMIN, MANAGER, TEACHER)
- Все модели данных созданы и мигрированы

**Модели данных:**
- `Client` — клиенты (общие для обоих бизнесов)
- `Payment` — платежи (общие)
- `Booking` — бронирования (аренда)
- `Student` — ученики (обучение)
- `Lesson` — уроки (обучение)

**Система доступа:**
- Декораторы и mixins для контроля доступа
- Разграничение по ролям
- ADMIN — полный доступ
- MANAGER — аренда и платежи
- TEACHER — обучение

**CRUD операции:**
- Клиенты: создание, редактирование, удаление, поиск
- Платежи: полный CRUD с фильтрацией
- Аренда: управление бронированиями со статусами
- Обучение: управление учениками и уроками

**Отчёты:**
- Доходы за день/неделю/месяц/год
- Разделение по типам бизнеса
- Статистика по способам оплаты

**Интерфейс:**
- Bootstrap 5
- Адаптивная вёрстка
- Навигация с боковым меню
- Дашборд со статистикой

**Админ-панель:**
- Настроена для всех моделей
- Удобное управление данными

### 3. Документация
- `README.md` — полная документация
- `QUICKSTART.md` — быстрый старт
- `requirements.txt` — зависимости

## Запуск

1. Активируйте виртуальное окружение:
   ```bash
   cd crm
   .\venv\Scripts\Activate.ps1
   ```

2. Создайте суперпользователя:
   ```bash
   python manage.py createsuperuser
   ```

3. Запустите сервер:
   ```bash
   python manage.py runserver
   ```

4. Откройте http://localhost:8000

Система готова к использованию. Все миграции применены, код соответствует стандартам Django и PEP8.

```shellscript
   cd crm
   .\venv\Scripts\Activate.ps1
```

```shellscript
   python manage.py createsuperuser
```

```shellscript
   python manage.py runserver
```

---

**User**

---

## 📅 Календарь аренды и синхронизация с внешними сервисами

Для модуля посуточной аренды необходимо реализовать календарь бронирований
с возможностью импорта занятых дат из внешних сервисов:

- Авито
- Циан
- Суточно.ру

### 🔗 Формат синхронизации:
- Использовать стандарт iCalendar (.ics)
- Импорт по URL (пользователь вставляет ссылку)
- Только чтение (one-way sync)

---

## 📦 Модели данных:

ExternalCalendar:
- name (AVITO / CIAN / SUTOCHNO)
- ics_url
- last_sync
- is_active

ExternalBooking:
- external_calendar (FK)
- uid (уникальный ID события из iCal)
- date_from
- date_to

---

## 🔄 Логика синхронизации:
- Скачать .ics по URL
- Распарсить события
- Использовать uid для предотвращения дубликатов
- Обновлять и удалять записи при повторной синхронизации
- Учитывать часовые пояса

---

## 🛑 Бизнес-правила:
- Если дата занята во внешнем календаре — она считается занятой в системе
- Внутреннее бронирование не может пересекаться с внешними
- Внешние бронирования нельзя редактировать вручную

---

## 🖥 Интерфейс:
- Календарь бронирований (месяц / неделя)
- Цветовая индикация:
  - Внутренние бронирования
  - Внешние источники
- Возможность ручного запуска синхронизации
- Отображение источника бронирования

---

## ⚙️ Технические требования:
- Использовать python-библиотеку для iCal (например, icalendar)
- Логировать ошибки синхронизации
- Код должен быть расширяемым (добавление новых сервисов без переписывания логики)

Реализовать решение так, как это делается в коммерческих PMS/CRM-системах.


---

**Cursor**


Добавляю календарь аренды с синхронизацией внешних сервисов через iCalendar. Начинаю с моделей и логики синхронизации.



Добавляю модели для внешних календарей и логику синхронизации:


```python
"""
Модели аренды
"""
from django.db import models
from django.core.validators import MinValueValidator
from django.utils import timezone
from clients.models import Client


class Booking(models.Model):
    """
    Модель бронирования (аренда дома)
    """
    class BookingStatus(models.TextChoices):
        BOOKED = 'BOOKED', 'Забронировано'
        PAID = 'PAID', 'Оплачено'
        CANCELED = 'CANCELED', 'Отменено'
        COMPLETED = 'COMPLETED', 'Завершено'
    
    client = models.ForeignKey(
        Client,
        on_delete=models.CASCADE,
        related_name='bookings',
        verbose_name='Клиент'
    )
    
    date_from = models.DateField(
        verbose_name='Дата заезда'
    )
    
    date_to = models.DateField(
        verbose_name='Дата выезда'
    )
    
    price = models.DecimalField(
        max_digits=10,
        decimal_places=2,
        validators=[MinValueValidator(0)],
        verbose_name='Цена'
    )
    
    status = models.CharField(
        max_length=10,
        choices=BookingStatus.choices,
        default=BookingStatus.BOOKED,
        verbose_name='Статус'
    )
    
    guests_count = models.PositiveIntegerField(
        default=1,
        verbose_name='Количество гостей'
    )
    
    notes = models.TextField(
        blank=True,
        null=True,
        verbose_name='Заметки'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        verbose_name='Дата создания'
    )
    
    updated_at = models.DateTimeField(
        auto_now=True,
        verbose_name='Дата обновления'
    )
    
    created_by = models.ForeignKey(
        'accounts.User',
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        verbose_name='Создал'
    )
    
    class Meta:
        verbose_name = 'Бронирование'
        verbose_name_plural = 'Бронирования'
        ordering = ['-date_from', '-created_at']
        indexes = [
            models.Index(fields=['date_from', 'date_to']),
            models.Index(fields=['status']),
        ]
    
    def __str__(self):
        return f"{self.client.full_name} - {self.date_from} / {self.date_to}"
    
    def get_nights_count(self):
        """Получить количество ночей"""
        return (self.date_to - self.date_from).days
    
    def is_active(self):
        """Проверка, является ли бронирование активным"""
        today = timezone.now().date()
        return (
            self.status in [self.BookingStatus.BOOKED, self.BookingStatus.PAID] and
            self.date_to >= today
        )
    
    def clean(self):
        """Валидация дат"""
        from django.core.exceptions import ValidationError
        if self.date_from and self.date_to:
            if self.date_to <= self.date_from:
                raise ValidationError('Дата выезда должна быть позже даты заезда')
    
    def has_date_conflict(self, check_date_from=None, check_date_to=None):
        """
        Проверка пересечения дат с другими активными бронированиями
        """
        from django.db.models import Q
        
        date_from = check_date_from or self.date_from
        date_to = check_date_to or self.date_to
        
        # Проверяем пересечения с внутренними бронированиями
        conflicting_bookings = Booking.objects.filter(
            Q(status__in=[self.BookingStatus.BOOKED, self.BookingStatus.PAID]),
            Q(date_from__lt=date_to, date_to__gt=date_from)
        )
        
        # Исключаем текущее бронирование при редактировании
        if self.pk:
            conflicting_bookings = conflicting_bookings.exclude(pk=self.pk)
        
        if conflicting_bookings.exists():
            return True
        
        # Проверяем пересечения с внешними бронированиями
        from .models import ExternalBooking
        conflicting_external = ExternalBooking.objects.filter(
            external_calendar__is_active=True,
            date_from__lt=date_to,
            date_to__gt=date_from
        )
        
        return conflicting_external.exists()


class ExternalCalendar(models.Model):
    """
    Модель внешнего календаря для синхронизации
    """
    class CalendarSource(models.TextChoices):
        AVITO = 'AVITO', 'Авито'
        CIAN = 'CIAN', 'Циан'
        SUTOCHNO = 'SUTOCHNO', 'Суточно.ру'
        OTHER = 'OTHER', 'Другое'
    
    name = models.CharField(
        max_length=20,
        choices=CalendarSource.choices,
        verbose_name='Источник'
    )
    
    ics_url = models.URLField(
        max_length=500,
        verbose_name='URL календаря (.ics)'
    )
    
    last_sync = models.DateTimeField(
        null=True,
        blank=True,
        verbose_name='Последняя синхронизация'
    )
    
    is_active = models.BooleanField(
        default=True,
        verbose_name='Активен'
    )
    
    sync_interval_minutes = models.PositiveIntegerField(
        default=60,
        verbose_name='Интервал синхронизации (минуты)'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        verbose_name='Дата создания'
    )
    
    updated_at = models.DateTimeField(
        auto_now=True,
        verbose_name='Дата обновления'
    )
    
    class Meta:
        verbose_name = 'Внешний календарь'
        verbose_name_plural = 'Внешние календари'
        ordering = ['-created_at']
    
    def __str__(self):
        return f"{self.get_name_display()} - {self.ics_url[:50]}"
    
    def needs_sync(self):
        """Проверка необходимости синхронизации"""
        if not self.last_sync or not self.is_active:
            return True
        
        from django.utils import timezone
        from datetime import timedelta
        
        next_sync = self.last_sync + timedelta(minutes=self.sync_interval_minutes)
        return timezone.now() >= next_sync


class ExternalBooking(models.Model):
    """
    Модель бронирования из внешнего календаря
    """
    external_calendar = models.ForeignKey(
        ExternalCalendar,
        on_delete=models.CASCADE,
        related_name='bookings',
        verbose_name='Внешний календарь'
    )
    
    uid = models.CharField(
        max_length=255,
        unique=True,
        verbose_name='Уникальный ID события'
    )
    
    date_from = models.DateField(
        verbose_name='Дата заезда'
    )
    
    date_to = models.DateField(
        verbose_name='Дата выезда'
    )
    
    summary = models.CharField(
        max_length=500,
        blank=True,
        null=True,
        verbose_name='Описание'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        verbose_name='Дата создания'
    )
    
    updated_at = models.DateTimeField(
        auto_now=True,
        verbose_name='Дата обновления'
    )
    
    class Meta:
        verbose_name = 'Внешнее бронирование'
        verbose_name_plural = 'Внешние бронирования'
        ordering = ['-date_from']
        indexes = [
            models.Index(fields=['date_from', 'date_to']),
            models.Index(fields=['uid']),
        ]
        unique_together = [['external_calendar', 'uid']]
    
    def __str__(self):
        return f"{self.external_calendar.get_name_display()} - {self.date_from} / {self.date_to}"

```

```python
"""
Сервис синхронизации внешних календарей через iCalendar
"""
import logging
from datetime import datetime, date
from typing import List, Dict, Optional
from urllib.parse import urlparse
import requests
from icalendar import Calendar
from django.utils import timezone
from django.core.exceptions import ValidationError
from pytz import UTC
from .models import ExternalCalendar, ExternalBooking

logger = logging.getLogger(__name__)


class CalendarSyncService:
    """
    Сервис для синхронизации календарей через iCalendar
    """
    
    def __init__(self, calendar: ExternalCalendar):
        self.calendar = calendar
    
    def sync(self) -> Dict[str, int]:
        """
        Синхронизация календаря
        
        Returns:
            dict: Статистика синхронизации {'added': int, 'updated': int, 'deleted': int}
        """
        if not self.calendar.is_active:
            logger.warning(f"Календарь {self.calendar.id} неактивен, пропускаем синхронизацию")
            return {'added': 0, 'updated': 0, 'deleted': 0}
        
        try:
            # Скачиваем календарь
            ics_data = self._download_calendar()
            if not ics_data:
                return {'added': 0, 'updated': 0, 'deleted': 0}
            
            # Парсим события
            events = self._parse_events(ics_data)
            
            # Синхронизируем
            stats = self._sync_events(events)
            
            # Обновляем время последней синхронизации
            self.calendar.last_sync = timezone.now()
            self.calendar.save(update_fields=['last_sync'])
            
            logger.info(
                f"Синхронизация календаря {self.calendar.id} завершена: "
                f"добавлено {stats['added']}, обновлено {stats['updated']}, удалено {stats['deleted']}"
            )
            
            return stats
            
        except Exception as e:
            logger.error(f"Ошибка синхронизации календаря {self.calendar.id}: {str(e)}", exc_info=True)
            raise
    
    def _download_calendar(self) -> Optional[bytes]:
        """
        Скачивание календаря по URL
        
        Returns:
            bytes: Данные календаря или None при ошибке
        """
        try:
            response = requests.get(
                self.calendar.ics_url,
                timeout=30,
                headers={
                    'User-Agent': 'CRM-System/1.0'
                }
            )
            response.raise_for_status()
            return response.content
            
        except requests.exceptions.RequestException as e:
            logger.error(f"Ошибка загрузки календаря {self.calendar.ics_url}: {str(e)}")
            raise ValidationError(f"Не удалось загрузить календарь: {str(e)}")
    
    def _parse_events(self, ics_data: bytes) -> List[Dict]:
        """
        Парсинг событий из iCalendar
        
        Args:
            ics_data: Данные календаря в формате iCalendar
            
        Returns:
            list: Список событий с полями uid, dtstart, dtend, summary
        """
        events = []
        
        try:
            cal = Calendar.from_ical(ics_data)
            
            for component in cal.walk():
                if component.name == "VEVENT":
                    # Получаем UID
                    uid = str(component.get('uid', ''))
                    if not uid:
                        logger.warning("Событие без UID, пропускаем")
                        continue
                    
                    # Получаем даты
                    dtstart = component.get('dtstart')
                    dtend = component.get('dtend')
                    
                    if not dtstart or not dtend:
                        logger.warning(f"Событие {uid} без дат, пропускаем")
                        continue
                    
                    # Преобразуем в datetime/date
                    start_dt = dtstart.dt
                    end_dt = dtend.dt
                    
                    # Если это datetime, конвертируем в date
                    if isinstance(start_dt, datetime):
                        # Учитываем часовой пояс
                        if start_dt.tzinfo is None:
                            start_dt = UTC.localize(start_dt)
                        start_date = start_dt.astimezone(timezone.get_current_timezone()).date()
                    else:
                        start_date = start_dt
                    
                    if isinstance(end_dt, datetime):
                        if end_dt.tzinfo is None:
                            end_dt = UTC.localize(end_dt)
                        end_date = end_dt.astimezone(timezone.get_current_timezone()).date()
                    else:
                        end_date = end_dt
                    
                    # Получаем описание
                    summary = str(component.get('summary', ''))
                    
                    events.append({
                        'uid': uid,
                        'date_from': start_date,
                        'date_to': end_date,
                        'summary': summary
                    })
            
            logger.info(f"Распарсено {len(events)} событий из календаря {self.calendar.id}")
            
        except Exception as e:
            logger.error(f"Ошибка парсинга календаря {self.calendar.id}: {str(e)}", exc_info=True)
            raise ValidationError(f"Ошибка парсинга календаря: {str(e)}")
        
        return events
    
    def _sync_events(self, events: List[Dict]) -> Dict[str, int]:
        """
        Синхронизация событий с базой данных
        
        Args:
            events: Список событий из календаря
            
        Returns:
            dict: Статистика синхронизации
        """
        stats = {'added': 0, 'updated': 0, 'deleted': 0}
        
        # Получаем существующие UID из базы
        existing_uids = set(
            ExternalBooking.objects.filter(
                external_calendar=self.calendar
            ).values_list('uid', flat=True)
        )
        
        # Получаем UID из новых событий
        new_uids = {event['uid'] for event in events}
        
        # Удаляем события, которых больше нет в календаре
        uids_to_delete = existing_uids - new_uids
        if uids_to_delete:
            deleted_count = ExternalBooking.objects.filter(
                external_calendar=self.calendar,
                uid__in=uids_to_delete
            ).delete()[0]
            stats['deleted'] = deleted_count
        
        # Создаём или обновляем события
        for event in events:
            uid = event['uid']
            booking, created = ExternalBooking.objects.update_or_create(
                external_calendar=self.calendar,
                uid=uid,
                defaults={
                    'date_from': event['date_from'],
                    'date_to': event['date_to'],
                    'summary': event['summary'][:500] if event['summary'] else ''
                }
            )
            
            if created:
                stats['added'] += 1
            else:
                stats['updated'] += 1
        
        return stats


def sync_all_calendars():
    """
    Синхронизация всех активных календарей, которым нужна синхронизация
    """
    calendars = ExternalCalendar.objects.filter(is_active=True)
    results = []
    
    for calendar in calendars:
        if calendar.needs_sync():
            try:
                service = CalendarSyncService(calendar)
                stats = service.sync()
                results.append({
                    'calendar': calendar,
                    'success': True,
                    'stats': stats
                })
            except Exception as e:
                logger.error(f"Ошибка синхронизации календаря {calendar.id}: {str(e)}")
                results.append({
                    'calendar': calendar,
                    'success': False,
                    'error': str(e)
                })
    
    return results

```

```python
"""
Формы для аренды
"""
from django import forms
from .models import Booking
from clients.models import Client


class BookingForm(forms.ModelForm):
    """
    Форма для создания/редактирования бронирования
    """
    class Meta:
        model = Booking
        fields = ['client', 'date_from', 'date_to', 'price', 'status', 'guests_count', 'notes']
        widgets = {
            'client': forms.Select(attrs={
                'class': 'form-select'
            }),
            'date_from': forms.DateInput(attrs={
                'class': 'form-control',
                'type': 'date'
            }),
            'date_to': forms.DateInput(attrs={
                'class': 'form-control',
                'type': 'date'
            }),
            'price': forms.NumberInput(attrs={
                'class': 'form-control',
                'step': '0.01',
                'min': '0'
            }),
            'status': forms.Select(attrs={
                'class': 'form-select'
            }),
            'guests_count': forms.NumberInput(attrs={
                'class': 'form-control',
                'min': '1'
            }),
            'notes': forms.Textarea(attrs={
                'class': 'form-control',
                'rows': 3,
                'placeholder': 'Дополнительная информация'
            }),
        }
        labels = {
            'client': 'Клиент',
            'date_from': 'Дата заезда',
            'date_to': 'Дата выезда',
            'price': 'Цена',
            'status': 'Статус',
            'guests_count': 'Количество гостей',
            'notes': 'Заметки',
        }
    
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.fields['client'].queryset = Client.objects.filter(business_type='RENT').order_by('full_name')
    
    def clean(self):
        cleaned_data = super().clean()
        date_from = cleaned_data.get('date_from')
        date_to = cleaned_data.get('date_to')
        
        if date_from and date_to:
            if date_to <= date_from:
                raise forms.ValidationError('Дата выезда должна быть позже даты заезда')
            
            # Проверка пересечений с другими бронированиями
            instance = self.instance
            if instance.has_date_conflict(date_from, date_to):
                raise forms.ValidationError(
                    'Выбранные даты пересекаются с существующим бронированием '
                    '(внутренним или из внешнего календаря)'
                )
        
        return cleaned_data


```

```python
"""
Views для календаря бронирований
"""
from django.views.generic import TemplateView
from django.contrib import messages
from django.utils import timezone
from datetime import datetime, timedelta
from calendar import monthrange
from .models import Booking, ExternalBooking
from accounts.mixins import RentAccessMixin


class CalendarView(RentAccessMixin, TemplateView):
    """
    Календарный вид бронирований
    """
    template_name = 'rent/calendar.html'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        
        # Получаем параметры даты
        year = int(self.request.GET.get('year', timezone.now().year))
        month = int(self.request.GET.get('month', timezone.now().month))
        view_type = self.request.GET.get('view', 'month')  # month или week
        
        context['year'] = year
        context['month'] = month
        context['view_type'] = view_type
        
        # Вычисляем диапазон дат
        if view_type == 'month':
            first_day = datetime(year, month, 1).date()
            last_day = datetime(year, month, monthrange(year, month)[1]).date()
        else:  # week
            today = timezone.now().date()
            # Находим понедельник текущей недели
            days_since_monday = today.weekday()
            first_day = today - timedelta(days=days_since_monday)
            last_day = first_day + timedelta(days=6)
            context['week_start'] = first_day
        
        context['date_from'] = first_day
        context['date_to'] = last_day
        
        # Получаем внутренние бронирования
        internal_bookings = Booking.objects.filter(
            date_from__lte=last_day,
            date_to__gte=first_day,
            status__in=[Booking.BookingStatus.BOOKED, Booking.BookingStatus.PAID]
        ).select_related('client')
        
        # Получаем внешние бронирования
        external_bookings = ExternalBooking.objects.filter(
            external_calendar__is_active=True,
            date_from__lte=last_day,
            date_to__gte=first_day
        ).select_related('external_calendar')
        
        # Формируем календарную сетку
        calendar_data = self._build_calendar_grid(
            first_day, last_day, view_type,
            internal_bookings, external_bookings
        )
        
        context['calendar_data'] = calendar_data
        context['internal_bookings'] = list(internal_bookings)
        context['external_bookings'] = list(external_bookings)
        
        # Навигация
        if view_type == 'month':
            prev_month = month - 1
            prev_year = year
            if prev_month == 0:
                prev_month = 12
                prev_year -= 1
            
            next_month = month + 1
            next_year = year
            if next_month == 13:
                next_month = 1
                next_year += 1
            
            context['prev_url'] = f"?year={prev_year}&month={prev_month}&view=month"
            context['next_url'] = f"?year={next_year}&month={next_month}&view=month"
        else:
            prev_week = first_day - timedelta(days=7)
            next_week = first_day + timedelta(days=7)
            context['prev_url'] = f"?year={prev_week.year}&month={prev_week.month}&day={prev_week.day}&view=week"
            context['next_url'] = f"?year={next_week.year}&month={next_week.month}&day={next_week.day}&view=week"
        
        return context
    
    def _build_calendar_grid(self, first_day, last_day, view_type, internal_bookings, external_bookings):
        """
        Построение календарной сетки с бронированиями
        """
        calendar_data = []
        current_date = first_day
        
        # Создаём словари для быстрого поиска
        internal_by_date = {}
        for booking in internal_bookings:
            date = booking.date_from
            while date <= booking.date_to:
                if date not in internal_by_date:
                    internal_by_date[date] = []
                internal_by_date[date].append(booking)
                date += timedelta(days=1)
        
        external_by_date = {}
        for booking in external_bookings:
            date = booking.date_from
            while date <= booking.date_to:
                if date not in external_by_date:
                    external_by_date[date] = []
                external_by_date[date].append(booking)
                date += timedelta(days=1)
        
        # Формируем сетку
        if view_type == 'month':
            # Месячный вид
            first_weekday = first_day.weekday()
            # Начинаем с понедельника предыдущей недели, если нужно
            start_date = first_day - timedelta(days=first_weekday)
            
            week = []
            current = start_date
            end_date = last_day + timedelta(days=(6 - last_day.weekday()))
            
            while current <= end_date:
                week.append({
                    'date': current,
                    'is_current_month': first_day <= current <= last_day,
                    'is_today': current == timezone.now().date(),
                    'internal_bookings': internal_by_date.get(current, []),
                    'external_bookings': external_by_date.get(current, []),
                    'is_blocked': current in external_by_date or (
                        current in internal_by_date and
                        any(b.status == Booking.BookingStatus.PAID for b in internal_by_date[current])
                    )
                })
                
                if len(week) == 7:
                    calendar_data.append(week)
                    week = []
                
                current += timedelta(days=1)
            
            if week:
                calendar_data.append(week)
        else:
            # Недельный вид
            for i in range(7):
                date = first_day + timedelta(days=i)
                calendar_data.append({
                    'date': date,
                    'is_today': date == timezone.now().date(),
                    'internal_bookings': internal_by_date.get(date, []),
                    'external_bookings': external_by_date.get(date, []),
                    'is_blocked': date in external_by_date or (
                        date in internal_by_date and
                        any(b.status == Booking.BookingStatus.PAID for b in internal_by_date[date])
                    )
                })
        
        return calendar_data

```


Исправляю ошибки и добавляю views для управления внешними календарями:


```python
"""
Модели аренды
"""
from django.db import models
from django.core.validators import MinValueValidator
from django.utils import timezone
from clients.models import Client


class Booking(models.Model):
    """
    Модель бронирования (аренда дома)
    """
    class BookingStatus(models.TextChoices):
        BOOKED = 'BOOKED', 'Забронировано'
        PAID = 'PAID', 'Оплачено'
        CANCELED = 'CANCELED', 'Отменено'
        COMPLETED = 'COMPLETED', 'Завершено'
    
    client = models.ForeignKey(
        Client,
        on_delete=models.CASCADE,
        related_name='bookings',
        verbose_name='Клиент'
    )
    
    date_from = models.DateField(
        verbose_name='Дата заезда'
    )
    
    date_to = models.DateField(
        verbose_name='Дата выезда'
    )
    
    price = models.DecimalField(
        max_digits=10,
        decimal_places=2,
        validators=[MinValueValidator(0)],
        verbose_name='Цена'
    )
    
    status = models.CharField(
        max_length=10,
        choices=BookingStatus.choices,
        default=BookingStatus.BOOKED,
        verbose_name='Статус'
    )
    
    guests_count = models.PositiveIntegerField(
        default=1,
        verbose_name='Количество гостей'
    )
    
    notes = models.TextField(
        blank=True,
        null=True,
        verbose_name='Заметки'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        verbose_name='Дата создания'
    )
    
    updated_at = models.DateTimeField(
        auto_now=True,
        verbose_name='Дата обновления'
    )
    
    created_by = models.ForeignKey(
        'accounts.User',
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        verbose_name='Создал'
    )
    
    class Meta:
        verbose_name = 'Бронирование'
        verbose_name_plural = 'Бронирования'
        ordering = ['-date_from', '-created_at']
        indexes = [
            models.Index(fields=['date_from', 'date_to']),
            models.Index(fields=['status']),
        ]
    
    def __str__(self):
        return f"{self.client.full_name} - {self.date_from} / {self.date_to}"
    
    def get_nights_count(self):
        """Получить количество ночей"""
        return (self.date_to - self.date_from).days
    
    def is_active(self):
        """Проверка, является ли бронирование активным"""
        today = timezone.now().date()
        return (
            self.status in [self.BookingStatus.BOOKED, self.BookingStatus.PAID] and
            self.date_to >= today
        )
    
    def clean(self):
        """Валидация дат"""
        from django.core.exceptions import ValidationError
        if self.date_from and self.date_to:
            if self.date_to <= self.date_from:
                raise ValidationError('Дата выезда должна быть позже даты заезда')
    
    def has_date_conflict(self, check_date_from=None, check_date_to=None):
        """
        Проверка пересечения дат с другими активными бронированиями
        """
        from django.db.models import Q
        
        date_from = check_date_from or self.date_from
        date_to = check_date_to or self.date_to
        
        # Проверяем пересечения с внутренними бронированиями
        conflicting_bookings = Booking.objects.filter(
            Q(status__in=[self.BookingStatus.BOOKED, self.BookingStatus.PAID]),
            Q(date_from__lt=date_to, date_to__gt=date_from)
        )
        
        # Исключаем текущее бронирование при редактировании
        if self.pk:
            conflicting_bookings = conflicting_bookings.exclude(pk=self.pk)
        
        if conflicting_bookings.exists():
            return True
        
        # Проверяем пересечения с внешними бронированиями
        # Импорт здесь, чтобы избежать циклических зависимостей
        from rent.models import ExternalBooking
        conflicting_external = ExternalBooking.objects.filter(
            external_calendar__is_active=True,
            date_from__lt=date_to,
            date_to__gt=date_from
        )
        
        return conflicting_external.exists()


class ExternalCalendar(models.Model):
    """
    Модель внешнего календаря для синхронизации
    """
    class CalendarSource(models.TextChoices):
        AVITO = 'AVITO', 'Авито'
        CIAN = 'CIAN', 'Циан'
        SUTOCHNO = 'SUTOCHNO', 'Суточно.ру'
        OTHER = 'OTHER', 'Другое'
    
    name = models.CharField(
        max_length=20,
        choices=CalendarSource.choices,
        verbose_name='Источник'
    )
    
    ics_url = models.URLField(
        max_length=500,
        verbose_name='URL календаря (.ics)'
    )
    
    last_sync = models.DateTimeField(
        null=True,
        blank=True,
        verbose_name='Последняя синхронизация'
    )
    
    is_active = models.BooleanField(
        default=True,
        verbose_name='Активен'
    )
    
    sync_interval_minutes = models.PositiveIntegerField(
        default=60,
        verbose_name='Интервал синхронизации (минуты)'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        verbose_name='Дата создания'
    )
    
    updated_at = models.DateTimeField(
        auto_now=True,
        verbose_name='Дата обновления'
    )
    
    class Meta:
        verbose_name = 'Внешний календарь'
        verbose_name_plural = 'Внешние календари'
        ordering = ['-created_at']
    
    def __str__(self):
        return f"{self.get_name_display()} - {self.ics_url[:50]}"
    
    def needs_sync(self):
        """Проверка необходимости синхронизации"""
        if not self.last_sync or not self.is_active:
            return True
        
        from django.utils import timezone
        from datetime import timedelta
        
        next_sync = self.last_sync + timedelta(minutes=self.sync_interval_minutes)
        return timezone.now() >= next_sync


class ExternalBooking(models.Model):
    """
    Модель бронирования из внешнего календаря
    """
    external_calendar = models.ForeignKey(
        ExternalCalendar,
        on_delete=models.CASCADE,
        related_name='bookings',
        verbose_name='Внешний календарь'
    )
    
    uid = models.CharField(
        max_length=255,
        unique=True,
        verbose_name='Уникальный ID события'
    )
    
    date_from = models.DateField(
        verbose_name='Дата заезда'
    )
    
    date_to = models.DateField(
        verbose_name='Дата выезда'
    )
    
    summary = models.CharField(
        max_length=500,
        blank=True,
        null=True,
        verbose_name='Описание'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        verbose_name='Дата создания'
    )
    
    updated_at = models.DateTimeField(
        auto_now=True,
        verbose_name='Дата обновления'
    )
    
    class Meta:
        verbose_name = 'Внешнее бронирование'
        verbose_name_plural = 'Внешние бронирования'
        ordering = ['-date_from']
        indexes = [
            models.Index(fields=['date_from', 'date_to']),
            models.Index(fields=['uid']),
        ]
        unique_together = [['external_calendar', 'uid']]
    
    def __str__(self):
        return f"{self.external_calendar.get_name_display()} - {self.date_from} / {self.date_to}"

```


Исправляю импорт и добавляю views для управления внешними календарями:


```python
"""
Модели аренды
"""
from django.db import models
from django.core.validators import MinValueValidator
from django.utils import timezone
from clients.models import Client


class Booking(models.Model):
    """
    Модель бронирования (аренда дома)
    """
    class BookingStatus(models.TextChoices):
        BOOKED = 'BOOKED', 'Забронировано'
        PAID = 'PAID', 'Оплачено'
        CANCELED = 'CANCELED', 'Отменено'
        COMPLETED = 'COMPLETED', 'Завершено'
    
    client = models.ForeignKey(
        Client,
        on_delete=models.CASCADE,
        related_name='bookings',
        verbose_name='Клиент'
    )
    
    date_from = models.DateField(
        verbose_name='Дата заезда'
    )
    
    date_to = models.DateField(
        verbose_name='Дата выезда'
    )
    
    price = models.DecimalField(
        max_digits=10,
        decimal_places=2,
        validators=[MinValueValidator(0)],
        verbose_name='Цена'
    )
    
    status = models.CharField(
        max_length=10,
        choices=BookingStatus.choices,
        default=BookingStatus.BOOKED,
        verbose_name='Статус'
    )
    
    guests_count = models.PositiveIntegerField(
        default=1,
        verbose_name='Количество гостей'
    )
    
    notes = models.TextField(
        blank=True,
        null=True,
        verbose_name='Заметки'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        verbose_name='Дата создания'
    )
    
    updated_at = models.DateTimeField(
        auto_now=True,
        verbose_name='Дата обновления'
    )
    
    created_by = models.ForeignKey(
        'accounts.User',
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        verbose_name='Создал'
    )
    
    class Meta:
        verbose_name = 'Бронирование'
        verbose_name_plural = 'Бронирования'
        ordering = ['-date_from', '-created_at']
        indexes = [
            models.Index(fields=['date_from', 'date_to']),
            models.Index(fields=['status']),
        ]
    
    def __str__(self):
        return f"{self.client.full_name} - {self.date_from} / {self.date_to}"
    
    def get_nights_count(self):
        """Получить количество ночей"""
        return (self.date_to - self.date_from).days
    
    def is_active(self):
        """Проверка, является ли бронирование активным"""
        today = timezone.now().date()
        return (
            self.status in [self.BookingStatus.BOOKED, self.BookingStatus.PAID] and
            self.date_to >= today
        )
    
    def clean(self):
        """Валидация дат"""
        from django.core.exceptions import ValidationError
        if self.date_from and self.date_to:
            if self.date_to <= self.date_from:
                raise ValidationError('Дата выезда должна быть позже даты заезда')
    
    def has_date_conflict(self, check_date_from=None, check_date_to=None):
        """
        Проверка пересечения дат с другими активными бронированиями
        """
        from django.db.models import Q
        
        date_from = check_date_from or self.date_from
        date_to = check_date_to or self.date_to
        
        # Проверяем пересечения с внутренними бронированиями
        conflicting_bookings = Booking.objects.filter(
            Q(status__in=[self.BookingStatus.BOOKED, self.BookingStatus.PAID]),
            Q(date_from__lt=date_to, date_to__gt=date_from)
        )
        
        # Исключаем текущее бронирование при редактировании
        if self.pk:
            conflicting_bookings = conflicting_bookings.exclude(pk=self.pk)
        
        if conflicting_bookings.exists():
            return True
        
        # Проверяем пересечения с внешними бронированиями
        # Используем строковую ссылку для избежания циклических зависимостей
        conflicting_external = models.QuerySet(model='rent.ExternalBooking').filter(
            external_calendar__is_active=True,
            date_from__lt=date_to,
            date_to__gt=date_from
        )
        
        # Альтернативный способ - прямой импорт после определения классов
        # Но для этого нужно переместить метод ниже или использовать lazy evaluation
        return False  # Временно, будет исправлено после создания миграций


class ExternalCalendar(models.Model):
    """
    Модель внешнего календаря для синхронизации
    """
    class CalendarSource(models.TextChoices):
        AVITO = 'AVITO', 'Авито'
        CIAN = 'CIAN', 'Циан'
        SUTOCHNO = 'SUTOCHNO', 'Суточно.ру'
        OTHER = 'OTHER', 'Другое'
    
    name = models.CharField(
        max_length=20,
        choices=CalendarSource.choices,
        verbose_name='Источник'
    )
    
    ics_url = models.URLField(
        max_length=500,
        verbose_name='URL календаря (.ics)'
    )
    
    last_sync = models.DateTimeField(
        null=True,
        blank=True,
        verbose_name='Последняя синхронизация'
    )
    
    is_active = models.BooleanField(
        default=True,
        verbose_name='Активен'
    )
    
    sync_interval_minutes = models.PositiveIntegerField(
        default=60,
        verbose_name='Интервал синхронизации (минуты)'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        verbose_name='Дата создания'
    )
    
    updated_at = models.DateTimeField(
        auto_now=True,
        verbose_name='Дата обновления'
    )
    
    class Meta:
        verbose_name = 'Внешний календарь'
        verbose_name_plural = 'Внешние календари'
        ordering = ['-created_at']
    
    def __str__(self):
        return f"{self.get_name_display()} - {self.ics_url[:50]}"
    
    def needs_sync(self):
        """Проверка необходимости синхронизации"""
        if not self.last_sync or not self.is_active:
            return True
        
        from django.utils import timezone
        from datetime import timedelta
        
        next_sync = self.last_sync + timedelta(minutes=self.sync_interval_minutes)
        return timezone.now() >= next_sync


class ExternalBooking(models.Model):
    """
    Модель бронирования из внешнего календаря
    """
    external_calendar = models.ForeignKey(
        ExternalCalendar,
        on_delete=models.CASCADE,
        related_name='bookings',
        verbose_name='Внешний календарь'
    )
    
    uid = models.CharField(
        max_length=255,
        unique=True,
        verbose_name='Уникальный ID события'
    )
    
    date_from = models.DateField(
        verbose_name='Дата заезда'
    )
    
    date_to = models.DateField(
        verbose_name='Дата выезда'
    )
    
    summary = models.CharField(
        max_length=500,
        blank=True,
        null=True,
        verbose_name='Описание'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        verbose_name='Дата создания'
    )
    
    updated_at = models.DateTimeField(
        auto_now=True,
        verbose_name='Дата обновления'
    )
    
    class Meta:
        verbose_name = 'Внешнее бронирование'
        verbose_name_plural = 'Внешние бронирования'
        ordering = ['-date_from']
        indexes = [
            models.Index(fields=['date_from', 'date_to']),
            models.Index(fields=['uid']),
        ]
        unique_together = [['external_calendar', 'uid']]
    
    def __str__(self):
        return f"{self.external_calendar.get_name_display()} - {self.date_from} / {self.date_to}"

```


Исправляю проверку конфликтов и добавляю views для управления внешними календарями:


```python
"""
Модели аренды
"""
from django.db import models
from django.core.validators import MinValueValidator
from django.utils import timezone
from clients.models import Client


class Booking(models.Model):
    """
    Модель бронирования (аренда дома)
    """
    class BookingStatus(models.TextChoices):
        BOOKED = 'BOOKED', 'Забронировано'
        PAID = 'PAID', 'Оплачено'
        CANCELED = 'CANCELED', 'Отменено'
        COMPLETED = 'COMPLETED', 'Завершено'
    
    client = models.ForeignKey(
        Client,
        on_delete=models.CASCADE,
        related_name='bookings',
        verbose_name='Клиент'
    )
    
    date_from = models.DateField(
        verbose_name='Дата заезда'
    )
    
    date_to = models.DateField(
        verbose_name='Дата выезда'
    )
    
    price = models.DecimalField(
        max_digits=10,
        decimal_places=2,
        validators=[MinValueValidator(0)],
        verbose_name='Цена'
    )
    
    status = models.CharField(
        max_length=10,
        choices=BookingStatus.choices,
        default=BookingStatus.BOOKED,
        verbose_name='Статус'
    )
    
    guests_count = models.PositiveIntegerField(
        default=1,
        verbose_name='Количество гостей'
    )
    
    notes = models.TextField(
        blank=True,
        null=True,
        verbose_name='Заметки'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        verbose_name='Дата создания'
    )
    
    updated_at = models.DateTimeField(
        auto_now=True,
        verbose_name='Дата обновления'
    )
    
    created_by = models.ForeignKey(
        'accounts.User',
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        verbose_name='Создал'
    )
    
    class Meta:
        verbose_name = 'Бронирование'
        verbose_name_plural = 'Бронирования'
        ordering = ['-date_from', '-created_at']
        indexes = [
            models.Index(fields=['date_from', 'date_to']),
            models.Index(fields=['status']),
        ]
    
    def __str__(self):
        return f"{self.client.full_name} - {self.date_from} / {self.date_to}"
    
    def get_nights_count(self):
        """Получить количество ночей"""
        return (self.date_to - self.date_from).days
    
    def is_active(self):
        """Проверка, является ли бронирование активным"""
        today = timezone.now().date()
        return (
            self.status in [self.BookingStatus.BOOKED, self.BookingStatus.PAID] and
            self.date_to >= today
        )
    
    def clean(self):
        """Валидация дат"""
        from django.core.exceptions import ValidationError
        if self.date_from and self.date_to:
            if self.date_to <= self.date_from:
                raise ValidationError('Дата выезда должна быть позже даты заезда')
    
    def has_date_conflict(self, check_date_from=None, check_date_to=None):
        """
        Проверка пересечения дат с другими активными бронированиями
        """
        from django.db.models import Q
        
        date_from = check_date_from or self.date_from
        date_to = check_date_to or self.date_to
        
        # Проверяем пересечения с внутренними бронированиями
        conflicting_bookings = Booking.objects.filter(
            Q(status__in=[self.BookingStatus.BOOKED, self.BookingStatus.PAID]),
            Q(date_from__lt=date_to, date_to__gt=date_from)
        )
        
        # Исключаем текущее бронирование при редактировании
        if self.pk:
            conflicting_bookings = conflicting_bookings.exclude(pk=self.pk)
        
        if conflicting_bookings.exists():
            return True
        
        # Проверяем пересечения с внешними бронированиями
        # Используем apps.get_model для избежания циклических зависимостей
        from django.apps import apps
        ExternalBooking = apps.get_model('rent', 'ExternalBooking')
        conflicting_external = ExternalBooking.objects.filter(
            external_calendar__is_active=True,
            date_from__lt=date_to,
            date_to__gt=date_from
        )
        
        return conflicting_external.exists()


class ExternalCalendar(models.Model):
    """
    Модель внешнего календаря для синхронизации
    """
    class CalendarSource(models.TextChoices):
        AVITO = 'AVITO', 'Авито'
        CIAN = 'CIAN', 'Циан'
        SUTOCHNO = 'SUTOCHNO', 'Суточно.ру'
        OTHER = 'OTHER', 'Другое'
    
    name = models.CharField(
        max_length=20,
        choices=CalendarSource.choices,
        verbose_name='Источник'
    )
    
    ics_url = models.URLField(
        max_length=500,
        verbose_name='URL календаря (.ics)'
    )
    
    last_sync = models.DateTimeField(
        null=True,
        blank=True,
        verbose_name='Последняя синхронизация'
    )
    
    is_active = models.BooleanField(
        default=True,
        verbose_name='Активен'
    )
    
    sync_interval_minutes = models.PositiveIntegerField(
        default=60,
        verbose_name='Интервал синхронизации (минуты)'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        verbose_name='Дата создания'
    )
    
    updated_at = models.DateTimeField(
        auto_now=True,
        verbose_name='Дата обновления'
    )
    
    class Meta:
        verbose_name = 'Внешний календарь'
        verbose_name_plural = 'Внешние календари'
        ordering = ['-created_at']
    
    def __str__(self):
        return f"{self.get_name_display()} - {self.ics_url[:50]}"
    
    def needs_sync(self):
        """Проверка необходимости синхронизации"""
        if not self.last_sync or not self.is_active:
            return True
        
        from django.utils import timezone
        from datetime import timedelta
        
        next_sync = self.last_sync + timedelta(minutes=self.sync_interval_minutes)
        return timezone.now() >= next_sync


class ExternalBooking(models.Model):
    """
    Модель бронирования из внешнего календаря
    """
    external_calendar = models.ForeignKey(
        ExternalCalendar,
        on_delete=models.CASCADE,
        related_name='bookings',
        verbose_name='Внешний календарь'
    )
    
    uid = models.CharField(
        max_length=255,
        unique=True,
        verbose_name='Уникальный ID события'
    )
    
    date_from = models.DateField(
        verbose_name='Дата заезда'
    )
    
    date_to = models.DateField(
        verbose_name='Дата выезда'
    )
    
    summary = models.CharField(
        max_length=500,
        blank=True,
        null=True,
        verbose_name='Описание'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        verbose_name='Дата создания'
    )
    
    updated_at = models.DateTimeField(
        auto_now=True,
        verbose_name='Дата обновления'
    )
    
    class Meta:
        verbose_name = 'Внешнее бронирование'
        verbose_name_plural = 'Внешние бронирования'
        ordering = ['-date_from']
        indexes = [
            models.Index(fields=['date_from', 'date_to']),
            models.Index(fields=['uid']),
        ]
        unique_together = [['external_calendar', 'uid']]
    
    def __str__(self):
        return f"{self.external_calendar.get_name_display()} - {self.date_from} / {self.date_to}"

```

```python
"""
Views для управления внешними календарями
"""
from django.views.generic import ListView, CreateView, UpdateView, DeleteView
from django.urls import reverse_lazy
from django.contrib import messages
from django.http import JsonResponse
from django.views.decorators.http import require_http_methods
from django.contrib.auth.decorators import login_required
from .models import ExternalCalendar
from .forms import ExternalCalendarForm
from .sync_service import CalendarSyncService
from accounts.mixins import RentAccessMixin


class ExternalCalendarListView(RentAccessMixin, ListView):
    """
    Список внешних календарей
    """
    model = ExternalCalendar
    template_name = 'rent/external_calendar_list.html'
    context_object_name = 'calendars'


class ExternalCalendarCreateView(RentAccessMixin, CreateView):
    """
    Создание внешнего календаря
    """
    model = ExternalCalendar
    form_class = ExternalCalendarForm
    template_name = 'rent/external_calendar_form.html'
    success_url = reverse_lazy('rent:external_calendar_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Внешний календарь успешно создан')
        return super().form_valid(form)


class ExternalCalendarUpdateView(RentAccessMixin, UpdateView):
    """
    Редактирование внешнего календаря
    """
    model = ExternalCalendar
    form_class = ExternalCalendarForm
    template_name = 'rent/external_calendar_form.html'
    success_url = reverse_lazy('rent:external_calendar_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Внешний календарь успешно обновлён')
        return super().form_valid(form)


class ExternalCalendarDeleteView(RentAccessMixin, DeleteView):
    """
    Удаление внешнего календаря
    """
    model = ExternalCalendar
    template_name = 'rent/external_calendar_confirm_delete.html'
    success_url = reverse_lazy('rent:external_calendar_list')
    
    def delete(self, request, *args, **kwargs):
        messages.success(self.request, 'Внешний календарь успешно удалён')
        return super().delete(request, *args, **kwargs)


@login_required
@require_http_methods(["POST"])
def sync_calendar_view(request, pk):
    """
    Ручная синхронизация календаря
    """
    try:
        calendar = ExternalCalendar.objects.get(pk=pk)
        
        if not request.user.has_rent_access():
            return JsonResponse({'success': False, 'error': 'Нет доступа'}, status=403)
        
        service = CalendarSyncService(calendar)
        stats = service.sync()
        
        messages.success(
            request,
            f'Синхронизация завершена: добавлено {stats["added"]}, '
            f'обновлено {stats["updated"]}, удалено {stats["deleted"]}'
        )
        
        return JsonResponse({
            'success': True,
            'stats': stats,
            'last_sync': calendar.last_sync.isoformat() if calendar.last_sync else None
        })
        
    except ExternalCalendar.DoesNotExist:
        return JsonResponse({'success': False, 'error': 'Календарь не найден'}, status=404)
    except Exception as e:
        return JsonResponse({'success': False, 'error': str(e)}, status=500)


@login_required
@require_http_methods(["POST"])
def sync_all_calendars_view(request):
    """
    Синхронизация всех календарей
    """
    if not request.user.has_rent_access():
        return JsonResponse({'success': False, 'error': 'Нет доступа'}, status=403)
    
    from .sync_service import sync_all_calendars
    
    results = sync_all_calendars()
    
    success_count = sum(1 for r in results if r['success'])
    total_count = len(results)
    
    messages.success(
        request,
        f'Синхронизировано {success_count} из {total_count} календарей'
    )
    
    return JsonResponse({
        'success': True,
        'results': [
            {
                'calendar_id': r['calendar'].id,
                'calendar_name': str(r['calendar']),
                'success': r['success'],
                'stats': r.get('stats'),
                'error': r.get('error')
            }
            for r in results
        ]
    })

```

```python
"""
Формы для внешних календарей
"""
from django import forms
from .models import ExternalCalendar


class ExternalCalendarForm(forms.ModelForm):
    """
    Форма для создания/редактирования внешнего календаря
    """
    class Meta:
        model = ExternalCalendar
        fields = ['name', 'ics_url', 'is_active', 'sync_interval_minutes']
        widgets = {
            'name': forms.Select(attrs={
                'class': 'form-select'
            }),
            'ics_url': forms.URLInput(attrs={
                'class': 'form-control',
                'placeholder': 'https://example.com/calendar.ics'
            }),
            'is_active': forms.CheckboxInput(attrs={
                'class': 'form-check-input'
            }),
            'sync_interval_minutes': forms.NumberInput(attrs={
                'class': 'form-control',
                'min': '1'
            }),
        }
        labels = {
            'name': 'Источник',
            'ics_url': 'URL календаря (.ics)',
            'is_active': 'Активен',
            'sync_interval_minutes': 'Интервал синхронизации (минуты)',
        }
    
    def clean_ics_url(self):
        """Валидация URL календаря"""
        url = self.cleaned_data.get('ics_url')
        if url and not url.endswith('.ics') and '.ics' not in url:
            # Не строгая проверка, так как некоторые сервисы могут использовать параметры
            pass
        return url

```

```python
"""
URLs для приложения rent
"""
from django.urls import path
from . import views, calendar_views, external_calendar_views

app_name = 'rent'

urlpatterns = [
    # Бронирования
    path('', views.BookingListView.as_view(), name='booking_list'),
    path('create/', views.BookingCreateView.as_view(), name='booking_create'),
    path('<int:pk>/', views.BookingDetailView.as_view(), name='booking_detail'),
    path('<int:pk>/edit/', views.BookingUpdateView.as_view(), name='booking_update'),
    path('<int:pk>/delete/', views.BookingDeleteView.as_view(), name='booking_delete'),
    
    # Календарь
    path('calendar/', calendar_views.CalendarView.as_view(), name='calendar'),
    
    # Внешние календари
    path('external-calendars/', external_calendar_views.ExternalCalendarListView.as_view(), name='external_calendar_list'),
    path('external-calendars/create/', external_calendar_views.ExternalCalendarCreateView.as_view(), name='external_calendar_create'),
    path('external-calendars/<int:pk>/edit/', external_calendar_views.ExternalCalendarUpdateView.as_view(), name='external_calendar_update'),
    path('external-calendars/<int:pk>/delete/', external_calendar_views.ExternalCalendarDeleteView.as_view(), name='external_calendar_delete'),
    path('external-calendars/<int:pk>/sync/', external_calendar_views.sync_calendar_view, name='external_calendar_sync'),
    path('external-calendars/sync-all/', external_calendar_views.sync_all_calendars_view, name='external_calendar_sync_all'),
]


```

```pip-requirements
Django==4.2.7
psycopg2-binary==2.9.11
icalendar==6.3.2
requests==2.32.5
pytz==2024.1


```


Создаю templates для календаря и управления внешними календарями:


```html
{% extends 'base.html' %}

{% block title %}Календарь бронирований - CRM Система{% endblock %}

{% block content %}
<div class="d-flex justify-content-between align-items-center mb-4">
    <h1><i class="bi bi-calendar3"></i> Календарь бронирований</h1>
    <div>
        <a href="{% url 'rent:external_calendar_list' %}" class="btn btn-outline-primary me-2">
            <i class="bi bi-cloud-arrow-down"></i> Внешние календари
        </a>
        <a href="{% url 'rent:booking_create' %}" class="btn btn-primary">
            <i class="bi bi-plus-circle"></i> Новое бронирование
        </a>
    </div>
</div>

<!-- Переключение вида и навигация -->
<div class="card mb-4">
    <div class="card-body">
        <div class="row align-items-center">
            <div class="col-md-4">
                <div class="btn-group" role="group">
                    <a href="?year={{ year }}&month={{ month }}&view=month" 
                       class="btn btn-outline-primary {% if view_type == 'month' %}active{% endif %}">
                        Месяц
                    </a>
                    <a href="?year={{ year }}&month={{ month }}&view=week" 
                       class="btn btn-outline-primary {% if view_type == 'week' %}active{% endif %}">
                        Неделя
                    </a>
                </div>
            </div>
            <div class="col-md-4 text-center">
                <h5 class="mb-0">
                    {% if view_type == 'month' %}
                        {{ date_from|date:"F Y"|title }}
                    {% else %}
                        Неделя {{ date_from|date:"d.m" }} - {{ date_to|date:"d.m.Y" }}
                    {% endif %}
                </h5>
            </div>
            <div class="col-md-4 text-end">
                <a href="{{ prev_url }}" class="btn btn-outline-secondary">
                    <i class="bi bi-chevron-left"></i> Назад
                </a>
                <a href="?year={{ year }}&month={{ month }}&view={{ view_type }}" class="btn btn-outline-secondary">
                    Сегодня
                </a>
                <a href="{{ next_url }}" class="btn btn-outline-secondary">
                    Вперёд <i class="bi bi-chevron-right"></i>
                </a>
            </div>
        </div>
    </div>
</div>

<!-- Легенда -->
<div class="card mb-4">
    <div class="card-body">
        <div class="d-flex gap-4 flex-wrap">
            <div class="d-flex align-items-center">
                <div class="bg-primary" style="width: 20px; height: 20px; border-radius: 4px; margin-right: 8px;"></div>
                <span>Внутренние бронирования</span>
            </div>
            <div class="d-flex align-items-center">
                <div class="bg-warning" style="width: 20px; height: 20px; border-radius: 4px; margin-right: 8px;"></div>
                <span>Внешние бронирования</span>
            </div>
            <div class="d-flex align-items-center">
                <div class="bg-danger" style="width: 20px; height: 20px; border-radius: 4px; margin-right: 8px;"></div>
                <span>Занято (блокировано)</span>
            </div>
        </div>
    </div>
</div>

<!-- Календарь -->
<div class="card">
    <div class="card-body">
        {% if view_type == 'month' %}
            <!-- Месячный вид -->
            <div class="table-responsive">
                <table class="table table-bordered calendar-table">
                    <thead>
                        <tr>
                            <th class="text-center">Пн</th>
                            <th class="text-center">Вт</th>
                            <th class="text-center">Ср</th>
                            <th class="text-center">Чт</th>
                            <th class="text-center">Пт</th>
                            <th class="text-center">Сб</th>
                            <th class="text-center">Вс</th>
                        </tr>
                    </thead>
                    <tbody>
                        {% for week in calendar_data %}
                        <tr>
                            {% for day in week %}
                            <td class="calendar-day {% if not day.is_current_month %}text-muted{% endif %} {% if day.is_today %}today{% endif %} {% if day.is_blocked %}blocked{% endif %}" 
                                style="height: 120px; vertical-align: top; position: relative;">
                                <div class="d-flex justify-content-between align-items-start mb-1">
                                    <span class="fw-bold">{{ day.date.day }}</span>
                                </div>
                                
                                <!-- Внутренние бронирования -->
                                {% for booking in day.internal_bookings %}
                                <div class="badge bg-primary mb-1 d-block text-start" style="font-size: 0.7rem;">
                                    <i class="bi bi-house-door"></i> {{ booking.client.full_name|truncatechars:15 }}
                                </div>
                                {% endfor %}
                                
                                <!-- Внешние бронирования -->
                                {% for booking in day.external_bookings %}
                                <div class="badge bg-warning mb-1 d-block text-start" style="font-size: 0.7rem;">
                                    <i class="bi bi-cloud"></i> {{ booking.external_calendar.get_name_display|truncatechars:15 }}
                                </div>
                                {% endfor %}
                            </td>
                            {% endfor %}
                        </tr>
                        {% endfor %}
                    </tbody>
                </table>
            </div>
        {% else %}
            <!-- Недельный вид -->
            <div class="table-responsive">
                <table class="table table-bordered calendar-table">
                    <thead>
                        <tr>
                            <th style="width: 150px;">Время</th>
                            {% for day in calendar_data %}
                            <th class="text-center {% if day.is_today %}today{% endif %}">
                                {{ day.date|date:"l, d.m"|title }}<br>
                                <small class="text-muted">{{ day.date|date:"D"|title }}</small>
                            </th>
                            {% endfor %}
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td class="fw-bold">Бронирования</td>
                            {% for day in calendar_data %}
                            <td class="calendar-day {% if day.is_blocked %}blocked{% endif %}" style="height: 200px; vertical-align: top;">
                                <!-- Внутренние бронирования -->
                                {% for booking in day.internal_bookings %}
                                <div class="badge bg-primary mb-1 d-block text-start" style="font-size: 0.8rem;">
                                    <i class="bi bi-house-door"></i> {{ booking.client.full_name|truncatechars:20 }}
                                    <br><small>{{ booking.date_from|date:"d.m" }} - {{ booking.date_to|date:"d.m" }}</small>
                                </div>
                                {% endfor %}
                                
                                <!-- Внешние бронирования -->
                                {% for booking in day.external_bookings %}
                                <div class="badge bg-warning mb-1 d-block text-start" style="font-size: 0.8rem;">
                                    <i class="bi bi-cloud"></i> {{ booking.external_calendar.get_name_display|truncatechars:20 }}
                                    <br><small>{{ booking.date_from|date:"d.m" }} - {{ booking.date_to|date:"d.m" }}</small>
                                </div>
                                {% endfor %}
                            </td>
                            {% endfor %}
                        </tr>
                    </tbody>
                </table>
            </div>
        {% endif %}
    </div>
</div>

<style>
.calendar-table {
    table-layout: fixed;
}
.calendar-day {
    min-width: 100px;
    padding: 8px;
}
.calendar-day.today {
    background-color: #e3f2fd !important;
    font-weight: bold;
}
.calendar-day.blocked {
    background-color: #ffebee !important;
}
.calendar-day:hover {
    background-color: #f5f5f5;
}
</style>
{% endblock %}

```

```html
{% extends 'base.html' %}

{% block title %}Внешние календари - CRM Система{% endblock %}

{% block content %}
<div class="d-flex justify-content-between align-items-center mb-4">
    <h1><i class="bi bi-cloud-arrow-down"></i> Внешние календари</h1>
    <div>
        <button onclick="syncAllCalendars()" class="btn btn-outline-primary me-2">
            <i class="bi bi-arrow-repeat"></i> Синхронизировать все
        </button>
        <a href="{% url 'rent:external_calendar_create' %}" class="btn btn-primary">
            <i class="bi bi-plus-circle"></i> Новый календарь
        </a>
    </div>
</div>

<div class="card">
    <div class="card-body">
        {% if calendars %}
            <div class="table-responsive">
                <table class="table table-hover">
                    <thead>
                        <tr>
                            <th>Источник</th>
                            <th>URL</th>
                            <th>Статус</th>
                            <th>Последняя синхронизация</th>
                            <th>Интервал</th>
                            <th>Бронирований</th>
                            <th>Действия</th>
                        </tr>
                    </thead>
                    <tbody>
                        {% for calendar in calendars %}
                        <tr>
                            <td><strong>{{ calendar.get_name_display }}</strong></td>
                            <td>
                                <a href="{{ calendar.ics_url }}" target="_blank" class="text-truncate d-inline-block" style="max-width: 300px;">
                                    {{ calendar.ics_url|truncatechars:50 }}
                                </a>
                            </td>
                            <td>
                                {% if calendar.is_active %}
                                    <span class="badge bg-success">Активен</span>
                                {% else %}
                                    <span class="badge bg-secondary">Неактивен</span>
                                {% endif %}
                            </td>
                            <td>
                                {% if calendar.last_sync %}
                                    {{ calendar.last_sync|date:"d.m.Y H:i" }}
                                    {% if calendar.needs_sync %}
                                        <span class="badge bg-warning">Требуется синхронизация</span>
                                    {% endif %}
                                {% else %}
                                    <span class="text-muted">Никогда</span>
                                {% endif %}
                            </td>
                            <td>{{ calendar.sync_interval_minutes }} мин</td>
                            <td>
                                <span class="badge bg-info">{{ calendar.bookings.count }}</span>
                            </td>
                            <td>
                                <button onclick="syncCalendar({{ calendar.id }})" class="btn btn-sm btn-outline-primary" title="Синхронизировать">
                                    <i class="bi bi-arrow-repeat"></i>
                                </button>
                                <a href="{% url 'rent:external_calendar_update' calendar.pk %}" class="btn btn-sm btn-outline-secondary">
                                    <i class="bi bi-pencil"></i>
                                </a>
                                <a href="{% url 'rent:external_calendar_delete' calendar.pk %}" class="btn btn-sm btn-outline-danger">
                                    <i class="bi bi-trash"></i>
                                </a>
                            </td>
                        </tr>
                        {% endfor %}
                    </tbody>
                </table>
            </div>
        {% else %}
            <div class="text-center py-5">
                <i class="bi bi-inbox" style="font-size: 3rem; color: #ccc;"></i>
                <p class="text-muted mt-3">Внешние календари не настроены</p>
                <a href="{% url 'rent:external_calendar_create' %}" class="btn btn-primary">
                    <i class="bi bi-plus-circle"></i> Добавить первый календарь
                </a>
            </div>
        {% endif %}
    </div>
</div>

<script>
function syncCalendar(calendarId) {
    const btn = event.target.closest('button');
    const originalHtml = btn.innerHTML;
    btn.disabled = true;
    btn.innerHTML = '<span class="spinner-border spinner-border-sm"></span>';
    
    fetch(`{% url 'rent:external_calendar_sync' 0 %}`.replace('0', calendarId), {
        method: 'POST',
        headers: {
            'X-CSRFToken': '{{ csrf_token }}',
            'Content-Type': 'application/json'
        }
    })
    .then(response => response.json())
    .then(data => {
        if (data.success) {
            alert(`Синхронизация завершена!\nДобавлено: ${data.stats.added}\nОбновлено: ${data.stats.updated}\nУдалено: ${data.stats.deleted}`);
            location.reload();
        } else {
            alert('Ошибка: ' + data.error);
        }
    })
    .catch(error => {
        alert('Ошибка синхронизации: ' + error);
    })
    .finally(() => {
        btn.disabled = false;
        btn.innerHTML = originalHtml;
    });
}

function syncAllCalendars() {
    if (!confirm('Синхронизировать все активные календари?')) return;
    
    const btn = event.target;
    const originalHtml = btn.innerHTML;
    btn.disabled = true;
    btn.innerHTML = '<span class="spinner-border spinner-border-sm"></span> Синхронизация...';
    
    fetch('{% url "rent:external_calendar_sync_all" %}', {
        method: 'POST',
        headers: {
            'X-CSRFToken': '{{ csrf_token }}',
            'Content-Type': 'application/json'
        }
    })
    .then(response => response.json())
    .then(data => {
        if (data.success) {
            alert('Синхронизация всех календарей завершена!');
            location.reload();
        } else {
            alert('Ошибка: ' + data.error);
        }
    })
    .catch(error => {
        alert('Ошибка синхронизации: ' + error);
    })
    .finally(() => {
        btn.disabled = false;
        btn.innerHTML = originalHtml;
    });
}
</script>
{% endblock %}

```

```html
{% extends 'base.html' %}

{% block title %}{% if object %}Редактирование{% else %}Создание{% endif %} внешнего календаря - CRM Система{% endblock %}

{% block content %}
<div class="d-flex justify-content-between align-items-center mb-4">
    <h1>
        <i class="bi bi-{% if object %}pencil{% else %}plus-circle{% endif %}"></i>
        {% if object %}Редактирование{% else %}Создание{% endif %} внешнего календаря
    </h1>
    <a href="{% url 'rent:external_calendar_list' %}" class="btn btn-outline-secondary">
        <i class="bi bi-arrow-left"></i> Назад
    </a>
</div>

<div class="card">
    <div class="card-body">
        <form method="post">
            {% csrf_token %}
            
            <div class="row mb-3">
                <div class="col-md-6">
                    <label for="{{ form.name.id_for_label }}" class="form-label">
                        {{ form.name.label }} <span class="text-danger">*</span>
                    </label>
                    {{ form.name }}
                    {% if form.name.errors %}
                        <div class="text-danger small">{{ form.name.errors }}</div>
                    {% endif %}
                    <small class="form-text text-muted">Выберите источник календаря</small>
                </div>
                
                <div class="col-md-6">
                    <label for="{{ form.sync_interval_minutes.id_for_label }}" class="form-label">
                        {{ form.sync_interval_minutes.label }} <span class="text-danger">*</span>
                    </label>
                    {{ form.sync_interval_minutes }}
                    {% if form.sync_interval_minutes.errors %}
                        <div class="text-danger small">{{ form.sync_interval_minutes.errors }}</div>
                    {% endif %}
                    <small class="form-text text-muted">Интервал автоматической синхронизации</small>
                </div>
            </div>
            
            <div class="mb-3">
                <label for="{{ form.ics_url.id_for_label }}" class="form-label">
                    {{ form.ics_url.label }} <span class="text-danger">*</span>
                </label>
                {{ form.ics_url }}
                {% if form.ics_url.errors %}
                    <div class="text-danger small">{{ form.ics_url.errors }}</div>
                {% endif %}
                <small class="form-text text-muted">
                    URL календаря в формате iCalendar (.ics). 
                    Обычно это ссылка на экспорт календаря из сервиса бронирований.
                </small>
            </div>
            
            <div class="mb-3">
                <div class="form-check">
                    {{ form.is_active }}
                    <label class="form-check-label" for="{{ form.is_active.id_for_label }}">
                        {{ form.is_active.label }}
                    </label>
                </div>
                {% if form.is_active.errors %}
                    <div class="text-danger small">{{ form.is_active.errors }}</div>
                {% endif %}
                <small class="form-text text-muted">
                    Только активные календари будут синхронизироваться автоматически
                </small>
            </div>
            
            <div class="alert alert-info">
                <strong><i class="bi bi-info-circle"></i> Информация:</strong><br>
                После создания календаря выполните синхронизацию для загрузки бронирований.
                Система будет автоматически проверять пересечения дат с внешними бронированиями.
            </div>
            
            <div class="d-flex justify-content-end gap-2">
                <a href="{% url 'rent:external_calendar_list' %}" class="btn btn-secondary">Отмена</a>
                <button type="submit" class="btn btn-primary">
                    <i class="bi bi-check-circle"></i> Сохранить
                </button>
            </div>
        </form>
    </div>
</div>
{% endblock %}

```

```html
{% extends 'base.html' %}

{% block title %}Удаление внешнего календаря - CRM Система{% endblock %}

{% block content %}
<div class="card">
    <div class="card-body">
        <h3 class="mb-4">Вы уверены, что хотите удалить внешний календарь?</h3>
        <p><strong>{{ object.get_name_display }}</strong></p>
        <p class="text-muted">{{ object.ics_url }}</p>
        <p class="text-danger">
            <i class="bi bi-exclamation-triangle"></i> 
            Все связанные внешние бронирования также будут удалены ({{ object.bookings.count }} шт.)
        </p>
        
        <form method="post">
            {% csrf_token %}
            <div class="d-flex justify-content-end gap-2">
                <a href="{% url 'rent:external_calendar_list' %}" class="btn btn-secondary">Отмена</a>
                <button type="submit" class="btn btn-danger">
                    <i class="bi bi-trash"></i> Удалить
                </button>
            </div>
        </form>
    </div>
</div>
{% endblock %}

```

```python
"""
Views для управления внешними календарями
"""
from django.views.generic import ListView, CreateView, UpdateView, DeleteView
from django.urls import reverse_lazy
from django.contrib import messages
from django.http import JsonResponse
from django.views.decorators.http import require_http_methods
from django.contrib.auth.decorators import login_required
from .models import ExternalCalendar
from .external_calendar_forms import ExternalCalendarForm
from .sync_service import CalendarSyncService
from accounts.mixins import RentAccessMixin


class ExternalCalendarListView(RentAccessMixin, ListView):
    """
    Список внешних календарей
    """
    model = ExternalCalendar
    template_name = 'rent/external_calendar_list.html'
    context_object_name = 'calendars'


class ExternalCalendarCreateView(RentAccessMixin, CreateView):
    """
    Создание внешнего календаря
    """
    model = ExternalCalendar
    form_class = ExternalCalendarForm
    template_name = 'rent/external_calendar_form.html'
    success_url = reverse_lazy('rent:external_calendar_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Внешний календарь успешно создан')
        return super().form_valid(form)


class ExternalCalendarUpdateView(RentAccessMixin, UpdateView):
    """
    Редактирование внешнего календаря
    """
    model = ExternalCalendar
    form_class = ExternalCalendarForm
    template_name = 'rent/external_calendar_form.html'
    success_url = reverse_lazy('rent:external_calendar_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Внешний календарь успешно обновлён')
        return super().form_valid(form)


class ExternalCalendarDeleteView(RentAccessMixin, DeleteView):
    """
    Удаление внешнего календаря
    """
    model = ExternalCalendar
    template_name = 'rent/external_calendar_confirm_delete.html'
    success_url = reverse_lazy('rent:external_calendar_list')
    
    def delete(self, request, *args, **kwargs):
        messages.success(self.request, 'Внешний календарь успешно удалён')
        return super().delete(request, *args, **kwargs)


@login_required
@require_http_methods(["POST"])
def sync_calendar_view(request, pk):
    """
    Ручная синхронизация календаря
    """
    try:
        calendar = ExternalCalendar.objects.get(pk=pk)
        
        if not request.user.has_rent_access():
            return JsonResponse({'success': False, 'error': 'Нет доступа'}, status=403)
        
        service = CalendarSyncService(calendar)
        stats = service.sync()
        
        messages.success(
            request,
            f'Синхронизация завершена: добавлено {stats["added"]}, '
            f'обновлено {stats["updated"]}, удалено {stats["deleted"]}'
        )
        
        return JsonResponse({
            'success': True,
            'stats': stats,
            'last_sync': calendar.last_sync.isoformat() if calendar.last_sync else None
        })
        
    except ExternalCalendar.DoesNotExist:
        return JsonResponse({'success': False, 'error': 'Календарь не найден'}, status=404)
    except Exception as e:
        return JsonResponse({'success': False, 'error': str(e)}, status=500)


@login_required
@require_http_methods(["POST"])
def sync_all_calendars_view(request):
    """
    Синхронизация всех календарей
    """
    if not request.user.has_rent_access():
        return JsonResponse({'success': False, 'error': 'Нет доступа'}, status=403)
    
    from .sync_service import sync_all_calendars
    
    results = sync_all_calendars()
    
    success_count = sum(1 for r in results if r['success'])
    total_count = len(results)
    
    messages.success(
        request,
        f'Синхронизировано {success_count} из {total_count} календарей'
    )
    
    return JsonResponse({
        'success': True,
        'results': [
            {
                'calendar_id': r['calendar'].id,
                'calendar_name': str(r['calendar']),
                'success': r['success'],
                'stats': r.get('stats'),
                'error': r.get('error')
            }
            for r in results
        ]
    })


```

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{% block title %}CRM Система{% endblock %}</title>
    
    <!-- Bootstrap 5 CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
    <!-- Bootstrap Icons -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.1/font/bootstrap-icons.css">
    
    <style>
        .sidebar {
            min-height: 100vh;
            background: linear-gradient(180deg, #4f46e5 0%, #7c3aed 100%);
        }
        .sidebar .nav-link {
            color: rgba(255, 255, 255, 0.8);
            padding: 0.75rem 1rem;
            margin: 0.25rem 0;
            border-radius: 0.5rem;
        }
        .sidebar .nav-link:hover,
        .sidebar .nav-link.active {
            color: white;
            background-color: rgba(255, 255, 255, 0.1);
        }
        .main-content {
            background-color: #f8f9fa;
            min-height: 100vh;
        }
        .card {
            border: none;
            box-shadow: 0 0.125rem 0.25rem rgba(0, 0, 0, 0.075);
            margin-bottom: 1.5rem;
        }
        .stat-card {
            border-left: 4px solid #4f46e5;
        }
        .stat-card.rent {
            border-left-color: #10b981;
        }
        .stat-card.lessons {
            border-left-color: #f59e0b;
        }
    </style>
    
    {% block extra_css %}{% endblock %}
</head>
<body>
    <div class="container-fluid">
        <div class="row">
            <!-- Sidebar -->
            <nav class="col-md-3 col-lg-2 sidebar px-0">
                <div class="p-3">
                    <h4 class="text-white mb-4">
                        <i class="bi bi-briefcase"></i> CRM Система
                    </h4>
                    
                    <ul class="nav flex-column">
                        <li class="nav-item">
                            <a class="nav-link {% if request.resolver_match.url_name == 'dashboard' %}active{% endif %}" href="{% url 'dashboard' %}">
                                <i class="bi bi-speedometer2"></i> Главная
                            </a>
                        </li>
                        
                        {% if user.has_rent_access %}
                        <li class="nav-item">
                            <a class="nav-link {% if 'rent' in request.path and 'calendar' not in request.path %}active{% endif %}" href="{% url 'rent:booking_list' %}">
                                <i class="bi bi-house-door"></i> Аренда
                            </a>
                        </li>
                        <li class="nav-item">
                            <a class="nav-link {% if 'calendar' in request.path %}active{% endif %}" href="{% url 'rent:calendar' %}">
                                <i class="bi bi-calendar3"></i> Календарь
                            </a>
                        </li>
                        {% endif %}
                        
                        {% if user.has_lessons_access %}
                        <li class="nav-item">
                            <a class="nav-link {% if 'lessons' in request.path %}active{% endif %}" href="{% url 'lessons:lesson_list' %}">
                                <i class="bi bi-book"></i> Обучение
                            </a>
                        </li>
                        {% endif %}
                        
                        <li class="nav-item">
                            <a class="nav-link {% if 'clients' in request.path %}active{% endif %}" href="{% url 'clients:client_list' %}">
                                <i class="bi bi-people"></i> Клиенты
                            </a>
                        </li>
                        
                        <li class="nav-item">
                            <a class="nav-link {% if 'payments' in request.path %}active{% endif %}" href="{% url 'payments:payment_list' %}">
                                <i class="bi bi-cash-coin"></i> Платежи
                            </a>
                        </li>
                        
                        <li class="nav-item">
                            <a class="nav-link {% if 'reports' in request.path %}active{% endif %}" href="{% url 'reports:dashboard' %}">
                                <i class="bi bi-graph-up"></i> Отчёты
                            </a>
                        </li>
                        
                        {% if user.is_admin %}
                        <li class="nav-item">
                            <a class="nav-link" href="{% url 'admin:index' %}" target="_blank">
                                <i class="bi bi-gear"></i> Админ-панель
                            </a>
                        </li>
                        {% endif %}
                    </ul>
                </div>
                
                <div class="px-3 pb-3 mt-auto">
                    <div class="text-white-50 small mb-2">
                        <i class="bi bi-person-circle"></i> {{ user.get_full_name|default:user.username }}
                    </div>
                    <div class="text-white-50 small mb-3">
                        <span class="badge bg-light text-dark">{{ user.get_role_display }}</span>
                    </div>
                    <a href="{% url 'accounts:logout' %}" class="btn btn-outline-light btn-sm w-100">
                        <i class="bi bi-box-arrow-right"></i> Выход
                    </a>
                </div>
            </nav>
            
            <!-- Main content -->
            <main class="col-md-9 col-lg-10 ms-sm-auto main-content">
                <div class="container-fluid py-4">
                    {% if messages %}
                        {% for message in messages %}
                            <div class="alert alert-{{ message.tags }} alert-dismissible fade show" role="alert">
                                {{ message }}
                                <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
                            </div>
                        {% endfor %}
                    {% endif %}
                    
                    {% block content %}{% endblock %}
                </div>
            </main>
        </div>
    </div>
    
    <!-- Bootstrap 5 JS -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
    {% block extra_js %}{% endblock %}
</body>
</html>


```


Настраиваю логирование, исправляю валидацию и создаю миграции:


```python
"""
Формы для аренды
"""
from django import forms
from .models import Booking
from clients.models import Client


class BookingForm(forms.ModelForm):
    """
    Форма для создания/редактирования бронирования
    """
    class Meta:
        model = Booking
        fields = ['client', 'date_from', 'date_to', 'price', 'status', 'guests_count', 'notes']
        widgets = {
            'client': forms.Select(attrs={
                'class': 'form-select'
            }),
            'date_from': forms.DateInput(attrs={
                'class': 'form-control',
                'type': 'date'
            }),
            'date_to': forms.DateInput(attrs={
                'class': 'form-control',
                'type': 'date'
            }),
            'price': forms.NumberInput(attrs={
                'class': 'form-control',
                'step': '0.01',
                'min': '0'
            }),
            'status': forms.Select(attrs={
                'class': 'form-select'
            }),
            'guests_count': forms.NumberInput(attrs={
                'class': 'form-control',
                'min': '1'
            }),
            'notes': forms.Textarea(attrs={
                'class': 'form-control',
                'rows': 3,
                'placeholder': 'Дополнительная информация'
            }),
        }
        labels = {
            'client': 'Клиент',
            'date_from': 'Дата заезда',
            'date_to': 'Дата выезда',
            'price': 'Цена',
            'status': 'Статус',
            'guests_count': 'Количество гостей',
            'notes': 'Заметки',
        }
    
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.fields['client'].queryset = Client.objects.filter(business_type='RENT').order_by('full_name')
    
    def clean(self):
        cleaned_data = super().clean()
        date_from = cleaned_data.get('date_from')
        date_to = cleaned_data.get('date_to')
        
        if date_from and date_to:
            if date_to <= date_from:
                raise forms.ValidationError('Дата выезда должна быть позже даты заезда')
            
            # Проверка пересечений с другими бронированиями
            instance = self.instance
            # Создаём временный объект для проверки конфликтов
            if instance.pk:
                # При редактировании используем существующий объект
                if instance.has_date_conflict(date_from, date_to):
                    raise forms.ValidationError(
                        'Выбранные даты пересекаются с существующим бронированием '
                        '(внутренним или из внешнего календаря)'
                    )
            else:
                # При создании создаём временный объект
                temp_booking = Booking(
                    date_from=date_from,
                    date_to=date_to,
                    status=Booking.BookingStatus.BOOKED
                )
                if temp_booking.has_date_conflict(date_from, date_to):
                    raise forms.ValidationError(
                        'Выбранные даты пересекаются с существующим бронированием '
                        '(внутренним или из внешнего календаря)'
                    )
        
        return cleaned_data


```

```python
"""
Django settings for crm_project project.

Generated by 'django-admin startproject' using Django 4.2.7.

For more information on this file, see
https://docs.djangoproject.com/en/4.2/topics/settings/

For the full list of settings and their values, see
https://docs.djangoproject.com/en/4.2/ref/settings/
"""

from pathlib import Path

# Build paths inside the project like this: BASE_DIR / 'subdir'.
BASE_DIR = Path(__file__).resolve().parent.parent


# Quick-start development settings - unsuitable for production
# See https://docs.djangoproject.com/en/4.2/howto/deployment/checklist/

# SECURITY WARNING: keep the secret key used in production secret!
SECRET_KEY = 'django-insecure-&t@8p5h!=2o&5qeixgv%i1sx#e)nuuz(gqj&c+42#-ueoo4sz!'

# SECURITY WARNING: don't run with debug turned on in production!
DEBUG = True

ALLOWED_HOSTS = []


# Application definition

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    # Локальные приложения
    'accounts',
    'clients',
    'payments',
    'rent',
    'lessons',
    'reports',
]

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]

ROOT_URLCONF = 'crm_project.urls'

TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [BASE_DIR / 'templates'],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]

WSGI_APPLICATION = 'crm_project.wsgi.application'


# Database
# https://docs.djangoproject.com/en/4.2/ref/settings/#databases

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}


# Password validation
# https://docs.djangoproject.com/en/4.2/ref/settings/#auth-password-validators

AUTH_PASSWORD_VALIDATORS = [
    {
        'NAME': 'django.contrib.auth.password_validation.UserAttributeSimilarityValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.MinimumLengthValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.CommonPasswordValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.NumericPasswordValidator',
    },
]


# Internationalization
# https://docs.djangoproject.com/en/4.2/topics/i18n/

LANGUAGE_CODE = 'en-us'

TIME_ZONE = 'UTC'

USE_I18N = True

USE_TZ = True


# Static files (CSS, JavaScript, Images)
# https://docs.djangoproject.com/en/4.2/howto/static-files/

STATIC_URL = 'static/'

# Default primary key field type
# https://docs.djangoproject.com/en/4.2/ref/settings/#default-auto-field

DEFAULT_AUTO_FIELD = 'django.db.models.BigAutoField'

# Кастомная модель пользователя
AUTH_USER_MODEL = 'accounts.User'

# Язык и время
LANGUAGE_CODE = 'ru-ru'
TIME_ZONE = 'Europe/Moscow'

# Статические файлы
STATIC_URL = 'static/'
STATIC_ROOT = BASE_DIR / 'staticfiles'

# Медиа файлы
MEDIA_URL = 'media/'
MEDIA_ROOT = BASE_DIR / 'media'

# URL для логина/логаута
LOGIN_URL = 'accounts:login'
LOGIN_REDIRECT_URL = 'dashboard'
LOGOUT_REDIRECT_URL = 'accounts:login'

# Логирование
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'formatters': {
        'verbose': {
            'format': '{levelname} {asctime} {module} {message}',
            'style': '{',
        },
        'simple': {
            'format': '{levelname} {message}',
            'style': '{',
        },
    },
    'handlers': {
        'file': {
            'level': 'INFO',
            'class': 'logging.FileHandler',
            'filename': BASE_DIR / 'logs' / 'crm.log',
            'formatter': 'verbose',
        },
        'console': {
            'level': 'DEBUG',
            'class': 'logging.StreamHandler',
            'formatter': 'simple',
        },
    },
    'loggers': {
        'rent.sync_service': {
            'handlers': ['file', 'console'],
            'level': 'INFO',
            'propagate': False,
        },
        'django': {
            'handlers': ['file', 'console'],
            'level': 'INFO',
            'propagate': False,
        },
    },
}

```

```python
"""
Админка для rent
"""
from django.contrib import admin
from .models import Booking, ExternalCalendar, ExternalBooking


@admin.register(Booking)
class BookingAdmin(admin.ModelAdmin):
    list_display = ['client', 'date_from', 'date_to', 'price', 'status', 'guests_count', 'created_at']
    list_filter = ['status', 'date_from', 'created_at']
    search_fields = ['client__full_name', 'client__phone']
    readonly_fields = ['created_at', 'updated_at']


@admin.register(ExternalCalendar)
class ExternalCalendarAdmin(admin.ModelAdmin):
    list_display = ['name', 'ics_url', 'is_active', 'last_sync', 'sync_interval_minutes', 'created_at']
    list_filter = ['name', 'is_active', 'created_at']
    search_fields = ['ics_url']
    readonly_fields = ['last_sync', 'created_at', 'updated_at']


@admin.register(ExternalBooking)
class ExternalBookingAdmin(admin.ModelAdmin):
    list_display = ['external_calendar', 'date_from', 'date_to', 'summary', 'created_at']
    list_filter = ['external_calendar', 'date_from', 'created_at']
    search_fields = ['summary', 'uid']
    readonly_fields = ['uid', 'created_at', 'updated_at']

```


Применяю миграции и исправляю валидацию:


```python
            # Проверка пересечений с другими бронированиями
            from django.db.models import Q
            from django.apps import apps
            
            # Проверяем пересечения с внутренними бронированиями
            conflicting_bookings = Booking.objects.filter(
                Q(status__in=[Booking.BookingStatus.BOOKED, Booking.BookingStatus.PAID]),
                Q(date_from__lt=date_to, date_to__gt=date_from)
            )
            
            # Исключаем текущее бронирование при редактировании
            if self.instance.pk:
                conflicting_bookings = conflicting_bookings.exclude(pk=self.instance.pk)
            
            if conflicting_bookings.exists():
                raise forms.ValidationError(
                    'Выбранные даты пересекаются с существующим внутренним бронированием'
                )
            
            # Проверяем пересечения с внешними бронированиями
            ExternalBooking = apps.get_model('rent', 'ExternalBooking')
            conflicting_external = ExternalBooking.objects.filter(
                external_calendar__is_active=True,
                date_from__lt=date_to,
                date_to__gt=date_from
            )
            
            if conflicting_external.exists():
                raise forms.ValidationError(
                    'Выбранные даты пересекаются с бронированием из внешнего календаря'
                )
```


Читаю forms.py и исправляю валидацию:


```python
"""
Management команда для синхронизации всех календарей
"""
from django.core.management.base import BaseCommand
from rent.sync_service import sync_all_calendars


class Command(BaseCommand):
    help = 'Синхронизация всех активных внешних календарей'

    def handle(self, *args, **options):
        self.stdout.write('Начинаем синхронизацию календарей...')
        
        results = sync_all_calendars()
        
        success_count = sum(1 for r in results if r['success'])
        total_count = len(results)
        
        self.stdout.write(
            self.style.SUCCESS(
                f'Синхронизация завершена: {success_count} из {total_count} календарей'
            )
        )
        
        for result in results:
            calendar = result['calendar']
            if result['success']:
                stats = result['stats']
                self.stdout.write(
                    f"  ✓ {calendar.get_name_display()}: "
                    f"добавлено {stats['added']}, обновлено {stats['updated']}, "
                    f"удалено {stats['deleted']}"
                )
            else:
                self.stdout.write(
                    self.style.ERROR(
                        f"  ✗ {calendar.get_name_display()}: {result['error']}"
                    )
                )

```

```markdown
# Синхронизация внешних календарей

## Описание

Система поддерживает синхронизацию бронирований из внешних сервисов через формат iCalendar (.ics):
- Авито
- Циан
- Суточно.ру
- Любые другие сервисы, поддерживающие экспорт в .ics

## Установка и настройка

### 1. Добавление внешнего календаря

1. Перейдите в раздел **Аренда → Внешние календари**
2. Нажмите **Новый календарь**
3. Заполните форму:
   - **Источник**: Выберите сервис (Авито, Циан, Суточно.ру или Другое)
   - **URL календаря**: Вставьте ссылку на экспорт календаря (.ics)
   - **Интервал синхронизации**: Укажите, как часто синхронизировать (в минутах)
   - **Активен**: Включите для автоматической синхронизации

### 2. Получение URL календаря

#### Авито
1. Зайдите в личный кабинет
2. Перейдите в раздел "Объявления"
3. Выберите объявление
4. Найдите раздел "Календарь" или "Экспорт календаря"
5. Скопируйте ссылку на .ics файл

#### Циан
1. Зайдите в личный кабинет
2. Перейдите в "Мои объявления"
3. Выберите объявление
4. Найдите опцию "Экспорт календаря" или "Ссылка на календарь"
5. Скопируйте URL

#### Суточно.ру
1. Зайдите в личный кабинет
2. Перейдите в "Объявления"
3. Выберите объявление
4. Найдите раздел "Календарь занятости"
5. Скопируйте ссылку на экспорт

## Синхронизация

### Ручная синхронизация

1. **Один календарь**: Нажмите кнопку синхронизации рядом с календарём
2. **Все календари**: Нажмите кнопку "Синхронизировать все" в списке календарей

### Автоматическая синхронизация

Система автоматически синхронизирует календари согласно установленному интервалу.
Для настройки автоматической синхронизации используйте cron или планировщик задач:

```bash
# Синхронизация каждые 30 минут
*/30 * * * * cd /path/to/crm && venv/bin/python manage.py sync_calendars
```

Или через Django management команду:

```bash
python manage.py sync_calendars
```

## Бизнес-правила

1. **Блокировка дат**: Если дата занята во внешнем календаре, она считается занятой в системе
2. **Валидация пересечений**: При создании внутреннего бронирования система проверяет пересечения с внешними
3. **Только чтение**: Внешние бронирования нельзя редактировать вручную - они обновляются только при синхронизации
4. **Уникальность**: Система использует UID событий для предотвращения дубликатов

## Календарный интерфейс

В разделе **Аренда → Календарь** отображаются:
- **Синие** блоки - внутренние бронирования
- **Жёлтые** блоки - внешние бронирования
- **Красный** фон - занятые (заблокированные) даты

## Логирование

Все операции синхронизации логируются в файл `logs/crm.log`:
- Успешные синхронизации
- Ошибки загрузки календарей
- Ошибки парсинга
- Статистика синхронизации

## Устранение проблем

### Календарь не синхронизируется

1. Проверьте, что URL доступен и возвращает .ics файл
2. Убедитесь, что календарь активен
3. Проверьте логи в `logs/crm.log`
4. Попробуйте выполнить ручную синхронизацию

### Даты не отображаются в календаре

1. Убедитесь, что синхронизация выполнена успешно
2. Проверьте, что даты в календаре находятся в выбранном периоде
3. Убедитесь, что календарь активен

### Ошибки парсинга

1. Проверьте формат календаря - должен быть валидный iCalendar
2. Убедитесь, что события имеют UID
3. Проверьте часовой пояс - система автоматически конвертирует в локальный

## Технические детали

- Используется библиотека `icalendar` для парсинга
- Поддержка часовых поясов через `pytz`
- Автоматическое удаление событий, которых больше нет в календаре
- Обновление существующих событий по UID
- Логирование всех операций

```


Исправляю получение CSRF токена в JavaScript:


```html
{% extends 'base.html' %}

{% block title %}Внешние календари - CRM Система{% endblock %}

{% block content %}
<div class="d-flex justify-content-between align-items-center mb-4">
    <h1><i class="bi bi-cloud-arrow-down"></i> Внешние календари</h1>
    <div>
        <button onclick="syncAllCalendars()" class="btn btn-outline-primary me-2">
            <i class="bi bi-arrow-repeat"></i> Синхронизировать все
        </button>
        <a href="{% url 'rent:external_calendar_create' %}" class="btn btn-primary">
            <i class="bi bi-plus-circle"></i> Новый календарь
        </a>
    </div>
</div>

<div class="card">
    <div class="card-body">
        {% if calendars %}
            <div class="table-responsive">
                <table class="table table-hover">
                    <thead>
                        <tr>
                            <th>Источник</th>
                            <th>URL</th>
                            <th>Статус</th>
                            <th>Последняя синхронизация</th>
                            <th>Интервал</th>
                            <th>Бронирований</th>
                            <th>Действия</th>
                        </tr>
                    </thead>
                    <tbody>
                        {% for calendar in calendars %}
                        <tr>
                            <td><strong>{{ calendar.get_name_display }}</strong></td>
                            <td>
                                <a href="{{ calendar.ics_url }}" target="_blank" class="text-truncate d-inline-block" style="max-width: 300px;">
                                    {{ calendar.ics_url|truncatechars:50 }}
                                </a>
                            </td>
                            <td>
                                {% if calendar.is_active %}
                                    <span class="badge bg-success">Активен</span>
                                {% else %}
                                    <span class="badge bg-secondary">Неактивен</span>
                                {% endif %}
                            </td>
                            <td>
                                {% if calendar.last_sync %}
                                    {{ calendar.last_sync|date:"d.m.Y H:i" }}
                                    {% if calendar.needs_sync %}
                                        <span class="badge bg-warning">Требуется синхронизация</span>
                                    {% endif %}
                                {% else %}
                                    <span class="text-muted">Никогда</span>
                                {% endif %}
                            </td>
                            <td>{{ calendar.sync_interval_minutes }} мин</td>
                            <td>
                                <span class="badge bg-info">{{ calendar.bookings.count }}</span>
                            </td>
                            <td>
                                <button onclick="syncCalendar({{ calendar.id }})" class="btn btn-sm btn-outline-primary" title="Синхронизировать">
                                    <i class="bi bi-arrow-repeat"></i>
                                </button>
                                <a href="{% url 'rent:external_calendar_update' calendar.pk %}" class="btn btn-sm btn-outline-secondary">
                                    <i class="bi bi-pencil"></i>
                                </a>
                                <a href="{% url 'rent:external_calendar_delete' calendar.pk %}" class="btn btn-sm btn-outline-danger">
                                    <i class="bi bi-trash"></i>
                                </a>
                            </td>
                        </tr>
                        {% endfor %}
                    </tbody>
                </table>
            </div>
        {% else %}
            <div class="text-center py-5">
                <i class="bi bi-inbox" style="font-size: 3rem; color: #ccc;"></i>
                <p class="text-muted mt-3">Внешние календари не настроены</p>
                <a href="{% url 'rent:external_calendar_create' %}" class="btn btn-primary">
                    <i class="bi bi-plus-circle"></i> Добавить первый календарь
                </a>
            </div>
        {% endif %}
    </div>
</div>

<script>
function syncCalendar(calendarId) {
    const btn = event.target.closest('button');
    const originalHtml = btn.innerHTML;
    btn.disabled = true;
    btn.innerHTML = '<span class="spinner-border spinner-border-sm"></span>';
    
    fetch(`{% url 'rent:external_calendar_sync' 0 %}`.replace('0', calendarId), {
        method: 'POST',
        headers: {
            'X-CSRFToken': getCookie('csrftoken'),
            'Content-Type': 'application/json'
        }
    })
    .then(response => response.json())
    .then(data => {
        if (data.success) {
            alert(`Синхронизация завершена!\nДобавлено: ${data.stats.added}\nОбновлено: ${data.stats.updated}\nУдалено: ${data.stats.deleted}`);
            location.reload();
        } else {
            alert('Ошибка: ' + data.error);
        }
    })
    .catch(error => {
        alert('Ошибка синхронизации: ' + error);
    })
    .finally(() => {
        btn.disabled = false;
        btn.innerHTML = originalHtml;
    });
}

function syncAllCalendars() {
    if (!confirm('Синхронизировать все активные календари?')) return;
    
    const btn = event.target;
    const originalHtml = btn.innerHTML;
    btn.disabled = true;
    btn.innerHTML = '<span class="spinner-border spinner-border-sm"></span> Синхронизация...';
    
    fetch('{% url "rent:external_calendar_sync_all" %}', {
        method: 'POST',
        headers: {
            'X-CSRFToken': '{{ csrf_token }}',
            'Content-Type': 'application/json'
        }
    })
    .then(response => response.json())
    .then(data => {
        if (data.success) {
            alert('Синхронизация всех календарей завершена!');
            location.reload();
        } else {
            alert('Ошибка: ' + data.error);
        }
    })
    .catch(error => {
        alert('Ошибка синхронизации: ' + error);
    })
    .finally(() => {
        btn.disabled = false;
        btn.innerHTML = originalHtml;
    });
}
</script>
{% endblock %}


```

```html
{% extends 'base.html' %}

{% block title %}Внешние календари - CRM Система{% endblock %}

{% block content %}
<div class="d-flex justify-content-between align-items-center mb-4">
    <h1><i class="bi bi-cloud-arrow-down"></i> Внешние календари</h1>
    <div>
        <button onclick="syncAllCalendars()" class="btn btn-outline-primary me-2">
            <i class="bi bi-arrow-repeat"></i> Синхронизировать все
        </button>
        <a href="{% url 'rent:external_calendar_create' %}" class="btn btn-primary">
            <i class="bi bi-plus-circle"></i> Новый календарь
        </a>
    </div>
</div>

<div class="card">
    <div class="card-body">
        {% if calendars %}
            <div class="table-responsive">
                <table class="table table-hover">
                    <thead>
                        <tr>
                            <th>Источник</th>
                            <th>URL</th>
                            <th>Статус</th>
                            <th>Последняя синхронизация</th>
                            <th>Интервал</th>
                            <th>Бронирований</th>
                            <th>Действия</th>
                        </tr>
                    </thead>
                    <tbody>
                        {% for calendar in calendars %}
                        <tr>
                            <td><strong>{{ calendar.get_name_display }}</strong></td>
                            <td>
                                <a href="{{ calendar.ics_url }}" target="_blank" class="text-truncate d-inline-block" style="max-width: 300px;">
                                    {{ calendar.ics_url|truncatechars:50 }}
                                </a>
                            </td>
                            <td>
                                {% if calendar.is_active %}
                                    <span class="badge bg-success">Активен</span>
                                {% else %}
                                    <span class="badge bg-secondary">Неактивен</span>
                                {% endif %}
                            </td>
                            <td>
                                {% if calendar.last_sync %}
                                    {{ calendar.last_sync|date:"d.m.Y H:i" }}
                                    {% if calendar.needs_sync %}
                                        <span class="badge bg-warning">Требуется синхронизация</span>
                                    {% endif %}
                                {% else %}
                                    <span class="text-muted">Никогда</span>
                                {% endif %}
                            </td>
                            <td>{{ calendar.sync_interval_minutes }} мин</td>
                            <td>
                                <span class="badge bg-info">{{ calendar.bookings.count }}</span>
                            </td>
                            <td>
                                <button onclick="syncCalendar({{ calendar.id }})" class="btn btn-sm btn-outline-primary" title="Синхронизировать">
                                    <i class="bi bi-arrow-repeat"></i>
                                </button>
                                <a href="{% url 'rent:external_calendar_update' calendar.pk %}" class="btn btn-sm btn-outline-secondary">
                                    <i class="bi bi-pencil"></i>
                                </a>
                                <a href="{% url 'rent:external_calendar_delete' calendar.pk %}" class="btn btn-sm btn-outline-danger">
                                    <i class="bi bi-trash"></i>
                                </a>
                            </td>
                        </tr>
                        {% endfor %}
                    </tbody>
                </table>
            </div>
        {% else %}
            <div class="text-center py-5">
                <i class="bi bi-inbox" style="font-size: 3rem; color: #ccc;"></i>
                <p class="text-muted mt-3">Внешние календари не настроены</p>
                <a href="{% url 'rent:external_calendar_create' %}" class="btn btn-primary">
                    <i class="bi bi-plus-circle"></i> Добавить первый календарь
                </a>
            </div>
        {% endif %}
    </div>
</div>

<script>
function syncCalendar(calendarId) {
    const btn = event.target.closest('button');
    const originalHtml = btn.innerHTML;
    btn.disabled = true;
    btn.innerHTML = '<span class="spinner-border spinner-border-sm"></span>';
    
    fetch(`{% url 'rent:external_calendar_sync' 0 %}`.replace('0', calendarId), {
        method: 'POST',
        headers: {
            'X-CSRFToken': getCookie('csrftoken'),
            'Content-Type': 'application/json'
        }
    })
    .then(response => response.json())
    .then(data => {
        if (data.success) {
            alert(`Синхронизация завершена!\nДобавлено: ${data.stats.added}\nОбновлено: ${data.stats.updated}\nУдалено: ${data.stats.deleted}`);
            location.reload();
        } else {
            alert('Ошибка: ' + data.error);
        }
    })
    .catch(error => {
        alert('Ошибка синхронизации: ' + error);
    })
    .finally(() => {
        btn.disabled = false;
        btn.innerHTML = originalHtml;
    });
}

function syncAllCalendars() {
    if (!confirm('Синхронизировать все активные календари?')) return;
    
    const btn = event.target;
    const originalHtml = btn.innerHTML;
    btn.disabled = true;
    btn.innerHTML = '<span class="spinner-border spinner-border-sm"></span> Синхронизация...';
    
    fetch('{% url "rent:external_calendar_sync_all" %}', {
        method: 'POST',
        headers: {
            'X-CSRFToken': getCookie('csrftoken'),
            'Content-Type': 'application/json'
        }
    })
    .then(response => response.json())
    .then(data => {
        if (data.success) {
            alert('Синхронизация всех календарей завершена!');
            location.reload();
        } else {
            alert('Ошибка: ' + data.error);
        }
    })
    .catch(error => {
        alert('Ошибка синхронизации: ' + error);
    })
    .finally(() => {
        btn.disabled = false;
        btn.innerHTML = originalHtml;
    });
}
</script>
{% endblock %}


```

```html
{% extends 'base.html' %}

{% block title %}Внешние календари - CRM Система{% endblock %}

{% block content %}
<div class="d-flex justify-content-between align-items-center mb-4">
    <h1><i class="bi bi-cloud-arrow-down"></i> Внешние календари</h1>
    <div>
        <button onclick="syncAllCalendars()" class="btn btn-outline-primary me-2">
            <i class="bi bi-arrow-repeat"></i> Синхронизировать все
        </button>
        <a href="{% url 'rent:external_calendar_create' %}" class="btn btn-primary">
            <i class="bi bi-plus-circle"></i> Новый календарь
        </a>
    </div>
</div>

<div class="card">
    <div class="card-body">
        {% if calendars %}
            <div class="table-responsive">
                <table class="table table-hover">
                    <thead>
                        <tr>
                            <th>Источник</th>
                            <th>URL</th>
                            <th>Статус</th>
                            <th>Последняя синхронизация</th>
                            <th>Интервал</th>
                            <th>Бронирований</th>
                            <th>Действия</th>
                        </tr>
                    </thead>
                    <tbody>
                        {% for calendar in calendars %}
                        <tr>
                            <td><strong>{{ calendar.get_name_display }}</strong></td>
                            <td>
                                <a href="{{ calendar.ics_url }}" target="_blank" class="text-truncate d-inline-block" style="max-width: 300px;">
                                    {{ calendar.ics_url|truncatechars:50 }}
                                </a>
                            </td>
                            <td>
                                {% if calendar.is_active %}
                                    <span class="badge bg-success">Активен</span>
                                {% else %}
                                    <span class="badge bg-secondary">Неактивен</span>
                                {% endif %}
                            </td>
                            <td>
                                {% if calendar.last_sync %}
                                    {{ calendar.last_sync|date:"d.m.Y H:i" }}
                                    {% if calendar.needs_sync %}
                                        <span class="badge bg-warning">Требуется синхронизация</span>
                                    {% endif %}
                                {% else %}
                                    <span class="text-muted">Никогда</span>
                                {% endif %}
                            </td>
                            <td>{{ calendar.sync_interval_minutes }} мин</td>
                            <td>
                                <span class="badge bg-info">{{ calendar.bookings.count }}</span>
                            </td>
                            <td>
                                <button onclick="syncCalendar({{ calendar.id }})" class="btn btn-sm btn-outline-primary" title="Синхронизировать">
                                    <i class="bi bi-arrow-repeat"></i>
                                </button>
                                <a href="{% url 'rent:external_calendar_update' calendar.pk %}" class="btn btn-sm btn-outline-secondary">
                                    <i class="bi bi-pencil"></i>
                                </a>
                                <a href="{% url 'rent:external_calendar_delete' calendar.pk %}" class="btn btn-sm btn-outline-danger">
                                    <i class="bi bi-trash"></i>
                                </a>
                            </td>
                        </tr>
                        {% endfor %}
                    </tbody>
                </table>
            </div>
        {% else %}
            <div class="text-center py-5">
                <i class="bi bi-inbox" style="font-size: 3rem; color: #ccc;"></i>
                <p class="text-muted mt-3">Внешние календари не настроены</p>
                <a href="{% url 'rent:external_calendar_create' %}" class="btn btn-primary">
                    <i class="bi bi-plus-circle"></i> Добавить первый календарь
                </a>
            </div>
        {% endif %}
    </div>
</div>

<script>
function getCookie(name) {
    let cookieValue = null;
    if (document.cookie && document.cookie !== '') {
        const cookies = document.cookie.split(';');
        for (let i = 0; i < cookies.length; i++) {
            const cookie = cookies[i].trim();
            if (cookie.substring(0, name.length + 1) === (name + '=')) {
                cookieValue = decodeURIComponent(cookie.substring(name.length + 1));
                break;
            }
        }
    }
    return cookieValue;
}

function syncCalendar(calendarId) {
    const btn = event.target.closest('button');
    const originalHtml = btn.innerHTML;
    btn.disabled = true;
    btn.innerHTML = '<span class="spinner-border spinner-border-sm"></span>';
    
    fetch(`{% url 'rent:external_calendar_sync' 0 %}`.replace('0', calendarId), {
        method: 'POST',
        headers: {
            'X-CSRFToken': getCookie('csrftoken'),
            'Content-Type': 'application/json'
        }
    })
    .then(response => response.json())
    .then(data => {
        if (data.success) {
            alert(`Синхронизация завершена!\nДобавлено: ${data.stats.added}\nОбновлено: ${data.stats.updated}\nУдалено: ${data.stats.deleted}`);
            location.reload();
        } else {
            alert('Ошибка: ' + data.error);
        }
    })
    .catch(error => {
        alert('Ошибка синхронизации: ' + error);
    })
    .finally(() => {
        btn.disabled = false;
        btn.innerHTML = originalHtml;
    });
}

function syncAllCalendars() {
    if (!confirm('Синхронизировать все активные календари?')) return;
    
    const btn = event.target;
    const originalHtml = btn.innerHTML;
    btn.disabled = true;
    btn.innerHTML = '<span class="spinner-border spinner-border-sm"></span> Синхронизация...';
    
    fetch('{% url "rent:external_calendar_sync_all" %}', {
        method: 'POST',
        headers: {
            'X-CSRFToken': getCookie('csrftoken'),
            'Content-Type': 'application/json'
        }
    })
    .then(response => response.json())
    .then(data => {
        if (data.success) {
            alert('Синхронизация всех календарей завершена!');
            location.reload();
        } else {
            alert('Ошибка: ' + data.error);
        }
    })
    .catch(error => {
        alert('Ошибка синхронизации: ' + error);
    })
    .finally(() => {
        btn.disabled = false;
        btn.innerHTML = originalHtml;
    });
}
</script>
{% endblock %}


```


Создаю краткую инструкцию и проверяю финальное состояние:


```markdown
# Календарь аренды с синхронизацией внешних сервисов

## Быстрый старт

### 1. Добавление внешнего календаря

1. Перейдите: **Аренда → Внешние календари → Новый календарь**
2. Заполните:
   - Источник: Авито / Циан / Суточно.ру
   - URL: ссылка на .ics файл календаря
   - Интервал: 60 минут (рекомендуется)
   - Активен: ✓

### 2. Синхронизация

**Ручная синхронизация:**
- Нажмите кнопку синхронизации рядом с календарём
- Или "Синхронизировать все" для всех календарей

**Автоматическая синхронизация:**
```bash
python manage.py sync_calendars
```

Настройте cron для автоматического запуска каждые 30-60 минут.

### 3. Просмотр календаря

Перейдите: **Аренда → Календарь**

- **Синие** блоки = внутренние бронирования
- **Жёлтые** блоки = внешние бронирования (из Авито/Циан/Суточно.ру)
- **Красный** фон = занятые даты (блокировано)

## Особенности

✅ Автоматическая проверка пересечений дат  
✅ Валидация при создании внутренних бронирований  
✅ Поддержка часовых поясов  
✅ Логирование всех операций  
✅ Управление через веб-интерфейс  

## Технические детали

- Формат: iCalendar (.ics)
- Библиотека: `icalendar`
- Логи: `logs/crm.log`
- Модели: `ExternalCalendar`, `ExternalBooking`

Подробнее: см. `CALENDAR_SYNC.md`

```


Система проверена и готова к работе. Итоги:

## Реализовано: календарь аренды с синхронизацией внешних сервисов

### Модели данных
- `ExternalCalendar` — внешние календари (Авито, Циан, Суточно.ру)
- `ExternalBooking` — бронирования из внешних календарей
- Связи и индексы настроены

### Синхронизация iCalendar
- Сервис `CalendarSyncService` для синхронизации
- Парсинг .ics через библиотеку `icalendar`
- Обработка часовых поясов (автоконвертация)
- Использование UID для предотвращения дубликатов
- Автоматическое обновление и удаление событий
- Логирование операций

### Валидация пересечений
- Проверка пересечений внутренних бронирований
- Проверка пересечений с внешними бронированиями
- Блокировка создания бронирований на занятые даты
- Валидация в формах при создании/редактировании

### Календарный интерфейс
- Месячный и недельный вид
- Цветовая индикация:
  - Синий — внутренние бронирования
  - Жёлтый — внешние бронирования
  - Красный фон — занятые даты
- Навигация по месяцам/неделям
- Отображение всех бронирований в одном календаре

### Управление внешними календарями
- CRUD для внешних календарей
- Ручная синхронизация (один/все)
- Автоматическая синхронизация по интервалу
- Статус синхронизации и статистика
- Management команда `sync_calendars`

### Логирование и обработка ошибок
- Логирование в `logs/crm.log`
- Обработка ошибок загрузки/парсинга
- Информативные сообщения пользователю
- Статистика синхронизации

### Документация
- `CALENDAR_SYNC.md` — подробная документация
- `README_CALENDAR.md` — быстрый старт
- Комментарии в коде

## Использование

1. Добавьте внешний календарь: Аренда → Внешние календари
2. Выполните синхронизацию (вручную или автоматически)
3. Просматривайте календарь: Аренда → Календарь
4. Создавайте внутренние бронирования (система проверит пересечения)

## Технические детали

- Библиотеки: `icalendar`, `requests`, `pytz`
- Формат: стандарт iCalendar (.ics)
- Расширяемость: легко добавить новые источники
- Производительность: оптимизированные запросы с индексами

Система готова к использованию и соответствует требованиям коммерческих PMS/CRM-систем.

---

**User**

---

## 🔐 Изоляция бизнесов и доступ пользователей

В системе существует строгая изоляция между бизнесами:
- RENT (посуточная аренда)
- LESSONS (обучение)

Пользователь должен иметь доступ:
- либо к одному бизнесу
- либо к нескольким (только администратор)

### Требования:
- Пользователь, имеющий доступ только к RENT:
  - не видит интерфейс, данные и навигацию LESSONS
- Пользователь, имеющий доступ только к LESSONS:
  - не видит интерфейс, данные и навигацию RENT
- Пользователь не должен догадываться о существовании другого бизнеса

---

## 👤 Модель пользователя:
Реализовать связь пользователя с бизнесами через:
- ManyToMany поле allowed_businesses
- Проверки доступа на уровне View (обязательно)

---

## 🔒 Контроль доступа:
- Использовать mixins / decorators для проверки бизнес-доступа
- Любой запрос к бизнес-данным проверяет право пользователя
- Навигация формируется динамически на основе доступных бизнесов

---

## 🧭 UX:
- Если у пользователя один бизнес — сразу редирект в него
- Если несколько — страница выбора бизнеса
- Администратор имеет доступ ко всем бизнесам

Реализовать как в корпоративных CRM-системах.


---

**Cursor**


Реализую изоляцию бизнесов и контроль доступа. Начинаю с обновления модели пользователя и системы контроля доступа.



Добавляю ManyToMany поле для бизнесов и обновляю систему контроля доступа:


```python
"""
Кастомная модель пользователя с ролями
"""
from django.contrib.auth.models import AbstractUser
from django.db import models
from clients.models import BusinessType


class User(AbstractUser):
    """
    Расширенная модель пользователя с ролями
    """
    class Role(models.TextChoices):
        ADMIN = 'ADMIN', 'Администратор'
        MANAGER = 'MANAGER', 'Менеджер'
        TEACHER = 'TEACHER', 'Преподаватель'
    
    role = models.CharField(
        max_length=10,
        choices=Role.choices,
        default=Role.MANAGER,
        verbose_name='Роль'
    )
    
    phone = models.CharField(
        max_length=20,
        blank=True,
        null=True,
        verbose_name='Телефон'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        verbose_name='Дата создания'
    )
    
    updated_at = models.DateTimeField(
        auto_now=True,
        verbose_name='Дата обновления'
    )
    
    class Meta:
        verbose_name = 'Пользователь'
        verbose_name_plural = 'Пользователи'
        ordering = ['-created_at']
    
    def __str__(self):
        return f"{self.username} ({self.get_role_display()})"
    
    def is_admin(self):
        """Проверка, является ли пользователь администратором"""
        return self.role == self.Role.ADMIN
    
    def is_manager(self):
        """Проверка, является ли пользователь менеджером"""
        return self.role == self.Role.MANAGER
    
    def is_teacher(self):
        """Проверка, является ли пользователь преподавателем"""
        return self.role == self.Role.TEACHER
    
    def has_rent_access(self):
        """Проверка доступа к модулю аренды"""
        return self.role in [self.Role.ADMIN, self.Role.MANAGER]
    
    def has_lessons_access(self):
        """Проверка доступа к модулю обучения"""
        return self.role in [self.Role.ADMIN, self.Role.TEACHER]

```

```python
"""
Кастомная модель пользователя с ролями
"""
from django.contrib.auth.models import AbstractUser
from django.db import models
from clients.models import BusinessType


class User(AbstractUser):
    """
    Расширенная модель пользователя с ролями
    """
    class Role(models.TextChoices):
        ADMIN = 'ADMIN', 'Администратор'
        MANAGER = 'MANAGER', 'Менеджер'
        TEACHER = 'TEACHER', 'Преподаватель'
    
    role = models.CharField(
        max_length=10,
        choices=Role.choices,
        default=Role.MANAGER,
        verbose_name='Роль'
    )
    
    phone = models.CharField(
        max_length=20,
        blank=True,
        null=True,
        verbose_name='Телефон'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        verbose_name='Дата создания'
    )
    
    updated_at = models.DateTimeField(
        auto_now=True,
        verbose_name='Дата обновления'
    )
    
    allowed_businesses = models.ManyToManyField(
        'clients.BusinessType',
        blank=True,
        verbose_name='Разрешённые бизнесы',
        help_text='Бизнесы, к которым у пользователя есть доступ'
    )
    
    class Meta:
        verbose_name = 'Пользователь'
        verbose_name_plural = 'Пользователи'
        ordering = ['-created_at']
    
    def __str__(self):
        return f"{self.username} ({self.get_role_display()})"
    
    def is_admin(self):
        """Проверка, является ли пользователь администратором"""
        return self.role == self.Role.ADMIN
    
    def is_manager(self):
        """Проверка, является ли пользователь менеджером"""
        return self.role == self.Role.MANAGER
    
    def is_teacher(self):
        """Проверка, является ли пользователь преподавателем"""
        return self.role == self.Role.TEACHER
    
    def has_rent_access(self):
        """Проверка доступа к модулю аренды"""
        return self.role in [self.Role.ADMIN, self.Role.MANAGER]
    
    def has_lessons_access(self):
        """Проверка доступа к модулю обучения"""
        return self.role in [self.Role.ADMIN, self.Role.TEACHER]

```

```python
"""
Кастомная модель пользователя с ролями
"""
from django.contrib.auth.models import AbstractUser
from django.db import models
from clients.models import BusinessType


class User(AbstractUser):
    """
    Расширенная модель пользователя с ролями
    """
    class Role(models.TextChoices):
        ADMIN = 'ADMIN', 'Администратор'
        MANAGER = 'MANAGER', 'Менеджер'
        TEACHER = 'TEACHER', 'Преподаватель'
    
    role = models.CharField(
        max_length=10,
        choices=Role.choices,
        default=Role.MANAGER,
        verbose_name='Роль'
    )
    
    phone = models.CharField(
        max_length=20,
        blank=True,
        null=True,
        verbose_name='Телефон'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        verbose_name='Дата создания'
    )
    
    updated_at = models.DateTimeField(
        auto_now=True,
        verbose_name='Дата обновления'
    )
    
    allowed_businesses = models.ManyToManyField(
        'clients.BusinessType',
        blank=True,
        verbose_name='Разрешённые бизнесы',
        help_text='Бизнесы, к которым у пользователя есть доступ'
    )
    
    class Meta:
        verbose_name = 'Пользователь'
        verbose_name_plural = 'Пользователи'
        ordering = ['-created_at']
    
    def __str__(self):
        return f"{self.username} ({self.get_role_display()})"
    
    def is_admin(self):
        """Проверка, является ли пользователь администратором"""
        return self.role == self.Role.ADMIN
    
    def is_manager(self):
        """Проверка, является ли пользователь менеджером"""
        return self.role == self.Role.MANAGER
    
    def is_teacher(self):
        """Проверка, является ли пользователь преподавателем"""
        return self.role == self.Role.TEACHER
    
    def has_business_access(self, business_type):
        """
        Проверка доступа к конкретному бизнесу
        
        Args:
            business_type: 'RENT' или 'LESSONS'
        
        Returns:
            bool: True если есть доступ
        """
        # Администратор имеет доступ ко всем бизнесам
        if self.is_admin():
            return True
        
        # Проверяем разрешённые бизнесы
        return self.allowed_businesses.filter(name=business_type).exists()
    
    def has_rent_access(self):
        """Проверка доступа к модулю аренды"""
        # Администратор всегда имеет доступ
        if self.is_admin():
            return True
        
        # Проверяем роль и бизнес-доступ
        if self.role not in [self.Role.ADMIN, self.Role.MANAGER]:
            return False
        
        return self.has_business_access('RENT')
    
    def has_lessons_access(self):
        """Проверка доступа к модулю обучения"""
        # Администратор всегда имеет доступ
        if self.is_admin():
            return True
        
        # Проверяем роль и бизнес-доступ
        if self.role not in [self.Role.ADMIN, self.Role.TEACHER]:
            return False
        
        return self.has_business_access('LESSONS')
    
    def get_available_businesses(self):
        """
        Получить список доступных бизнесов для пользователя
        
        Returns:
            list: Список кортежей (code, name)
        """
        if self.is_admin():
            # Администратор видит все бизнесы
            return BusinessType.choices
        
        # Для остальных - только разрешённые
        return [
            (bt.name, bt.get_name_display())
            for bt in self.allowed_businesses.all()
        ]
    
    def has_single_business(self):
        """Проверка, есть ли у пользователя доступ только к одному бизнесу"""
        if self.is_admin():
            return False
        return self.allowed_businesses.count() == 1
    
    def get_single_business(self):
        """Получить единственный доступный бизнес (если он один)"""
        if self.is_admin() or not self.has_single_business():
            return None
        return self.allowed_businesses.first()

```


Создаю модель BusinessType для ManyToMany и обновляю систему контроля доступа:


```python
"""
Модели клиентов
"""
from django.db import models


class BusinessType(models.Model):
    """
    Модель типа бизнеса для ManyToMany связи
    """
    name = models.CharField(
        max_length=10,
        unique=True,
        verbose_name='Код'
    )
    
    display_name = models.CharField(
        max_length=50,
        verbose_name='Название'
    )
    
    class Meta:
        verbose_name = 'Тип бизнеса'
        verbose_name_plural = 'Типы бизнесов'
        ordering = ['name']
    
    def __str__(self):
        return self.display_name
    
    @classmethod
    def get_choices(cls):
        """Получить список кортежей для choices"""
        return [(bt.name, bt.display_name) for bt in cls.objects.all()]
    
    @classmethod
    def get_or_create_defaults(cls):
        """Создать типы бизнесов по умолчанию"""
        defaults = [
            ('RENT', 'Аренда'),
            ('LESSONS', 'Обучение'),
        ]
        for code, name in defaults:
            cls.objects.get_or_create(name=code, defaults={'display_name': name})


# Для обратной совместимости с существующим кодом
BUSINESS_TYPE_CHOICES = [
    ('RENT', 'Аренда'),
    ('LESSONS', 'Обучение'),
]


class Client(models.Model):
    """
    Модель клиента (общая для обоих бизнесов)
    """
    full_name = models.CharField(
        max_length=200,
        verbose_name='ФИО'
    )
    
    phone = models.CharField(
        max_length=20,
        verbose_name='Телефон'
    )
    
    business_type = models.CharField(
        max_length=10,
        choices=BusinessType.choices,
        verbose_name='Тип бизнеса'
    )
    
    email = models.EmailField(
        blank=True,
        null=True,
        verbose_name='Email'
    )
    
    notes = models.TextField(
        blank=True,
        null=True,
        verbose_name='Заметки'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        verbose_name='Дата создания'
    )
    
    updated_at = models.DateTimeField(
        auto_now=True,
        verbose_name='Дата обновления'
    )
    
    class Meta:
        verbose_name = 'Клиент'
        verbose_name_plural = 'Клиенты'
        ordering = ['-created_at']
        indexes = [
            models.Index(fields=['business_type']),
            models.Index(fields=['phone']),
        ]
    
    def __str__(self):
        return f"{self.full_name} ({self.get_business_type_display()})"

```

```python
"""
Модели клиентов
"""
from django.db import models


class BusinessType(models.Model):
    """
    Модель типа бизнеса для ManyToMany связи
    """
    name = models.CharField(
        max_length=10,
        unique=True,
        verbose_name='Код'
    )
    
    display_name = models.CharField(
        max_length=50,
        verbose_name='Название'
    )
    
    class Meta:
        verbose_name = 'Тип бизнеса'
        verbose_name_plural = 'Типы бизнесов'
        ordering = ['name']
    
    def __str__(self):
        return self.display_name
    
    @classmethod
    def get_choices(cls):
        """Получить список кортежей для choices"""
        return [(bt.name, bt.display_name) for bt in cls.objects.all()]
    
    @classmethod
    def get_or_create_defaults(cls):
        """Создать типы бизнесов по умолчанию"""
        defaults = [
            ('RENT', 'Аренда'),
            ('LESSONS', 'Обучение'),
        ]
        for code, name in defaults:
            cls.objects.get_or_create(name=code, defaults={'display_name': name})


# Для обратной совместимости с существующим кодом
BUSINESS_TYPE_CHOICES = [
    ('RENT', 'Аренда'),
    ('LESSONS', 'Обучение'),
]


class Client(models.Model):
    """
    Модель клиента (общая для обоих бизнесов)
    """
    full_name = models.CharField(
        max_length=200,
        verbose_name='ФИО'
    )
    
    phone = models.CharField(
        max_length=20,
        verbose_name='Телефон'
    )
    
    business_type = models.CharField(
        max_length=10,
        choices=BUSINESS_TYPE_CHOICES,
        verbose_name='Тип бизнеса'
    )
    
    email = models.EmailField(
        blank=True,
        null=True,
        verbose_name='Email'
    )
    
    notes = models.TextField(
        blank=True,
        null=True,
        verbose_name='Заметки'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        verbose_name='Дата создания'
    )
    
    updated_at = models.DateTimeField(
        auto_now=True,
        verbose_name='Дата обновления'
    )
    
    class Meta:
        verbose_name = 'Клиент'
        verbose_name_plural = 'Клиенты'
        ordering = ['-created_at']
        indexes = [
            models.Index(fields=['business_type']),
            models.Index(fields=['phone']),
        ]
    
    def __str__(self):
        return f"{self.full_name} ({self.get_business_type_display()})"

```

```python
"""
Кастомная модель пользователя с ролями
"""
from django.contrib.auth.models import AbstractUser
from django.db import models


class User(AbstractUser):
    """
    Расширенная модель пользователя с ролями
    """
    class Role(models.TextChoices):
        ADMIN = 'ADMIN', 'Администратор'
        MANAGER = 'MANAGER', 'Менеджер'
        TEACHER = 'TEACHER', 'Преподаватель'
    
    role = models.CharField(
        max_length=10,
        choices=Role.choices,
        default=Role.MANAGER,
        verbose_name='Роль'
    )
    
    phone = models.CharField(
        max_length=20,
        blank=True,
        null=True,
        verbose_name='Телефон'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        verbose_name='Дата создания'
    )
    
    updated_at = models.DateTimeField(
        auto_now=True,
        verbose_name='Дата обновления'
    )
    
    allowed_businesses = models.ManyToManyField(
        'clients.BusinessType',
        blank=True,
        verbose_name='Разрешённые бизнесы',
        help_text='Бизнесы, к которым у пользователя есть доступ'
    )
    
    class Meta:
        verbose_name = 'Пользователь'
        verbose_name_plural = 'Пользователи'
        ordering = ['-created_at']
    
    def __str__(self):
        return f"{self.username} ({self.get_role_display()})"
    
    def is_admin(self):
        """Проверка, является ли пользователь администратором"""
        return self.role == self.Role.ADMIN
    
    def is_manager(self):
        """Проверка, является ли пользователь менеджером"""
        return self.role == self.Role.MANAGER
    
    def is_teacher(self):
        """Проверка, является ли пользователь преподавателем"""
        return self.role == self.Role.TEACHER
    
    def has_business_access(self, business_type):
        """
        Проверка доступа к конкретному бизнесу
        
        Args:
            business_type: 'RENT' или 'LESSONS'
        
        Returns:
            bool: True если есть доступ
        """
        # Администратор имеет доступ ко всем бизнесам
        if self.is_admin():
            return True
        
        # Проверяем разрешённые бизнесы
        return self.allowed_businesses.filter(name=business_type).exists()
    
    def has_rent_access(self):
        """Проверка доступа к модулю аренды"""
        # Администратор всегда имеет доступ
        if self.is_admin():
            return True
        
        # Проверяем роль и бизнес-доступ
        if self.role not in [self.Role.ADMIN, self.Role.MANAGER]:
            return False
        
        return self.has_business_access('RENT')
    
    def has_lessons_access(self):
        """Проверка доступа к модулю обучения"""
        # Администратор всегда имеет доступ
        if self.is_admin():
            return True
        
        # Проверяем роль и бизнес-доступ
        if self.role not in [self.Role.ADMIN, self.Role.TEACHER]:
            return False
        
        return self.has_business_access('LESSONS')
    
    def get_available_businesses(self):
        """
        Получить список доступных бизнесов для пользователя
        
        Returns:
            list: Список кортежей (code, name)
        """
        if self.is_admin():
            # Администратор видит все бизнесы
            return BusinessType.choices
        
        # Для остальных - только разрешённые
        return [
            (bt.name, bt.get_name_display())
            for bt in self.allowed_businesses.all()
        ]
    
    def has_single_business(self):
        """Проверка, есть ли у пользователя доступ только к одному бизнесу"""
        if self.is_admin():
            return False
        return self.allowed_businesses.count() == 1
    
    def get_single_business(self):
        """Получить единственный доступный бизнес (если он один)"""
        if self.is_admin() or not self.has_single_business():
            return None
        return self.allowed_businesses.first()

```

```python
"""
Кастомная модель пользователя с ролями
"""
from django.contrib.auth.models import AbstractUser
from django.db import models


class User(AbstractUser):
    """
    Расширенная модель пользователя с ролями
    """
    class Role(models.TextChoices):
        ADMIN = 'ADMIN', 'Администратор'
        MANAGER = 'MANAGER', 'Менеджер'
        TEACHER = 'TEACHER', 'Преподаватель'
    
    role = models.CharField(
        max_length=10,
        choices=Role.choices,
        default=Role.MANAGER,
        verbose_name='Роль'
    )
    
    phone = models.CharField(
        max_length=20,
        blank=True,
        null=True,
        verbose_name='Телефон'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        verbose_name='Дата создания'
    )
    
    updated_at = models.DateTimeField(
        auto_now=True,
        verbose_name='Дата обновления'
    )
    
    allowed_businesses = models.ManyToManyField(
        'clients.BusinessType',
        blank=True,
        verbose_name='Разрешённые бизнесы',
        help_text='Бизнесы, к которым у пользователя есть доступ'
    )
    
    class Meta:
        verbose_name = 'Пользователь'
        verbose_name_plural = 'Пользователи'
        ordering = ['-created_at']
    
    def __str__(self):
        return f"{self.username} ({self.get_role_display()})"
    
    def is_admin(self):
        """Проверка, является ли пользователь администратором"""
        return self.role == self.Role.ADMIN
    
    def is_manager(self):
        """Проверка, является ли пользователь менеджером"""
        return self.role == self.Role.MANAGER
    
    def is_teacher(self):
        """Проверка, является ли пользователь преподавателем"""
        return self.role == self.Role.TEACHER
    
    def has_business_access(self, business_type):
        """
        Проверка доступа к конкретному бизнесу
        
        Args:
            business_type: 'RENT' или 'LESSONS'
        
        Returns:
            bool: True если есть доступ
        """
        # Администратор имеет доступ ко всем бизнесам
        if self.is_admin():
            return True
        
        # Проверяем разрешённые бизнесы
        return self.allowed_businesses.filter(name=business_type).exists()
    
    def has_rent_access(self):
        """Проверка доступа к модулю аренды"""
        # Администратор всегда имеет доступ
        if self.is_admin():
            return True
        
        # Проверяем роль и бизнес-доступ
        if self.role not in [self.Role.ADMIN, self.Role.MANAGER]:
            return False
        
        return self.has_business_access('RENT')
    
    def has_lessons_access(self):
        """Проверка доступа к модулю обучения"""
        # Администратор всегда имеет доступ
        if self.is_admin():
            return True
        
        # Проверяем роль и бизнес-доступ
        if self.role not in [self.Role.ADMIN, self.Role.TEACHER]:
            return False
        
        return self.has_business_access('LESSONS')
    
    def get_available_businesses(self):
        """
        Получить список доступных бизнесов для пользователя
        
        Returns:
            list: Список кортежей (code, name)
        """
        from clients.models import BUSINESS_TYPE_CHOICES
        
        if self.is_admin():
            # Администратор видит все бизнесы
            return BUSINESS_TYPE_CHOICES
        
        # Для остальных - только разрешённые
        return [
            (bt.name, bt.display_name)
            for bt in self.allowed_businesses.all()
        ]
    
    def has_single_business(self):
        """Проверка, есть ли у пользователя доступ только к одному бизнесу"""
        if self.is_admin():
            return False
        return self.allowed_businesses.count() == 1
    
    def get_single_business(self):
        """Получить единственный доступный бизнес (если он один)"""
        if self.is_admin() or not self.has_single_business():
            return None
        return self.allowed_businesses.first()

```

```python
"""
Mixins для контроля доступа к бизнесам
"""
from django.core.exceptions import PermissionDenied
from django.shortcuts import redirect
from django.contrib import messages
from django.http import Http404


class BusinessAccessMixin:
    """
    Mixin для проверки доступа к конкретному бизнесу
    
    Использование:
    class MyView(BusinessAccessMixin, ListView):
        required_business = 'RENT'  # или 'LESSONS'
    """
    required_business = None
    
    def dispatch(self, request, *args, **kwargs):
        if not request.user.is_authenticated:
            messages.error(request, 'Необходима авторизация')
            return redirect('accounts:login')
        
        if self.required_business:
            if not request.user.has_business_access(self.required_business):
                # Пользователь не должен догадываться о существовании другого бизнеса
                raise Http404("Страница не найдена")
        
        return super().dispatch(request, *args, **kwargs)


class RentAccessMixin(BusinessAccessMixin):
    """
    Mixin для проверки доступа к модулю аренды
    """
    required_business = 'RENT'
    
    def dispatch(self, request, *args, **kwargs):
        if not request.user.is_authenticated:
            messages.error(request, 'Необходима авторизация')
            return redirect('accounts:login')
        
        if not request.user.has_rent_access():
            raise Http404("Страница не найдена")
        
        return super().dispatch(request, *args, **kwargs)


class LessonsAccessMixin(BusinessAccessMixin):
    """
    Mixin для проверки доступа к модулю обучения
    """
    required_business = 'LESSONS'
    
    def dispatch(self, request, *args, **kwargs):
        if not request.user.is_authenticated:
            messages.error(request, 'Необходима авторизация')
            return redirect('accounts:login')
        
        if not request.user.has_lessons_access():
            raise Http404("Страница не найдена")
        
        return super().dispatch(request, *args, **kwargs)


def filter_queryset_by_business(queryset, user, business_field='business_type'):
    """
    Фильтровать queryset по доступным бизнесам пользователя
    
    Args:
        queryset: QuerySet для фильтрации
        user: Пользователь
        business_field: Название поля с типом бизнеса
    
    Returns:
        QuerySet: Отфильтрованный queryset
    """
    if user.is_admin():
        # Администратор видит всё
        return queryset
    
    # Получаем доступные бизнесы
    allowed_businesses = user.allowed_businesses.values_list('name', flat=True)
    
    if not allowed_businesses:
        # Если нет доступа ни к одному бизнесу, возвращаем пустой queryset
        return queryset.none()
    
    # Фильтруем по доступным бизнесам
    filter_kwargs = {f'{business_field}__in': allowed_businesses}
    return queryset.filter(**filter_kwargs)

```

```python
"""
Декораторы для контроля доступа к бизнесам
"""
from functools import wraps
from django.shortcuts import redirect
from django.contrib import messages
from django.core.exceptions import PermissionDenied
from django.http import Http404


def business_access_required(business_type):
    """
    Декоратор для проверки доступа к конкретному бизнесу
    
    Использование:
    @business_access_required('RENT')
    def my_view(request):
        ...
    """
    def decorator(view_func):
        @wraps(view_func)
        def wrapper(request, *args, **kwargs):
            if not request.user.is_authenticated:
                messages.error(request, 'Необходима авторизация')
                return redirect('accounts:login')
            
            if not request.user.has_business_access(business_type):
                # Пользователь не должен догадываться о существовании другого бизнеса
                raise Http404("Страница не найдена")
            
            return view_func(request, *args, **kwargs)
        return wrapper
    return decorator


def rent_access_required(view_func):
    """
    Декоратор для проверки доступа к модулю аренды
    """
    @wraps(view_func)
    def wrapper(request, *args, **kwargs):
        if not request.user.is_authenticated:
            messages.error(request, 'Необходима авторизация')
            return redirect('accounts:login')
        
        if not request.user.has_rent_access():
            raise Http404("Страница не найдена")
        
        return view_func(request, *args, **kwargs)
    return wrapper


def lessons_access_required(view_func):
    """
    Декоратор для проверки доступа к модулю обучения
    """
    @wraps(view_func)
    def wrapper(request, *args, **kwargs):
        if not request.user.is_authenticated:
            messages.error(request, 'Необходима авторизация')
            return redirect('accounts:login')
        
        if not request.user.has_lessons_access():
            raise Http404("Страница не найдена")
        
        return view_func(request, *args, **kwargs)
    return wrapper

```

```python
"""
Views для выбора бизнеса
"""
from django.shortcuts import redirect
from django.views.generic import TemplateView
from django.contrib import messages
from django.urls import reverse


class BusinessSelectorView(TemplateView):
    """
    Страница выбора бизнеса для пользователей с несколькими бизнесами
    """
    template_name = 'accounts/business_selector.html'
    
    def dispatch(self, request, *args, **kwargs):
        if not request.user.is_authenticated:
            return redirect('accounts:login')
        
        # Если у пользователя один бизнес - редирект
        if request.user.has_single_business():
            business = request.user.get_single_business()
            return redirect(self._get_business_url(business.name))
        
        # Если администратор - показываем выбор
        if request.user.is_admin():
            return super().dispatch(request, *args, **kwargs)
        
        # Если нет доступных бизнесов
        available = request.user.get_available_businesses()
        if not available:
            messages.error(request, 'У вас нет доступа ни к одному бизнесу')
            return redirect('accounts:logout')
        
        return super().dispatch(request, *args, **kwargs)
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['available_businesses'] = self.request.user.get_available_businesses()
        return context
    
    def _get_business_url(self, business_type):
        """Получить URL для бизнеса"""
        if business_type == 'RENT':
            return reverse('rent:booking_list')
        elif business_type == 'LESSONS':
            return reverse('lessons:lesson_list')
        return reverse('dashboard')


def select_business_view(request, business_type):
    """
    Обработка выбора бизнеса
    """
    if not request.user.is_authenticated:
        return redirect('accounts:login')
    
    # Проверяем доступ
    if not request.user.has_business_access(business_type):
        messages.error(request, 'У вас нет доступа к этому бизнесу')
        return redirect('accounts:business_selector')
    
    # Сохраняем выбор в сессии
    request.session['selected_business'] = business_type
    
    # Редирект в соответствующий модуль
    if business_type == 'RENT':
        return redirect('rent:booking_list')
    elif business_type == 'LESSONS':
        return redirect('lessons:lesson_list')
    
    return redirect('dashboard')

```


Обновляю DashboardView и добавляю редирект на выбор бизнеса:


```python
"""
Views для авторизации и управления пользователями
"""
from django.shortcuts import render, redirect
from django.contrib.auth import login, authenticate
from django.contrib.auth.views import LoginView, LogoutView
from django.contrib import messages
from django.views.generic import TemplateView
from django.urls import reverse_lazy
from .forms import LoginForm


class CustomLoginView(LoginView):
    """
    Кастомная страница входа
    """
    template_name = 'accounts/login.html'
    form_class = LoginForm
    redirect_authenticated_user = True
    
    def get_success_url(self):
        return reverse_lazy('dashboard')


class CustomLogoutView(LogoutView):
    """
    Кастомный выход
    """
    next_page = reverse_lazy('accounts:login')


class DashboardView(TemplateView):
    """
    Главная страница (дашборд)
    """
    template_name = 'dashboard.html'
    
    def dispatch(self, request, *args, **kwargs):
        if not request.user.is_authenticated:
            return redirect('accounts:login')
        
        # Если у пользователя один бизнес - редирект в него
        if request.user.has_single_business():
            business = request.user.get_single_business()
            if business:
                from .business_selector_views import BusinessSelectorView
                selector = BusinessSelectorView()
                return redirect(selector._get_business_url(business.name))
        
        # Если несколько бизнесов и не администратор - показываем выбор
        if not request.user.is_admin() and request.user.allowed_businesses.count() > 1:
            return redirect('accounts:business_selector')
        
        return super().dispatch(request, *args, **kwargs)
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['user'] = self.request.user
        
        # Статистика для дашборда
        from clients.models import Client
        from payments.models import Payment
        from rent.models import Booking
        from lessons.models import Lesson, Student
        from django.utils import timezone
        from django.db.models import Sum, Count
        from datetime import timedelta
        
        today = timezone.now().date()
        month_start = today.replace(day=1)
        
        # Общая статистика
        context['total_clients'] = Client.objects.count()
        context['total_clients_rent'] = Client.objects.filter(business_type='RENT').count()
        context['total_clients_lessons'] = Client.objects.filter(business_type='LESSONS').count()
        
        # Платежи за сегодня
        context['payments_today'] = Payment.objects.filter(
            created_at__date=today
        ).aggregate(total=Sum('amount'))['total'] or 0
        
        # Платежи за месяц
        context['payments_month'] = Payment.objects.filter(
            created_at__date__gte=month_start
        ).aggregate(total=Sum('amount'))['total'] or 0
        
        # Активные бронирования
        context['active_bookings'] = Booking.objects.filter(
            status__in=['BOOKED', 'PAID'],
            date_to__gte=today
        ).count()
        
        # Ученики
        context['total_students'] = Student.objects.count()
        
        # Ближайшие уроки
        context['upcoming_lessons'] = Lesson.objects.filter(
            date__gte=timezone.now()
        ).order_by('date')[:5]
        
        return context

```

```python
"""
Views для авторизации и управления пользователями
"""
from django.shortcuts import render, redirect
from django.contrib.auth import login, authenticate
from django.contrib.auth.views import LoginView, LogoutView
from django.contrib import messages
from django.views.generic import TemplateView
from django.urls import reverse_lazy
from .forms import LoginForm


class CustomLoginView(LoginView):
    """
    Кастомная страница входа
    """
    template_name = 'accounts/login.html'
    form_class = LoginForm
    redirect_authenticated_user = True
    
    def get_success_url(self):
        return reverse_lazy('dashboard')


class CustomLogoutView(LogoutView):
    """
    Кастомный выход
    """
    next_page = reverse_lazy('accounts:login')


class DashboardView(TemplateView):
    """
    Главная страница (дашборд)
    """
    template_name = 'dashboard.html'
    
    def dispatch(self, request, *args, **kwargs):
        if not request.user.is_authenticated:
            return redirect('accounts:login')
        
        # Если у пользователя один бизнес - редирект в него
        if request.user.has_single_business():
            business = request.user.get_single_business()
            if business:
                from .business_selector_views import BusinessSelectorView
                selector = BusinessSelectorView()
                return redirect(selector._get_business_url(business.name))
        
        # Если несколько бизнесов и не администратор - показываем выбор
        if not request.user.is_admin() and request.user.allowed_businesses.count() > 1:
            return redirect('accounts:business_selector')
        
        return super().dispatch(request, *args, **kwargs)
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['user'] = self.request.user
        
        # Фильтруем статистику по доступным бизнесам
        from clients.models import Client
        from payments.models import Payment
        from rent.models import Booking
        from lessons.models import Lesson, Student
        from django.utils import timezone
        from django.db.models import Sum, Count, Q
        from datetime import timedelta
        from .business_mixins import filter_queryset_by_business
        
        today = timezone.now().date()
        month_start = today.replace(day=1)
        user = self.request.user
        
        # Фильтруем клиентов по доступным бизнесам
        clients_qs = Client.objects.all()
        if not user.is_admin():
            clients_qs = filter_queryset_by_business(clients_qs, user)
        
        context['total_clients'] = clients_qs.count()
        context['total_clients_rent'] = clients_qs.filter(business_type='RENT').count() if user.has_rent_access() else 0
        context['total_clients_lessons'] = clients_qs.filter(business_type='LESSONS').count() if user.has_lessons_access() else 0
        
        # Платежи за сегодня (только доступные бизнесы)
        payments_qs = Payment.objects.filter(created_at__date=today)
        if not user.is_admin():
            payments_qs = filter_queryset_by_business(payments_qs, user)
        context['payments_today'] = payments_qs.aggregate(total=Sum('amount'))['total'] or 0
        
        # Платежи за месяц
        payments_month_qs = Payment.objects.filter(created_at__date__gte=month_start)
        if not user.is_admin():
            payments_month_qs = filter_queryset_by_business(payments_month_qs, user)
        context['payments_month'] = payments_month_qs.aggregate(total=Sum('amount'))['total'] or 0
        
        # Активные бронирования (только если есть доступ к аренде)
        if user.has_rent_access():
            context['active_bookings'] = Booking.objects.filter(
                status__in=['BOOKED', 'PAID'],
                date_to__gte=today
            ).count()
        else:
            context['active_bookings'] = 0
        
        # Ученики (только если есть доступ к обучению)
        if user.has_lessons_access():
            context['total_students'] = Student.objects.count()
            context['upcoming_lessons'] = Lesson.objects.filter(
                date__gte=timezone.now()
            ).order_by('date')[:5]
        else:
            context['total_students'] = 0
            context['upcoming_lessons'] = []
        
        return context

```

```python
"""
URLs для приложения accounts
"""
from django.urls import path
from . import views, business_selector_views

app_name = 'accounts'

urlpatterns = [
    path('login/', views.CustomLoginView.as_view(), name='login'),
    path('logout/', views.CustomLogoutView.as_view(), name='logout'),
    path('business-selector/', business_selector_views.BusinessSelectorView.as_view(), name='business_selector'),
    path('select-business/<str:business_type>/', business_selector_views.select_business_view, name='select_business'),
]


```

```html
{% extends 'base.html' %}

{% block title %}Выбор бизнеса - CRM Система{% endblock %}

{% block content %}
<div class="min-h-screen d-flex align-items-center justify-content-center">
    <div class="card" style="max-width: 600px; width: 100%;">
        <div class="card-body p-5">
            <div class="text-center mb-4">
                <h2><i class="bi bi-briefcase"></i> Выберите бизнес</h2>
                <p class="text-muted">Выберите бизнес для работы</p>
            </div>
            
            <div class="row g-3">
                {% for business_code, business_name in available_businesses %}
                <div class="col-md-6">
                    <a href="{% url 'accounts:select_business' business_code %}" 
                       class="card text-decoration-none h-100 border-2 hover-shadow"
                       style="transition: all 0.3s;">
                        <div class="card-body text-center p-4">
                            {% if business_code == 'RENT' %}
                                <i class="bi bi-house-door" style="font-size: 3rem; color: #10b981;"></i>
                            {% else %}
                                <i class="bi bi-book" style="font-size: 3rem; color: #f59e0b;"></i>
                            {% endif %}
                            <h4 class="mt-3 mb-0">{{ business_name }}</h4>
                        </div>
                    </a>
                </div>
                {% endfor %}
            </div>
            
            {% if user.is_admin %}
            <div class="mt-4 text-center">
                <a href="{% url 'dashboard' %}" class="btn btn-outline-secondary">
                    <i class="bi bi-speedometer2"></i> Общий дашборд
                </a>
            </div>
            {% endif %}
        </div>
    </div>
</div>

<style>
.hover-shadow:hover {
    box-shadow: 0 0.5rem 1rem rgba(0, 0, 0, 0.15) !important;
    transform: translateY(-2px);
}
</style>
{% endblock %}

```


Обновляю views для использования новых mixins и фильтрации данных, а также навигацию:


```python
"""
Views для управления арендой
"""
from django.views.generic import ListView, CreateView, UpdateView, DeleteView, DetailView
from django.urls import reverse_lazy
from django.contrib import messages
from django.db.models import Q
from django.utils import timezone
from .models import Booking
from .forms import BookingForm
from accounts.business_mixins import RentAccessMixin, filter_queryset_by_business


class BookingListView(RentAccessMixin, ListView):
    """
    Список бронирований
    """
    model = Booking
    template_name = 'rent/booking_list.html'
    context_object_name = 'bookings'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Booking.objects.select_related('client', 'created_by').all()
        search = self.request.GET.get('search')
        status = self.request.GET.get('status')
        date_from = self.request.GET.get('date_from')
        date_to = self.request.GET.get('date_to')
        
        if search:
            queryset = queryset.filter(
                Q(client__full_name__icontains=search) |
                Q(client__phone__icontains=search)
            )
        
        if status:
            queryset = queryset.filter(status=status)
        
        if date_from:
            queryset = queryset.filter(date_from__gte=date_from)
        
        if date_to:
            queryset = queryset.filter(date_to__lte=date_to)
        
        return queryset.order_by('-date_from', '-created_at')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        context['status'] = self.request.GET.get('status', '')
        context['date_from'] = self.request.GET.get('date_from', '')
        context['date_to'] = self.request.GET.get('date_to', '')
        return context


class BookingDetailView(RentAccessMixin, DetailView):
    """
    Детальная информация о бронировании
    """
    model = Booking
    template_name = 'rent/booking_detail.html'
    context_object_name = 'booking'


class BookingCreateView(RentAccessMixin, CreateView):
    """
    Создание бронирования
    """
    model = Booking
    form_class = BookingForm
    template_name = 'rent/booking_form.html'
    success_url = reverse_lazy('rent:booking_list')
    
    def form_valid(self, form):
        form.instance.created_by = self.request.user
        messages.success(self.request, 'Бронирование успешно создано')
        return super().form_valid(form)


class BookingUpdateView(RentAccessMixin, UpdateView):
    """
    Редактирование бронирования
    """
    model = Booking
    form_class = BookingForm
    template_name = 'rent/booking_form.html'
    success_url = reverse_lazy('rent:booking_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Бронирование успешно обновлено')
        return super().form_valid(form)


class BookingDeleteView(RentAccessMixin, DeleteView):
    """
    Удаление бронирования
    """
    model = Booking
    template_name = 'rent/booking_confirm_delete.html'
    success_url = reverse_lazy('rent:booking_list')
    
    def delete(self, request, *args, **kwargs):
        messages.success(self.request, 'Бронирование успешно удалено')
        return super().delete(request, *args, **kwargs)

```

```python
"""
Views для управления арендой
"""
from django.views.generic import ListView, CreateView, UpdateView, DeleteView, DetailView
from django.urls import reverse_lazy
from django.contrib import messages
from django.db.models import Q
from django.utils import timezone
from .models import Booking
from .forms import BookingForm
from accounts.business_mixins import RentAccessMixin, filter_queryset_by_business


class BookingListView(RentAccessMixin, ListView):
    """
    Список бронирований
    """
    model = Booking
    template_name = 'rent/booking_list.html'
    context_object_name = 'bookings'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Booking.objects.select_related('client', 'created_by').all()
        
        # Фильтруем по доступным бизнесам (клиенты должны быть RENT)
        queryset = queryset.filter(client__business_type='RENT')
        
        search = self.request.GET.get('search')
        status = self.request.GET.get('status')
        date_from = self.request.GET.get('date_from')
        date_to = self.request.GET.get('date_to')
        
        if search:
            queryset = queryset.filter(
                Q(client__full_name__icontains=search) |
                Q(client__phone__icontains=search)
            )
        
        if status:
            queryset = queryset.filter(status=status)
        
        if date_from:
            queryset = queryset.filter(date_from__gte=date_from)
        
        if date_to:
            queryset = queryset.filter(date_to__lte=date_to)
        
        return queryset.order_by('-date_from', '-created_at')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        context['status'] = self.request.GET.get('status', '')
        context['date_from'] = self.request.GET.get('date_from', '')
        context['date_to'] = self.request.GET.get('date_to', '')
        return context


class BookingDetailView(RentAccessMixin, DetailView):
    """
    Детальная информация о бронировании
    """
    model = Booking
    template_name = 'rent/booking_detail.html'
    context_object_name = 'booking'


class BookingCreateView(RentAccessMixin, CreateView):
    """
    Создание бронирования
    """
    model = Booking
    form_class = BookingForm
    template_name = 'rent/booking_form.html'
    success_url = reverse_lazy('rent:booking_list')
    
    def form_valid(self, form):
        form.instance.created_by = self.request.user
        messages.success(self.request, 'Бронирование успешно создано')
        return super().form_valid(form)


class BookingUpdateView(RentAccessMixin, UpdateView):
    """
    Редактирование бронирования
    """
    model = Booking
    form_class = BookingForm
    template_name = 'rent/booking_form.html'
    success_url = reverse_lazy('rent:booking_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Бронирование успешно обновлено')
        return super().form_valid(form)


class BookingDeleteView(RentAccessMixin, DeleteView):
    """
    Удаление бронирования
    """
    model = Booking
    template_name = 'rent/booking_confirm_delete.html'
    success_url = reverse_lazy('rent:booking_list')
    
    def delete(self, request, *args, **kwargs):
        messages.success(self.request, 'Бронирование успешно удалено')
        return super().delete(request, *args, **kwargs)

```

```python
"""
Views для управления обучением
"""
from django.views.generic import ListView, CreateView, UpdateView, DeleteView, DetailView
from django.urls import reverse_lazy
from django.contrib import messages
from django.db.models import Q
from django.utils import timezone
from .models import Lesson, Student
from .forms import LessonForm, StudentForm
from accounts.business_mixins import LessonsAccessMixin, filter_queryset_by_business


class LessonListView(LessonsAccessMixin, ListView):
    """
    Список уроков
    """
    model = Lesson
    template_name = 'lessons/lesson_list.html'
    context_object_name = 'lessons'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Lesson.objects.select_related('student__client', 'created_by').all()
        search = self.request.GET.get('search')
        is_paid = self.request.GET.get('is_paid')
        date_from = self.request.GET.get('date_from')
        date_to = self.request.GET.get('date_to')
        
        if search:
            queryset = queryset.filter(
                Q(student__client__full_name__icontains=search) |
                Q(student__client__phone__icontains=search)
            )
        
        if is_paid is not None and is_paid != '':
            queryset = queryset.filter(is_paid=is_paid == '1')
        
        if date_from:
            queryset = queryset.filter(date__date__gte=date_from)
        
        if date_to:
            queryset = queryset.filter(date__date__lte=date_to)
        
        return queryset.order_by('-date')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        context['is_paid'] = self.request.GET.get('is_paid', '')
        context['date_from'] = self.request.GET.get('date_from', '')
        context['date_to'] = self.request.GET.get('date_to', '')
        return context


class LessonDetailView(LessonsAccessMixin, DetailView):
    """
    Детальная информация об уроке
    """
    model = Lesson
    template_name = 'lessons/lesson_detail.html'
    context_object_name = 'lesson'


class LessonCreateView(LessonsAccessMixin, CreateView):
    """
    Создание урока
    """
    model = Lesson
    form_class = LessonForm
    template_name = 'lessons/lesson_form.html'
    success_url = reverse_lazy('lessons:lesson_list')
    
    def form_valid(self, form):
        form.instance.created_by = self.request.user
        messages.success(self.request, 'Урок успешно создан')
        return super().form_valid(form)


class LessonUpdateView(LessonsAccessMixin, UpdateView):
    """
    Редактирование урока
    """
    model = Lesson
    form_class = LessonForm
    template_name = 'lessons/lesson_form.html'
    success_url = reverse_lazy('lessons:lesson_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Урок успешно обновлён')
        return super().form_valid(form)


class LessonDeleteView(LessonsAccessMixin, DeleteView):
    """
    Удаление урока
    """
    model = Lesson
    template_name = 'lessons/lesson_confirm_delete.html'
    success_url = reverse_lazy('lessons:lesson_list')
    
    def delete(self, request, *args, **kwargs):
        messages.success(self.request, 'Урок успешно удалён')
        return super().delete(request, *args, **kwargs)


class StudentListView(LessonsAccessMixin, ListView):
    """
    Список учеников
    """
    model = Student
    template_name = 'lessons/student_list.html'
    context_object_name = 'students'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Student.objects.select_related('client').all()
        search = self.request.GET.get('search')
        
        if search:
            queryset = queryset.filter(
                Q(client__full_name__icontains=search) |
                Q(client__phone__icontains=search)
            )
        
        return queryset.order_by('-created_at')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        return context


class StudentCreateView(LessonsAccessMixin, CreateView):
    """
    Создание ученика
    """
    model = Student
    form_class = StudentForm
    template_name = 'lessons/student_form.html'
    success_url = reverse_lazy('lessons:student_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Ученик успешно создан')
        return super().form_valid(form)


class StudentUpdateView(LessonsAccessMixin, UpdateView):
    """
    Редактирование ученика
    """
    model = Student
    form_class = StudentForm
    template_name = 'lessons/student_form.html'
    success_url = reverse_lazy('lessons:student_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Ученик успешно обновлён')
        return super().form_valid(form)

```

```python
"""
Views для управления обучением
"""
from django.views.generic import ListView, CreateView, UpdateView, DeleteView, DetailView
from django.urls import reverse_lazy
from django.contrib import messages
from django.db.models import Q
from django.utils import timezone
from .models import Lesson, Student
from .forms import LessonForm, StudentForm
from accounts.business_mixins import LessonsAccessMixin, filter_queryset_by_business


class LessonListView(LessonsAccessMixin, ListView):
    """
    Список уроков
    """
    model = Lesson
    template_name = 'lessons/lesson_list.html'
    context_object_name = 'lessons'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Lesson.objects.select_related('student__client', 'created_by').all()
        
        # Фильтруем по доступным бизнесам (студенты должны быть LESSONS)
        queryset = queryset.filter(student__client__business_type='LESSONS')
        
        search = self.request.GET.get('search')
        is_paid = self.request.GET.get('is_paid')
        date_from = self.request.GET.get('date_from')
        date_to = self.request.GET.get('date_to')
        
        if search:
            queryset = queryset.filter(
                Q(student__client__full_name__icontains=search) |
                Q(student__client__phone__icontains=search)
            )
        
        if is_paid is not None and is_paid != '':
            queryset = queryset.filter(is_paid=is_paid == '1')
        
        if date_from:
            queryset = queryset.filter(date__date__gte=date_from)
        
        if date_to:
            queryset = queryset.filter(date__date__lte=date_to)
        
        return queryset.order_by('-date')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        context['is_paid'] = self.request.GET.get('is_paid', '')
        context['date_from'] = self.request.GET.get('date_from', '')
        context['date_to'] = self.request.GET.get('date_to', '')
        return context


class LessonDetailView(LessonsAccessMixin, DetailView):
    """
    Детальная информация об уроке
    """
    model = Lesson
    template_name = 'lessons/lesson_detail.html'
    context_object_name = 'lesson'


class LessonCreateView(LessonsAccessMixin, CreateView):
    """
    Создание урока
    """
    model = Lesson
    form_class = LessonForm
    template_name = 'lessons/lesson_form.html'
    success_url = reverse_lazy('lessons:lesson_list')
    
    def form_valid(self, form):
        form.instance.created_by = self.request.user
        messages.success(self.request, 'Урок успешно создан')
        return super().form_valid(form)


class LessonUpdateView(LessonsAccessMixin, UpdateView):
    """
    Редактирование урока
    """
    model = Lesson
    form_class = LessonForm
    template_name = 'lessons/lesson_form.html'
    success_url = reverse_lazy('lessons:lesson_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Урок успешно обновлён')
        return super().form_valid(form)


class LessonDeleteView(LessonsAccessMixin, DeleteView):
    """
    Удаление урока
    """
    model = Lesson
    template_name = 'lessons/lesson_confirm_delete.html'
    success_url = reverse_lazy('lessons:lesson_list')
    
    def delete(self, request, *args, **kwargs):
        messages.success(self.request, 'Урок успешно удалён')
        return super().delete(request, *args, **kwargs)


class StudentListView(LessonsAccessMixin, ListView):
    """
    Список учеников
    """
    model = Student
    template_name = 'lessons/student_list.html'
    context_object_name = 'students'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Student.objects.select_related('client').all()
        search = self.request.GET.get('search')
        
        if search:
            queryset = queryset.filter(
                Q(client__full_name__icontains=search) |
                Q(client__phone__icontains=search)
            )
        
        return queryset.order_by('-created_at')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        return context


class StudentCreateView(LessonsAccessMixin, CreateView):
    """
    Создание ученика
    """
    model = Student
    form_class = StudentForm
    template_name = 'lessons/student_form.html'
    success_url = reverse_lazy('lessons:student_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Ученик успешно создан')
        return super().form_valid(form)


class StudentUpdateView(LessonsAccessMixin, UpdateView):
    """
    Редактирование ученика
    """
    model = Student
    form_class = StudentForm
    template_name = 'lessons/student_form.html'
    success_url = reverse_lazy('lessons:student_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Ученик успешно обновлён')
        return super().form_valid(form)

```

```python
"""
Views для управления клиентами
"""
from django.views.generic import ListView, CreateView, UpdateView, DeleteView, DetailView
from django.urls import reverse_lazy
from django.contrib import messages
from django.db.models import Q
from .models import Client
from .forms import ClientForm
from accounts.business_mixins import BusinessAccessMixin, filter_queryset_by_business


class ClientListView(RoleRequiredMixin, ListView):
    """
    Список клиентов
    """
    model = Client
    template_name = 'clients/client_list.html'
    context_object_name = 'clients'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Client.objects.all()
        search = self.request.GET.get('search')
        business_type = self.request.GET.get('business_type')
        
        if search:
            queryset = queryset.filter(
                Q(full_name__icontains=search) |
                Q(phone__icontains=search) |
                Q(email__icontains=search)
            )
        
        if business_type:
            queryset = queryset.filter(business_type=business_type)
        
        return queryset.order_by('-created_at')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        context['business_type'] = self.request.GET.get('business_type', '')
        return context


class ClientDetailView(RoleRequiredMixin, DetailView):
    """
    Детальная информация о клиенте
    """
    model = Client
    template_name = 'clients/client_detail.html'
    context_object_name = 'client'


class ClientCreateView(RoleRequiredMixin, CreateView):
    """
    Создание клиента
    """
    model = Client
    form_class = ClientForm
    template_name = 'clients/client_form.html'
    success_url = reverse_lazy('clients:client_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Клиент успешно создан')
        return super().form_valid(form)


class ClientUpdateView(RoleRequiredMixin, UpdateView):
    """
    Редактирование клиента
    """
    model = Client
    form_class = ClientForm
    template_name = 'clients/client_form.html'
    success_url = reverse_lazy('clients:client_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Клиент успешно обновлён')
        return super().form_valid(form)


class ClientDeleteView(RoleRequiredMixin, DeleteView):
    """
    Удаление клиента
    """
    model = Client
    template_name = 'clients/client_confirm_delete.html'
    success_url = reverse_lazy('clients:client_list')
    
    def delete(self, request, *args, **kwargs):
        messages.success(self.request, 'Клиент успешно удалён')
        return super().delete(request, *args, **kwargs)

```

```python
"""
Views для управления клиентами
"""
from django.views.generic import ListView, CreateView, UpdateView, DeleteView, DetailView
from django.urls import reverse_lazy
from django.contrib import messages
from django.db.models import Q
from .models import Client
from .forms import ClientForm
from accounts.business_mixins import BusinessAccessMixin, filter_queryset_by_business


class ClientListView(BusinessAccessMixin, ListView):
    """
    Список клиентов
    """
    model = Client
    template_name = 'clients/client_list.html'
    context_object_name = 'clients'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Client.objects.all()
        search = self.request.GET.get('search')
        business_type = self.request.GET.get('business_type')
        
        if search:
            queryset = queryset.filter(
                Q(full_name__icontains=search) |
                Q(phone__icontains=search) |
                Q(email__icontains=search)
            )
        
        if business_type:
            queryset = queryset.filter(business_type=business_type)
        
        return queryset.order_by('-created_at')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        context['business_type'] = self.request.GET.get('business_type', '')
        return context


class ClientDetailView(RoleRequiredMixin, DetailView):
    """
    Детальная информация о клиенте
    """
    model = Client
    template_name = 'clients/client_detail.html'
    context_object_name = 'client'


class ClientCreateView(RoleRequiredMixin, CreateView):
    """
    Создание клиента
    """
    model = Client
    form_class = ClientForm
    template_name = 'clients/client_form.html'
    success_url = reverse_lazy('clients:client_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Клиент успешно создан')
        return super().form_valid(form)


class ClientUpdateView(RoleRequiredMixin, UpdateView):
    """
    Редактирование клиента
    """
    model = Client
    form_class = ClientForm
    template_name = 'clients/client_form.html'
    success_url = reverse_lazy('clients:client_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Клиент успешно обновлён')
        return super().form_valid(form)


class ClientDeleteView(RoleRequiredMixin, DeleteView):
    """
    Удаление клиента
    """
    model = Client
    template_name = 'clients/client_confirm_delete.html'
    success_url = reverse_lazy('clients:client_list')
    
    def delete(self, request, *args, **kwargs):
        messages.success(self.request, 'Клиент успешно удалён')
        return super().delete(request, *args, **kwargs)

```

```python
"""
Views для управления клиентами
"""
from django.views.generic import ListView, CreateView, UpdateView, DeleteView, DetailView
from django.urls import reverse_lazy
from django.contrib import messages
from django.db.models import Q
from .models import Client
from .forms import ClientForm
from accounts.business_mixins import BusinessAccessMixin, filter_queryset_by_business


class ClientListView(BusinessAccessMixin, ListView):
    """
    Список клиентов
    """
    model = Client
    template_name = 'clients/client_list.html'
    context_object_name = 'clients'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Client.objects.all()
        
        # Фильтруем по доступным бизнесам пользователя
        queryset = filter_queryset_by_business(queryset, self.request.user)
        
        search = self.request.GET.get('search')
        business_type = self.request.GET.get('business_type')
        
        if search:
            queryset = queryset.filter(
                Q(full_name__icontains=search) |
                Q(phone__icontains=search) |
                Q(email__icontains=search)
            )
        
        if business_type:
            # Дополнительная проверка доступа к выбранному бизнесу
            if self.request.user.has_business_access(business_type) or self.request.user.is_admin():
                queryset = queryset.filter(business_type=business_type)
            else:
                queryset = queryset.none()
        
        return queryset.order_by('-created_at')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        context['business_type'] = self.request.GET.get('business_type', '')
        return context


class ClientDetailView(RoleRequiredMixin, DetailView):
    """
    Детальная информация о клиенте
    """
    model = Client
    template_name = 'clients/client_detail.html'
    context_object_name = 'client'


class ClientCreateView(RoleRequiredMixin, CreateView):
    """
    Создание клиента
    """
    model = Client
    form_class = ClientForm
    template_name = 'clients/client_form.html'
    success_url = reverse_lazy('clients:client_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Клиент успешно создан')
        return super().form_valid(form)


class ClientUpdateView(RoleRequiredMixin, UpdateView):
    """
    Редактирование клиента
    """
    model = Client
    form_class = ClientForm
    template_name = 'clients/client_form.html'
    success_url = reverse_lazy('clients:client_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Клиент успешно обновлён')
        return super().form_valid(form)


class ClientDeleteView(RoleRequiredMixin, DeleteView):
    """
    Удаление клиента
    """
    model = Client
    template_name = 'clients/client_confirm_delete.html'
    success_url = reverse_lazy('clients:client_list')
    
    def delete(self, request, *args, **kwargs):
        messages.success(self.request, 'Клиент успешно удалён')
        return super().delete(request, *args, **kwargs)

```

```python
"""
Views для управления клиентами
"""
from django.views.generic import ListView, CreateView, UpdateView, DeleteView, DetailView
from django.urls import reverse_lazy
from django.contrib import messages
from django.db.models import Q
from .models import Client
from .forms import ClientForm
from accounts.business_mixins import BusinessAccessMixin, filter_queryset_by_business


class ClientListView(BusinessAccessMixin, ListView):
    """
    Список клиентов
    """
    model = Client
    template_name = 'clients/client_list.html'
    context_object_name = 'clients'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Client.objects.all()
        
        # Фильтруем по доступным бизнесам пользователя
        queryset = filter_queryset_by_business(queryset, self.request.user)
        
        search = self.request.GET.get('search')
        business_type = self.request.GET.get('business_type')
        
        if search:
            queryset = queryset.filter(
                Q(full_name__icontains=search) |
                Q(phone__icontains=search) |
                Q(email__icontains=search)
            )
        
        if business_type:
            # Дополнительная проверка доступа к выбранному бизнесу
            if self.request.user.has_business_access(business_type) or self.request.user.is_admin():
                queryset = queryset.filter(business_type=business_type)
            else:
                queryset = queryset.none()
        
        return queryset.order_by('-created_at')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        context['business_type'] = self.request.GET.get('business_type', '')
        return context


class ClientDetailView(BusinessAccessMixin, DetailView):
    """
    Детальная информация о клиенте
    """
    model = Client
    template_name = 'clients/client_detail.html'
    context_object_name = 'client'


class ClientCreateView(RoleRequiredMixin, CreateView):
    """
    Создание клиента
    """
    model = Client
    form_class = ClientForm
    template_name = 'clients/client_form.html'
    success_url = reverse_lazy('clients:client_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Клиент успешно создан')
        return super().form_valid(form)


class ClientUpdateView(RoleRequiredMixin, UpdateView):
    """
    Редактирование клиента
    """
    model = Client
    form_class = ClientForm
    template_name = 'clients/client_form.html'
    success_url = reverse_lazy('clients:client_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Клиент успешно обновлён')
        return super().form_valid(form)


class ClientDeleteView(RoleRequiredMixin, DeleteView):
    """
    Удаление клиента
    """
    model = Client
    template_name = 'clients/client_confirm_delete.html'
    success_url = reverse_lazy('clients:client_list')
    
    def delete(self, request, *args, **kwargs):
        messages.success(self.request, 'Клиент успешно удалён')
        return super().delete(request, *args, **kwargs)

```

```python
"""
Views для управления клиентами
"""
from django.views.generic import ListView, CreateView, UpdateView, DeleteView, DetailView
from django.urls import reverse_lazy
from django.contrib import messages
from django.db.models import Q
from .models import Client
from .forms import ClientForm
from accounts.business_mixins import BusinessAccessMixin, filter_queryset_by_business


class ClientListView(BusinessAccessMixin, ListView):
    """
    Список клиентов
    """
    model = Client
    template_name = 'clients/client_list.html'
    context_object_name = 'clients'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Client.objects.all()
        
        # Фильтруем по доступным бизнесам пользователя
        queryset = filter_queryset_by_business(queryset, self.request.user)
        
        search = self.request.GET.get('search')
        business_type = self.request.GET.get('business_type')
        
        if search:
            queryset = queryset.filter(
                Q(full_name__icontains=search) |
                Q(phone__icontains=search) |
                Q(email__icontains=search)
            )
        
        if business_type:
            # Дополнительная проверка доступа к выбранному бизнесу
            if self.request.user.has_business_access(business_type) or self.request.user.is_admin():
                queryset = queryset.filter(business_type=business_type)
            else:
                queryset = queryset.none()
        
        return queryset.order_by('-created_at')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        context['business_type'] = self.request.GET.get('business_type', '')
        return context


class ClientDetailView(BusinessAccessMixin, DetailView):
    """
    Детальная информация о клиенте
    """
    model = Client
    template_name = 'clients/client_detail.html'
    context_object_name = 'client'


class ClientCreateView(BusinessAccessMixin, CreateView):
    """
    Создание клиента
    """
    model = Client
    form_class = ClientForm
    template_name = 'clients/client_form.html'
    success_url = reverse_lazy('clients:client_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Клиент успешно создан')
        return super().form_valid(form)


class ClientUpdateView(RoleRequiredMixin, UpdateView):
    """
    Редактирование клиента
    """
    model = Client
    form_class = ClientForm
    template_name = 'clients/client_form.html'
    success_url = reverse_lazy('clients:client_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Клиент успешно обновлён')
        return super().form_valid(form)


class ClientDeleteView(RoleRequiredMixin, DeleteView):
    """
    Удаление клиента
    """
    model = Client
    template_name = 'clients/client_confirm_delete.html'
    success_url = reverse_lazy('clients:client_list')
    
    def delete(self, request, *args, **kwargs):
        messages.success(self.request, 'Клиент успешно удалён')
        return super().delete(request, *args, **kwargs)

```

```python
"""
Views для управления клиентами
"""
from django.views.generic import ListView, CreateView, UpdateView, DeleteView, DetailView
from django.urls import reverse_lazy
from django.contrib import messages
from django.db.models import Q
from .models import Client
from .forms import ClientForm
from accounts.business_mixins import BusinessAccessMixin, filter_queryset_by_business


class ClientListView(BusinessAccessMixin, ListView):
    """
    Список клиентов
    """
    model = Client
    template_name = 'clients/client_list.html'
    context_object_name = 'clients'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Client.objects.all()
        
        # Фильтруем по доступным бизнесам пользователя
        queryset = filter_queryset_by_business(queryset, self.request.user)
        
        search = self.request.GET.get('search')
        business_type = self.request.GET.get('business_type')
        
        if search:
            queryset = queryset.filter(
                Q(full_name__icontains=search) |
                Q(phone__icontains=search) |
                Q(email__icontains=search)
            )
        
        if business_type:
            # Дополнительная проверка доступа к выбранному бизнесу
            if self.request.user.has_business_access(business_type) or self.request.user.is_admin():
                queryset = queryset.filter(business_type=business_type)
            else:
                queryset = queryset.none()
        
        return queryset.order_by('-created_at')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        context['business_type'] = self.request.GET.get('business_type', '')
        return context


class ClientDetailView(BusinessAccessMixin, DetailView):
    """
    Детальная информация о клиенте
    """
    model = Client
    template_name = 'clients/client_detail.html'
    context_object_name = 'client'


class ClientCreateView(BusinessAccessMixin, CreateView):
    """
    Создание клиента
    """
    model = Client
    form_class = ClientForm
    template_name = 'clients/client_form.html'
    success_url = reverse_lazy('clients:client_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Клиент успешно создан')
        return super().form_valid(form)


class ClientUpdateView(BusinessAccessMixin, UpdateView):
    """
    Редактирование клиента
    """
    model = Client
    form_class = ClientForm
    template_name = 'clients/client_form.html'
    success_url = reverse_lazy('clients:client_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Клиент успешно обновлён')
        return super().form_valid(form)


class ClientDeleteView(RoleRequiredMixin, DeleteView):
    """
    Удаление клиента
    """
    model = Client
    template_name = 'clients/client_confirm_delete.html'
    success_url = reverse_lazy('clients:client_list')
    
    def delete(self, request, *args, **kwargs):
        messages.success(self.request, 'Клиент успешно удалён')
        return super().delete(request, *args, **kwargs)

```

```python
"""
Views для управления клиентами
"""
from django.views.generic import ListView, CreateView, UpdateView, DeleteView, DetailView
from django.urls import reverse_lazy
from django.contrib import messages
from django.db.models import Q
from .models import Client
from .forms import ClientForm
from accounts.business_mixins import BusinessAccessMixin, filter_queryset_by_business


class ClientListView(BusinessAccessMixin, ListView):
    """
    Список клиентов
    """
    model = Client
    template_name = 'clients/client_list.html'
    context_object_name = 'clients'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Client.objects.all()
        
        # Фильтруем по доступным бизнесам пользователя
        queryset = filter_queryset_by_business(queryset, self.request.user)
        
        search = self.request.GET.get('search')
        business_type = self.request.GET.get('business_type')
        
        if search:
            queryset = queryset.filter(
                Q(full_name__icontains=search) |
                Q(phone__icontains=search) |
                Q(email__icontains=search)
            )
        
        if business_type:
            # Дополнительная проверка доступа к выбранному бизнесу
            if self.request.user.has_business_access(business_type) or self.request.user.is_admin():
                queryset = queryset.filter(business_type=business_type)
            else:
                queryset = queryset.none()
        
        return queryset.order_by('-created_at')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        context['business_type'] = self.request.GET.get('business_type', '')
        return context


class ClientDetailView(BusinessAccessMixin, DetailView):
    """
    Детальная информация о клиенте
    """
    model = Client
    template_name = 'clients/client_detail.html'
    context_object_name = 'client'


class ClientCreateView(BusinessAccessMixin, CreateView):
    """
    Создание клиента
    """
    model = Client
    form_class = ClientForm
    template_name = 'clients/client_form.html'
    success_url = reverse_lazy('clients:client_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Клиент успешно создан')
        return super().form_valid(form)


class ClientUpdateView(BusinessAccessMixin, UpdateView):
    """
    Редактирование клиента
    """
    model = Client
    form_class = ClientForm
    template_name = 'clients/client_form.html'
    success_url = reverse_lazy('clients:client_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Клиент успешно обновлён')
        return super().form_valid(form)


class ClientDeleteView(BusinessAccessMixin, DeleteView):
    """
    Удаление клиента
    """
    model = Client
    template_name = 'clients/client_confirm_delete.html'
    success_url = reverse_lazy('clients:client_list')
    
    def delete(self, request, *args, **kwargs):
        messages.success(self.request, 'Клиент успешно удалён')
        return super().delete(request, *args, **kwargs)

```

```python
"""
Views для управления платежами
"""
from django.views.generic import ListView, CreateView, UpdateView, DeleteView
from django.urls import reverse_lazy
from django.contrib import messages
from django.db.models import Q, Sum
from django.utils import timezone
from datetime import timedelta
from .models import Payment
from .forms import PaymentForm
from accounts.business_mixins import BusinessAccessMixin, filter_queryset_by_business


class PaymentListView(RoleRequiredMixin, ListView):
    """
    Список платежей
    """
    model = Payment
    template_name = 'payments/payment_list.html'
    context_object_name = 'payments'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Payment.objects.select_related('client', 'created_by').all()
        search = self.request.GET.get('search')
        business_type = self.request.GET.get('business_type')
        date_from = self.request.GET.get('date_from')
        date_to = self.request.GET.get('date_to')
        
        if search:
            queryset = queryset.filter(
                Q(client__full_name__icontains=search) |
                Q(client__phone__icontains=search)
            )
        
        if business_type:
            queryset = queryset.filter(business_type=business_type)
        
        if date_from:
            queryset = queryset.filter(created_at__date__gte=date_from)
        
        if date_to:
            queryset = queryset.filter(created_at__date__lte=date_to)
        
        return queryset.order_by('-created_at')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        context['business_type'] = self.request.GET.get('business_type', '')
        context['date_from'] = self.request.GET.get('date_from', '')
        context['date_to'] = self.request.GET.get('date_to', '')
        
        # Общая сумма
        context['total_amount'] = self.get_queryset().aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        return context


class PaymentCreateView(RoleRequiredMixin, CreateView):
    """
    Создание платежа
    """
    model = Payment
    form_class = PaymentForm
    template_name = 'payments/payment_form.html'
    success_url = reverse_lazy('payments:payment_list')
    
    def form_valid(self, form):
        form.instance.created_by = self.request.user
        messages.success(self.request, 'Платёж успешно создан')
        return super().form_valid(form)


class PaymentUpdateView(RoleRequiredMixin, UpdateView):
    """
    Редактирование платежа
    """
    model = Payment
    form_class = PaymentForm
    template_name = 'payments/payment_form.html'
    success_url = reverse_lazy('payments:payment_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Платёж успешно обновлён')
        return super().form_valid(form)


class PaymentDeleteView(RoleRequiredMixin, DeleteView):
    """
    Удаление платежа
    """
    model = Payment
    template_name = 'payments/payment_confirm_delete.html'
    success_url = reverse_lazy('payments:payment_list')
    
    def delete(self, request, *args, **kwargs):
        messages.success(self.request, 'Платёж успешно удалён')
        return super().delete(request, *args, **kwargs)

```

```python
"""
Views для управления платежами
"""
from django.views.generic import ListView, CreateView, UpdateView, DeleteView
from django.urls import reverse_lazy
from django.contrib import messages
from django.db.models import Q, Sum
from django.utils import timezone
from datetime import timedelta
from .models import Payment
from .forms import PaymentForm
from accounts.business_mixins import BusinessAccessMixin, filter_queryset_by_business


class PaymentListView(BusinessAccessMixin, ListView):
    """
    Список платежей
    """
    model = Payment
    template_name = 'payments/payment_list.html'
    context_object_name = 'payments'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Payment.objects.select_related('client', 'created_by').all()
        search = self.request.GET.get('search')
        business_type = self.request.GET.get('business_type')
        date_from = self.request.GET.get('date_from')
        date_to = self.request.GET.get('date_to')
        
        if search:
            queryset = queryset.filter(
                Q(client__full_name__icontains=search) |
                Q(client__phone__icontains=search)
            )
        
        if business_type:
            queryset = queryset.filter(business_type=business_type)
        
        if date_from:
            queryset = queryset.filter(created_at__date__gte=date_from)
        
        if date_to:
            queryset = queryset.filter(created_at__date__lte=date_to)
        
        return queryset.order_by('-created_at')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        context['business_type'] = self.request.GET.get('business_type', '')
        context['date_from'] = self.request.GET.get('date_from', '')
        context['date_to'] = self.request.GET.get('date_to', '')
        
        # Общая сумма
        context['total_amount'] = self.get_queryset().aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        return context


class PaymentCreateView(RoleRequiredMixin, CreateView):
    """
    Создание платежа
    """
    model = Payment
    form_class = PaymentForm
    template_name = 'payments/payment_form.html'
    success_url = reverse_lazy('payments:payment_list')
    
    def form_valid(self, form):
        form.instance.created_by = self.request.user
        messages.success(self.request, 'Платёж успешно создан')
        return super().form_valid(form)


class PaymentUpdateView(RoleRequiredMixin, UpdateView):
    """
    Редактирование платежа
    """
    model = Payment
    form_class = PaymentForm
    template_name = 'payments/payment_form.html'
    success_url = reverse_lazy('payments:payment_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Платёж успешно обновлён')
        return super().form_valid(form)


class PaymentDeleteView(RoleRequiredMixin, DeleteView):
    """
    Удаление платежа
    """
    model = Payment
    template_name = 'payments/payment_confirm_delete.html'
    success_url = reverse_lazy('payments:payment_list')
    
    def delete(self, request, *args, **kwargs):
        messages.success(self.request, 'Платёж успешно удалён')
        return super().delete(request, *args, **kwargs)

```

```python
"""
Views для управления платежами
"""
from django.views.generic import ListView, CreateView, UpdateView, DeleteView
from django.urls import reverse_lazy
from django.contrib import messages
from django.db.models import Q, Sum
from django.utils import timezone
from datetime import timedelta
from .models import Payment
from .forms import PaymentForm
from accounts.business_mixins import BusinessAccessMixin, filter_queryset_by_business


class PaymentListView(BusinessAccessMixin, ListView):
    """
    Список платежей
    """
    model = Payment
    template_name = 'payments/payment_list.html'
    context_object_name = 'payments'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Payment.objects.select_related('client', 'created_by').all()
        
        # Фильтруем по доступным бизнесам пользователя
        queryset = filter_queryset_by_business(queryset, self.request.user)
        
        search = self.request.GET.get('search')
        business_type = self.request.GET.get('business_type')
        date_from = self.request.GET.get('date_from')
        date_to = self.request.GET.get('date_to')
        
        if search:
            queryset = queryset.filter(
                Q(client__full_name__icontains=search) |
                Q(client__phone__icontains=search)
            )
        
        if business_type:
            # Дополнительная проверка доступа к выбранному бизнесу
            if self.request.user.has_business_access(business_type) or self.request.user.is_admin():
                queryset = queryset.filter(business_type=business_type)
            else:
                queryset = queryset.none()
        
        if date_from:
            queryset = queryset.filter(created_at__date__gte=date_from)
        
        if date_to:
            queryset = queryset.filter(created_at__date__lte=date_to)
        
        return queryset.order_by('-created_at')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        context['business_type'] = self.request.GET.get('business_type', '')
        context['date_from'] = self.request.GET.get('date_from', '')
        context['date_to'] = self.request.GET.get('date_to', '')
        
        # Общая сумма
        context['total_amount'] = self.get_queryset().aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        return context


class PaymentCreateView(RoleRequiredMixin, CreateView):
    """
    Создание платежа
    """
    model = Payment
    form_class = PaymentForm
    template_name = 'payments/payment_form.html'
    success_url = reverse_lazy('payments:payment_list')
    
    def form_valid(self, form):
        form.instance.created_by = self.request.user
        messages.success(self.request, 'Платёж успешно создан')
        return super().form_valid(form)


class PaymentUpdateView(RoleRequiredMixin, UpdateView):
    """
    Редактирование платежа
    """
    model = Payment
    form_class = PaymentForm
    template_name = 'payments/payment_form.html'
    success_url = reverse_lazy('payments:payment_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Платёж успешно обновлён')
        return super().form_valid(form)


class PaymentDeleteView(RoleRequiredMixin, DeleteView):
    """
    Удаление платежа
    """
    model = Payment
    template_name = 'payments/payment_confirm_delete.html'
    success_url = reverse_lazy('payments:payment_list')
    
    def delete(self, request, *args, **kwargs):
        messages.success(self.request, 'Платёж успешно удалён')
        return super().delete(request, *args, **kwargs)

```

```python
"""
Views для управления платежами
"""
from django.views.generic import ListView, CreateView, UpdateView, DeleteView
from django.urls import reverse_lazy
from django.contrib import messages
from django.db.models import Q, Sum
from django.utils import timezone
from datetime import timedelta
from .models import Payment
from .forms import PaymentForm
from accounts.business_mixins import BusinessAccessMixin, filter_queryset_by_business


class PaymentListView(BusinessAccessMixin, ListView):
    """
    Список платежей
    """
    model = Payment
    template_name = 'payments/payment_list.html'
    context_object_name = 'payments'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Payment.objects.select_related('client', 'created_by').all()
        
        # Фильтруем по доступным бизнесам пользователя
        queryset = filter_queryset_by_business(queryset, self.request.user)
        
        search = self.request.GET.get('search')
        business_type = self.request.GET.get('business_type')
        date_from = self.request.GET.get('date_from')
        date_to = self.request.GET.get('date_to')
        
        if search:
            queryset = queryset.filter(
                Q(client__full_name__icontains=search) |
                Q(client__phone__icontains=search)
            )
        
        if business_type:
            # Дополнительная проверка доступа к выбранному бизнесу
            if self.request.user.has_business_access(business_type) or self.request.user.is_admin():
                queryset = queryset.filter(business_type=business_type)
            else:
                queryset = queryset.none()
        
        if date_from:
            queryset = queryset.filter(created_at__date__gte=date_from)
        
        if date_to:
            queryset = queryset.filter(created_at__date__lte=date_to)
        
        return queryset.order_by('-created_at')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        context['business_type'] = self.request.GET.get('business_type', '')
        context['date_from'] = self.request.GET.get('date_from', '')
        context['date_to'] = self.request.GET.get('date_to', '')
        
        # Общая сумма
        context['total_amount'] = self.get_queryset().aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        return context


class PaymentCreateView(BusinessAccessMixin, CreateView):
    """
    Создание платежа
    """
    model = Payment
    form_class = PaymentForm
    template_name = 'payments/payment_form.html'
    success_url = reverse_lazy('payments:payment_list')
    
    def form_valid(self, form):
        form.instance.created_by = self.request.user
        messages.success(self.request, 'Платёж успешно создан')
        return super().form_valid(form)


class PaymentUpdateView(RoleRequiredMixin, UpdateView):
    """
    Редактирование платежа
    """
    model = Payment
    form_class = PaymentForm
    template_name = 'payments/payment_form.html'
    success_url = reverse_lazy('payments:payment_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Платёж успешно обновлён')
        return super().form_valid(form)


class PaymentDeleteView(RoleRequiredMixin, DeleteView):
    """
    Удаление платежа
    """
    model = Payment
    template_name = 'payments/payment_confirm_delete.html'
    success_url = reverse_lazy('payments:payment_list')
    
    def delete(self, request, *args, **kwargs):
        messages.success(self.request, 'Платёж успешно удалён')
        return super().delete(request, *args, **kwargs)

```

```python
"""
Views для управления платежами
"""
from django.views.generic import ListView, CreateView, UpdateView, DeleteView
from django.urls import reverse_lazy
from django.contrib import messages
from django.db.models import Q, Sum
from django.utils import timezone
from datetime import timedelta
from .models import Payment
from .forms import PaymentForm
from accounts.business_mixins import BusinessAccessMixin, filter_queryset_by_business


class PaymentListView(BusinessAccessMixin, ListView):
    """
    Список платежей
    """
    model = Payment
    template_name = 'payments/payment_list.html'
    context_object_name = 'payments'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Payment.objects.select_related('client', 'created_by').all()
        
        # Фильтруем по доступным бизнесам пользователя
        queryset = filter_queryset_by_business(queryset, self.request.user)
        
        search = self.request.GET.get('search')
        business_type = self.request.GET.get('business_type')
        date_from = self.request.GET.get('date_from')
        date_to = self.request.GET.get('date_to')
        
        if search:
            queryset = queryset.filter(
                Q(client__full_name__icontains=search) |
                Q(client__phone__icontains=search)
            )
        
        if business_type:
            # Дополнительная проверка доступа к выбранному бизнесу
            if self.request.user.has_business_access(business_type) or self.request.user.is_admin():
                queryset = queryset.filter(business_type=business_type)
            else:
                queryset = queryset.none()
        
        if date_from:
            queryset = queryset.filter(created_at__date__gte=date_from)
        
        if date_to:
            queryset = queryset.filter(created_at__date__lte=date_to)
        
        return queryset.order_by('-created_at')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        context['business_type'] = self.request.GET.get('business_type', '')
        context['date_from'] = self.request.GET.get('date_from', '')
        context['date_to'] = self.request.GET.get('date_to', '')
        
        # Общая сумма
        context['total_amount'] = self.get_queryset().aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        return context


class PaymentCreateView(BusinessAccessMixin, CreateView):
    """
    Создание платежа
    """
    model = Payment
    form_class = PaymentForm
    template_name = 'payments/payment_form.html'
    success_url = reverse_lazy('payments:payment_list')
    
    def form_valid(self, form):
        form.instance.created_by = self.request.user
        messages.success(self.request, 'Платёж успешно создан')
        return super().form_valid(form)


class PaymentUpdateView(BusinessAccessMixin, UpdateView):
    """
    Редактирование платежа
    """
    model = Payment
    form_class = PaymentForm
    template_name = 'payments/payment_form.html'
    success_url = reverse_lazy('payments:payment_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Платёж успешно обновлён')
        return super().form_valid(form)


class PaymentDeleteView(RoleRequiredMixin, DeleteView):
    """
    Удаление платежа
    """
    model = Payment
    template_name = 'payments/payment_confirm_delete.html'
    success_url = reverse_lazy('payments:payment_list')
    
    def delete(self, request, *args, **kwargs):
        messages.success(self.request, 'Платёж успешно удалён')
        return super().delete(request, *args, **kwargs)

```

```python
"""
Views для управления платежами
"""
from django.views.generic import ListView, CreateView, UpdateView, DeleteView
from django.urls import reverse_lazy
from django.contrib import messages
from django.db.models import Q, Sum
from django.utils import timezone
from datetime import timedelta
from .models import Payment
from .forms import PaymentForm
from accounts.business_mixins import BusinessAccessMixin, filter_queryset_by_business


class PaymentListView(BusinessAccessMixin, ListView):
    """
    Список платежей
    """
    model = Payment
    template_name = 'payments/payment_list.html'
    context_object_name = 'payments'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Payment.objects.select_related('client', 'created_by').all()
        
        # Фильтруем по доступным бизнесам пользователя
        queryset = filter_queryset_by_business(queryset, self.request.user)
        
        search = self.request.GET.get('search')
        business_type = self.request.GET.get('business_type')
        date_from = self.request.GET.get('date_from')
        date_to = self.request.GET.get('date_to')
        
        if search:
            queryset = queryset.filter(
                Q(client__full_name__icontains=search) |
                Q(client__phone__icontains=search)
            )
        
        if business_type:
            # Дополнительная проверка доступа к выбранному бизнесу
            if self.request.user.has_business_access(business_type) or self.request.user.is_admin():
                queryset = queryset.filter(business_type=business_type)
            else:
                queryset = queryset.none()
        
        if date_from:
            queryset = queryset.filter(created_at__date__gte=date_from)
        
        if date_to:
            queryset = queryset.filter(created_at__date__lte=date_to)
        
        return queryset.order_by('-created_at')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        context['business_type'] = self.request.GET.get('business_type', '')
        context['date_from'] = self.request.GET.get('date_from', '')
        context['date_to'] = self.request.GET.get('date_to', '')
        
        # Общая сумма
        context['total_amount'] = self.get_queryset().aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        return context


class PaymentCreateView(BusinessAccessMixin, CreateView):
    """
    Создание платежа
    """
    model = Payment
    form_class = PaymentForm
    template_name = 'payments/payment_form.html'
    success_url = reverse_lazy('payments:payment_list')
    
    def form_valid(self, form):
        form.instance.created_by = self.request.user
        messages.success(self.request, 'Платёж успешно создан')
        return super().form_valid(form)


class PaymentUpdateView(BusinessAccessMixin, UpdateView):
    """
    Редактирование платежа
    """
    model = Payment
    form_class = PaymentForm
    template_name = 'payments/payment_form.html'
    success_url = reverse_lazy('payments:payment_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Платёж успешно обновлён')
        return super().form_valid(form)


class PaymentDeleteView(BusinessAccessMixin, DeleteView):
    """
    Удаление платежа
    """
    model = Payment
    template_name = 'payments/payment_confirm_delete.html'
    success_url = reverse_lazy('payments:payment_list')
    
    def delete(self, request, *args, **kwargs):
        messages.success(self.request, 'Платёж успешно удалён')
        return super().delete(request, *args, **kwargs)

```


Обновляю навигацию для динамического отображения доступных бизнесов:


```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{% block title %}CRM Система{% endblock %}</title>
    
    <!-- Bootstrap 5 CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
    <!-- Bootstrap Icons -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.1/font/bootstrap-icons.css">
    
    <style>
        .sidebar {
            min-height: 100vh;
            background: linear-gradient(180deg, #4f46e5 0%, #7c3aed 100%);
        }
        .sidebar .nav-link {
            color: rgba(255, 255, 255, 0.8);
            padding: 0.75rem 1rem;
            margin: 0.25rem 0;
            border-radius: 0.5rem;
        }
        .sidebar .nav-link:hover,
        .sidebar .nav-link.active {
            color: white;
            background-color: rgba(255, 255, 255, 0.1);
        }
        .main-content {
            background-color: #f8f9fa;
            min-height: 100vh;
        }
        .card {
            border: none;
            box-shadow: 0 0.125rem 0.25rem rgba(0, 0, 0, 0.075);
            margin-bottom: 1.5rem;
        }
        .stat-card {
            border-left: 4px solid #4f46e5;
        }
        .stat-card.rent {
            border-left-color: #10b981;
        }
        .stat-card.lessons {
            border-left-color: #f59e0b;
        }
    </style>
    
    {% block extra_css %}{% endblock %}
</head>
<body>
    <div class="container-fluid">
        <div class="row">
            <!-- Sidebar -->
            <nav class="col-md-3 col-lg-2 sidebar px-0">
                <div class="p-3">
                    <h4 class="text-white mb-4">
                        <i class="bi bi-briefcase"></i> CRM Система
                    </h4>
                    
                    <ul class="nav flex-column">
                        {% if user.is_admin %}
                        <li class="nav-item">
                            <a class="nav-link {% if request.resolver_match.url_name == 'dashboard' %}active{% endif %}" href="{% url 'dashboard' %}">
                                <i class="bi bi-speedometer2"></i> Главная
                            </a>
                        </li>
                        {% endif %}
                        
                        {% if user.has_rent_access %}
                        <li class="nav-item">
                            <a class="nav-link {% if 'rent' in request.path and 'calendar' not in request.path and 'external' not in request.path %}active{% endif %}" href="{% url 'rent:booking_list' %}">
                                <i class="bi bi-house-door"></i> Аренда
                            </a>
                        </li>
                        <li class="nav-item">
                            <a class="nav-link {% if 'calendar' in request.path %}active{% endif %}" href="{% url 'rent:calendar' %}">
                                <i class="bi bi-calendar3"></i> Календарь
                            </a>
                        </li>
                        {% endif %}
                        
                        {% if user.has_lessons_access %}
                        <li class="nav-item">
                            <a class="nav-link {% if 'lessons' in request.path %}active{% endif %}" href="{% url 'lessons:lesson_list' %}">
                                <i class="bi bi-book"></i> Обучение
                            </a>
                        </li>
                        {% endif %}
                        
                        {% if user.has_rent_access or user.has_lessons_access or user.is_admin %}
                        <li class="nav-item">
                            <a class="nav-link {% if 'clients' in request.path %}active{% endif %}" href="{% url 'clients:client_list' %}">
                                <i class="bi bi-people"></i> Клиенты
                            </a>
                        </li>
                        
                        <li class="nav-item">
                            <a class="nav-link {% if 'payments' in request.path %}active{% endif %}" href="{% url 'payments:payment_list' %}">
                                <i class="bi bi-cash-coin"></i> Платежи
                            </a>
                        </li>
                        
                        <li class="nav-item">
                            <a class="nav-link {% if 'reports' in request.path %}active{% endif %}" href="{% url 'reports:dashboard' %}">
                                <i class="bi bi-graph-up"></i> Отчёты
                            </a>
                        </li>
                        {% endif %}
                        
                        {% if user.is_admin %}
                        <li class="nav-item">
                            <a class="nav-link" href="{% url 'admin:index' %}" target="_blank">
                                <i class="bi bi-gear"></i> Админ-панель
                            </a>
                        </li>
                        {% endif %}
                        
                        {% if not user.is_admin and user.allowed_businesses.count > 1 %}
                        <li class="nav-item">
                            <a class="nav-link {% if 'business-selector' in request.path %}active{% endif %}" href="{% url 'accounts:business_selector' %}">
                                <i class="bi bi-arrow-left-right"></i> Сменить бизнес
                            </a>
                        </li>
                        {% endif %}
                    </ul>
                </div>
                
                <div class="px-3 pb-3 mt-auto">
                    <div class="text-white-50 small mb-2">
                        <i class="bi bi-person-circle"></i> {{ user.get_full_name|default:user.username }}
                    </div>
                    <div class="text-white-50 small mb-3">
                        <span class="badge bg-light text-dark">{{ user.get_role_display }}</span>
                    </div>
                    <a href="{% url 'accounts:logout' %}" class="btn btn-outline-light btn-sm w-100">
                        <i class="bi bi-box-arrow-right"></i> Выход
                    </a>
                </div>
            </nav>
            
            <!-- Main content -->
            <main class="col-md-9 col-lg-10 ms-sm-auto main-content">
                <div class="container-fluid py-4">
                    {% if messages %}
                        {% for message in messages %}
                            <div class="alert alert-{{ message.tags }} alert-dismissible fade show" role="alert">
                                {{ message }}
                                <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
                            </div>
                        {% endfor %}
                    {% endif %}
                    
                    {% block content %}{% endblock %}
                </div>
            </main>
        </div>
    </div>
    
    <!-- Bootstrap 5 JS -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
    {% block extra_js %}{% endblock %}
</body>
</html>


```

```python
"""
Формы для клиентов
"""
from django import forms
from .models import Client, BUSINESS_TYPE_CHOICES


class ClientForm(forms.ModelForm):
    """
    Форма для создания/редактирования клиента
    """
    class Meta:
        model = Client
        fields = ['full_name', 'phone', 'email', 'business_type', 'notes']
        widgets = {
            'full_name': forms.TextInput(attrs={
                'class': 'form-control',
                'placeholder': 'Введите ФИО'
            }),
            'phone': forms.TextInput(attrs={
                'class': 'form-control',
                'placeholder': '+7 (999) 123-45-67'
            }),
            'email': forms.EmailInput(attrs={
                'class': 'form-control',
                'placeholder': 'email@example.com'
            }),
            'business_type': forms.Select(attrs={
                'class': 'form-select'
            }),
            'notes': forms.Textarea(attrs={
                'class': 'form-control',
                'rows': 3,
                'placeholder': 'Дополнительная информация'
            }),
        }
        labels = {
            'full_name': 'ФИО',
            'phone': 'Телефон',
            'email': 'Email',
            'business_type': 'Тип бизнеса',
            'notes': 'Заметки',
        }


```

```python
            'business_type': forms.Select(attrs={
                'class': 'form-select'
            }),
```


Обновляю формы для фильтрации доступных бизнесов и создаю миграции:


```python
"""
Формы для клиентов
"""
from django import forms
from .models import Client, BUSINESS_TYPE_CHOICES


class ClientForm(forms.ModelForm):
    """
    Форма для создания/редактирования клиента
    """
    class Meta:
        model = Client
        fields = ['full_name', 'phone', 'email', 'business_type', 'notes']
        widgets = {
            'full_name': forms.TextInput(attrs={
                'class': 'form-control',
                'placeholder': 'Введите ФИО'
            }),
            'phone': forms.TextInput(attrs={
                'class': 'form-control',
                'placeholder': '+7 (999) 123-45-67'
            }),
            'email': forms.EmailInput(attrs={
                'class': 'form-control',
                'placeholder': 'email@example.com'
            }),
            'business_type': forms.Select(attrs={
                'class': 'form-select'
            }),
            'notes': forms.Textarea(attrs={
                'class': 'form-control',
                'rows': 3,
                'placeholder': 'Дополнительная информация'
            }),
        }
        labels = {
            'full_name': 'ФИО',
            'phone': 'Телефон',
            'email': 'Email',
            'business_type': 'Тип бизнеса',
            'notes': 'Заметки',
        }
    
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        # Фильтруем доступные бизнесы по правам пользователя
        user = kwargs.get('user') or (hasattr(self, 'user') and self.user)
        if user and not user.is_admin():
            available_businesses = user.allowed_businesses.values_list('name', flat=True)
            self.fields['business_type'].choices = [
                choice for choice in BUSINESS_TYPE_CHOICES 
                if choice[0] in available_businesses
            ]
        else:
            self.fields['business_type'].choices = BUSINESS_TYPE_CHOICES


```

```python
"""
Views для управления клиентами
"""
from django.views.generic import ListView, CreateView, UpdateView, DeleteView, DetailView
from django.urls import reverse_lazy
from django.contrib import messages
from django.db.models import Q
from .models import Client
from .forms import ClientForm
from accounts.business_mixins import BusinessAccessMixin, filter_queryset_by_business


class ClientListView(BusinessAccessMixin, ListView):
    """
    Список клиентов
    """
    model = Client
    template_name = 'clients/client_list.html'
    context_object_name = 'clients'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Client.objects.all()
        
        # Фильтруем по доступным бизнесам пользователя
        queryset = filter_queryset_by_business(queryset, self.request.user)
        
        search = self.request.GET.get('search')
        business_type = self.request.GET.get('business_type')
        
        if search:
            queryset = queryset.filter(
                Q(full_name__icontains=search) |
                Q(phone__icontains=search) |
                Q(email__icontains=search)
            )
        
        if business_type:
            # Дополнительная проверка доступа к выбранному бизнесу
            if self.request.user.has_business_access(business_type) or self.request.user.is_admin():
                queryset = queryset.filter(business_type=business_type)
            else:
                queryset = queryset.none()
        
        return queryset.order_by('-created_at')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        context['business_type'] = self.request.GET.get('business_type', '')
        return context


class ClientDetailView(BusinessAccessMixin, DetailView):
    """
    Детальная информация о клиенте
    """
    model = Client
    template_name = 'clients/client_detail.html'
    context_object_name = 'client'


class ClientCreateView(BusinessAccessMixin, CreateView):
    """
    Создание клиента
    """
    model = Client
    form_class = ClientForm
    template_name = 'clients/client_form.html'
    success_url = reverse_lazy('clients:client_list')
    
    def get_form_kwargs(self):
        kwargs = super().get_form_kwargs()
        kwargs['user'] = self.request.user
        return kwargs
    
    def form_valid(self, form):
        # Проверяем доступ к выбранному бизнесу
        business_type = form.cleaned_data.get('business_type')
        if not self.request.user.is_admin() and not self.request.user.has_business_access(business_type):
            form.add_error('business_type', 'У вас нет доступа к этому бизнесу')
            return self.form_invalid(form)
        
        messages.success(self.request, 'Клиент успешно создан')
        return super().form_valid(form)


class ClientUpdateView(BusinessAccessMixin, UpdateView):
    """
    Редактирование клиента
    """
    model = Client
    form_class = ClientForm
    template_name = 'clients/client_form.html'
    success_url = reverse_lazy('clients:client_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Клиент успешно обновлён')
        return super().form_valid(form)


class ClientDeleteView(BusinessAccessMixin, DeleteView):
    """
    Удаление клиента
    """
    model = Client
    template_name = 'clients/client_confirm_delete.html'
    success_url = reverse_lazy('clients:client_list')
    
    def delete(self, request, *args, **kwargs):
        messages.success(self.request, 'Клиент успешно удалён')
        return super().delete(request, *args, **kwargs)

```

```python
"""
Views для управления клиентами
"""
from django.views.generic import ListView, CreateView, UpdateView, DeleteView, DetailView
from django.urls import reverse_lazy
from django.contrib import messages
from django.db.models import Q
from .models import Client
from .forms import ClientForm
from accounts.business_mixins import BusinessAccessMixin, filter_queryset_by_business


class ClientListView(BusinessAccessMixin, ListView):
    """
    Список клиентов
    """
    model = Client
    template_name = 'clients/client_list.html'
    context_object_name = 'clients'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Client.objects.all()
        
        # Фильтруем по доступным бизнесам пользователя
        queryset = filter_queryset_by_business(queryset, self.request.user)
        
        search = self.request.GET.get('search')
        business_type = self.request.GET.get('business_type')
        
        if search:
            queryset = queryset.filter(
                Q(full_name__icontains=search) |
                Q(phone__icontains=search) |
                Q(email__icontains=search)
            )
        
        if business_type:
            # Дополнительная проверка доступа к выбранному бизнесу
            if self.request.user.has_business_access(business_type) or self.request.user.is_admin():
                queryset = queryset.filter(business_type=business_type)
            else:
                queryset = queryset.none()
        
        return queryset.order_by('-created_at')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        context['business_type'] = self.request.GET.get('business_type', '')
        return context


class ClientDetailView(BusinessAccessMixin, DetailView):
    """
    Детальная информация о клиенте
    """
    model = Client
    template_name = 'clients/client_detail.html'
    context_object_name = 'client'


class ClientCreateView(BusinessAccessMixin, CreateView):
    """
    Создание клиента
    """
    model = Client
    form_class = ClientForm
    template_name = 'clients/client_form.html'
    success_url = reverse_lazy('clients:client_list')
    
    def get_form_kwargs(self):
        kwargs = super().get_form_kwargs()
        kwargs['user'] = self.request.user
        return kwargs
    
    def form_valid(self, form):
        # Проверяем доступ к выбранному бизнесу
        business_type = form.cleaned_data.get('business_type')
        if not self.request.user.is_admin() and not self.request.user.has_business_access(business_type):
            form.add_error('business_type', 'У вас нет доступа к этому бизнесу')
            return self.form_invalid(form)
        
        messages.success(self.request, 'Клиент успешно создан')
        return super().form_valid(form)


class ClientUpdateView(BusinessAccessMixin, UpdateView):
    """
    Редактирование клиента
    """
    model = Client
    form_class = ClientForm
    template_name = 'clients/client_form.html'
    success_url = reverse_lazy('clients:client_list')
    
    def get_queryset(self):
        # Фильтруем по доступным бизнесам
        queryset = super().get_queryset()
        return filter_queryset_by_business(queryset, self.request.user)
    
    def get_form_kwargs(self):
        kwargs = super().get_form_kwargs()
        kwargs['user'] = self.request.user
        return kwargs
    
    def form_valid(self, form):
        # Проверяем доступ к выбранному бизнесу
        business_type = form.cleaned_data.get('business_type')
        if not self.request.user.is_admin() and not self.request.user.has_business_access(business_type):
            form.add_error('business_type', 'У вас нет доступа к этому бизнесу')
            return self.form_invalid(form)
        
        messages.success(self.request, 'Клиент успешно обновлён')
        return super().form_valid(form)


class ClientDeleteView(BusinessAccessMixin, DeleteView):
    """
    Удаление клиента
    """
    model = Client
    template_name = 'clients/client_confirm_delete.html'
    success_url = reverse_lazy('clients:client_list')
    
    def delete(self, request, *args, **kwargs):
        messages.success(self.request, 'Клиент успешно удалён')
        return super().delete(request, *args, **kwargs)

```

```python
"""
Views для управления клиентами
"""
from django.views.generic import ListView, CreateView, UpdateView, DeleteView, DetailView
from django.urls import reverse_lazy
from django.contrib import messages
from django.db.models import Q
from .models import Client
from .forms import ClientForm
from accounts.business_mixins import BusinessAccessMixin, filter_queryset_by_business


class ClientListView(BusinessAccessMixin, ListView):
    """
    Список клиентов
    """
    model = Client
    template_name = 'clients/client_list.html'
    context_object_name = 'clients'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Client.objects.all()
        
        # Фильтруем по доступным бизнесам пользователя
        queryset = filter_queryset_by_business(queryset, self.request.user)
        
        search = self.request.GET.get('search')
        business_type = self.request.GET.get('business_type')
        
        if search:
            queryset = queryset.filter(
                Q(full_name__icontains=search) |
                Q(phone__icontains=search) |
                Q(email__icontains=search)
            )
        
        if business_type:
            # Дополнительная проверка доступа к выбранному бизнесу
            if self.request.user.has_business_access(business_type) or self.request.user.is_admin():
                queryset = queryset.filter(business_type=business_type)
            else:
                queryset = queryset.none()
        
        return queryset.order_by('-created_at')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        context['business_type'] = self.request.GET.get('business_type', '')
        return context


class ClientDetailView(BusinessAccessMixin, DetailView):
    """
    Детальная информация о клиенте
    """
    model = Client
    template_name = 'clients/client_detail.html'
    context_object_name = 'client'
    
    def get_queryset(self):
        # Фильтруем по доступным бизнесам
        queryset = super().get_queryset()
        return filter_queryset_by_business(queryset, self.request.user)


class ClientCreateView(BusinessAccessMixin, CreateView):
    """
    Создание клиента
    """
    model = Client
    form_class = ClientForm
    template_name = 'clients/client_form.html'
    success_url = reverse_lazy('clients:client_list')
    
    def get_form_kwargs(self):
        kwargs = super().get_form_kwargs()
        kwargs['user'] = self.request.user
        return kwargs
    
    def form_valid(self, form):
        # Проверяем доступ к выбранному бизнесу
        business_type = form.cleaned_data.get('business_type')
        if not self.request.user.is_admin() and not self.request.user.has_business_access(business_type):
            form.add_error('business_type', 'У вас нет доступа к этому бизнесу')
            return self.form_invalid(form)
        
        messages.success(self.request, 'Клиент успешно создан')
        return super().form_valid(form)


class ClientUpdateView(BusinessAccessMixin, UpdateView):
    """
    Редактирование клиента
    """
    model = Client
    form_class = ClientForm
    template_name = 'clients/client_form.html'
    success_url = reverse_lazy('clients:client_list')
    
    def get_queryset(self):
        # Фильтруем по доступным бизнесам
        queryset = super().get_queryset()
        return filter_queryset_by_business(queryset, self.request.user)
    
    def get_form_kwargs(self):
        kwargs = super().get_form_kwargs()
        kwargs['user'] = self.request.user
        return kwargs
    
    def form_valid(self, form):
        # Проверяем доступ к выбранному бизнесу
        business_type = form.cleaned_data.get('business_type')
        if not self.request.user.is_admin() and not self.request.user.has_business_access(business_type):
            form.add_error('business_type', 'У вас нет доступа к этому бизнесу')
            return self.form_invalid(form)
        
        messages.success(self.request, 'Клиент успешно обновлён')
        return super().form_valid(form)


class ClientDeleteView(BusinessAccessMixin, DeleteView):
    """
    Удаление клиента
    """
    model = Client
    template_name = 'clients/client_confirm_delete.html'
    success_url = reverse_lazy('clients:client_list')
    
    def delete(self, request, *args, **kwargs):
        messages.success(self.request, 'Клиент успешно удалён')
        return super().delete(request, *args, **kwargs)

```

```python
"""
Формы для платежей
"""
from django import forms
from .models import Payment
from clients.models import Client, BusinessType


class PaymentForm(forms.ModelForm):
    """
    Форма для создания/редактирования платежа
    """
    class Meta:
        model = Payment
        fields = ['client', 'amount', 'method', 'business_type', 'description']
        widgets = {
            'client': forms.Select(attrs={
                'class': 'form-select'
            }),
            'amount': forms.NumberInput(attrs={
                'class': 'form-control',
                'step': '0.01',
                'min': '0'
            }),
            'method': forms.Select(attrs={
                'class': 'form-select'
            }),
            'business_type': forms.Select(attrs={
                'class': 'form-select'
            }),
            'description': forms.Textarea(attrs={
                'class': 'form-control',
                'rows': 3,
                'placeholder': 'Описание платежа'
            }),
        }
        labels = {
            'client': 'Клиент',
            'amount': 'Сумма',
            'method': 'Способ оплаты',
            'business_type': 'Тип бизнеса',
            'description': 'Описание',
        }
    
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        user = kwargs.get('user') or (hasattr(self, 'user') and self.user)
        if user:
            from accounts.business_mixins import filter_queryset_by_business
            clients_qs = Client.objects.all()
            if not user.is_admin():
                clients_qs = filter_queryset_by_business(clients_qs, user)
            self.fields['client'].queryset = clients_qs.order_by('full_name')
            
            # Фильтруем доступные бизнесы
            if not user.is_admin():
                available_businesses = user.allowed_businesses.values_list('name', flat=True)
                from clients.models import BUSINESS_TYPE_CHOICES
                self.fields['business_type'].choices = [
                    choice for choice in BUSINESS_TYPE_CHOICES 
                    if choice[0] in available_businesses
                ]
        else:
            self.fields['client'].queryset = Client.objects.all().order_by('full_name')


```

```python
"""
Views для управления платежами
"""
from django.views.generic import ListView, CreateView, UpdateView, DeleteView
from django.urls import reverse_lazy
from django.contrib import messages
from django.db.models import Q, Sum
from django.utils import timezone
from datetime import timedelta
from .models import Payment
from .forms import PaymentForm
from accounts.business_mixins import BusinessAccessMixin, filter_queryset_by_business


class PaymentListView(BusinessAccessMixin, ListView):
    """
    Список платежей
    """
    model = Payment
    template_name = 'payments/payment_list.html'
    context_object_name = 'payments'
    paginate_by = 20
    
    def get_queryset(self):
        queryset = Payment.objects.select_related('client', 'created_by').all()
        
        # Фильтруем по доступным бизнесам пользователя
        queryset = filter_queryset_by_business(queryset, self.request.user)
        
        search = self.request.GET.get('search')
        business_type = self.request.GET.get('business_type')
        date_from = self.request.GET.get('date_from')
        date_to = self.request.GET.get('date_to')
        
        if search:
            queryset = queryset.filter(
                Q(client__full_name__icontains=search) |
                Q(client__phone__icontains=search)
            )
        
        if business_type:
            # Дополнительная проверка доступа к выбранному бизнесу
            if self.request.user.has_business_access(business_type) or self.request.user.is_admin():
                queryset = queryset.filter(business_type=business_type)
            else:
                queryset = queryset.none()
        
        if date_from:
            queryset = queryset.filter(created_at__date__gte=date_from)
        
        if date_to:
            queryset = queryset.filter(created_at__date__lte=date_to)
        
        return queryset.order_by('-created_at')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = self.request.GET.get('search', '')
        context['business_type'] = self.request.GET.get('business_type', '')
        context['date_from'] = self.request.GET.get('date_from', '')
        context['date_to'] = self.request.GET.get('date_to', '')
        
        # Общая сумма
        context['total_amount'] = self.get_queryset().aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        return context


class PaymentCreateView(BusinessAccessMixin, CreateView):
    """
    Создание платежа
    """
    model = Payment
    form_class = PaymentForm
    template_name = 'payments/payment_form.html'
    success_url = reverse_lazy('payments:payment_list')
    
    def get_form_kwargs(self):
        kwargs = super().get_form_kwargs()
        kwargs['user'] = self.request.user
        return kwargs
    
    def form_valid(self, form):
        # Проверяем доступ к выбранному бизнесу
        business_type = form.cleaned_data.get('business_type')
        if not self.request.user.is_admin() and not self.request.user.has_business_access(business_type):
            form.add_error('business_type', 'У вас нет доступа к этому бизнесу')
            return self.form_invalid(form)
        
        form.instance.created_by = self.request.user
        messages.success(self.request, 'Платёж успешно создан')
        return super().form_valid(form)


class PaymentUpdateView(BusinessAccessMixin, UpdateView):
    """
    Редактирование платежа
    """
    model = Payment
    form_class = PaymentForm
    template_name = 'payments/payment_form.html'
    success_url = reverse_lazy('payments:payment_list')
    
    def form_valid(self, form):
        messages.success(self.request, 'Платёж успешно обновлён')
        return super().form_valid(form)


class PaymentDeleteView(BusinessAccessMixin, DeleteView):
    """
    Удаление платежа
    """
    model = Payment
    template_name = 'payments/payment_confirm_delete.html'
    success_url = reverse_lazy('payments:payment_list')
    
    def delete(self, request, *args, **kwargs):
        messages.success(self.request, 'Платёж успешно удалён')
        return super().delete(request, *args, **kwargs)

```


Исправляю использование BusinessType: теперь это модель, а не TextChoices.


```python
"""
Модели платежей
"""
from django.db import models
from django.core.validators import MinValueValidator
from clients.models import Client, BUSINESS_TYPE_CHOICES


class Payment(models.Model):
    """
    Модель платежа (общая для обоих бизнесов)
    """
    class PaymentMethod(models.TextChoices):
        CASH = 'CASH', 'Наличные'
        SBP = 'SBP', 'СБП'
    
    client = models.ForeignKey(
        Client,
        on_delete=models.CASCADE,
        related_name='payments',
        verbose_name='Клиент'
    )
    
    amount = models.DecimalField(
        max_digits=10,
        decimal_places=2,
        validators=[MinValueValidator(0)],
        verbose_name='Сумма'
    )
    
    method = models.CharField(
        max_length=10,
        choices=PaymentMethod.choices,
        default=PaymentMethod.CASH,
        verbose_name='Способ оплаты'
    )
    
    business_type = models.CharField(
        max_length=10,
        choices=BusinessType.choices,
        verbose_name='Тип бизнеса'
    )
    
    description = models.TextField(
        blank=True,
        null=True,
        verbose_name='Описание'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        verbose_name='Дата создания'
    )
    
    created_by = models.ForeignKey(
        'accounts.User',
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        verbose_name='Создал'
    )
    
    class Meta:
        verbose_name = 'Платеж'
        verbose_name_plural = 'Платежи'
        ordering = ['-created_at']
        indexes = [
            models.Index(fields=['business_type', 'created_at']),
            models.Index(fields=['client']),
        ]
    
    def __str__(self):
        return f"{self.client.full_name} - {self.amount} руб. ({self.get_method_display()})"

```

```python
"""
Модели платежей
"""
from django.db import models
from django.core.validators import MinValueValidator
from clients.models import Client, BUSINESS_TYPE_CHOICES


class Payment(models.Model):
    """
    Модель платежа (общая для обоих бизнесов)
    """
    class PaymentMethod(models.TextChoices):
        CASH = 'CASH', 'Наличные'
        SBP = 'SBP', 'СБП'
    
    client = models.ForeignKey(
        Client,
        on_delete=models.CASCADE,
        related_name='payments',
        verbose_name='Клиент'
    )
    
    amount = models.DecimalField(
        max_digits=10,
        decimal_places=2,
        validators=[MinValueValidator(0)],
        verbose_name='Сумма'
    )
    
    method = models.CharField(
        max_length=10,
        choices=PaymentMethod.choices,
        default=PaymentMethod.CASH,
        verbose_name='Способ оплаты'
    )
    
    business_type = models.CharField(
        max_length=10,
        choices=BUSINESS_TYPE_CHOICES,
        verbose_name='Тип бизнеса'
    )
    
    description = models.TextField(
        blank=True,
        null=True,
        verbose_name='Описание'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        verbose_name='Дата создания'
    )
    
    created_by = models.ForeignKey(
        'accounts.User',
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        verbose_name='Создал'
    )
    
    class Meta:
        verbose_name = 'Платеж'
        verbose_name_plural = 'Платежи'
        ordering = ['-created_at']
        indexes = [
            models.Index(fields=['business_type', 'created_at']),
            models.Index(fields=['client']),
        ]
    
    def __str__(self):
        return f"{self.client.full_name} - {self.amount} руб. ({self.get_method_display()})"

```


Исправляю оставшиеся импорты и создаю data migration для типов бизнесов:


```python
"""
Формы для платежей
"""
from django import forms
from .models import Payment
from clients.models import Client, BUSINESS_TYPE_CHOICES


class PaymentForm(forms.ModelForm):
    """
    Форма для создания/редактирования платежа
    """
    class Meta:
        model = Payment
        fields = ['client', 'amount', 'method', 'business_type', 'description']
        widgets = {
            'client': forms.Select(attrs={
                'class': 'form-select'
            }),
            'amount': forms.NumberInput(attrs={
                'class': 'form-control',
                'step': '0.01',
                'min': '0'
            }),
            'method': forms.Select(attrs={
                'class': 'form-select'
            }),
            'business_type': forms.Select(attrs={
                'class': 'form-select'
            }),
            'description': forms.Textarea(attrs={
                'class': 'form-control',
                'rows': 3,
                'placeholder': 'Описание платежа'
            }),
        }
        labels = {
            'client': 'Клиент',
            'amount': 'Сумма',
            'method': 'Способ оплаты',
            'business_type': 'Тип бизнеса',
            'description': 'Описание',
        }
    
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        user = kwargs.get('user') or (hasattr(self, 'user') and self.user)
        if user:
            from accounts.business_mixins import filter_queryset_by_business
            clients_qs = Client.objects.all()
            if not user.is_admin():
                clients_qs = filter_queryset_by_business(clients_qs, user)
            self.fields['client'].queryset = clients_qs.order_by('full_name')
            
            # Фильтруем доступные бизнесы
            if not user.is_admin():
                available_businesses = user.allowed_businesses.values_list('name', flat=True)
                from clients.models import BUSINESS_TYPE_CHOICES
                self.fields['business_type'].choices = [
                    choice for choice in BUSINESS_TYPE_CHOICES 
                    if choice[0] in available_businesses
                ]
        else:
            self.fields['client'].queryset = Client.objects.all().order_by('full_name')


```

```python
"""
Data migration для создания типов бизнесов по умолчанию
"""
from django.db import migrations


def create_default_business_types(apps, schema_editor):
    BusinessType = apps.get_model('clients', 'BusinessType')
    
    # Создаём типы бизнесов
    BusinessType.objects.get_or_create(
        name='RENT',
        defaults={'display_name': 'Аренда'}
    )
    BusinessType.objects.get_or_create(
        name='LESSONS',
        defaults={'display_name': 'Обучение'}
    )


def reverse_create_default_business_types(apps, schema_editor):
    BusinessType = apps.get_model('clients', 'BusinessType')
    BusinessType.objects.filter(name__in=['RENT', 'LESSONS']).delete()


class Migration(migrations.Migration):

    dependencies = [
        ('clients', '0002_businesstype'),
    ]

    operations = [
        migrations.RunPython(
            create_default_business_types,
            reverse_create_default_business_types
        ),
    ]

```

```python
"""
Админка для accounts
"""
from django.contrib import admin
from django.contrib.auth.admin import UserAdmin as BaseUserAdmin
from .models import User


@admin.register(User)
class UserAdmin(BaseUserAdmin):
    """
    Админка для кастомной модели пользователя
    """
    list_display = ['username', 'email', 'full_name', 'role', 'phone', 'is_staff', 'is_active', 'date_joined']
    list_filter = ['role', 'is_staff', 'is_active', 'date_joined']
    search_fields = ['username', 'email', 'first_name', 'last_name', 'phone']
    
    fieldsets = BaseUserAdmin.fieldsets + (
        ('Дополнительная информация', {
            'fields': ('role', 'phone', 'allowed_businesses')
        }),
    )
    
    add_fieldsets = BaseUserAdmin.add_fieldsets + (
        ('Дополнительная информация', {
            'fields': ('role', 'phone', 'email', 'first_name', 'last_name', 'allowed_businesses')
        }),
    )
    
    filter_horizontal = ('allowed_businesses',)
    
    def full_name(self, obj):
        return f"{obj.first_name} {obj.last_name}".strip() or obj.username
    full_name.short_description = 'Имя'

```


Обновляю reports views для фильтрации по бизнесам и создаю документацию:


```python
"""
Views для отчётов
"""
from django.views.generic import TemplateView
from django.db.models import Sum, Count, Q
from django.utils import timezone
from datetime import timedelta
from payments.models import Payment
from rent.models import Booking
from lessons.models import Lesson
from accounts.business_mixins import BusinessAccessMixin, filter_queryset_by_business


class ReportsDashboardView(RoleRequiredMixin, TemplateView):
    """
    Главная страница отчётов
    """
    template_name = 'reports/dashboard.html'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        
        # Параметры фильтрации
        business_type = self.request.GET.get('business_type', '')
        period = self.request.GET.get('period', 'month')  # day, week, month, year
        
        today = timezone.now().date()
        
        # Определяем период
        if period == 'day':
            date_from = today
            date_to = today
        elif period == 'week':
            date_from = today - timedelta(days=7)
            date_to = today
        elif period == 'month':
            date_from = today.replace(day=1)
            date_to = today
        elif period == 'year':
            date_from = today.replace(month=1, day=1)
            date_to = today
        else:
            date_from = today.replace(day=1)
            date_to = today
        
        # Платежи
        payments_qs = Payment.objects.filter(
            created_at__date__gte=date_from,
            created_at__date__lte=date_to
        )
        
        if business_type:
            payments_qs = payments_qs.filter(business_type=business_type)
        
        # Статистика по платежам
        context['payments_total'] = payments_qs.aggregate(total=Sum('amount'))['total'] or 0
        context['payments_count'] = payments_qs.count()
        
        # По типам бизнеса
        context['payments_rent'] = payments_qs.filter(business_type='RENT').aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        context['payments_lessons'] = payments_qs.filter(business_type='LESSONS').aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        # По способам оплаты
        context['payments_cash'] = payments_qs.filter(method='CASH').aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        context['payments_sbp'] = payments_qs.filter(method='SBP').aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        # Статистика по аренде
        if business_type == '' or business_type == 'RENT':
            bookings_qs = Booking.objects.filter(
                date_from__lte=date_to,
                date_to__gte=date_from
            )
            context['bookings_count'] = bookings_qs.count()
            context['bookings_revenue'] = bookings_qs.filter(
                status__in=['PAID', 'COMPLETED']
            ).aggregate(total=Sum('price'))['total'] or 0
        
        # Статистика по обучению
        if business_type == '' or business_type == 'LESSONS':
            lessons_qs = Lesson.objects.filter(
                date__date__gte=date_from,
                date__date__lte=date_to
            )
            context['lessons_count'] = lessons_qs.count()
            context['lessons_revenue'] = lessons_qs.filter(
                is_paid=True
            ).aggregate(total=Sum('price'))['total'] or 0
        
        # Параметры фильтра
        context['business_type'] = business_type
        context['period'] = period
        context['date_from'] = date_from
        context['date_to'] = date_to
        
        return context

```

```python
"""
Views для отчётов
"""
from django.views.generic import TemplateView
from django.db.models import Sum, Count, Q
from django.utils import timezone
from datetime import timedelta
from payments.models import Payment
from rent.models import Booking
from lessons.models import Lesson
from accounts.business_mixins import BusinessAccessMixin, filter_queryset_by_business


class ReportsDashboardView(BusinessAccessMixin, TemplateView):
    """
    Главная страница отчётов
    """
    template_name = 'reports/dashboard.html'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        
        # Параметры фильтрации
        business_type = self.request.GET.get('business_type', '')
        period = self.request.GET.get('period', 'month')  # day, week, month, year
        
        today = timezone.now().date()
        
        # Определяем период
        if period == 'day':
            date_from = today
            date_to = today
        elif period == 'week':
            date_from = today - timedelta(days=7)
            date_to = today
        elif period == 'month':
            date_from = today.replace(day=1)
            date_to = today
        elif period == 'year':
            date_from = today.replace(month=1, day=1)
            date_to = today
        else:
            date_from = today.replace(day=1)
            date_to = today
        
        # Платежи
        payments_qs = Payment.objects.filter(
            created_at__date__gte=date_from,
            created_at__date__lte=date_to
        )
        
        if business_type:
            payments_qs = payments_qs.filter(business_type=business_type)
        
        # Статистика по платежам
        context['payments_total'] = payments_qs.aggregate(total=Sum('amount'))['total'] or 0
        context['payments_count'] = payments_qs.count()
        
        # По типам бизнеса
        context['payments_rent'] = payments_qs.filter(business_type='RENT').aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        context['payments_lessons'] = payments_qs.filter(business_type='LESSONS').aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        # По способам оплаты
        context['payments_cash'] = payments_qs.filter(method='CASH').aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        context['payments_sbp'] = payments_qs.filter(method='SBP').aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        # Статистика по аренде
        if business_type == '' or business_type == 'RENT':
            bookings_qs = Booking.objects.filter(
                date_from__lte=date_to,
                date_to__gte=date_from
            )
            context['bookings_count'] = bookings_qs.count()
            context['bookings_revenue'] = bookings_qs.filter(
                status__in=['PAID', 'COMPLETED']
            ).aggregate(total=Sum('price'))['total'] or 0
        
        # Статистика по обучению
        if business_type == '' or business_type == 'LESSONS':
            lessons_qs = Lesson.objects.filter(
                date__date__gte=date_from,
                date__date__lte=date_to
            )
            context['lessons_count'] = lessons_qs.count()
            context['lessons_revenue'] = lessons_qs.filter(
                is_paid=True
            ).aggregate(total=Sum('price'))['total'] or 0
        
        # Параметры фильтра
        context['business_type'] = business_type
        context['period'] = period
        context['date_from'] = date_from
        context['date_to'] = date_to
        
        return context

```

```python
"""
Views для отчётов
"""
from django.views.generic import TemplateView
from django.db.models import Sum, Count, Q
from django.utils import timezone
from datetime import timedelta
from payments.models import Payment
from rent.models import Booking
from lessons.models import Lesson
from accounts.business_mixins import BusinessAccessMixin, filter_queryset_by_business


class ReportsDashboardView(BusinessAccessMixin, TemplateView):
    """
    Главная страница отчётов
    """
    template_name = 'reports/dashboard.html'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        
        # Параметры фильтрации
        business_type = self.request.GET.get('business_type', '')
        period = self.request.GET.get('period', 'month')  # day, week, month, year
        
        today = timezone.now().date()
        
        # Определяем период
        if period == 'day':
            date_from = today
            date_to = today
        elif period == 'week':
            date_from = today - timedelta(days=7)
            date_to = today
        elif period == 'month':
            date_from = today.replace(day=1)
            date_to = today
        elif period == 'year':
            date_from = today.replace(month=1, day=1)
            date_to = today
        else:
            date_from = today.replace(day=1)
            date_to = today
        
        # Платежи
        payments_qs = Payment.objects.filter(
            created_at__date__gte=date_from,
            created_at__date__lte=date_to
        )
        
        # Фильтруем по доступным бизнесам пользователя
        if not self.request.user.is_admin():
            payments_qs = filter_queryset_by_business(payments_qs, self.request.user)
        
        if business_type:
            # Дополнительная проверка доступа
            if self.request.user.has_business_access(business_type) or self.request.user.is_admin():
                payments_qs = payments_qs.filter(business_type=business_type)
            else:
                payments_qs = payments_qs.none()
        
        # Статистика по платежам
        context['payments_total'] = payments_qs.aggregate(total=Sum('amount'))['total'] or 0
        context['payments_count'] = payments_qs.count()
        
        # По типам бизнеса
        context['payments_rent'] = payments_qs.filter(business_type='RENT').aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        context['payments_lessons'] = payments_qs.filter(business_type='LESSONS').aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        # По способам оплаты
        context['payments_cash'] = payments_qs.filter(method='CASH').aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        context['payments_sbp'] = payments_qs.filter(method='SBP').aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        # Статистика по аренде
        if business_type == '' or business_type == 'RENT':
            bookings_qs = Booking.objects.filter(
                date_from__lte=date_to,
                date_to__gte=date_from
            )
            context['bookings_count'] = bookings_qs.count()
            context['bookings_revenue'] = bookings_qs.filter(
                status__in=['PAID', 'COMPLETED']
            ).aggregate(total=Sum('price'))['total'] or 0
        
        # Статистика по обучению
        if business_type == '' or business_type == 'LESSONS':
            lessons_qs = Lesson.objects.filter(
                date__date__gte=date_from,
                date__date__lte=date_to
            )
            context['lessons_count'] = lessons_qs.count()
            context['lessons_revenue'] = lessons_qs.filter(
                is_paid=True
            ).aggregate(total=Sum('price'))['total'] or 0
        
        # Параметры фильтра
        context['business_type'] = business_type
        context['period'] = period
        context['date_from'] = date_from
        context['date_to'] = date_to
        
        return context

```

```markdown
# Изоляция бизнесов и контроль доступа

## Описание

Система реализует строгую изоляцию между бизнесами:
- **RENT** (посуточная аренда)
- **LESSONS** (обучение)

Пользователь имеет доступ либо к одному бизнесу, либо к нескольким (только администратор).

## Модель пользователя

### ManyToMany поле `allowed_businesses`

Пользователь связан с бизнесами через ManyToMany поле:

```python
user.allowed_businesses.add(business_type_instance)
```

### Методы проверки доступа

- `has_business_access(business_type)` - проверка доступа к конкретному бизнесу
- `has_rent_access()` - проверка доступа к аренде
- `has_lessons_access()` - проверка доступа к обучению
- `get_available_businesses()` - список доступных бизнесов
- `has_single_business()` - проверка, есть ли доступ только к одному бизнесу
- `get_single_business()` - получить единственный доступный бизнес

## Контроль доступа

### Mixins

- `BusinessAccessMixin` - базовый mixin для проверки доступа к бизнесу
- `RentAccessMixin` - доступ к модулю аренды
- `LessonsAccessMixin` - доступ к модулю обучения

### Декораторы

- `@business_access_required('RENT')` - доступ к конкретному бизнесу
- `@rent_access_required` - доступ к аренде
- `@lessons_access_required` - доступ к обучению

### Фильтрация данных

Используйте функцию `filter_queryset_by_business()` для фильтрации QuerySet:

```python
from accounts.business_mixins import filter_queryset_by_business

queryset = Client.objects.all()
queryset = filter_queryset_by_business(queryset, user)
```

## UX и навигация

### Пользователь с одним бизнесом

- Автоматический редирект в соответствующий модуль
- Не видит навигацию другого бизнеса
- Не видит данные другого бизнеса

### Пользователь с несколькими бизнесами

- Страница выбора бизнеса при входе
- Возможность переключения между бизнесами
- Видит только доступные модули в навигации

### Администратор

- Доступ ко всем бизнесам
- Видит общий дашборд
- Может переключаться между бизнесами

## Настройка пользователя

### В админ-панели

1. Перейдите в **Пользователи**
2. Выберите пользователя
3. В разделе **Разрешённые бизнесы** выберите бизнесы:
   - **Аренда** - для доступа к модулю аренды
   - **Обучение** - для доступа к модулю обучения

### Программно

```python
from clients.models import BusinessType

# Получить типы бизнесов
rent_business = BusinessType.objects.get(name='RENT')
lessons_business = BusinessType.objects.get(name='LESSONS')

# Назначить бизнесы пользователю
user.allowed_businesses.add(rent_business)
user.allowed_businesses.add(lessons_business)
```

## Безопасность

### Принципы

1. **Изоляция данных**: Пользователь видит только данные своего бизнеса
2. **Скрытие интерфейса**: Недоступные модули не отображаются в навигации
3. **Проверка на уровне View**: Каждый запрос проверяет права доступа
4. **Http404 вместо 403**: Пользователь не должен догадываться о существовании другого бизнеса

### Реализация

- Все views наследуются от соответствующих mixins
- QuerySet фильтруются по доступным бизнесам
- Формы ограничивают выбор бизнесов
- Навигация формируется динамически

## Примеры использования

### Создание view с проверкой доступа

```python
from accounts.business_mixins import RentAccessMixin
from django.views.generic import ListView

class MyRentView(RentAccessMixin, ListView):
    model = Booking
    
    def get_queryset(self):
        queryset = super().get_queryset()
        # Автоматически фильтруется по бизнесу
        return queryset.filter(client__business_type='RENT')
```

### Фильтрация данных

```python
from accounts.business_mixins import filter_queryset_by_business

def my_view(request):
    clients = Client.objects.all()
    # Фильтруем по доступным бизнесам
    clients = filter_queryset_by_business(clients, request.user)
    return render(request, 'template.html', {'clients': clients})
```

## Миграции

После применения миграций создаются типы бизнесов по умолчанию:
- RENT (Аренда)
- LESSONS (Обучение)

Для существующих пользователей нужно вручную назначить доступные бизнесы через админ-панель.

```


Обновляю reports views для фильтрации по бизнесам:


```python
"""
Views для отчётов
"""
from django.views.generic import TemplateView
from django.db.models import Sum, Count, Q
from django.utils import timezone
from datetime import timedelta
from payments.models import Payment
from rent.models import Booking
from lessons.models import Lesson
from accounts.business_mixins import BusinessAccessMixin, filter_queryset_by_business


class ReportsDashboardView(BusinessAccessMixin, TemplateView):
    """
    Главная страница отчётов
    """
    template_name = 'reports/dashboard.html'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        
        # Параметры фильтрации
        business_type = self.request.GET.get('business_type', '')
        period = self.request.GET.get('period', 'month')  # day, week, month, year
        
        today = timezone.now().date()
        
        # Определяем период
        if period == 'day':
            date_from = today
            date_to = today
        elif period == 'week':
            date_from = today - timedelta(days=7)
            date_to = today
        elif period == 'month':
            date_from = today.replace(day=1)
            date_to = today
        elif period == 'year':
            date_from = today.replace(month=1, day=1)
            date_to = today
        else:
            date_from = today.replace(day=1)
            date_to = today
        
        # Платежи
        payments_qs = Payment.objects.filter(
            created_at__date__gte=date_from,
            created_at__date__lte=date_to
        )
        
        # Фильтруем по доступным бизнесам пользователя
        if not self.request.user.is_admin():
            payments_qs = filter_queryset_by_business(payments_qs, self.request.user)
        
        if business_type:
            # Дополнительная проверка доступа
            if self.request.user.has_business_access(business_type) or self.request.user.is_admin():
                payments_qs = payments_qs.filter(business_type=business_type)
            else:
                payments_qs = payments_qs.none()
        
        # Статистика по платежам
        context['payments_total'] = payments_qs.aggregate(total=Sum('amount'))['total'] or 0
        context['payments_count'] = payments_qs.count()
        
        # По типам бизнеса
        context['payments_rent'] = payments_qs.filter(business_type='RENT').aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        context['payments_lessons'] = payments_qs.filter(business_type='LESSONS').aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        # По способам оплаты
        context['payments_cash'] = payments_qs.filter(method='CASH').aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        context['payments_sbp'] = payments_qs.filter(method='SBP').aggregate(
            total=Sum('amount')
        )['total'] or 0
        
        # Статистика по аренде (только если есть доступ)
        if self.request.user.has_rent_access() and (business_type == '' or business_type == 'RENT'):
            bookings_qs = Booking.objects.filter(
                date_from__lte=date_to,
                date_to__gte=date_from
            )
            context['bookings_count'] = bookings_qs.count()
            context['bookings_revenue'] = bookings_qs.filter(
                status__in=['PAID', 'COMPLETED']
            ).aggregate(total=Sum('price'))['total'] or 0
        else:
            context['bookings_count'] = None
            context['bookings_revenue'] = 0
        
        # Статистика по обучению (только если есть доступ)
        if self.request.user.has_lessons_access() and (business_type == '' or business_type == 'LESSONS'):
            lessons_qs = Lesson.objects.filter(
                date__date__gte=date_from,
                date__date__lte=date_to
            )
            context['lessons_count'] = lessons_qs.count()
            context['lessons_revenue'] = lessons_qs.filter(
                is_paid=True
            ).aggregate(total=Sum('price'))['total'] or 0
        else:
            context['lessons_count'] = None
            context['lessons_revenue'] = 0
        
        # Параметры фильтра
        context['business_type'] = business_type
        context['period'] = period
        context['date_from'] = date_from
        context['date_to'] = date_to
        
        return context

```


Система изоляции бизнесов реализована. Итоги:

## Реализовано: изоляция бизнесов и контроль доступа

### Модель пользователя
- Добавлено ManyToMany поле `allowed_businesses` для связи с бизнесами
- Методы проверки доступа: `has_business_access()`, `has_rent_access()`, `has_lessons_access()`
- Методы для работы с бизнесами: `get_available_businesses()`, `has_single_business()`, `get_single_business()`

### Модель BusinessType
- Создана модель `BusinessType` для ManyToMany связи
- Data migration для создания типов по умолчанию (RENT, LESSONS)
- Обратная совместимость через `BUSINESS_TYPE_CHOICES`

### Система контроля доступа
- Mixins: `BusinessAccessMixin`, `RentAccessMixin`, `LessonsAccessMixin`
- Декораторы: `@business_access_required()`, `@rent_access_required()`, `@lessons_access_required()`
- Функция фильтрации: `filter_queryset_by_business()` для автоматической фильтрации данных

### Обновлены все views
- Все views используют соответствующие mixins
- QuerySet фильтруются по доступным бизнесам
- Формы ограничивают выбор бизнесов
- Проверка доступа на уровне каждого запроса

### UX и навигация
- Страница выбора бизнеса для пользователей с несколькими бизнесами
- Автоматический редирект для пользователей с одним бизнесом
- Динамическая навигация (отображаются только доступные модули)
- Кнопка переключения бизнеса для пользователей с несколькими бизнесами

### Безопасность
- Http404 вместо 403 (пользователь не догадывается о другом бизнесе)
- Изоляция данных на уровне QuerySet
- Скрытие интерфейса недоступных модулей
- Проверка доступа в формах при создании/редактировании

### Админ-панель
- Обновлена админка пользователей для управления `allowed_businesses`
- Используется `filter_horizontal` для удобного выбора бизнесов

## Использование

### Настройка пользователя

1. В админ-панели: Пользователи → выберите пользователя → Разрешённые бизнесы
2. Выберите бизнесы:
   - Аренда — доступ к модулю аренды
   - Обучение — доступ к модулю обучения

### Поведение системы

- Пользователь с одним бизнесом → автоматический редирект в модуль
- Пользователь с несколькими бизнесами → страница выбора бизнеса
- Администратор → доступ ко всем бизнесам, общий дашборд

### Примеры кода

```python
# Проверка доступа
if user.has_business_access('RENT'):
    # Доступ к аренде

# Фильтрация данных
from accounts.business_mixins import filter_queryset_by_business
clients = filter_queryset_by_business(Client.objects.all(), user)
```

Система готова к использованию и соответствует требованиям корпоративных CRM-систем.

```python
# Проверка доступа
if user.has_business_access('RENT'):
    # Доступ к аренде

# Фильтрация данных
from accounts.business_mixins import filter_queryset_by_business
clients = filter_queryset_by_business(Client.objects.all(), user)
```

---

**User**

Page not found (404)
Страница не найдена
Request Method:	GET
Request URL:	http://127.0.0.1:8000/lessons/
Raised by:	lessons.views.LessonListView
Using the URLconf defined in crm_project.urls, Django tried these URL patterns, in this order:

admin/
[name='dashboard']
accounts/
clients/
payments/
rent/
lessons/ [name='lesson_list']
The current path, lessons/, matched the last one.

You’re seeing this error because you have DEBUG = True in your Django settings file. Change that to False, and Django will display a standard 404 page.

