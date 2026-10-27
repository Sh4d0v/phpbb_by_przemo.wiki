# Aktualizacja i migracja

Procedury poniżej pochodzą z materiałów archiwalnych. Aktualizatory modyfikują bazę danych i mogą uszkodzić forum przy niezgodnej wersji, przerwaniu operacji lub błędnym prefiksie.

## Kopia zapasowa

Przed każdą migracją wykonaj kopię całej bazy (struktura i dane) oraz wszystkich plików forum. Sprawdź, czy kopie da się odczytać. Najpierw przeprowadź procedurę na kopii w odizolowanym środowisku.

## Aktualizacja instalacji by Przemo do 1.13.0

W bieżącym repozytorium `scripts/update.php` i `scripts/update.sql` przygotowują bazę Przema 1.12.9 do wersji 1.13.0. Skrypt sprawdza typ instalacji i dla oryginalnego phpBB 2.0.x może dołączyć `scripts/update_orig.sql`. Nie zakładaj, że ta ścieżka bezpośrednio obejmuje każdą starszą wersję Przema; potwierdź źródłową wersję w konfiguracji forum i przeanalizuj instrukcje wyświetlone przez aktualizator.

1. Wykonaj kopię plików i całej bazy danych. Najpierw przeprowadź operację na kopii środowiska.
2. Sprawdź, czy baza ma prefiks zgodny z konfiguracją forum oraz czy aktualizacja dotyczy wersji 1.12.9.
3. Zaloguj się do forum jako administrator. Wgraj katalog `scripts/` z wydania 1.13.0 i uruchom `/scripts/update.php`. Aktualizator czyta i przetwarza pliki SQL; nie uruchamiaj `update.sql` ręcznie ani ponownie po częściowym błędzie bez wcześniejszego sprawdzenia stanu bazy.
4. Przeczytaj wynik dla każdej wykonanej i pominiętej instrukcji. Sprawdź je z kopią bazy i listą używanych modyfikacji.
5. Zgodnie z instrukcją dołączoną do aktualizatora, po zakończeniu aktualizacji bazy wgraj pliki wersji 1.13.0, zachowując dotychczasowy `config.php`.
6. Zablokuj lub usuń publiczny dostęp do `scripts/update.php`. Sprawdź logowanie, forum, prywatne wiadomości, publikowanie, style i Panel Administracyjny.

**Uwaga na dane opcjonalnych modyfikacji:** `scripts/update.sql` usuwa tabele galerii albumów (`album*`), chatboxa (`chatbox*`), Photo Album (`pa_*`) i portalu (`portal_config`), usuwa też pola urodzin użytkownika i jeden wpis modułu statystyk. Jeżeli instalacja przechowuje w nich potrzebne dane, nie wykonuj aktualizacji przed przygotowaniem eksportu i zaplanowaniem migracji tych danych. Aktualizator dopasowuje prefiks `phpbb_` do prefiksu instalacji.

Wersję 1.13.0 instaluj na kopii i sprawdź przed podmianą plików. Szczegóły poprawek i ograniczenia zgodności opisuje [Patch 1.13.0](Patch-1.13.0) oraz [Kompatybilność PHP i MySQL](Kompatybilnosc-PHP-i-MySQL).

## Migracja z oryginalnego phpBB 2.0.x

Archiwalna strona projektu opisuje migrację danych przez `/scripts/update.php`, a następnie wymianę plików. Zalecała przed operacją ustawić styl `subSilver` jako domyślny i dla użytkowników oraz dostosować style do wersji Przema. Wspomniane zapytanie `UPDATE phpbb_users SET user_style = 1;` wymaga zmiany `phpbb_` na rzeczywisty prefiks tabel.

Nie wykonuj tego zapytania bez sprawdzenia schematu, prefiksu i kopii bazy. Po migracji zweryfikuj style i konta, a następnie sprawdź wynik działania forum.

## Oryginalne źródła

- [Instrukcja instalacji, aktualizacji i migracji w Wayback Machine](https://web.archive.org/web/20260408150902/http://www.przemo.org/phpBB2/index.php?page=install)
- [`scripts/update.php`](https://github.com/Sh4d0v/phpbb_by_przemo/blob/main/scripts/update.php)
- [`docs/readme.html`](https://github.com/Sh4d0v/phpbb_by_przemo/blob/main/docs/readme.html)
