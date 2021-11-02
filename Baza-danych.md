Aktualnie nasza baza danych jest prowadzona za pomocą Firebase Cloud Firestore. Jest to beztabelowa baza danych, której dokumentacja znajdziesz [tutaj](https://firebase.google.com/docs/firestore).

## Zapytania do bazy danych
Wszystkie zapytania znajdują się w projekcie pod ścieżką `dziennik-malucha\src\action`. 

**Aktualnie w tej części projektu prowadzone są zmiany, żeby uporządkować wszystkie zapytania i podzielić je na odpowiednie pliki.**

Każdy nowy plik powinien specjalizować się w jednym rozwiązaniu .
> Np. Wszystkie zapytania odnośnie pobierania i aktualizowania jadłospisu znajdują się w jednym pliku o nazwie `fetchKindergardenMeals`, gdzie akcje dotyczące aktualności znajdują się w pliku `fetchKindergardenFeed`.

## Struktura bazy danych

### users
Kolekcja ta zawiera listę użytkowników.

Nazwą pojedynczego dokumentu jest id użytkownika.

Obiekt ten zawiera podstawowe informacje takie jak e-mail, imię oraz nazwisko podane podczas rejestracji.

Tablica `kindergardens` zawiera przedszkola , które składają się z nazwy oraz id przedszkola.

Pole `role` definiuje role użytkownika gdzie `ADMIN` posiada możliwość edycji strony głownej oraz dodawania użytkowników, a `USER` nie posiada dodatkowych funkcjonalności.


### kindergardens
Kolekcja ta zawiera listę przedszkoli.

Nazwą pojedynczego dokumentu jest id przedszkola.

Dokument ten składa się z pól:
* String `name`, który jest wyświetlaną nazwą przedszkola.

* Tablica `users`, która zawiera użytkowników danego przedszkola.

Zawiera ona:

`uid` - id danego użytkownika.

`groups` - lista przedszkoli do których użytkownik należy.

`power` - uprawnienia użytkownika w danym przedszkolu.

* Tablica `children`, która zawiera dzieci dodane przez użytkowników przedszkola.

#### Kolekcja `data`

* Dokument `feed` przechowujący wszystkie aktualności strony głównej przedszkola.

* Dokument `meals` zawierający listę posiłków dodanych przez administratora przedszkola.

Nazwa obiektów tego dokumentu jest dniem, w którym dany jadłospis obowiązuje.

#### Kolekcja `groups`

Zawiera ona dokumenty, który każdy jest osobną grupą.
Każdy z dokumentów posiada nazwę oraz listę użytkowników przypisanych do danej grupy.

**Obecnie grupy znajdują się w rozbudowie, więc dokumenty mogą być niekompletne**










