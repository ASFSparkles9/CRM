# Исправление ошибки 404 на странице /lessons/

## Проблема

При попытке доступа к `/lessons/` возникает ошибка 404, хотя URL правильно зарегистрирован.

## Причина

Ошибка возникает из-за того, что `LessonsAccessMixin` выбрасывает Http404, если пользователь не имеет доступа к модулю обучения.

Доступ к урокам требует:
1. Роль пользователя должна быть `ADMIN` или `TEACHER`
2. Пользователь должен иметь доступ к бизнесу `LESSONS` в поле `allowed_businesses`

## Решение

### Вариант 1: Использование management команды (рекомендуется)

```bash
# Активация виртуального окружения
cd crm
.\venv\Scripts\Activate.ps1  # Windows
# или
source venv/bin/activate  # Linux/Mac

# Диагностика проблемы
python manage.py fix_lessons_access

# Автоматическое исправление
python manage.py fix_lessons_access --fix

# Проверка конкретного пользователя
python manage.py fix_lessons_access --username admin
```

### Вариант 2: Ручное исправление через админ-панель

1. Войдите в админ-панель Django: http://127.0.0.1:8000/admin/
2. Перейдите в **Пользователи** (Accounts → Users)
3. Выберите пользователя, который должен иметь доступ к урокам
4. Убедитесь, что:
   - **Роль** установлена в `ADMIN` или `TEACHER`
   - В разделе **Разрешённые бизнесы** выбран **Обучение** (LESSONS)
5. Сохраните изменения

### Вариант 3: Исправление через Django shell

```python
from accounts.models import User
from clients.models import BusinessType

# Получить пользователя
user = User.objects.get(username='ваш_username')

# Убедиться, что типы бизнесов созданы
BusinessType.get_or_create_defaults()

# Получить бизнес LESSONS
lessons_bt = BusinessType.objects.get(name='LESSONS')

# Добавить доступ к LESSONS
user.allowed_businesses.add(lessons_bt)

# Убедиться, что роль правильная
if not user.is_admin() and not user.is_teacher():
    user.role = User.Role.TEACHER  # или User.Role.ADMIN
    user.save()

# Проверить доступ
print(f"Доступ к урокам: {user.has_lessons_access()}")
```

## Проверка

После исправления попробуйте снова открыть http://127.0.0.1:8000/lessons/

Если проблема сохраняется:
1. Проверьте, что пользователь авторизован
2. Проверьте роль пользователя (должна быть ADMIN или TEACHER)
3. Проверьте, что бизнес LESSONS назначен в `allowed_businesses`
4. Проверьте логи Django для диагностики (добавлено логирование в mixin)

## Дополнительная информация

- Администраторы (`ADMIN`) автоматически имеют доступ ко всем бизнесам
- Преподаватели (`TEACHER`) должны иметь явный доступ к бизнесу LESSONS
- Менеджеры (`MANAGER`) не имеют доступа к модулю обучения


