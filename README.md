# NIGHT18 AI – starter PWA 0.1

## Co już działa
- responsywny interfejs PWA po polsku
- przełączanie trybu obraz/film i parametry filmu
- zapisywanie promptów i historia w localStorage
- lokalna galeria zdjęć/filmów w IndexedDB
- eksport promptów i historii do JSON
- podstawowy service worker i manifest

## Czego jeszcze nie ma
Generator nie jest podłączony do żadnego dostawcy. Nie wpisuj kluczy API do `app.js` ani do plików dostępnych w przeglądarce. Docelowo potrzebny jest mały backend/proxy, który bezpiecznie przechowuje klucz dostawcy i obsługuje zadania generowania. Darmowe limity i obsługa treści dla dorosłych zależą od regulaminu danego dostawcy; nie zakładaj, że darmowy plan pozwala na takie treści.

## Uruchomienie testowe na komputerze
W katalogu projektu uruchom:
`python -m http.server 8000`
Następnie otwórz `http://localhost:8000`.

## Instalacja na Androidzie
PWA wymaga HTTPS (albo localhost do testów). Umieść zawartość katalogu na hostingu obsługującym HTTPS, otwórz adres w Chrome na telefonie, wybierz menu ⋮ → „Zainstaluj aplikację” lub „Dodaj do ekranu głównego”.

## Następny etap
Wybór hostingu i dostawcy AI, sprawdzenie darmowego limitu, regulaminu i dostępności API. Dopiero potem podłączymy backend i realne generowanie. Prywatność: galeria jest lokalna na urządzeniu, ale kopie zapasowe, udostępnianie i API mogą przenosić dane poza telefon.
