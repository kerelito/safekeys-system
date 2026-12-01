# SafeKeys — system zarządzania dostępem do skrytek

SafeKeys jest prototypem systemu do przechowywania i ewidencjonowania kluczy. Łączy sterownik ESP32, czytniki RFID, klawiaturę, czujniki drzwi, aplikację serwerową oraz panel operatora. Repozytorium zawiera kod źródłowy, testy i narzędzia do badań prototypu. Niniejszy plik stanowi dokumentację projektu.

## Zakres i stan projektu

System obsługuje trzy skrytki. Umożliwia otwieranie ich za pomocą jednorazowego kodu, uprawnionego znacznika RFID lub polecenia operatora. Identyfikuje przedmioty RFID, rejestruje ich wydanie i zwrot, przekazuje stan urządzenia do panelu oraz zapisuje zdarzenia w MongoDB.

Oprogramowanie zawiera moduł rejestracji badań funkcjonalnych i czasowych. Kompilacja firmware i testy programowe nie potwierdzają działania obwodu zamka ani parametrów rzeczywistej sieci. Wyniki badań fizycznych należy zebrać oddzielnie na podłączonym prototypie.

## Architektura

```text
Klawiatura, RFID, kontaktrony
             │
             ▼
ESP32 ── WSS/HTTPS ── Serwer Express ── MongoDB
  │                         │
  ├─ przekaźniki             └─ Socket.IO / REST ── Panel operatora
  └─ sygnalizacja LED
```

| Warstwa | Implementacja | Zadania |
| --- | --- | --- |
| Sterownik | ESP32, Arduino, PlatformIO | Odczyt wejść, sterowanie przekaźnikami i LED, komunikacja z serwerem |
| Serwer | Node.js, Express, Socket.IO, `ws`, Mongoose | Autoryzacja, logika skrytek i zwrotów, kolejka poleceń, zapis danych |
| Panel | HTML, CSS, JavaScript | Obsługa operatora, podgląd stanu, diagnostyka i eksport |
| Baza danych | MongoDB | Użytkownicy, przedmioty, kody, sesje zwrotu, zdarzenia i stan urządzenia |

Firmware używa połączenia WSS pod `/device/ws`. Po utracie tego połączenia korzysta z HTTPS (`/device/sync` i `/device/actions`). Panel komunikuje się z serwerem przez REST i Socket.IO.

## Struktura repozytorium

| Ścieżka | Zawartość |
| --- | --- |
| `hardware/safekeys/src/main.cpp` | Aktywne oprogramowanie ESP32 |
| `hardware/safekeys/platformio.ini` | Konfiguracja kompilacji PlatformIO |
| `hardware/safekeys/include/secrets.example.h` | Wzór lokalnej konfiguracji danych dostępowych |
| `software/server/` | Serwer, modele danych i usługi |
| `software/public/` | Panel operatora serwowany przez Express |
| `software/test/` | Testy automatyczne |
| `software/scripts/` | Narzędzia diagnostyczne i demonstracyjne |

## Wymagania

- Node.js `>=20.19.0 <21` i npm;
- MongoDB dostępne dla serwera;
- PlatformIO Core do kompilacji firmware;
- ESP32, cztery czytniki RC522, klawiatura z interfejsem I²C, trzy kontaktrony, trzy przekaźniki i pasek WS2812B do badań fizycznych.

## Uruchomienie serwera i panelu

1. Zainstaluj zależności:

   ```bash
   npm --prefix software ci
   ```

2. Utwórz lokalną konfigurację:

   ```bash
   cp software/.env.example software/.env
   ```

3. Ustaw co najmniej `MONGODB_URI`, `SESSION_SECRET`, `DEVICE_API_KEY` oraz dane pierwszego konta `ADMIN_1_*`. Wartości przykładowe trzeba zastąpić własnymi. Plik `.env` jest pomijany przez Git.

4. Uruchom serwer:

   ```bash
   npm start
   ```

Panel jest domyślnie dostępny pod `http://localhost:3000`. Serwer udostępnia bezpośrednio pliki z `software/public/`; osobny etap kompilacji panelu nie jest wymagany. Główny skrypt `npm run build` instaluje zależności katalogu `software` i nie tworzy pakietu aplikacji.

### Ważniejsze zmienne środowiskowe

| Zmienna | Znaczenie |
| --- | --- |
| `MONGODB_URI` | Adres bazy MongoDB |
| `SESSION_SECRET` | Klucz podpisujący sesje panelu |
| `DEVICE_API_KEY` | Wspólny klucz uwierzytelniający urządzenie |
| `ADMIN_1_USERNAME`, `ADMIN_1_PASSWORD` | Dane konta inicjalnego, używane przy pustej kolekcji kont |
| `PORT`, `HOST` | Port i adres nasłuchu serwera |
| `DEVICE_WS_PATH` | Ścieżka WebSocket urządzenia |
| `RETURN_SESSION_TIMEOUT_MS` | Domyślny czas sesji zwrotu |

Pozostałe ustawienia, w tym poczta i opcjonalna integracja z Discordem, są opisane w `software/.env.example`.

## Firmware ESP32

Utwórz lokalny plik konfiguracyjny i uzupełnij identyfikator sieci, hasło, klucz urządzenia, dane panelu serwisowego oraz certyfikat CA:

```bash
cp hardware/safekeys/include/secrets.example.h hardware/safekeys/include/secrets.h
```

