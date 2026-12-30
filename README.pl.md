<p align="center">
  <img src="media/sonora.png" width="104" alt="Ikona Sonory">
</p>

<h1 align="center">Sonora dla Sony WH-1000XM6</h1>

<p align="center">
  <strong>Steruj słuchawkami Sony z paska menu na Macu.</strong>
</p>

<p align="center">
  <a href="https://github.com/donrafau/Sonora/releases/download/v1.6.2/Sonora-1.6.2-arm64.dmg"><strong>Pobierz Sonorę 1.6.2 na Maca ↓</strong></a> ·
  <a href="INSTALACJA.md">Instalacja krok po kroku</a> ·
  <a href="README.md">English</a>
</p>

<p align="center">macOS 26 lub nowszy · Apple Silicon · Polski i angielski · 11,8 MiB</p>

<p align="center"><a href="https://github.com/donrafau/Sonora/releases/tag/v1.7.1">Mac: wersja testowa 1.7.1</a> · <a href="TESTY.md">Instrukcja testów</a> · 1000X THE COLLEXION, WH-1000XM5 i WH-1000XM4</p>

<p align="center"><a href="https://github.com/donrafau/Sonora/releases/tag/windows-v1.1.0-preview.4"><strong>Windows 11 x64 · wersja testowa 1.1.0-preview.4 ↓</strong></a><br>Bez podpisu · oczekuje na testy na Windows i fizycznych słuchawkach</p>

<p align="center">
  Sonora współpracuje z <a href="https://github.com/donrafau/Fala/blob/main/README.pl.md"><strong>Falą</strong></a> · <a href="PORADNIK.md#fala">Jak połączyć aplikacje</a><br>
  Przytrzymaj skrót, żeby przyciszyć dźwięk z Maca i usłyszeć otoczenie. Puść, żeby wrócić do swoich ustawień.
</p>

![Sonora na macOS z ustawieniami Sony WH-1000XM6, stanem baterii, kodekiem AAC i trybem Ambient](media/dzwiek.png)

**Sonora** to niezależna aplikacja na Maca do sterowania słuchawkami nausznymi Sony WH-1000XM6. Możesz włączyć redukcję hałasu, usłyszeć rozmówcę obok siebie albo przełączyć dźwięk z telefonu na Maca bez przerywania połączenia Bluetooth. Sonora odczytuje ustawienia bezpośrednio ze słuchawek. Działa lokalnie i nie wymaga konta.

## Speak-to-Chat bez przerywania rozmowy

