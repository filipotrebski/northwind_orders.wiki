# Przygotowanie środowiska

Wymagania:
* Java 8
* Scala 2.12
* Docker

Stworzenie kontenera

`docker run --name some-mysql -e MYSQL_ROOT_PASSWORD=password -p 3306:3306 -d mysql:5.7`

Logownie do kontenera:

`docker exec -it some-mysql /bin/bash`

Stworzenie instancji bazy danych w kontenerze:

`create database northwind;`
