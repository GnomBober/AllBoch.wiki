https://habr.com/ru/articles/578744/
читал с ссылки, выполняемая команда была такой:
"docker run --name test-postgres -p 5432:5432 -e POSTGRES_USER=admin -e POSTGRES_PASSWORD=admin -e POSTGRES_DB=public -d postgres:13.3"
потом запускал с докер десктоп

потом скачал пгадмин и добавил сервер как localhost:5432 admin/admin