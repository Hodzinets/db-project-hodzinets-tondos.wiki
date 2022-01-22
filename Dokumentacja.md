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

# Przykładowe operacje na bazie danych - Order

Załóżmy, że chcemy dodać nowe zamówienie. Wykorzystać do tego możemy `POST /order` z następującym BODY:
```
{
    "customerId": "ALFKI",
    "employeeId": 1,
    "freight": true,
    "orderDetails": [
        {
            "discount": 30,
            "productId": 1,
            "quantity": 1
        }
    ],
    "requiredDate": "2022-01-15",
    "shipAddress": "ul. Krakowska 2/3",
    "shipCity": "Kraków",
    "shipCountry": "Polska",
    "shipName": "Jan Kowalski",
    "shipPostalCode": "31-550",
    "shipRegion": "małopolskie",
    "shipperId": 1
}
``` 

W odpowiedzi otrzymujemy kompletną strukturę nowego zamówienia:
```
{
  "id": 11080,
  "customer": {
    "id": "ALFKI",
    "companyName": "Alfreds Futterkiste",
    "contactName": "Maria Anders",
    "contactTitle": null,
    "address": "Obere Str. 57",
    "city": "Berlin",
    "region": "",
    "postalCode": "12209",
    "country": "Germany",
    "phone": "030-0074321",
    "fax": "030-0076545",
    "customerDemographics": []
  },
  "employee": {
    "id": 1,
    "lastName": "Davolio",
    "firstName": "Nancy",
    "title": "Sales Representative",
    "titleOfCourtesy": "Ms.",
    "birthDate": "1968-12-08",
    "hireDate": "1992-05-01",
    "address": "507 - 20th Ave. E.\\r\\nApt. 2A",
    "city": "Seattle",
    "region": "WA",
    "postalCode": "98122",
    "country": "United States",
    "homePhone": "(206) 555-9857",
    "extension": "5467",
    "photo": "",
    "notes": "Education includes a BA in psychology from Colorado State University.  She also completed \"The Art of the Cold Call.\"  Nancy is a member of Toastmasters International.",
    "reportsTo": 2,
    "photoPath": null,
    "territories": []
  },
  "orderDate": "2022-01-22",
  "requiredDate": "2022-01-15",
  "shippedDate": null,
  "shipper": {
    "id": 1,
    "companyName": "Speedy Express",
    "phone": "(503) 555-9831"
  },
  "freight": true,
  "shipName": "Jan Kowalski",
  "shipAddress": "ul. Krakowska 2/3",
  "shipCity": "Kraków",
  "shipRegion": "małopolskie",
  "shipPostalCode": "31-550",
  "shipCountry": "Polska",
  "orderDetails": [
    {
      "product": {
        "id": 1,
        "productName": "Chai",
        "supplier": {
          "id": 1,
          "companyName": "Exotic Liquids",
          "contactName": "Charlotte Cooper",
          "contactTitle": "Purchasing Manager",
          "address": "49 Gilbert St.",
          "city": "London",
          "region": null,
          "postalCode": "EC1 4SD",
          "country": "United Kingdom",
          "phone": "(171) 555-2222",
          "fax": null,
          "homePage": null
        },
        "category": {
          "id": 1,
          "categoryName": "Beverages",
          "description": "Soft drinks, coffees, teas, beers, and ales",
          "picture": null
        },
        "quantityPerUnit": "10 boxes x 20 bags",
        "unitPrice": 10,
        "unitsInStock": 38,
        "unitsOnOrder": 1,
        "reorderLevel": 10,
        "discontinued": false
      },
      "unitPrice": 10,
      "quantity": 1,
      "discount": 30
    }
  ]
}
```

### Walidacja

Chcąc zakupić więcej produktów, niż jest dostępnych w magazynie, wysyłamy przy identycznym zapytaniu jak powyżej dodatkowo `"quantity": 10000`. Otrzymujemy odpowiedź:
```
{
  "timestamp": "2022-01-22T09:52:39.875+00:00",
  "status": 400,
  "error": "Bad Request",
  "message": "There is no 10000 products 1 in stock",
  "path": "/order"
}
```

Podobnie dla nieistniejącego produktu `"productId": 9876`:

```
{
  "timestamp": "2022-01-22T09:54:41.645+00:00",
  "status": 404,
  "error": "Not Found",
  "message": "Product 9876 not found",
  "path": "/order"
}
```

Nieistniejący `"shipperId": 9876`:

```
{
  "timestamp": "2022-01-22T09:55:44.251+00:00",
  "status": 404,
  "error": "Not Found",
  "message": "Shipper not found",
  "path": "/order"
}
```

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
