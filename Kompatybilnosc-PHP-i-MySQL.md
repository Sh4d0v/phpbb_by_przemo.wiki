# Kompatybilność PHP i MySQL

**Stan informacji o wydaniach upstream: 29 listopada 2026.** Numery wersji i terminy wsparcia zmieniają się wraz z nowymi wydaniami.

## Aktualne wydania upstream

### PHP

- Najnowsza stabilna gałąź PHP to **8.6** (wydanie **8.6.0** z 19 listopada 2026).
- Najnowsze wydanie z gałęzi wymaganej przez phpBB by Przemo 1.13.1 to **PHP 8.5.13** z 19 listopada 2026. To wydanie zawiera poprawki bezpieczeństwa.
- PHP 8.5 otrzymuje aktywne wsparcie do 31 grudnia 2027 r., a poprawki bezpieczeństwa do 31 grudnia 2029 r. PHP 8.6 otrzymuje aktywne wsparcie do 31 grudnia 2028 r., a poprawki bezpieczeństwa do 31 grudnia 2030 r.

Źródła: [wydania PHP](https://www.php.net/downloads.php), [cykl wsparcia PHP](https://www.php.net/supported-versions.php), [ogłoszenie PHP 8.5.13](https://www.php.net/releases/8_5_13.php).

### MySQL

MySQL publikuje serie LTS i Innovation. Najnowsze wymienione w oficjalnych notach poprawki bezpieczeństwa to **MySQL 9.7.4.1 LTS** i **MySQL 26.10.0.1 Innovation**, obie z 24 listopada 2026 r. Sama obecność wersji w notach nie przesądza o dostępności pakietu dla każdej platformy; przed instalacją sprawdź [stronę pobierania MySQL](https://dev.mysql.com/downloads/mysql/).

Źródła: [noty MySQL 9.7 LTS](https://dev.mysql.com/doc/relnotes/mysql/9.7/en/), [noty MySQL 26.10 Innovation](https://dev.mysql.com/doc/relnotes/mysql/26.10/en/), [model wydań LTS i Innovation](https://dev.mysql.com/doc/refman/9.7/en/mysql-releases.html).

## Stan phpBB by Przemo 1.13.1

- Wymagane jest **PHP 8.5.x** z rozszerzeniem **`mysqli`**. Instalator sprawdza obecność MySQLi i używa tego sterownika. Demo 1.13.1 działa według właściciela projektu na PHP 8.5.13.
- Wymagana jest baza MySQL lub kompatybilna MariaDB dostępna przez MySQLi. Konto bazy musi mieć uprawnienia do tworzenia i modyfikowania tabel.
- Instalator nie ustala minimalnej wersji MySQL/MariaDB. Nie deklarujemy zgodności 1.13.1 z każdą wersją serwera ani z PHP 8.6; przed wdrożeniem sprawdź konkretną konfigurację na kopii forum.
- Wersja bazy na zrzucie CheckFiles z demo to MySQL 8.4.11-11; nie należy na tej podstawie wyciągać wniosków o obsłudze każdej instalacji.

## Co zostało sprawdzone

- Właściciel projektu potwierdza działanie demo 1.13.1 na PHP 8.5.13.
- CheckFiles w wydaniu sprawdza sumy kontrolne i rozmiary 1007 plików aplikacji, języków, szablonów i wymaganych zasobów; pomija konfigurację, dokumentację, grafiki demonstracyjne, generowany cache oraz instalator usuwany po instalacji.
- W repozytorium znajduje się statyczny [audyt bezpieczeństwa i zgodności](https://github.com/Sh4d0v/phpbb_by_przemo/blob/1.13.1/SECURITY_AND_COMPATIBILITY_AUDIT.md). Opisuje on zakres lokalnego przeglądu i nierozwiązane ryzyka; nie jest pełnym audytem bezpieczeństwa.
- Nie wykonywano deklaracji zgodności z każdą wersją MySQL/MariaDB. Przed migracją lub aktualizacją serwera wykonaj kopię plików i bazy oraz test na kopii instalacji.

## Zalecenia wdrożeniowe

1. Używaj PHP 8.5.x z `mysqli`; nie zakładaj, że zgodność z PHP 8.6 została sprawdzona.
2. Wybierz wspieraną wersję bazy danych i zweryfikuj ją na kopii forum.
3. Przed aktualizacją wykonaj kopię plików i całej bazy. Sprawdź logi po instalacji, logowaniu, wysyłaniu prywatnych wiadomości, publikowaniu postów i operacjach w Panelu Administracyjnym.
4. Przeczytaj [audyt bezpieczeństwa](https://github.com/Sh4d0v/phpbb_by_przemo/blob/1.13.1/SECURITY_AND_COMPATIBILITY_AUDIT.md); zgodność składniowa i uruchomienie demo nie zastępują audytu wdrożenia.
