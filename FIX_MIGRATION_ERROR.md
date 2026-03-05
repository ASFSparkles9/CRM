# Исправление ошибки: no such column: lessons_lesson.time_from

## Проблема

Ошибка возникает потому, что модель `Lesson` была обновлена (добавлены поля `time_from`, `time_to`), но миграции не применены к базе данных.

## Быстрое решение

### 1. Активируйте виртуальное окружение

```powershell
cd crm
.\venv\Scripts\Activate.ps1
```

### 2. Создайте миграции

```bash
python manage.py makemigrations lessons
```

### 3. Примените миграции

```bash
python manage.py migrate lessons
```

### 4. Если есть существующие уроки

Если в базе уже есть уроки со старым форматом (DateTimeField), выполните миграцию данных:

```bash
python manage.py shell
```

```python
from lessons.models import Lesson
from django.utils import timezone
from datetime import timedelta

# Проверяем, есть ли уроки со старым форматом
lessons = Lesson.objects.all()
for lesson in lessons:
    # Если date - это datetime, преобразуем
    if hasattr(lesson, 'date') and lesson.date:
        try:
            # Пытаемся получить time_from - если ошибка, значит старый формат
            _ = lesson.time_from
        except:
            # Преобразуем старый формат
            old_date = lesson.date
            lesson.date = old_date.date() if hasattr(old_date, 'date') else old_date
            lesson.time_from = old_date.time() if hasattr(old_date, 'time') else timezone.now().time()
            lesson.time_to = (old_date + timedelta(minutes=60)).time() if hasattr(old_date, 'time') else (timezone.now() + timedelta(minutes=60)).time()
            lesson.save()
            print(f"Мигрирован урок {lesson.id}")
```

### 5. Проверьте работу

Откройте http://127.0.0.1:8000/ - ошибка должна исчезнуть.

## Что было изменено

1. **Модель Lesson**:
   - `date`: изменён с `DateTimeField` на `DateField`
   - Добавлены поля: `time_from` (TimeField), `time_to` (TimeField)
   - Добавлено поле: `source_order` (ForeignKey к LessonOrder)

2. **Новые модели**:
   - `LessonOrder` - заказы на занятия
   - `TimeSlot` - временные слоты

3. **Обновлённые файлы**:
   - `accounts/views.py` - DashboardView обновлён для новой структуры
   - `templates/dashboard.html` - шаблон обновлён для отображения времени

## Если ошибка сохраняется

1. Убедитесь, что миграции применены:
   ```bash
   python manage.py showmigrations lessons
   ```
   Все миграции должны быть отмечены как `[X]`.

2. Проверьте структуру базы данных:
   ```bash
   python manage.py shell
   ```
   ```python
   from lessons.models import Lesson
   lesson = Lesson.objects.first()
   if lesson:
       print(lesson.date, lesson.time_from, lesson.time_to)
   ```

3. Если проблема сохраняется, создайте резервную копию и пересоздайте миграции:
   ```bash
   # Резервная копия
   copy db.sqlite3 db.sqlite3.backup
   
   # Удалите старые миграции (кроме __init__.py)
   # Затем создайте заново
   python manage.py makemigrations lessons
   python manage.py migrate lessons
   ```