Adres serwera, identyfikator urządzenia i ścieżka WSS są zdefiniowane w `hardware/safekeys/src/main.cpp` i wymagają dostosowania do środowiska uruchomieniowego. Plik `secrets.h` jest pomijany przez Git. Klucz urządzenia musi odpowiadać wartości `DEVICE_API_KEY` serwera.

Kompilacja:

```bash
cd hardware/safekeys
pio run -e esp32dev
```

Wgranie firmware i monitor portu szeregowego wymagają podłączonego urządzenia:

```bash
pio run -e esp32dev -t upload
pio device monitor -b 115200
```

Aktywny firmware przypisuje przekaźniki skrytek 1–3 do GPIO27, GPIO26 i GPIO25, a kontaktrony drzwi do GPIO33, GPIO19 i GPIO23. Pozostałe połączenia: I²C SDA/SCL na GPIO21/22; SPI RFID SCK/MISO/MOSI na GPIO18/16/17; reset RC522 na GPIO5; linie SS czytników skrytek na GPIO14/13/15 i czytnika administracyjnego na GPIO32; sygnał paska WS2812B na GPIO4. Przekaźniki są aktywne stanem niskim. GPIO5 i GPIO15 wymagają sprawdzenia poziomów podczas rozruchu ESP32.

Czas impulsu zamka ma w kodzie wartość `500 ms`. Dopuszczalność tej wartości dla zastosowanego zamka, obciążalność przekaźników oraz bilans zasilania wymagają potwierdzenia przed próbami fizycznymi. Kontaktrony są podłączone jako `INPUT_PULLUP` i wskazują stan zamknięty niskim poziomem.

## Funkcje systemu

- Kody czterocyfrowe mają określony czas ważności i są dezaktywowane po prawidłowym użyciu.
- Użytkownicy RFID otrzymują uprawnienia do wskazanych skrytek. Znaczniki administracyjne mają oddzielne reguły dostępu.
- Przedmiot RFID może być przypisany do skrytki. Zwrot wymaga aktywnej sesji, zgodnego identyfikatora przedmiotu i zamknięcia drzwi.
- Polecenia dla ESP32 są zapisywane w kolejce z potwierdzeniami. Wiadomości urządzenia są identyfikowane przez `messageId`, a raporty stanu skrytek zawierają numery wersji.
- Panel zawiera role `master`, `admin`, `operator` i `viewer`, dziennik zdarzeń, diagnostykę oraz eksport danych.
- Wysyłka wiadomości e-mail i integracja z Discordem są opcjonalne.

Po odczycie znacznika wydanego przedmiotu serwer tworzy sesję zwrotu i kolejkuje polecenie `RETURN_ITEM`. ESP32 otwiera przypisaną skrytkę pojedynczym impulsem. Zakończenie zwrotu wymaga wykrycia oczekiwanego UID w tej skrytce oraz zamknięcia drzwi. Stan sesji `IN_PROGRESS` oznacza trwającą operację, a `COMPLETED` jej potwierdzenie przez system. Samo zakolejkowanie polecenia nie dowodzi fizycznego otwarcia.

## Weryfikacja

Testy oprogramowania serwera:

```bash
npm --prefix software test
```

Test integracyjny uruchamia izolowaną bazę MongoDB, serwer i przeglądarkę oraz emuluje zdarzenia ESP32:

```bash
npm --prefix software run test:integration
```

Test integracyjny wymaga dostępnych zależności i przeglądarki Chrome. Jego wyniki nie zastępują badań z podłączonym sterownikiem.

### Badania na prototypie

Panel zawiera 16 scenariuszy funkcjonalnych (W01–W10 i Z01–Z06) oraz sześć serii czasowych: autoryzację RFID, autoryzację kodem, aktualizację panelu, rozpoczęcie i zakończenie zwrotu oraz synchronizację po odzyskaniu łączności. Dla każdej serii należy zebrać co najmniej 10 ważnych prób. Wyniki nieudane, przerwane i nieważne pozostają w danych surowych.

Przed sesją fizyczną należy potwierdzić parametry zamka i zasilania, skonfigurować urządzenie oraz sprawdzić łączność. Wynik fizyczny trzeba potwierdzić obserwacją urządzenia; potwierdzenie komunikatu lub status programu nie jest równoważne otwarciu zamka. Moduł eksportuje `raw.csv`, `statistics.csv`, `report.md` i `chart.svg`. Dane symulowane i automatyczne mają odrębne oznaczenia i nie powinny być przedstawiane jako pomiary prototypu.

## Ograniczenia

- Wyniki działania przekaźników, czujników i zamków wymagają weryfikacji na fizycznym stanowisku.
- Konfiguracja adresu serwera w firmware jest zapisana w kodzie źródłowym.
- Serwer wykorzystuje domyślny magazyn sesji `express-session`; wdrożenie wielu instancji wymaga trwałego magazynu sesji.
- Wysyłanie znaczników badawczych z ESP32 nie ma trwałego bufora. Brakującego zdarzenia nie należy traktować jako rzeczywistego pomiaru.
- Repozytorium nie zawiera kompletnej dokumentacji CAD, PCB ani obudowy.

Kod w `software/package.json` ma deklarację licencji ISC, natomiast repozytorium nie zawiera pliku `LICENSE`. Warunki publicznej dystrybucji wymagają osobnego ustalenia.
