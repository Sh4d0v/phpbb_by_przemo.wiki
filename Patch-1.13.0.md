# Patch 1.13.0

Patch 1.13.0 to opublikowana aktualizacja archiwalnego kodu phpBB by Przemo. Zmiany obejmują kompatybilność ze współczesnym PHP, poprawki instalatora i mechanizmu haseł oraz migrację schematu bazy.

## Zakres zmian

- Zaktualizowano niezgodną z PHP 8 składnię indeksowania i dodano warstwę zgodności dla usuniętych funkcji starego PHP.
- Dawne konfiguracje `mysql` i `mysql4` korzystają ze sterownika MySQLi. Sterownik jest dostosowany do zmian wyjątków MySQLi w PHP 8.1+.
- Instalator otrzymał token CSRF, walidację podstawowych parametrów, bezpieczne generowanie `config.php`, restrykcyjne prawa pliku i hashowanie nowych haseł.
- Nowe hasła są zapisywane przez `password_hash()`. Stare hashe phpass i MD5 są weryfikowane przy logowaniu i migrowane do bieżącego formatu.
- Schemat rozszerza pola haseł do 255 znaków, a `scripts/update.php` aktualizuje istniejącą bazę z wersji 1.12.9 do 1.13.0.
- Dodano podstawowe zabezpieczenia Apache dla pliku konfiguracyjnego, źródeł SQL i katalogu uploadów.

## Instalacja i aktualizacja

Nową instalację wykonuje się przez `install.php`. Aktualizacja bazy z 1.12.9 używa `scripts/update.php`, a następnie należy wgrać pliki 1.13.0, zachowując `config.php`. Przed migracją wykonaj kopię plików i bazy oraz sprawdź ją na kopii środowiska.

## Uzupełniające poprawki 1.13.0 z 27 października 2026

Ta część poprawek uzupełnia zgodność z PHP 8 i naprawia błędy zgłoszone podczas uruchamiania forum:

- zabezpiecza wysyłkę e-mailowych powiadomień o prywatnej wiadomości przed błędem `count()` dla nieustawionych list CC/BCC; wiadomość mogła zostać zapisana, po czym żądanie kończyło się HTTP 500;
- inicjalizuje flagę powiadomienia GG i diagnostykę SQL w komunikatach;
- zabezpiecza brakujące indeksy w podglądach postów i brakujące wartości w profilu oraz formularzu publikowania;
- aktualizuje sumy kontrolne i rozmiary zmienionych plików w `check_data.php`.

## Uzupełniający audyt i poprawki — 27 października 2026

Wprowadzono również przegląd ACP i statyczny audyt bezpieczeństwa repozytorium:

- Utwardzono obsługę brakujących i niepoprawnych danych w wybranych narzędziach ACP, m.in. przebudowie indeksu wyszukiwarki, konfiguracji, mailach grupowych, emotikonach i statystykach.
- Usunięto `eval()` z podstawiania pól szablonów e-maili; odczyt wybranych danych serializowanych blokuje tworzenie obiektów PHP.
- Import stylów sprawdza ścieżki archiwum, odrzuca dowiązania symboliczne i ogranicza rozmiar oraz liczbę wpisów. Sprawdzane są także katalogi stylów dołączanych w konfiguracji ACP.
- Pobieranie obrazów profilu i feedu aktualizacji stylów ograniczono do publicznych adresów IPv4, HTTP/80, odpowiedzi 200, limitu rozmiaru i czasu. Pliki uploadu otrzymują losowe nazwy i ograniczone prawa.
- `check_files.php` i `dbloader/` otrzymały tokeny CSRF dla obsługiwanych zmian stanu; naprawiono również obsługę formularzy napraw w `check_files.php`.
- Odświeżono cały manifest `check_data.php` i sprawdzono jego 450 sum oraz rozmiarów.

### Kolejne poprawki Panelu Administracyjnego