W stabilnej **1.6.2** dla WH-1000XM6 i testowej **1.7.1** Sonora milczy, gdy słuchawki wykryją mowę i same włączą Ambient. Po powrocie do ANC nie odtwarza zaległych zapowiedzi. Ręczne zmiany poza rozmową nadal możesz usłyszeć. [Co sprawdziliśmy i jak przetestować poprawkę](SPEAK-TO-CHAT.md#polski)

Na zrzutach z wcześniejszego wydania widać zdjęcia. Aktualne instalatory dla Maca zawierają autorskie ilustracje słuchawek.

## Wydanie testowe · Sonora 1.7.1 (16)

**Masz 1000X THE COLLEXION (WH-1000XX), WH-1000XM5 lub WH-1000XM4?** [Wersja testowa na Maca](https://github.com/donrafau/Sonora/releases/tag/v1.7.1) dobiera profil i pokazuje opcje zgłaszane przez słuchawki. Zacznij od modelu i poziomu baterii. Możesz [zgłosić wynik](https://github.com/donrafau/Sonora/issues/new?template=test-1-7.md) bez zmiany ustawień. Zgłoszenie jest dobrowolne i publiczne. Pomiń dane osobowe, numery seryjne, adresy Bluetooth i logi.

Trzy nowe profile są **eksperymentalne**. Sprawdziliśmy je w symulacji i na podstawie dostępnych zapisów odpowiedzi urządzeń. Brakuje prób na fizycznych egzemplarzach. Działanie Speak-to-Chat w 1.7.1 potwierdziliśmy na WH-1000XM6 w wersji lokalnej z tym samym kodem wykonywalnym. Wersja testowa ma podpis ad hoc i nie ma notaryzacji Apple. [Instalacja, różnice między modelami i ograniczenia prób](TESTY.md) · [English guide](TESTING.md).

**Pobieranie i instrukcje poniżej dotyczą stabilnej [Sonory 1.6.2 dla WH-1000XM6](https://github.com/donrafau/Sonora/releases/latest)**

## Plany rozwoju

[Windows 11 x64 · 1.1.0-preview.4](https://github.com/donrafau/Sonora/releases/tag/windows-v1.1.0-preview.4) to najnowsze osobne wydanie testowe (portable ZIP i instalator EXE, changelog, instrukcja pierwszego uruchomienia, formularz feedbacku PL/EN, licencje oraz sumy SHA-256). Zachowano wykresy korektora i potwierdzanie profili, ulepszone karty połączenia i zasobnik, lokalne komunikaty głosowe, opcjonalne ściszanie dźwięku (domyślnie wyłączone) oraz możliwość lokalnego wyboru zdjęcia słuchawek. Preview.4 przerywa także aktywne i oczekujące zapowiedzi podczas potwierdzonej rozmowy Speak-to-Chat, pomija automatyczny Ambient i powrót do ANC; ręczne zmiany poza rozmową nadal mogą być ogłaszane po wiarygodnym odczycie stanu. Profile WH-1000XX, XM5 i XM4 są eksperymentalne; wszystkie cztery modele, także XM6, wymagają fizycznych prób na Windows. Aplikacja i instalator nie mają podpisu Authenticode. Nie wyłączaj zabezpieczeń systemowych. Poniższe instrukcje dla Maca nie dotyczą Windows.

## Pierwsze uruchomienie

1. Wybierz **menu Apple → Ten Mac** i sprawdź procesor i wersję systemu. Potrzebujesz Maca z układem Apple z serii M, macOS 26 lub nowszego i słuchawek **WH-1000XM6**. Do prób sprzętowych użyliśmy XM6 z oprogramowaniem 3.1.5. Zakres weryfikacji każdej wersji opisuje [raport](SPEAK-TO-CHAT.md#polski).
2. Pobierz [Sonora-1.6.2-arm64.dmg](https://github.com/donrafau/Sonora/releases/download/v1.6.2/Sonora-1.6.2-arm64.dmg). Otwórz plik w Finderze, przeciągnij **Sonorę** do folderu **Aplikacje** i wysuń obraz dysku.
3. Uruchom zainstalowaną kopię. Aby sterować słuchawkami, zezwól Sonorze na Bluetooth. Wybierz **Ustawienia systemowe → Bluetooth** i połącz słuchawki. Pozostaw nazwę `WH-1000XM6`.

> [!IMPORTANT]
> Ta wersja ma lokalny podpis ad hoc. Nie ma podpisu Apple Developer ID ani poświadczenia Apple. Przy pierwszym uruchomieniu macOS może wyświetlić ostrzeżenie. [Instrukcja ze wskazówkami dotyczącymi bezpieczeństwa](INSTALACJA.md) wyjaśnia, co zrobić krok po kroku. Do instalacji nie potrzebujesz konta deweloperskiego ani Terminala.

## Co możesz zrobić w Sonorze

| Funkcja | Możliwości |
| --- | --- |
| **Redukcja hałasu i otoczenie** | Wybierz ANC, Ambient Sound albo wyłącz oba tryby. Ustaw poziom 1–20, automatykę, czułość i skupienie na głosie. Przy skupieniu na głosie Sonora może wyłączyć Speak-to-Chat, a po powrocie do ANC przywrócić Twój wybór. |
| **Dźwięk** | Przełączaj tryby Standard i Cinema, sprawdź działanie DSEE Extreme i ustaw korektor dziesięciopasmowy. Zapisuj własne krzywe na Macu. Niektóre tryby ograniczają dostępność efektów. |
| **Dwa urządzenia Bluetooth** | Sprawdź bieżący kodek i źródło dźwięku. Przełącz źródło, przypnij je lub odłącz jedno urządzenie bez usuwania parowania. |
| **Pasek menu** | Zobacz procent baterii, steruj odtwarzaniem i sprawdź ustawienia po połączeniu. Najedź kursorem na powiadomienie, aby zatrzymać odliczanie. Zamknięcie okna pozostawia aplikację na pasku. |
| **Stereo i rozmowy** | Gdy Mac obniży jakość dźwięku, Sonora może wyświetlić ostrzeżenie i zaproponować przejście na wbudowany mikrofon. Osobno wybierzesz mikrofon do rozmów. |
| **Statystyki** | Sprawdź czas noszenia, odtwarzanie według trybu i ostatnie siedem dni. Sonora zlicza aktywność od chwili rozpoczęcia pomiaru. Słuchawki nie udostępniają jej kondycji baterii ani pełnego czasu pracy od nowości. |
| **Wygląd i komunikaty** | Dopasuj Liquid Glass do macOS albo ustaw własne krycie. Wybierz motyw i ikonę. Opcjonalne polskie komunikaty są odtwarzane lokalnie, gdy aktywnym wyjściem są te słuchawki. |

| [Korektor](media/korektor.png) | [Wygląd i Liquid Glass](media/wyglad.png) |
| --- | --- |
| ![Ustawienia korektora Sony na Macu](media/korektor.png) | ![Suwak krycia i opcje po połączeniu](media/wyglad.png) |

[Galeria](media/README.md) · [Poradnik, skróty i rozwiązywanie problemów](PORADNIK.md) · [Prywatność i weryfikacja pliku](SECURITY.md#polski)

## Telefon, telewizor i Fala

Mac musi pozostać połączony z XM6. Możesz zmienić ustawienia, gdy muzyka gra z drugiego urządzenia. Słuchawki mogą odegrać sygnał. Zmiana źródła lub rozłączenie może zatrzymać odtwarzanie. XM6 zgłaszają jeden kodek bieżącego strumienia bez dokładnej przepływności.

Gdy **Sony | Sound Connect** na telefonie zajmie sterowanie, Sonora poczeka i automatycznie odczyta nowe ustawienia po odzyskaniu dostępu. Informacje o parowaniu, aktualizacjach oprogramowania i funkcjach mobilnych znajdziesz w [instrukcji Sony WH-1000XM6](https://helpguide.sony.net/mdr/2984/v1/pl/).

## Sonora + Fala

[Fala](https://github.com/donrafau/Fala/blob/main/README.pl.md) pozwala ustawić osobne priorytety dla wyjścia dźwięku i mikrofonu. Gdy ponownie połączysz **WH-1000XM6**, Mac może automatycznie wybrać je do odtwarzania i nadal korzystać z mikrofonu MacBooka.

W **Click to Chat** przytrzymaj wybrany skrót. Fala przyciszy dźwięk aplikacji na Macu, a Sonora włączy tryb otoczenia na poziomie 20/20. Usłyszysz rozmówcę przez mikrofony słuchawek. Gdy puścisz klawisze, wrócą poprzednia głośność i tryb słuchawek. Przez cały czas to Sonora steruje słuchawkami przez Bluetooth.

Obie aplikacje działają też osobno. [Pobierz Falę](https://github.com/donrafau/Fala/releases/latest) · [Jak połączyć Sonorę z Falą](PORADNIK.md#fala)

## Pobieranie i pomoc

- [Sonora 1.6.2 · kompilacja 15](https://github.com/donrafau/Sonora/releases/tag/v1.6.2) · [Suma kontrolna SHA-256](https://github.com/donrafau/Sonora/releases/download/v1.6.2/SHA256SUMS.txt) · [Zgłoś problem](https://github.com/donrafau/Sonora/issues/new/choose)
- To repozytorium zawiera gotową aplikację i dokumentację. Archiwa **Source code**, które GitHub dodaje automatycznie, zawierają dokumentację i zrzuty ekranu. Na Maca wybierz **DMG**, a do testowania Windows — **ZIP** lub **EXE** w sekcji Releases.
- Zgłoszenie możesz napisać po polsku lub angielsku. Przed publikacją usuń ze zrzutów nazwy prywatnych urządzeń, tytuły nagrań i adresy Bluetooth.

Sonora to niezależny projekt. Sony i Apple nie są jego wydawcami. Nazwy i znaki towarowe należą do ich właścicieli. [Materiały i podziękowania](SECURITY.md#credits)
