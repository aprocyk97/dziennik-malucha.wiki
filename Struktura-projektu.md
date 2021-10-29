# Struktura projektu

## public

## src
### action
Folder zawierający funkcje wysyłające zapytania do bazy danych Firebase.
### components
> #### AppPage
> Strona główna Dziennika Malucha.
> #### FrontPage
> Folder zawierający podstrony Logowania, Rejestracji, Przypomnienia hasła i Profil. Do merge'owania z AppPage.
> #### KindergardenPage
> Strona każdego przedszkola.

### context
Tutaj są funkcje odpowiedzialne za przechowywanie danych w trakcie trwania sesji. Posługujemy się hookiem useContext.

### entities
Folder z interfejsami używanymi w całym projekcie.
### media
Folder zawierający grafiki używane w projekcie.
### styledHelpers
Folder zawierający style używane na obszarze całego projektu.

> #### Colors
> Tutaj umieszczamy kolory, których używamy ogólnie w projekcie. Kolory zapisujemy używając _HEX_.
> #### Fonts
> Rozmiary fontów.
> #### Components
> Style komponentów, które mają wyglądać tak samo na obszarze całego projektu.