- Naprawiono błąd krytyczny w zakładce ustawień profilu, który wynikał ze starego, niezacytowanego klucza językowego.
- Naprawiono podstrony konfiguracji załączników, kategorii, limitów i synchronizacji, usuwając próbę zwolnienia wyniku zapytania zwolnionego już wcześniej przez `common.php`.
- Uodporniono formularz pól profilu na brak tabeli oraz nieprzesłane pola formularza, tak aby strona nadal mogła się wyświetlić i pozwolić na utworzenie pierwszego pola.
- Usunięto nieaktualną zakładkę Uaktualnienia i plik przekierowujący do nieistniejącej strony autora.
- Naprawiono pustą stronę „Użytkownicy → Pola w profilu”: `get_tree_option()` przekazuje teraz pustą listę wykluczonych for jako tablicę do `in_array()`. Zabezpieczono też zamykanie niezainicjowanych uchwytów katalogu na stronie głównej Panelu Administracyjnego.
- Kontrola plików nie sprawdza już `install.php`, ponieważ plik należy usunąć po instalacji; jego brak nie jest zgłaszany jako uszkodzenie.

## Sprawdzenia i ograniczenia

Wszystkie 450 wpisów manifestu integralności zgadza się z plikami repozytorium. Właściciel projektu potwierdza, że demo 1.13.0 działa na PHP 8.5 i wszystkie funkcje działają bez błędów. W lokalnym audycie nie wykonywano integracyjnych testów MySQL ani migracji; wersji bazy używanej przez demo nie podano.

Audyt nie usuwa wszystkich ryzyk. W repozytorium pozostają ręcznie składane zapytania SQL, niejednolite kodowanie HTML, historyczny mechanizm sesji i cookies oraz formularze bez globalnego CSRF. `eval()` w kompilatorze szablonów/BBCode i warunkach modułów statystyk pozostaje zależny od lokalnych plików kodu i konfiguracji; nie instaluj niezaufanych stylów ani modułów. Zobacz raport [`SECURITY_AND_COMPATIBILITY_AUDIT.md`](https://github.com/Sh4d0v/phpbb_by_przemo/blob/main/SECURITY_AND_COMPATIBILITY_AUDIT.md) oraz stronę [Kompatybilność PHP i MySQL](Kompatybilnosc-PHP-i-MySQL).

Szczegółową listę zmian zawiera [historia wszystkich commitów](https://github.com/Sh4d0v/phpbb_by_przemo/commits/main/).

### Usunięcie nieaktywnego sprawdzacza aktualizacji

- Usunięto z Panelu Administracyjnego baner „Twoje forum jest aktualne”, przekierowanie sprawdzania oraz żądanie HTTP do `www.przemo.org` (w tym przesyłanie wersji, języka, adresu forum i liczby tematów).
- Usunięto z konfiguracji ACP opcję katalogu forów, która korzystała z tego samego nieaktywnego serwera.
- Nowe instalacje nie zapisują już `ri_time`, `ri_data` ani `public_category`; skrypt aktualizacji usuwa te pozostałości z istniejących baz.
- Kontrola plików otrzymała zaktualizowane sumy i rozmiary zmienionych plików.

### Usunięcie Gadu-Gadu

- Usunięto obsługę Gadu-Gadu z rejestracji, profili, widoków użytkowników i postów, powiadomień, shoutboxa oraz ustawień Panelu Administracyjnego.
- Usunięto pliki klienta i szablonu GG oraz stare ikony AIM; forum nie łączy się już z serwerem bramki ani nie pobiera obrazków statusu Gadu-Gadu.
- Nowe instalacje nie tworzą pól użytkowników ani ustawień konfiguracyjnych GG. Funkcja „Poleć znajomemu” nadal wysyła e-mail.
- Dla istniejących baz dołączono jednorazowy skrypt [`scripts/remove_gadu_gadu.sql`](https://github.com/Sh4d0v/phpbb_by_przemo/blob/main/scripts/remove_gadu_gadu.sql). Przed użyciem wykonaj kopię bazy, zastąp w nim `phpbb_` używanym prefiksem tabel i uruchom go tylko wtedy, gdy baza ma jeszcze wskazane kolumny GG.
