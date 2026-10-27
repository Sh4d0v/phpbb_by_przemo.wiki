# Kompatybilność PHP i MySQL

**Stan informacji o wydaniach: 27 października 2026.** Numery wersji PHP i MySQL poniżej pochodzą z oficjalnych stron projektu. Zmieniają się wraz z kolejnymi wydaniami.

## Aktualne wydania upstream

### PHP

- Najnowsza stabilna gałąź: **PHP 8.5**, wydanie **8.5.12** z 21 października 2026.
- Gałąź **PHP 8.4** ma wydanie **8.4.27** z 21 października 2026.
- PHP 8.5 otrzymuje aktywne wsparcie do 31 grudnia 2027 r. i poprawki bezpieczeństwa do 31 grudnia 2029 r. PHP 8.4 otrzymuje aktywne wsparcie do 31 grudnia 2026 r. i poprawki bezpieczeństwa do 31 grudnia 2028 r.

Źródła: [wydania PHP](https://www.php.net/downloads.php), [cykl wsparcia PHP](https://www.php.net/supported-versions.php).

### MySQL

MySQL publikuje osobne serie LTS i Innovation:

- Najnowsze wydanie **LTS**: **MySQL 9.7.4** z 20 października 2026. LTS jest przeznaczony dla środowisk, które wymagają stabilnego zestawu funkcji i długiego okresu wsparcia.
- Najnowsze wydanie **Innovation**: **MySQL 26.10.0** z 20 października 2026. Seria Innovation szybciej wprowadza nowe funkcje i zmiany zachowania.

Źródła: [noty wydania MySQL 9.7 LTS](https://dev.mysql.com/doc/relnotes/mysql/9.7/en/), [noty wydania MySQL 26.10 Innovation](https://dev.mysql.com/doc/relnotes/mysql/26.10/en/), [model wydań LTS i Innovation](https://dev.mysql.com/doc/refman/9.7/en/mysql-releases.html).

## Stan projektu phpBB by Przemo 1.13.0

1.13.0 modernizuje część archiwalnego kodu phpBB2, w tym obsługę składni PHP 8, wycofanych funkcji PHP, sterownika `mysqli` i weryfikacji haseł. Konfiguracje dawnych sterowników `mysql` i `mysql4` są kierowane do `mysqli`. Nie oznacza to, że każda funkcja forum została przetestowana ze wszystkimi aktualnymi wydaniami PHP i MySQL.

### Wymagania bieżących plików 1.13.0

- **PHP 8.5.x** z rozszerzeniem **`mysqli`**. Instalator sprawdza to rozszerzenie i wybiera sterownik MySQLi. Właściciel potwierdza, że demo działa na PHP 8.5, a wszystkie funkcje działają bez błędów.
- **MySQL lub kompatybilny MariaDB**, dostępny z PHP przez MySQLi. Konto bazy musi móc utworzyć i zmodyfikować tabele.
- Instalator nie ustala minimalnego numeru wersji serwera MySQL/MariaDB. Zalecanym punktem odniesienia jest wspierana linia MySQL LTS — obecnie MySQL 9.7 LTS (9.7.4 na dzień 27 października 2026). Zgodność konkretnej wersji bazy trzeba potwierdzić na kopii instalacji; wersja bazy używana przez demo nie jest podana.


Poprawki 1.13.0 powstawały m.in. na podstawie błędów zgłoszonych przy uruchomieniu na PHP 8.4–8.5. Najnowszy commit [`db0c28a`](https://github.com/Sh4d0v/phpbb_by_przemo/commit/db0c28a) rozszerza przegląd ACP i zabezpieczeń, m.in. obsługę importu stylów, pobieranie zdalnych plików, CSRF wybranych narzędzi oraz odporność na błędne dane. Właściciel projektu potwierdza, że demo na hostingu z PHP 8.5 działa bez błędów. To potwierdza działanie tej instalacji; nie jest gwarancją zgodności z każdą konfiguracją PHP lub MySQL.

### Co zostało sprawdzone

- Właściciel projektu potwierdza, że demo 1.13.0 działa na PHP 8.5, a wszystkie funkcje działają bez błędów.
- Zweryfikowano wszystkie 450 wpisów sum kontrolnych i rozmiarów w `check_data.php` oraz wykonano statyczny przegląd bezpieczeństwa; wyniki i pozostałe ryzyka opisuje [`SECURITY_AND_COMPATIBILITY_AUDIT.md`](https://github.com/Sh4d0v/phpbb_by_przemo/blob/main/SECURITY_AND_COMPATIBILITY_AUDIT.md).
- W tym lokalnym przeglądzie nie wykonywano instalacji ani migracji MySQL. Wersji bazy używanej przez demo nie podano, dlatego nie deklarujemy zgodności z każdą wersją MySQL.

## Zalecenia wdrożeniowe

1. Aktualne wydania upstream to PHP 8.5.12, PHP 8.4.27 oraz MySQL 9.7.4/26.10.0. Wymaganiem plików 1.13.0 jest PHP 8.5.x z MySQLi.
2. Do sprawdzania bazy wybieraj serię LTS, np. MySQL 9.7, zamiast Innovation. Zgodność forum z LTS również wymaga testu na kopii instalacji.
3. Przed aktualizacją serwera lub migracją bazy wykonaj kopię plików i bazy. Przeprowadź test na kopii, włącz logowanie błędów PHP i sprawdź logi po instalacji, logowaniu, wysyłaniu PW, publikowaniu postów oraz operacjach w ACP.
4. Pamiętaj, że zgodność techniczna nie jest równoznaczna z audytem bezpieczeństwa. Przed publicznym użyciem potrzebny jest odrębny audyt.
