# 🌐 Podstawy Technologii Webowych

Repozytorium zawiera projekty z laboratoriów kursu **Podstawy Technologii Webowych (PTW)**. Kolejne zadania pokazują pracę z HTML i CSS, interakcje w przeglądarce, API, aplikacje serwerowe oraz różne frameworki.

## 🏠 Strona główna i demo

Główny [index.html](./index.html) zawiera krótkie opisy laboratoriów, ikony użytych technologii i odnośniki do dostępnych demonstracji. Demo projektu jest opublikowane pod adresem:

**https://maciek104.github.io/**

Obecnie jako dostępne na GitHub Pages oznaczone są laboratoria A–D. Pozostałe projekty wymagają dodatkowego procesu budowania, serwera aplikacyjnego lub środowiska Cordova.

## 🧰 Technologie

<p align="center">
    <img src="https://skillicons.dev/icons?i=html,css,js,ts,php,symfony,vite,python" />
</p>

## 🧪 Laboratoria

### ✈️ LAB-A — strona podróżnicza

Pierwsze ćwiczenie z HTML i CSS. Strona przedstawia popularne miasta, zdjęcia oraz sekcje z tekstem. Dwa arkusze stylów pokazują alternatywne warianty wyglądu.

### ✅ LAB-B — lista zadań

Interaktywna lista To‑Do napisana w JavaScript. Umożliwia dodawanie, wyszukiwanie, edycję i usuwanie zadań oraz zmianę ich terminów. Dane są przechowywane w `localStorage`.

### 🧩 LAB-C — mapa i puzzle

Aplikacja wykorzystuje bibliotekę Leaflet do wyświetlania mapy. Wybrany widok jest rysowany na Canvas, dzielony na 16 puzzli i układany metodą przeciągnij i upuść. Dostępne jest również przejście do bieżącej lokalizacji użytkownika.

### 🌦️ LAB-D — pogoda

Aplikacja pobiera dane pogodowe dla wskazanego miasta z REST API. Wykorzystuje XMLHttpRequest do pobrania aktualnych warunków oraz Fetch API do pobrania prognozy pięciodniowej.

### 🎨 LAB-E — przełącznik stylów

Jednostronicowa aplikacja napisana w TypeScript i przygotowana z użyciem Vite. Pozwala przełączać trzy arkusze CSS bez przeładowywania strony; przyciski i przełącznik stylu są tworzone przez skrypt.

### 🔄 LAB-F — konwerter danych

Formularz PHP konwertuje dane pomiędzy formatami CSV, SSV, TSV, JSON i YAML. Obsługę formatów rozdzielono na enkodery, a wspólna klasa serializer koordynuje konwersję. Ostatnie dane i ustawienia formularza są zapamiętywane w ciasteczkach.

### ⚙️ LAB-G — własny framework PHP

Projekt prezentuje prosty framework zbudowany w architekturze MVC. Zawiera front controller, routing, kontrolery, szablony, autoloading oraz modele obsługujące operacje CRUD dla samochodów i wpisów. Dane są przechowywane w SQLite, a katalog `sql/` zawiera skrypty tworzące tabele.

### 🚗 LAB-H — aplikacja Symfony

Aplikacja do zarządzania samochodami wykorzystująca Symfony, Doctrine ORM, formularze, walidację i szablony Twig. Udostępnia listę rekordów, podgląd szczegółów oraz operacje dodawania, edycji i usuwania.

### 🧑‍💻 LAB-I — aplikacje Express

Laboratorium zawiera dwie aplikacje Node.js: serwer Express renderujący widok EJS z przekazanym imieniem i zarządzanie samochodami z użyciem Express, SQLite, EJS i LESS.

### 🐍 LAB-J — aplikacja Flask

Aplikacja Flask korzystająca z SQLite. Pozwala przeglądać listę samochodów i szczegóły rekordów, a także dodawać, edytować i usuwać dane. Widoki są renderowane z szablonów HTML.

### 🌤️ LAB-K — aplikacja pogodowa Cordova

Aplikacja pogodowa przygotowana w Apache Cordova. Pobiera aktualną pogodę i prognozę pięciodniową z REST API, korzystając z XMLHttpRequest oraz Fetch API. Konfiguracja projektu wymienia platformy Android, przeglądarkę i Electron. Laboratorium jest obecnie oznaczone na stronie głównej jako niedostępne.

## 👤 Autor

**Maciej Stępień**

- GitHub: [@Maciek104](https://github.com/Maciek104)