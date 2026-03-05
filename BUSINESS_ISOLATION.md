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



