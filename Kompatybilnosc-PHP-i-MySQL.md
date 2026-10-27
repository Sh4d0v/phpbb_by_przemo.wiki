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

Ostatnie poprawki 1.13.0 uwzględniają błędy z prób na hostingu z PHP 8.4–8.5. Przykładowo, e-mailowe powiadomienie o prywatnej wiadomości mogło wywołać błąd typu po zapisaniu wiadomości; poprawkę publikuje commit [`df6fe69`](https://github.com/Sh4d0v/phpbb_by_przemo/commit/df6fe69). Pełna ponowna weryfikacja działania po wdrożeniu tej poprawki pozostaje do wykonania.

### Co zostało sprawdzone

- Wcześniejszy przegląd składni 289 plików PHP wykonano lokalnie na PHP 8.2.28.
- Pliki zmienione w commicie `df6fe69` przeszły lokalne sprawdzenie składni PHP 8.2.28.
- Próby na PHP 8.4–8.5 ujawniły problemy środowiska uruchomieniowego; dlatego nie ma podstaw, by deklarować pełną zgodność wszystkich funkcji na tych wersjach.
- Nie wykonano pełnej instalacji, migracji danych ani testów regresyjnych na MySQL 9.7.4 lub MySQL 26.10.0.

## Zalecenia wdrożeniowe

1. Traktuj PHP 8.5.12, PHP 8.4.27 i MySQL 9.7.4/26.10.0 jako bieżące wersje upstream, a nie zatwierdzoną macierz wsparcia tego archiwalnego forum.
2. Do sprawdzania bazy wybieraj serię LTS, np. MySQL 9.7, zamiast Innovation. Zgodność forum z LTS również wymaga testu na kopii instalacji.
3. Przed aktualizacją serwera lub migracją bazy wykonaj kopię plików i bazy. Przeprowadź test na kopii, włącz logowanie błędów PHP i sprawdź logi po instalacji, logowaniu, wysyłaniu PW, publikowaniu postów oraz operacjach w ACP.
4. Nie podawaj historycznych wymagań PHP 4 i MySQL 3.2 z oryginalnej dokumentacji jako wymagań współczesnego serwera ani gwarancji działania.
5. Pamiętaj, że zgodność techniczna nie jest równoznaczna z audytem bezpieczeństwa. Przed publicznym użyciem potrzebny jest odrębny audyt.
