# phpBB modified by Przemo

Witaj w dokumentacji bieżącego wydania 1.13.0 polskiej modyfikacji phpBB 2 stworzonej przez Przema. Oryginalna wersja 1.12.9 jest zachowana na osobnej gałęzi repozytorium.

## Strony

- [Instalacja](Instalacja)
- [Patch 1.13.0](Patch-1.13.0)
- [Kompatybilność PHP i MySQL](Kompatybilnosc-PHP-i-MySQL)
- [Aktualizacja i migracja](Aktualizacja-i-migracja)
- [Konfiguracja i utrzymanie](Konfiguracja-i-utrzymanie)
- [Struktura projektu](Struktura-projektu)
- [Licencja i autorstwo](Licencja-i-autorzy)

## Wymagania bieżącej wersji 1.13.0

- PHP **8.5.x** z włączonym rozszerzeniem **`mysqli`**. Demo 1.13.0 działa na PHP 8.5 bez błędów.
- MySQL lub kompatybilny MariaDB dostępny przez MySQLi; konto bazy musi móc tworzyć i modyfikować tabele.
- Zalecana jest wspierana linia MySQL LTS. Instalator nie egzekwuje minimalnego numeru wersji bazy; wersję MySQL używaną przez demo należy ustalić osobno.

Dokładne informacje o aktualnych wydaniach i ograniczeniach zgodności znajdują się na stronie [Kompatybilność PHP i MySQL](Kompatybilnosc-PHP-i-MySQL). Przed publicznym wdrożeniem przeczytaj [audyt bezpieczeństwa](https://github.com/Sh4d0v/phpbb_by_przemo/blob/main/SECURITY_AND_COMPATIBILITY_AUDIT.md).

## Bieżące wersje i stan zgodności

Na dzień 27 października 2026 najnowszą stabilną gałęzią PHP jest 8.5 (wydanie 8.5.12), a najnowszym wydaniem PHP 8.4 jest 8.4.27. W MySQL aktualne wydanie Innovation to 26.10.0; najnowsze wydanie LTS to 9.7.4. Są to informacje o wydaniach upstream, a nie deklaracja zgodności phpBB by Przemo. Szczegóły i wynikające ograniczenia opisuje strona [Kompatybilność PHP i MySQL](Kompatybilnosc-PHP-i-MySQL).
