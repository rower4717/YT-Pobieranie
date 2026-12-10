# YT-Pobieranie

Rozszerzenie Google Chrome dla Windows 10/11 x64. Pobieranie dozwolonych materiałów z YouTube: MP4, MP3, całe playlisty i YouTube Mix (aktualnie załadowane pozycje). Wybór folderu docelowego.

## Pobierz wersję 1.2.2

**[Pobierz instalator ZIP](https://github.com/rower4717/YT-Pobieranie/raw/refs/heads/main/YT-Pobieranie-1.2.2.zip)**

1. Rozpakuj ZIP i uruchom `Instaluj.cmd`. Przy pierwszej instalacji pobierane są lokalne komponenty yt-dlp, Deno, FFmpeg i FFprobe.
2. Otwórz `chrome://extensions/`, włącz tryb dewelopera i kliknij „Załaduj rozpakowane”.
3. Wskaż katalog `%LOCALAPPDATA%\YT-Pobieranie\extension` (instalator kopiuje ścieżkę).
4. Odśwież YouTube. Ikona pobierania znajduje się w odtwarzaczu i nagłówku playlisty.

## Przejście z 1.2.0 lub 1.2.1 bez zamykania Chrome

Po zakończeniu bieżącego pobierania uruchom w PowerShell:

```powershell
$p = Join-Path $env:LOCALAPPDATA 'YT-Pobieranie\Aktualizuj.ps1'
$s = Get-Content -LiteralPath $p -Raw
$old = 'Get-Process -Name chrome,YTDownloadHost,yt-dlp,ffmpeg'
if ($s.Contains($old)) {
    Copy-Item -LiteralPath $p -Destination ($p+'.przed-1.2.2.bak') -Force
    $s.Replace($old,'Get-Process -Name YTDownloadHost,yt-dlp,ffmpeg') | Set-Content -LiteralPath $p -Encoding UTF8
}
Get-ScheduledTask -TaskName 'YT-Pobieranie-Aktualizacja-*' | Start-ScheduledTask
```

Harmonogram sam pobierze i zainstaluje aktualizację. Gdy wersja na dysku będzie 1.2.2, na stronie `chrome://extensions/` kliknij ikonę odświeżenia na kafelku dodatku. Odśwież również dotychczas otwarte karty YouTube. Nie zamykaj całego Chrome.

## Pobieranie w tle

Po wybraniu folderu i zapisaniu zadania można zamknąć kartę YouTube lub Chrome. Lokalny harmonogram Windows uruchamia niezależny proces pobierania. Kolejka obsługiwana jest kolejno; w menu ikony rozszerzenia dostępny jest stan zadań. Komputer musi być włączony i użytkownik zalogowany. Wyłączenie komputera lub wylogowanie może przerwać bieżące pobieranie; niedokończone zadania pozostają w kolejce.

## Aktualizacje

Harmonogram sprawdza aktualizacje przy logowaniu i co 30 minut, pobiera paczki w tle, sprawdza SHA-256 i zachowuje je w pamięci podręcznej. Instalacja nie wymaga zamknięcia Chrome, lecz czeka na zakończenie aktywnego pobierania. Dodatek sprawdza lokalną wersję co minutę i przeładowuje się, gdy wykryje nowszą zainstalowaną wersję. W razie błędu instalator próbuje przywrócić poprzednie pliki. Log: `%LOCALAPPDATA%\YT-Pobieranie\aktualizacje.log`.

## Udostępnianie

Kliknij ikonę rozszerzenia na pasku Chrome i „Udostępnij dodatek”. Link prowadzi do tej strony. Konto GitHub nie jest potrzebne.

## Informacje

Kod źródłowy znajduje się w ZIP-ie. Pierwsza instalacja rozszerzenia wymaga ręcznego załadowania w Chrome. Wersja 1.2.2 jest wersją testową: sprawdzono składnię JavaScript, symulowane przeładowanie rozszerzenia i integralność ZIP; wymagane są praktyczne testy kompilacji, harmonogramu i aktualizacji na Windows.

[Wersja 1.2.1](https://github.com/rower4717/YT-Pobieranie/blob/main/YT-Pobieranie-1.2.1.zip) · [Wersja 1.2.0](https://github.com/rower4717/YT-Pobieranie/blob/main/YT-Pobieranie-1.2.0.zip)

Używaj tylko do materiałów, które masz prawo pobrać zgodnie z zasadami YouTube.
