[Sonora](README.pl.md) · [English](TESTING.md) · [Wersja stabilna 1.6.1](https://github.com/donrafau/Sonora/releases/tag/v1.6.1)

# Jak przetestować Sonorę 1.7.0 na Macu

**Kompilacja 14 · macOS 26 lub nowszy · Apple silicon · polski i angielski**

Masz słuchawki **1000X THE COLLEXION (WH-1000XX)**, **WH-1000XM5** albo **WH-1000XM4**? Na początek wystarczy minuta. Sprawdź, czy Sonora rozpoznała model i odczytała poziom baterii. Możesz zgłosić wynik bez zmiany ustawień. Jeśli na co dzień korzystasz z WH-1000XM6, [wersją stabilną pozostaje 1.6.1](INSTALACJA.md).

[**Pobierz testowy DMG**](https://github.com/donrafau/Sonora/releases/download/v1.7.0/Sonora-1.7.0-arm64.dmg) · [Opis wydania](https://github.com/donrafau/Sonora/releases/tag/v1.7.0) · [Zgłoś wynik](https://github.com/donrafau/Sonora/issues/new?template=test-1-7.md)

![Symulacja WH-1000XX w Sonorze z pięcioma trybami słuchania i DSEE Ultimate](media/preview-1.7-pl.png)

*Polski interfejs z symulowanymi odczytami. W publicznej wersji Sonory używamy własnych ilustracji. Kolory i kształty są poglądowe. Oznaczenie modelu sprawdzisz w zakładce Urządzenie.*

## Jakich opcji się spodziewać

Sonora szuka połączonej pary, sprawdza usługę sterowania Sony i porównuje dane identyfikacyjne z listą obsługiwanych poleceń. Dostępność opcji zależy od oprogramowania słuchawek, rodzaju połączenia i aktywnego trybu słuchania. Brak przycisku może oznaczać, że słuchawki jeszcze nie potwierdziły obsługi. Wyszarzona opcja jest chwilowo niedostępna.

| Profil | Co sprawdzić |
| --- | --- |
| [1000X THE COLLEXION · WH-1000XX](https://helpguide.sony.net/mdr/2998/v1/pl/) | **Eksperymentalny.** Tryby Standard, Muzyka, Cinema, Gra i Muzyka w tle, DSEE Ultimate, automatyczny Ambient, skupienie na głosie i dziesięć pasm korektora. Ochrona akumulatora pojawi się po potwierdzeniu przez słuchawki. |
| [WH-1000XM5](https://helpguide.sony.net/mdr/wh1000xm5/v1/pl/) | **Eksperymentalny.** Ręczny Ambient ze skupieniem na głosie, DSEE Extreme, Clear Bass i pięć pasm korektora. Profil nie zawiera trybu Cinema ani automatycznego Ambient. |
| [WH-1000XM4](https://helpguide.sony.net/mdr/wh1000xm4/v1/pl/) | **Eksperymentalny.** Korektor i ręczny Ambient jak w XM5, dodatkowo redukcja szumu wiatru. Starszy protokół ogranicza sterowanie źródłami i nie pozwala pewnie wykryć rozmowy na drugim urządzeniu. Unikaj zmian w czasie rozmów. |
| [WH-1000XM6](https://helpguide.sony.net/mdr/2984/v1/pl/) | Dotychczasowy profil. Automatyczny Ambient, DSEE Extreme, dziesięć pasm i tryby słuchania, w tym Cinema. Sterowanie Ambient przez Click to Chat w Fali działa tylko w profilu XM6. |

Trzy nowe profile sprawdziliśmy w symulacji i na podstawie dostępnych zapisów odpowiedzi urządzeń. **Brakuje prób na fizycznych egzemplarzach.** Testy sprzętowe XM6 dotyczyły wcześniejszych wydań Sonory. Obecna wersja przeszła 4076 sprawdzeń automatycznych i 109 sprawdzeń interfejsu w 54 symulowanych widokach. Próby objęły wybór modelu, utratę połączenia, spóźnione i uszkodzone odpowiedzi oraz ponowny odczyt ustawień. Zgodność z konkretną wersją oprogramowania i rzeczywistą zmianę brzmienia można potwierdzić dopiero na słuchawkach.

## Instalacja wersji testowej

1. Otwórz **menu Apple → Ten Mac**. Sprawdź, czy masz układ Apple z serii M i macOS 26 lub nowszy. Ten plik DMG nie działa na Macach z procesorem Intel ani w systemie Windows.
2. Pobierz `Sonora-1.7.0-arm64.dmg` z sekcji **Assets** na [stronie wydania 1.7.0](https://github.com/donrafau/Sonora/releases/tag/v1.7.0). Archiwa „Source code” tworzone przez GitHub zawierają dokumentację i grafiki. Aplikację znajdziesz w DMG.
3. Pobierany plik ma **21 309 827 bajtów**. Możesz porównać jego sumę SHA-256 z [opublikowaną sumą](https://github.com/donrafau/Sonora/releases/download/v1.7.0/SHA256SUMS.txt) podaną także poniżej. Jeśli używasz Terminala, dla pliku w Pobranych wpisz `shasum -a 256 "$HOME/Downloads/Sonora-1.7.0-arm64.dmg"`.

```text
af845a570a15a403b640359839002e29723b24f2734f7263f0cc065d2c3eceeb
```

> [!WARNING]
> Aplikacja i DMG mają lokalne podpisy ad hoc. Brakuje podpisu Developer ID i notaryzacji Apple. Zgodna suma oznacza jedynie zgodność zawartości pliku. Jeśli suma się różni, Mac zgłasza uszkodzenie lub szkodliwe oprogramowanie albo masz wątpliwości co do źródła, przerwij instalację. Pozostaw włączone zabezpieczenia macOS.

4. Zakończ poprzednią Sonorę przez **⌘Q**. Zamknięcie okna pozostawia ją na pasku menu. Zachowaj instalator stabilnego wydania. Otwórz nowy DMG, przeciągnij **Sonorę** do folderu **Aplikacje** i w razie aktualizacji wybierz **Zastąp** w tym samym folderze. Wysuń dysk Sonora w Finderze.
5. Otwórz **Aplikacje → Sonora**. Jeśli Mac informuje wyłącznie o braku weryfikacji dewelopera lub aplikacji, przeczytaj [zalecenia Apple](https://support.apple.com/pl-pl/102445). Tylko jeśli ufasz temu plikowi, wybierz **Ustawienia systemowe → Prywatność i ochrona**. W sekcji Ochrona znajdź Sonorę, wybierz **Otwórz mimo to**, jeśli ta opcja jest dostępna, i potwierdź. Na Macu firmowym przestrzegaj ograniczeń administratora.
6. Zezwól Sonorze na dostęp do **Bluetooth**, aby mogła odczytywać dane słuchawek. Uprawnienie znajdziesz w **Prywatność i ochrona → Bluetooth**. Po aktualizacji system może ponowić pytanie.

## Pierwsza próba bez zmiany ustawień

1. Wstrzymaj odtwarzanie i zakończ rozmowy. W **Ustawieniach systemowych → Bluetooth** połącz jedną obsługiwaną parę. Zachowaj fabryczną nazwę. Dla WH-1000XX wybierz **1000X THE COLLEXION**. Użyj zwykłego połączenia Bluetooth Classic. Sonora pomija wpisy zaczynające się od `LE_` oraz słuchawki douszne WF.
2. Otwórz zakładkę **Urządzenie**. Sprawdź model, wersję oprogramowania i baterię. Jeśli rozpoznany model jest błędny, zakończ próbę na tym etapie. Gdy kanał sterowania zajmuje inna aplikacja, zamknij na chwilę Sony Sound Connect lub drugi program do sterowania i odśwież raz. Zachowaj parowanie.
3. Porównaj widoczne opcje z tabelą. Przy dwóch obsługiwanych parach słuchawek połączonych z tym samym Makiem Sonora wstrzymuje sterowanie. Jedna para połączona jednocześnie z telefonem lub telewizorem jest w porządku. Kodek dotyczy aktualnego strumienia, jeśli słuchawki go zgłaszają.
4. Opcjonalnie w spokojnym miejscu zapamiętaj bieżący tryb. Przełącz raz między ANC a Ambient, zaczekaj na potwierdzenie w słuchawkach i przywróć poprzedni tryb. Jeśli korzystasz z przycisku na słuchawkach, sprawdź, czy Sonora zauważyła zmianę. Nie testuj podczas prowadzenia pojazdu ani rozmowy.

## Dobrowolne zgłoszenie wyniku

[Otwórz formularz testu](https://github.com/donrafau/Sonora/issues/new?template=test-1-7.md) po zalogowaniu do GitHuba. Przyda się również informacja, że wszystko zadziałało. Podaj model, wersję oprogramowania, jeśli ją znasz, wersję macOS, widoczne opcje i wynik próby. **Urządzenie → Raport zgodności → Kopiuj raport** umieszcza krótki raport w schowku. Przeczytaj go przed wklejeniem i usuń prywatne informacje. Sonora niczego nie wysyła automatycznie.

Zgłoszenia są publiczne. Pomiń numery seryjne, adresy Bluetooth, nazwy osób i urządzeń, dane konta, tytuły multimediów, zrzuty z danymi osobowymi, nagrania i pełne logi. Zachowaj poufność szczegółów dotyczących bezpieczeństwa. Zobacz [zasady bezpieczeństwa](SECURITY.md#polski).

## Powrót do wersji stabilnej

Przywróć ustawienia zmienione podczas testu. Zakończ Sonorę przez **⌘Q**, zastąp aplikację [wydaniem 1.6.1](INSTALACJA.md) i otwórz ją ponownie. Stabilna wersja obsługuje tylko WH-1000XM6. Sama reinstalacja nie cofa zmian zapisanych w słuchawkach. Aby po prostu zakończyć testy, zamknij Sonorę i przenieś aplikację do Kosza.

