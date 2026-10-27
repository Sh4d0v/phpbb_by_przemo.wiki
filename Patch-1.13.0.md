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

Commit [`df6fe69`](https://github.com/Sh4d0v/phpbb_by_przemo/commit/df6fe69) uzupełnia zgodność z PHP 8 i poprawia błędy zgłoszone podczas uruchamiania forum:

- zabezpiecza wysyłkę e-mailowych powiadomień o prywatnej wiadomości przed błędem `count()` dla nieustawionych list CC/BCC; wiadomość mogła zostać zapisana, po czym żądanie kończyło się HTTP 500;
- inicjalizuje flagę powiadomienia GG i diagnostykę SQL w komunikatach;
- zabezpiecza brakujące indeksy w podglądach postów i brakujące wartości w profilu oraz formularzu publikowania;
- aktualizuje sumy kontrolne i rozmiary zmienionych plików w `check_data.php`.

## Sprawdzenia i ograniczenia

Wcześniej sprawdzono składnię 289 plików PHP na lokalnym PHP 8.2.28. Zmienione w powyższym commicie pliki ponownie przeszły `php -l` na PHP 8.2.28. Ręczne próby na zgłoszonym hostingu z PHP 8.4–8.5 ujawniły błędy, które były podstawą kolejnych poprawek; pełna funkcjonalność po wdrożeniu commita `df6fe69` nie została jeszcze potwierdzona. Migracji ani pełnego działania aplikacji nie sprawdzono na aktualnych wydaniach MySQL. Nie publikujemy więc gwarantowanej macierzy zgodności z najnowszym PHP/MySQL.

To wydanie nie zamyka wszystkich ryzyk bezpieczeństwa. Do dalszego audytu pozostają ręcznie składane zapytania SQL, kodowanie wyjścia HTML, pobieranie zdalnych avatarów (SSRF), sesje i cookies oraz formularze mutujące. Zobacz raport [`SECURITY_AND_COMPATIBILITY_AUDIT.md`](https://github.com/Sh4d0v/phpbb_by_przemo/blob/main/SECURITY_AND_COMPATIBILITY_AUDIT.md) oraz stronę [Kompatybilność PHP i MySQL](Kompatybilnosc-PHP-i-MySQL).
