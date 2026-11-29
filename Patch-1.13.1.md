# Wydanie 1.13.1

Wydanie 1.13.1 rozwija archiwalny silnik phpBB 2 / phpBB by Przemo. Gałąź [`1.13.1`](https://github.com/Sh4d0v/phpbb_by_przemo/tree/1.13.1) zawiera komplet plików tej wersji. Archiwum można pobrać ze strony [GitHub Releases](https://github.com/Sh4d0v/phpbb_by_przemo/releases/latest).

## Lista zmian

### Wygląd i obsługa

- Dodano responsywny styl subSilver oparty na Bootstrapie, przełączanie jasnego i ciemnego motywu oraz zapamiętywanie wyboru między stronami.
- Poprawiono widoki na telefonach: stronę główną, listę tematów, profile, autora przy poście, formularze, prywatne wiadomości, listę zgłoszeń i dodawanie ostrzeżeń.
- Wyłączono podpowiedzi overlib w mobilnym widoku tematów, gdzie nachodziły na zawartość i utrudniały obsługę.
- Ujednolicono nagłówki tabel i układ kolumn, poprawiono szerokość kolumny autora posta oraz avatar w profilu.
- Zastąpiono wskazane ikony kategorii, forów i moderacji ikonami SVG z zachowaniem rozmiarów; usunięto zastąpione grafiki GIF.
- Ustawiono logo phpBB by Przemo jako domyślne i dodano faviconę SVG.
- Przebudowano przyciski akcji w postach i wiadomościach prywatnych, w tym ignorowanie postu; dodano kopiowanie bezpośredniego adresu posta.
- Poprawiono zapamiętywanie decyzji dotyczącej informacji o cookies, aby okno nie migało przy przechodzeniu między stronami.

### Funkcje forum

- Dodano nowe BBCode: wyrównanie do lewej i prawej, justowanie, YouTube, spoiler oraz przekreślenie.
- Dodano wzmianki użytkowników przez `@`, podpowiedzi nazw i prywatne powiadomienie o wzmiance w temacie.
- Dodano ostrzeżenie przed przejściem na zewnętrzny adres URL.
- Dodano formularz kontaktowy wysyłający prywatną wiadomość do administratorów; formularz korzysta z zadania rachunkowego CAPTCHA.
- Rozbudowano masową korespondencję o filtr czasu ostatniego logowania oraz wypisywanie się z kolejnych wiadomości. Wypisane adresy są pomijane, a lista rezygnacji jest dostępna w Panelu Administracyjnym.
- Dodano generowanie mapy XML dla publicznie dostępnych forów i tematów oraz ustawienie publikowania mapy w Panelu Administracyjnym.
- Ograniczono nazwę użytkownika do 25 znaków.
- Ulepszono wyszukiwarkę; treść ukryta tagiem `[hide]` nie jest uwzględniana w wynikach.
- Poprawiono obsługę emoji w tytułach tematów i nazwach ostatnich postów.
- Ulepszono profile, listy użytkowników i grup, wyszukiwanie użytkowników oraz zarządzanie członkami.
- Dodano i poprawiono przyciski ostrzeżeń oraz uproszczono oznaczenie zamkniętego tematu.
- Domyślny czas wygaśnięcia postu wynosi 0 (bez wygaśnięcia); usunięto odnośniki i licznik dodawania tematów do ulubionych.

### Panel Administracyjny i statystyki

- Rozbudowano statystyki o wykresy, podsumowania administracyjne i wybór zakresu aktywności.
- Dodano kafelki danych na stronie głównej Panelu Administracyjnego.
- Dodano ustawienia informacji o cookies, tekst komunikatu i opcjonalny przycisk jego ponownego otwierania.
- Dodano ustawienia favicony i SSL, w tym wymuszanie HTTPS oraz bezpieczne ciasteczka.
- Dodano stronę mapy witryny, listę osób wypisanych z masowej korespondencji i ustawienia kryterium ostatniego logowania.
- Poprawiono formularze Panelu Administracyjnego, ustawienia załączników w prywatnych wiadomościach oraz wyświetlanie nazw forów w formularzach.
- Uzupełniono stronę główną Panelu o odnośniki do repozytorium i wydań oraz opis ustawień ShoutBoxa.

### Zgodność, języki i integralność plików

- Poprawiono zgodność kodu z PHP 8.5, obsługę formularzy, wartości brakujących i ostrzeżeń PHP.
- Dodane komunikaty interfejsu umieszczono w plikach językowych polskim i angielskim.
- Uproszczono rejestrację, usuwając przestarzałą obsługę COPPA.
- Zaktualizowano CheckFiles: sprawdza 1007 plików aplikacji, języków, szablonów i wymaganych zasobów; pomija konfigurację, dokumentację, grafiki demonstracyjne, generowany cache oraz instalator usuwany po instalacji.
- Dodano w CheckFiles odnośnik „Sprawdź jeszcze raz”.
- Zaktualizowano numery wydania w kodzie, instalatorze, aktualizatorze i dokumentacji.

## Wymagania i aktualizacja

Wydanie wymaga PHP 8.5.x z rozszerzeniem `mysqli` oraz serwera MySQL lub kompatybilnego MariaDB. Repozytorium nie deklaruje minimalnego numeru wersji serwera bazy ani zgodności z każdą konfiguracją.

Aktualizator w `scripts/update.php` przygotowuje bazę Przema 1.12.9 do wersji 1.13.1. Przed uruchomieniem wykonaj kopię plików i bazy, przeczytaj instrukcje aktualizatora i sprawdź zmiany bazy na kopii środowiska. Skrypt SQL usuwa tabele i kolumny niektórych dawnych dodatków, między innymi albumów, chatboxa, Photo Album i portalu; jeśli instalacja zawiera dane z tych dodatków, zaplanuj ich eksport przed migracją. Zachowaj `config.php` i po migracji zablokuj dostęp do `scripts/update.php`.

Szczegóły instalacji opisuje [strona Instalacja](Instalacja), a procedurę migracji [Aktualizacja i migracja](Aktualizacja-i-migracja). Wydanie nie jest deklaracją pełnego audytu bezpieczeństwa ani zgodności ze wszystkimi serwerami MySQL/MariaDB.
