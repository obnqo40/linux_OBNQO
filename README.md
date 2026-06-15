# My Project
Linux + Git + Docker + PostgreSQL Lab

Linux

Навигация

pwd        # показать текущую папку
ls         # показать содержимое
ls -la     # показать все файлы
cd         # перейти в папку

Работа с файлами

mkdir test         # создать папку
touch file.txt     # создать файл
cp file.txt copy.txt
mv copy.txt new.txt
cat file.txt
nano file.txt

Права доступа

chmod +x script.sh
chmod 755 script.sh
chmod 644 file.txt

Права:

- r = read
- w = write
- x = execute

Пример:

-rwxr-xr-x

Процессы

ps aux
htop
kill PID

Пример:

sleep 300

Завершение:

kill PID

Сеть

ping google.com
curl -I https://github.com
hostname -I
ss -tulpn

---

Git

Проверка:

git --version

Настройка:

git config --global user.name "Dima"
git config --global user.email "your@email.com"

Проверка:

git config --list

SSH

Создание ключа:

ssh-keygen -t ed25519

Запуск агента:

eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

Показать ключ:

cat ~/.ssh/id_ed25519.pub

Проверка GitHub:

ssh -T git@github.com

Работа с репозиторием

git init
git add .
git commit -m "Initial commit"
git push
git status

---

Docker

Проверка:

docker --version
docker ps
docker images

Образы

docker pull ubuntu
docker pull nginx
docker images

Контейнеры

Запуск:

docker run -it ubuntu bash

Запуск Nginx:

docker run -d \
--name my-nginx \
-p 8080:80 \
nginx

Просмотр:

docker ps
docker ps -a

Логи:

docker logs my-nginx

Вход в контейнер:

docker exec -it my-nginx bash

Остановка:

docker stop my-nginx

Запуск:

docker start my-nginx

Удаление:

docker rm my-nginx

---

Dockerfile

Создание собственного образа.

Dockerfile:

FROM nginx

COPY index.html /usr/share/nginx/html/index.html

Сборка:

docker build -t obnqo-nginx .

Запуск:

docker run -d \
--name obnqo-site \
-p 8080:80 \
obnqo-nginx

---

Docker Volumes

Создание тома:

docker volume create my-volume

Просмотр:

docker volume ls

Информация:

docker volume inspect my-volume

Подключение тома:

docker run -it \
--name volume-test \
-v my-volume:/data \
ubuntu bash

Главная идея:

Контейнер можно удалить, а данные в volume сохраняются.

---

PostgreSQL в Docker

Запуск:

docker run -d \
  --name postgres-db \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_DB=testdb \
  -p 5432:5432 \
  -v pgdata:/var/lib/postgresql \
  postgres

Подключение:

docker exec -it postgres-db psql -U postgres

Базы данных

Показать базы:

\l

Подключиться:

\c testdb

Создать базу:

CREATE DATABASE testdb;

Таблицы

Создать таблицу:

CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL
);

Добавить запись:

INSERT INTO users (name)
VALUES ('Dima');

Просмотреть данные:

SELECT * FROM users;

Показать таблицы:

\dt

Выход:

\q

---

Что освоено

- Linux
- Git
- GitHub SSH
- Docker
- Dockerfile
- Docker Volumes
- PostgreSQL
- Базовые SQL-запросы

Следующие темы:

- Docker Networks
- Nginx
- Reverse Proxy
- Docker Compose
- VPS
- GitHub Actions
- CI/CD
