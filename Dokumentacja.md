# Opis
Projekt jest aplikacją bazodanową napisaną przy pomocy **Java Spring Boot** z wykorzystaniem bazy danych **PostgreSQL**.

# Środowisko
Dla działania aplikacja potrzebuje zainstalowanego Maven oraz Docker na komputerze.

# Startup
Żeby odpalić aplikacje wystarczy wywołać skrypt `run.sh` który znajduje się w katalogu `/app` repozytorium. 

Wynikiem działania skryptu są stworzone dwa kontenery:
- db-app-postgres (instancja bazy dabnych, działa na porcie 5432)
- db-app (api, działa na porcie 8080)

Dane dostępowe do bazy danych
`db-app-user:db-app-password`

![](https://user-images.githubusercontent.com/16435458/149370873-30aa3c3c-0f74-4836-8075-1370cff9b2ca.png)

# Swagger

# Liquibase i inicjalizacja

