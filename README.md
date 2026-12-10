# YT-Pobieranie

Rozszerzenie Google Chrome dla Windows 10/11 x64. Pobieranie dozwolonych materiałów z YouTube: MP4, MP3, całe playlisty i YouTube Mix (aktualnie załadowane pozycje). Wybór folderu docelowego.

## Pobierz wersję 1.2.1

**[Pobierz instalator ZIP](https://github.com/rower4717/YT-Pobieranie/raw/refs/heads/main/YT-Pobieranie-1.2.1.zip)**

1. Rozpakuj ZIP i uruchom `Instaluj.cmd`. Przy pierwszej instalacji pobierane są lokalne komponenty yt-dlp, Deno, FFmpeg i FFprobe.
2. Otwórz `chrome://extensions/`, włącz tryb dewelopera i kliknij „Załaduj rozpakowane”.
3. Wskaż katalog `%LOCALAPPDATA%\YT-Pobieranie\extension` (instalator kopiuje ścieżkę).
4. Odśwież YouTube. Ikona pobierania znajduje się w odtwarzaczu i nagłówku playlisty.

Jeśli masz już starszą wersję z włączonym harmonogramem aktualizacji, pozostaw Chrome zamknięty do uruchomienia aktualizatora. Identyfikator rozszerzenia nie zmienia się. Nie trzeba instalować go ponownie.

## Pobieranie w tle

Po wybraniu folderu i zapisaniu zadania można zamknąć kartę YouTube lub Chrome. Lokalny harmonogram Windows uruchamia niezależny proces pobierania. Kolejka obsługiwana jest kolejno; w menu ikony rozszerzenia dostępny jest stan zadań. Komputer musi być włączony i użytkownik zalogowany. Wyłączenie komputera lub wylogowanie może przerwać bieżące pobieranie; niedokończone zadania pozostają w kolejce.

## Aktualizacje

Harmonogram sprawdza aktualizacje przy logowaniu i co 30 minut. Od wersji 1.2.1 pobiera paczki również przy otwartym Chrome, sprawdza SHA-256 i zachowuje je w pamięci podręcznej. Instalacja odbywa się po zamknięciu Chrome i zakończeniu bieżącego pobierania. W razie błędu próbuje przywrócić poprzednie pliki. Aktualizacja nie zamyka przeglądarki. Pierwsze przejście z 1.2.0 wymaga zamknięcia Chrome na czas pobrania i instalacji.

## Udostępnianie

Kliknij ikonę rozszerzenia na pasku Chrome i „Udostępnij dodatek”. Link prowadzi do tej strony. Konto GitHub nie jest potrzebne.

## Informacje

Kod źródłowy znajduje się w ZIP-ie. Pierwsza instalacja rozszerzenia wymaga ręcznego załadowania w Chrome. Wersja 1.2.1 jest wersją testową: sprawdzono składnię JavaScript, integralność ZIP oraz zachowanie identyfikatora i kodu interfejsu YouTube; wymagane są praktyczne testy kompilacji, harmonogramu i pobierania na Windows.

[Poprzednia wersja 1.2.0](https://github.com/rower4717/YT-Pobieranie/blob/main/YT-Pobieranie-1.2.0.zip)

Używaj tylko do materiałów, które masz prawo pobrać zgodnie z zasadami YouTube.
