
## Как запустить наш проект?

сперва клонируем проект:
```
git clone https://github.com/AttractorSchool/ESDP-AP-7-team-1.git
```
после переходим в директорию проекта:
```
cd ESDP-AP-7-team-1  
```

Создаем виртуальное окружение и устанавливаем зависимости
```
python -m venv venv
. venv/bin/activate # Для Linux
. venv/Scripts/activate # Для Windows
```
```
pip install -r requirements.txt
```

После переходим в:
```
cd source && cd environment
```
Создаем файл ".env" на основе ".env_template"

Запустите эту команду для генерации SECRET_KEY
```
python -c 'from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())'
```
Добавьте в .env такие данные:
```
DB_USER = 'user_name' #Имя пользователя от БД
DB_PASSWORD = 'user_password' #Пароль пользователя от БД
DB_NAME = 'db_name' #Название БД
DEBUG = "True"
SECRET_KEY = '...' #Вместо ... сгенерированный ранее SECRET_KEY
CSRF_TRUSTED_ORIGINS = 'http://*.127.0.0.1'
```

Создайте базу данных и роль в postgres:
```
create database postgress;
create user postgress with password 'postgress';
grant all privileges on database postgress to postgress;
```
Запускаем проект:
```
python manage.py migrate
python createsuperuser # Создаем супер пользователя для входа в админ панель
python manage.py runserver 
```
