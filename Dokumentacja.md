# Opis
Projekt jest aplikacją bazodanową napisaną przy pomocy **Java Spring Boot** z wykorzystaniem bazy danych **PostgreSQL**.

# Autorzy
* Mateusz Tondos
* Roman Hodzinets

# Technologie
* Java Spring Boot
* PostgreSQL
* Liquibase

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

# Baza danych
Struktura bazy danych powstała w oparciu o Northwind

![image](https://user-images.githubusercontent.com/16435458/149630401-16334d16-e142-43ce-b2c6-353bfa38bc0b.png)


# Prezentacja technologii - Liquibase

Baza danych inicjalizowana jest domyślnymi wartościami. Narzędzie Liquibase tworzy tabele oraz wypewnie ich korzystając ze skryptów znajdujących się [tutaj](https://github.com/Hodzinets/db-project-hodzinets-tondos/tree/main/app/src/main/resources/db/changelog/2022).

Aby kontrolować wersję bazy danych, liquibase tworzy dwie wewnętrzne tabele - `databasechangelog` oraz `databasechangeloglock`. Tabele te są źródłem informacji dla liquibase o tym, które migracje (pliki z sql z powyższego katalogu zostały wykonane).

![image](https://user-images.githubusercontent.com/25098043/149393678-08018e92-c8e4-4366-9c58-04f0b2aa28e2.png)


Tabela `databasechangeloglock` jest wykorzystywana do blokowania modyfikacji bazy danych w trakcie wykonywania inicjalizacji.

![image](https://user-images.githubusercontent.com/25098043/149393741-006ca2c9-75b6-464a-8e48-ab0f15e8c103.png)

Po inicjalizacji, widzimy że tabele wypełnione są danymi:

![image](https://user-images.githubusercontent.com/25098043/149850524-b708cf0b-a3b8-44ff-b7bc-9da328a5c7d5.png)

# Swagger
Zasoby udostępniane są za pomocą REST. Po uruchomieniu `./run.sh`, swagger ui nasłuchuje na porcie :8080
link-> [http://localhost:8080/swagger-ui/](http://localhost:8080/swagger-ui/)

![image](https://user-images.githubusercontent.com/16435458/149630369-fbe170e0-ae52-4489-a230-6fc17eb9d20e.png)

# Przykładowe operacje na bazie danych - Supplier
Po uruchomieniu dockera, należy udać się do http://localhost:8080/swagger-ui/#/. Załóżmy, że chcemy dodać nowego dostawcę: Supplier

Mamy do dyspozycji następujące operacje:

![image](https://user-images.githubusercontent.com/25098043/150633083-6ed9788c-f073-4fbf-88ce-059c3e791078.png)

### Create

Tworzymy suppliera korzystając z `POST /supplier` z następującym body:

```
{
  "address": "ul. Krakowska",
  "city": "Kraków",
  "companyName": "Polimex",
  "contactName": "Jan Kowalski",
  "contactTitle": "Pan",
  "country": "Polska",
  "fax": "1234512323",
  "homePage": "polimex.pl",
  "phone": "+48 501 123 435",
  "postalCode": "31-070",
  "region": "malopolskie"
}
```

Po uruchomieniu dostajemy odpowiedź z nowo stworzonym dostawcą oraz kodem HTTP 200.

### Read

Nasz nowo dodany dostawca pojawia się w kolekcji dostawców zwracanej przez `GET /suppliers`:

![image](https://user-images.githubusercontent.com/25098043/150633270-d9d1b0dc-734f-4242-8e90-f1af0d1df309.png)

Nasz nowo dodany dostawca otrzymał id = 31. Możemy za jego pomocą wysłać zapytanie o dane dostawcy o tym id korzystając z `GET ​/supplier​/{supplierId}`. Otrzymujemy kompletną strukturę reprezentującą dostawcę w bazie danych:

```
{
  "id": 31,
  "companyName": "Polimex",
  "contactName": "Jan Kowalski",
  "contactTitle": "Pan",
  "address": "ul. Krakowska",
  "city": "Kraków",
  "region": "malopolskie",
  "postalCode": "31-070",
  "country": "Polska",
  "phone": "+48 501 123 435",
  "fax": "1234512323",
  "homePage": "polimex.pl"
}
```

### Update

Chcąc zupdatować adres tego dostawcy, wykorzystamy endpoint `PUT ​/supplier​/{supplierId}`. Wysyłamy zapytanie z parametrem `supplierId=31` oraz BODY, w którym znajduje się nowy adres:
```
{
  "companyName": "Polimex",
  "contactName": "Jan Kowalski",
  "contactTitle": "Pan",
  "address": "ul. Warszawska 2/3",
  "city": "Kraków",
  "region": "malopolskie",
  "postalCode": "31-070",
  "country": "Polska",
  "phone": "+48 501 123 435",
  "fax": "1234512323",
  "homePage": "polimex.pl"
}
```

### Delete

Wreszcie, aby usunąć danego dostawcę możemy sykorzystać `DELETE ​/supplier​/{supplierId}` wraz z `supplierId=31`

# Dodanie Orderów, transakcyjność

Transakcyjność tworzenia orderów jest zapewniona przy pomocy adnotacji @Trasactional.
![image](https://user-images.githubusercontent.com/16435458/150633649-93b41c2a-bbb8-407c-9001-60a1ea015946.png)

Na początku tworzenia orderów sprawdzamy, czy istnieją encję Shipper, Customer oraz Employee powiązane z nowym zamówiniem.

![image](https://user-images.githubusercontent.com/16435458/150633689-1e7cb861-fd5d-4370-bb2f-8e0048a50e9e.png)

Dalej jest stworzony Order 

![image](https://user-images.githubusercontent.com/16435458/150633704-19916c95-1040-469c-8f39-21b0cdc6ab6a.png)

Zanim tworzymy OrderDetails. Podczas tego sprawdzamy, czy Produkt istnieje i czy jest dostepna liczba prodóktów w magazynie

![image](https://user-images.githubusercontent.com/16435458/150633753-9b6957ce-1bbb-4cf3-a4b6-f3180f4a5ef5.png)

W przypadku podanej zlej liczby produktów, występyje blęd, a tranzakcja zostaję skasowana.

![image](https://user-images.githubusercontent.com/16435458/150633807-943550f9-d138-4e16-82fa-bda54ccaf78b.png)

# Pomiary wydajności

Wszystki metody getAll w aplikacji są wykonane z poiarem czasowym wypisanym w logach:

![image](https://user-images.githubusercontent.com/16435458/150633855-20fadc6a-a721-499e-95c3-f3d888804bdd.png)

# Zrealizowane funkcjonalności

- Zostały zrealizowane mechanizmy implementujące operacje CRUD na wybranych tabelach:
> `Suppliers`
> `Categories`
- Operacje składania zamówień na produkty
-- za pomocą POST `/order` oraz BODY 
`{
  "customerId": "string",
  "employeeId": 0,
  "freight": true,
  "orderDetails": [
    {
      "discount": 0,
      "productId": 0,
      "quantity": 0
    }
  ],
  "requiredDate": "2022-01-15",
  "shipAddress": "string",
  "shipCity": "string",
  "shipCountry": "string",
  "shipName": "string",
  "shipPostalCode": "string",
  "shipRegion": "string",
  "shipperId": 0
}`
- pobieranie danych z tabel
> `Products`
> `Customers`
> `CustomerDemographic`
> `Employees`
> `Suppliers`
> `Categories`
> `Regions`
> `Shippers`
> `Territories`
- kontrola zasobów za pomocą `liquibase`
- transakcyjna realizacja operacji zakupu z wykorzystaniem `@Transactional`
- itp.
