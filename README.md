Простое веб-приложение TODO-лист с полной CRUD-функциональностью на Django.

## Технологии

- Python 3.8+
- Django 4.2.11
- SQLite
- Bootstrap (опционально в шаблонах)

## Установка и запуск

### 1. Клонирование репозитория

```bash
git clone <ваш-репозиторий>
cd django-todo-crud
```

2. Установка зависимостей
   bash
   pip install -r requirements.txt
3. Настройка базы данных
   bash
   python manage.py migrate
4. Создание суперпользователя (опционально)
   bash
   python manage.py createsuperuser
5. Запуск сервера
   bash
   python manage.py runserver
