# Panel dopłat kurierskich Allegro – instrukcja uruchomienia

Panel działa **lokalnie na Twoim komputerze** (nic nie jest wysyłane na obcy serwer). Łączy się bezpośrednio z API Allegro,
pobiera dopłaty z historii rozliczeń i łączy je z plikiem CSV (opakowanie + gabaryt).

## Krok 1 – Python (jednorazowo)
1. Wejdź na https://www.python.org/downloads/ i zainstaluj Pythona 3.8 lub nowszego.
2. W instalatorze **zaznacz „Add python.exe to PATH”**. Niczego więcej doinstalowywać nie trzeba.

## Krok 2 – Rozpakuj i uruchom
1. Rozpakuj ten folder, np. na Pulpit.
2. Windows: dwuklik na `START_WINDOWS.bat`. Mac/Linux: `START_MAC_LINUX.sh`.
3. Otworzy się przeglądarka z panelem (adres http://127.0.0.1:8765). Okno z czarnym tłem musi zostać otwarte – zamknięcie go wyłącza panel.
4. **Chcesz tylko obejrzeć, jak to wygląda?** W wierszu poleceń uruchom `python panel.py --demo` – panel pokaże dane przykładowe, bez logowania do Allegro.

## Krok 3 – Zarejestruj aplikację w Allegro (jednorazowo)
1. Zaloguj się na https://apps.developer.allegro.pl/ kontem Allegro, na którym sprzedajesz.
2. Kliknij dodanie nowej aplikacji. Nazwa dowolna (np. „Panel dopłat”).
3. Jako typ wybierz aplikację **bez dostępu do przeglądarki / „device flow”** (nazwa opcji może się nieco różnić). Adres przekierowania nie jest potrzebny.
4. W sekcji **Uprawnienia aplikacji** zaznacz **`allegro:api:billing:read`** („Finanse i płatności”). Wystarczy to jedno. Zaznacz też „Znam i akceptuję regulamin REST API Allegro”.
5. Zapisz i skopiuj z szczegółów aplikacji **Client ID** oraz **Client Secret**.

## Krok 4 – Połączenie w panelu
1. Zakładka **Połączenie z Allegro** → wpisz Client ID i Client Secret → **Zapisz**.
2. Kliknij **Zaloguj przez Allegro**. Panel pokaże kod i link. Otwórz link, zaloguj się, wpisz kod (jeśli strona o niego prosi) i kliknij **Zezwól**.
3. Panel sam wykryje zalogowanie. Logowanie odnawia się automatycznie.
   Jeśli pojawi się błąd o uprawnieniach (403), zaloguj się ponownie; upewnij się, że przy rejestracji aplikacji zaznaczyłaś `allegro:api:billing:read` (sekcja „Finanse i płatności”).
   To samo uprawnienie jest domyślnie wpisane w polu „Uprawnienia” w ustawieniach zaawansowanych.

## Krok 5 – Wskaż, które typy opłat to dopłaty
1. Zakładka **Typy opłat** → **Pobierz listę typów z Allegro**.
2. Przy każdym typie wybierz: **Dopłata podstawowa**, **Dopłata dodatkowa** albo **Pomiń** (np. prowizja od sprzedaży).
   Zapisuje się automatycznie. Typy „sugerowane” to tylko podpowiedź po nazwie.
3. Jeśli w jednym typie są i podstawowe, i dodatkowe dopłaty – dodaj **regułę szczegółową** (np. tekst „gabaryt” → dodatkowa).
   Reguła szuka tekstu w nazwie typu i w szczegółach operacji.

## Krok 6 – Wczytaj plik CSV
Zakładka **Plik CSV** → wybierz plik z BaseLinkera → **Wczytaj plik**. Program zgaduje kolumny (klucz = numer zamówienia Allegro UUID,
nr zamówienia, gabaryt, opakowanie); popraw je, jeśli trzeba. Plik jest zapamiętany. Kolejne pliki możesz dokładać
(„Dodaj do już wczytanych”). Opakowania „Foliopak” i „foliopak” są scalane.

## Krok 7 – Pobierz dopłaty
Zakładka **Dopłaty** → ustaw daty → **Pobierz z Allegro**. Potem filtruj po rodzaju (podstawowe/dodatkowe), typie, gabarycie,
opakowaniu, dopasowaniu do CSV; grupuj podsumowanie według gabarytu/opakowania/typu/dnia; **Eksport do CSV** zapisuje przefiltrowaną listę (Excel).

## Gdzie są moje dane?
W podfolderze `dane` obok programu (`config.json` z Client Secret i tokenem – nie udostępniaj go nikomu). Usunięcie folderu `dane` kasuje wszystko.

## Uwagi
- Allegro zwraca numer zamówienia tylko przy części typów operacji. Dopłaty bez numeru zamówienia nie dopasują się do CSV –
  zobaczysz je jako „brak w CSV”.
- Przy dopłatach pokazywane są wszystkie szczegóły, które Allegro zwróci w polu `additionalInfo`.
