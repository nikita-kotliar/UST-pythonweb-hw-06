# ДЗ-6: 

## Структура проекту

```
hw06/
├── alembic.ini              # Конфігурація Alembic
├── database.py              # Налаштування підключення до БД
├── models.py                # SQLAlchemy-моделі
├── seed.py                  # Наповнення БД тестовими даними
├── my_select.py             # 10 функцій вибірки (select_1 … select_10)
├── requirements.txt
```

## Запуск

### 1. Запустити PostgreSQL у Docker

```bash
docker run --name hw06-postgres -p 5432:5432 -e POSTGRES_PASSWORD=mysecretpassword -d postgres
```

### 2. Встановити залежності

```bash
pip install -r requirements.txt
```

### 3. Застосувати міграції

```bash
alembic upgrade head
```
(але іноді треба примусово створити структуру)
```bash
alembic revision --autogenerate -m "create_tables"
```

### 4. Заповнити базу даних

```bash
python seed.py
```

### 5. Виконати запити

```bash
python my_select.py
```

## Моделі

| Таблиця    | Опис                                                     |
|------------|----------------------------------------------------------|
| `groups`   | Групи студентів (3 групи)                                |
| `teachers` | Викладачі (3–5 осіб)                                     |
| `subjects` | Предмети, кожен пов'язаний із викладачем (5–8 предметів) |
| `students` | Студенти, кожен належить групі (30–50 осіб)              |
| `grades`   | Оцінки: студент + предмет + бал + дата (до 20 на студента) |

## Запити (my_select.py)

| Функція    | Опис                                                              |
|------------|-------------------------------------------------------------------|
| select_1() | Топ-5 студентів за середнім балом                                 |
| select_2(subject_id) | Студент із найвищим середнім балом з певного предмета  |
| select_3(subject_id) | Середній бал у групах з певного предмета               |
| select_4() | Середній бал на потоці                                           |
| select_5(teacher_id) | Курси певного викладача                                |
| select_6(group_id) | Список студентів у групі                                 |
| select_7(group_id, subject_id) | Оцінки групи з предмета                     |
| select_8(teacher_id) | Середній бал, який ставить викладач                    |
| select_9(student_id) | Курси, які відвідує студент                            |
| select_10(student_id, teacher_id) | Курси студента у певного викладача        |
