# Struktura projektu

Najważniejsze katalogi tej kopii:

| Ścieżka | Rola według zawartości repozytorium |
| --- | --- |
| `admin/` | pliki Panelu Administracyjnego |
| `includes/` | wspólny kod aplikacji, biblioteki i modyfikacje |
| `language/` | pliki językowe |
| `templates/` | szablony i zasoby stylów |
| `images/` | grafiki forum oraz katalogi danych użytkowników |
| `files/` | miejsce na załączniki |
| `scripts/` | skrypty aktualizacji i narzędzia administracyjne |
| `stat_modules/` | moduły statystyk |
| `attach_mod/` | składniki modyfikacji załączników |
| `docs/` | oryginalne materiały, autorzy i licencja |

Punkty wejścia aplikacji znajdują się w katalogu głównym, m.in. `index.php`, `viewforum.php`, `viewtopic.php`, `posting.php`, `login.php` i `install.php`. `config.php` zawiera dane połączenia z bazą; w repozytorium tej kopii jest pusty plik startowy.

`scripts/update.php` uruchamia aktualizację bazy Przema 1.12.9 do 1.13.0 przez plik `scripts/update.sql`; w rozpoznanej instalacji oryginalnego phpBB 2.0.x może także dołączyć `scripts/update_orig.sql`. Przed migracją zweryfikuj wersję źródłową i dane w opcjonalnych tabelach, które aktualizator usuwa. Zobacz [Aktualizacja i migracja](Aktualizacja-i-migracja).
