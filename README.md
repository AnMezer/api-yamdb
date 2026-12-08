# Проект `YaMDb API`


<p dir="auto"><a href="https://www.python.org/" rel="nofollow">
  <img src="https://img.shields.io/badge/-Python-464641?style=flat-square&logo=Python" alt="Python"/></a>
<a href="https://www.djangoproject.com/" rel="nofollow">
  <img src="https://img.shields.io/badge/Django-464646?style=flat-square&logo=django" alt="Django"/></a>
<a href="https://docs.pytest.org/en/6.2.x/" rel="nofollow">
  <img src="https://img.shields.io/badge/Pytest-464646?style=flat-square&logo=pytest" alt="Pytest"/></a>
<a href="https://www.postman.com/" rel="nofollow">
  <img src="https://img.shields.io/badge/Postman-464646?style=flat-square&logo=postman" alt="Postman"/></a>
<a href="#team" rel="nofollow">
  <img src="https://img.shields.io/badge/%F0%9F%A4%B7-Teamwork-blue" alt="Teamwork"/></a></p>

![](https://img.shields.io/badge/version-v1.0.0-red)


## Описание проекта YaMDb 🎬📚🎶

Проект YaMDb собирает отзывы пользователей на произведения. Сами произведения в YaMDb не хранятся, здесь нельзя посмотреть фильм или послушать музыку.

### Категории произведений
Произведения делятся на категории, такие как:
- **«Книги»**
- **«Фильмы»**
- **«Музыка»**

Например: В категории **«Книги»** могут быть произведения *«Винни-Пух и все-все-все»* и *«Марсианские хроники»*.
В категории **«Музыка»** — песня *«Давеча»* группы *«Жуки»* и *вторая сюита Баха*.
Список категорий может быть расширен (например, можно добавить категорию **«Изобразительное искусство»** или **«Ювелирка»**).

### Жанры
Произведению может быть присвоен жанр из списка предустановленных (например, **«Сказка»**, **«Рок»** или **«Артхаус»**).

Добавлять произведения, категории и жанры может только администратор.

### Отзывы и оценки
Благодарные или возмущённые пользователи оставляют к произведениям текстовые отзывы и ставят произведению оценку в диапазоне от `1` до `10` (целое число); из пользовательских оценок формируется усреднённая оценка произведения — ***`рейтинг`*** (целое число).

На одно произведение пользователь может оставить только один отзыв.

Пользователи могут оставлять комментарии к отзывам.

**Важно**: Добавлять отзывы, комментарии и ставить оценки могут только аутентифицированные пользователи.


## Как развернуть проект

1. Клонируйте репозиторий и перейдите в него в командной строке:
   ```bash
   git clone https://github.com/AnMezer/api-yamdb
   cd api-yamdb
   ```
   
2. Создайте и активируйте виртуальное окружение:
   ```bash
   python -m venv env
   source env/Scripts/activate
   python -m pip install --upgrade pip
   ```
   
3. Установите зависимости из файла *requirements.txt*:
   ```bash
   pip install -r requirements.txt
   ```
   
4. Перейдите в каталог проекта:
   ```bash
   cd api_yamdb
   ```
   
5. Выполните миграции базы данных:
   ```bash
   python manage.py migrate
   ```
   
6. Создайте суперпользователя:
   ```bash
   python manage.py createsuperuser
   ```
   
7. Запустите сервер разработки:
   ```bash
   python manage.py runserver
   ```

8. Для загрузки тестовых данных из csv файлов (`/static/data/`) воспользуйтесь командой.
Выполнение из корня проекта:
```bash
python api_yamdb\manage.py download api_yamdb\static\data
```
```bash
--reviews необязательный параметр - название приложения. По умолчанию reviews.
```
```bash
--clean необязательный параметр. если установлен, выполнится предварительная
очистка таблиц в БД.
```
```bash
--createsuperuser необязательный параметр. если установлен,
будет создан суперюзер с параметрами из константы SUPERUSER.
```
```bash
--splitter необязательный параметр. если установлен,
указывает разделитель в CSV файлах. По умолчанию запятая.
```bash
Слэши можно использовать любые, модуль os обработает их корректно.
```

После запуска проект станет доступным по адресу: http://127.0.0.1:8000

Документацию можно посмотреть по адресу: http://127.0.0.1:8000/redoc/


## [Полная документация к эндпоинтам](https://anmezer.github.io/api-yamdb/)



## Команда проекта

👨‍💻 Мезер Андрей (teamlead, dev-1). Контакты: [GitHub](https://github.com/AnMezer)

👨‍💻 Мамаков Алексей (dev-2). Контакты: [GitHub](https://github.com/KvazyModa00)

👩‍💻 Колесникова Татьяна (dev-3). Контакты: [GitHub](https://github.com/kolesnikova123/)
