# YT-Pobieranie

Rozszerzenie Google Chrome dla Windows 10/11 x64. Pobieranie dozwolonych materiałów z YouTube: MP4, MP3, całe playlisty i YouTube Mix (aktualnie załadowane pozycje). Wybór folderu docelowego.

## Pobierz wersję 1.2.10

**[Pobierz instalator ZIP](https://github.com/rower4717/YT-Pobieranie/raw/refs/heads/main/YT-Pobieranie-1.2.10.zip)**

1. Rozpakuj ZIP i uruchom `Instaluj.cmd`. Przy pierwszej instalacji pobierane są lokalne komponenty yt-dlp, Deno, FFmpeg i FFprobe.
2. Otwórz `chrome://extensions/`, włącz tryb dewelopera i kliknij „Załaduj rozpakowane”.
3. Instalator próbuje wpisać `%LOCALAPPDATA%\YT-Pobieranie\extension` w oknie wyboru katalogu Chrome. Zatwierdź folder samodzielnie. Jeśli automatyczne wpisywanie nie zadziała, użyj skopiowanej ścieżki (Ctrl+V). Nie wybieraj katalogu z rozpakowanego ZIP-a ani z Pobranych.
4. Odśwież YouTube. Ikona w odtwarzaczu służy wyłącznie do pobrania bieżącego materiału (MP4/MP3), a ikona w nagłówku playlisty wyłącznie do pobrania całej listy (MP4/MP3).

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

Harmonogram sam pobierze i zainstaluje aktualizację. Gdy wersja na dysku będzie 1.2.5, na stronie `chrome://extensions/` kliknij ikonę odświeżenia na kafelku dodatku, jeżeli jest załadowany ze stałego katalogu. Jeśli źródłem jest folder Pobrane, załaduj go ponownie z `%LOCALAPPDATA%\YT-Pobieranie\extension`. Odśwież również dotychczas otwarte karty YouTube. Nie zamykaj całego Chrome.

## Pobieranie w tle

Po wybraniu folderu i zapisaniu zadania można zamknąć kartę YouTube lub Chrome. Lokalny harmonogram Windows uruchamia niezależny proces pobierania. Kolejka obsługiwana jest kolejno; w menu ikony rozszerzenia dostępny jest stan zadań. Komputer musi być włączony i użytkownik zalogowany. Wyłączenie komputera lub wylogowanie może przerwać bieżące pobieranie; niedokończone zadania pozostają w kolejce.

## Aktualizacje

W menu dodatku (czerwona ikona na pasku Chrome) kliknij **Sprawdź aktualizacje**. Uruchomisz istniejące zadanie harmonogramu Windows bez czekania na kolejny cykl. Menu pokazuje ostatni stan aktualizatora: sprawdzanie, pobieranie, instalowanie, oczekiwanie na zakończenie pracy programu, aktualna wersja albo błąd. Chrome nie jest zamykany. Aktualizacje automatyczne pozostają włączone.

Harmonogram sprawdza aktualizacje przy logowaniu i co 30 minut, pobiera paczki w tle, sprawdza SHA-256 i zachowuje je w pamięci podręcznej. Instalacja nie wymaga zamknięcia Chrome, lecz czeka na zakończenie aktywnego pobierania. Dodatek sprawdza lokalną wersję co minutę i przeładowuje się, gdy wykryje nowszą zainstalowaną wersję. W razie błędu instalator próbuje przywrócić poprzednie pliki. Log: `%LOCALAPPDATA%\YT-Pobieranie\aktualizacje.log`.

## Udostępnianie

Kliknij ikonę rozszerzenia na pasku Chrome i „Udostępnij dodatek”. Link prowadzi do tej strony. Konto GitHub nie jest potrzebne.

## Informacje

Wersja 1.2.10 naprawia błąd składni Instaluj.ps1 wprowadzony w 1.2.6: fragment końca skryptu został wstawiony do wyrażenia regularnego okna wyboru folderu. Usunięto powielenie i przywrócono poprawne wyrażenie. Błąd uniemożliwiał instalowanie wersji 1.2.6–1.2.9. Pozostałe pliki poza manifestem i instrukcją zachowano bez zmian. Test na Windows pozostaje do wykonania.

Wersja 1.2.9 dodaje przycisk sprawdzania aktualizacji i odczyt stanu istniejącego aktualizatora. Nie zmieniono kodu pobierania materiałów ani uprawnień Chrome. Sprawdzono integralność archiwum; test kompilacji i działania harmonogramu na Windows pozostaje do wykonania.

Wersja 1.2.8 usuwa identyfikator YouTube z nazw nowych MP3 i MP4. Pliki o identycznych nazwach nie są nadpisywane. Licznik playlisty i Mix pokazuje liczbę potwierdzonych pozycji po przetworzeniu pliku (także w kolejce). Zachowano instalator z 1.2.6. Sprawdzono CRC plików archiwum, test kompilacji i pobierania na Windows pozostaje do wykonania.

Wersja 1.2.6 dodaje próbę automatycznego wpisania ścieżki w aktywnym oknie wyboru katalogu rozszerzenia Chrome (PL/EN). Nie zatwierdza instalacji, nie zmienia ustawień Chrome. W razie niezgodności okna pozostaje Ctrl+V. Mechanizm działa jedynie przy ręcznym uruchomieniu instalatora. Test na rzeczywistym Windows jest jeszcze wymagany. Pozostałe pliki poza instalatorem, manifestem i instrukcją nie zostały zmienione.

Wersja 1.2.5 zmienia uruchamianie obu zadań harmonogramu na Windows Script Host (`wscript.exe`), który uruchamia PowerShell bez widocznego okna i czeka na zakończenie zadania. Migracja obejmuje również istniejące instalacje. Wymaga dostępnego Windows Script Host i VBScript. Sprawdzono integralność archiwum oraz niezmienność pozostałych plików. Test działania na Windows pozostaje do wykonania.

Kod źródłowy znajduje się w ZIP-ie. Pierwsza instalacja rozszerzenia wymaga ręcznego załadowania w Chrome. Wersja 1.2.4 rozdziela menu pojedynczego materiału i całej playlisty. Sprawdzono składnię JavaScript, zakres obu menu, przekazywanie zakresu pobierania i integralność ZIP. Instalator, aktualizator, host i pozostałe pliki poza manifestem, content.js oraz instrukcją nie zostały zmienione. Test na rzeczywistym YouTube pozostaje do wykonania.

[Wersja 1.2.9](https://github.com/rower4717/YT-Pobieranie/blob/main/YT-Pobieranie-1.2.9.zip) · [Wersja 1.2.8](https://github.com/rower4717/YT-Pobieranie/blob/main/YT-Pobieranie-1.2.8.zip) · [Wersja 1.2.6](https://github.com/rower4717/YT-Pobieranie/blob/main/YT-Pobieranie-1.2.6.zip) · [Wersja 1.2.5](https://github.com/rower4717/YT-Pobieranie/blob/main/YT-Pobieranie-1.2.5.zip) · [Wersja 1.2.4](https://github.com/rower4717/YT-Pobieranie/blob/main/YT-Pobieranie-1.2.4.zip) · [Wersja 1.2.3](https://github.com/rower4717/YT-Pobieranie/blob/main/YT-Pobieranie-1.2.3.zip) · [Wersja 1.2.2](https://github.com/rower4717/YT-Pobieranie/blob/main/YT-Pobieranie-1.2.2.zip) · [Wersja 1.2.1](https://github.com/rower4717/YT-Pobieranie/blob/main/YT-Pobieranie-1.2.1.zip) · [Wersja 1.2.0](https://github.com/rower4717/YT-Pobieranie/blob/main/YT-Pobieranie-1.2.0.zip)

Używaj tylko do materiałów, które masz prawo pobrać zgodnie z zasadami YouTube.
