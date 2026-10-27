# Instalacja

Poniższe kroki dotyczą instalatora `install.php` z bieżących plików 1.13.0. Demo projektu działa na PHP 8.5 bez błędów; szczegóły bazy danych i ograniczenia opisuje strona [Kompatybilność PHP i MySQL](Kompatybilnosc-PHP-i-MySQL).

## Przed instalacją

1. Przygotuj serwer z PHP 8.5.x i włączonym rozszerzeniem `mysqli`. Demo 1.13.0 działa na PHP 8.5.
2. Utwórz bazę MySQL lub kompatybilną MariaDB oraz użytkownika z prawami tworzenia i modyfikowania tabel. Ustal host, nazwę bazy, login i hasło.
3. Wykonaj kopię zapasową, jeśli instalujesz w środowisku zawierającym jakiekolwiek istniejące dane.

## Kroki

1. Wgraj zawartość pakietu do katalogu forum na serwerze.
2. Otwórz w przeglądarce `https://twoja-domena.example/forum/install.php`, zmieniając domenę i ścieżkę na właściwe.
3. Sprawdź podstawowe ustawienia: domenę bez `http://`, port serwera oraz ścieżkę forum (np. `/forum`).
4. Podaj host bazy, nazwę bazy, użytkownika, hasło i prefiks tabel. Prefiks pozwala rozdzielić tabele kilku instalacji we wspólnej bazie.
5. Podaj nazwę, hasło i e-mail konta administratora.
6. Uruchom instalację. Instalator tworzy strukturę i dane początkowe, konto administratora oraz plik `config.php`.
7. Jeżeli PHP nie może zapisać `config.php`, zachowaj wygenerowany plik z instalatora i wgraj go ręcznie do katalogu głównego forum.
8. Po zakończeniu usuń lub zablokuj publiczny dostęp do `install.php`. Sprawdź także uprawnienia katalogów potrzebnych do zapisu.

## Po instalacji

- Zaloguj się do Panelu Administracyjnego i sprawdź działanie forum.
- Oryginalna dokumentacja opisuje narzędzie „Kontrola Systemu” / CheckFiles, które sprawdza pliki, prawa zapisu i strukturę bazy.
- Katalogi danych wymienione w dokumentacji to m.in. `files/`, `images/avatars/`, `images/photos/`, `images/signatures/`, `images/smiles/`, `templates/` i `language/`.
- Zachowaj kopię `config.php` poza katalogiem publicznym. Zawiera poświadczenia bazy danych.
