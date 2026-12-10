# YT-Pobieranie

Rozszerzenie Google Chrome dla Windows 10/11 x64. Pobieranie dozwolonych materiałów z YouTube: MP4, MP3, całe playlisty i YouTube Mix (aktualnie załadowane pozycje). Wybór folderu docelowego.

## Pobierz wersję 1.2.0

**[Pobierz instalator ZIP](https://github.com/rower4717/YT-Pobieranie/raw/refs/heads/main/YT-Pobieranie-1.2.0.zip)**

1. Rozpakuj ZIP i uruchom `Instaluj.cmd`. Przy pierwszej instalacji pobierane są lokalne komponenty yt-dlp, Deno, FFmpeg i FFprobe.
2. Otwórz `chrome://extensions/`, włącz tryb dewelopera i kliknij „Załaduj rozpakowane”.
3. Wskaż katalog `%LOCALAPPDATA%\YT-Pobieranie\extension` (instalator kopiuje ścieżkę).
4. Odśwież YouTube. Ikona pobierania znajduje się w odtwarzaczu i nagłówku playlisty.

Jeśli masz już starszą wersję, zakończ pobieranie, uruchom instalator i odśwież istniejące rozszerzenie na stronie `chrome://extensions/`. Identyfikator pozostaje bez zmian.

## Aktualizacje

Instalator rejestruje zadanie w Harmonogramie zadań Windows. Sprawdza ono wersję przy logowaniu i co 30 minut. Aktualizuje pliki, gdy Chrome i procesy pobierania są zamknięte, sprawdza SHA-256 i zachowuje kopię poprzedniej wersji na czas instalacji. W przypadku błędu próbuje ją przywrócić. Aktualizacja nie zamyka przeglądarki. Jeśli rejestracja zadania się nie powiedzie, instalator wyświetli ostrzeżenie.

## Udostępnianie

Kliknij ikonę rozszerzenia na pasku Chrome i „Udostępnij dodatek”. Link prowadzi do tej strony. Konto GitHub nie jest potrzebne.

## Informacje

Kod źródłowy znajduje się w ZIP-ie. Pierwsza instalacja rozszerzenia wymaga ręcznego załadowania w Chrome. Wersja 1.2.0 wymaga praktycznych testów na Windows; sprawdzono składnię JavaScript, integralność ZIP i zachowanie dotychczasowego kodu pobierania. Używaj tylko do materiałów, które masz prawo pobrać zgodnie z zasadami YouTube.
