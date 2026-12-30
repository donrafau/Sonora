[Sonora for Mac](README.md) · [Po polsku](#polski)

# Speak-to-Chat · macOS

## English

**When the headphones switch to Ambient Sound because you spoke, Sonora stays quiet.** It also skips the automatic return to noise cancelling. You can leave both Speak-to-Chat and Sonora announcements enabled.

| Choose a Mac build | Headphones | Checks |
| --- | --- | --- |
| [1.6.2 (15) · stable](https://github.com/donrafau/Sonora/releases/tag/v1.6.2) · [Install](INSTALL.md) | WH-1000XM6 | 2,628 automated checks. The conversation fix was applied separately to the XM6 branch. No separate live listening trial of this build. |
| [1.7.1 (16) · preview](https://github.com/donrafau/Sonora/releases/tag/v1.7.1) · [Install and test](TESTING.md) | WH-1000XM6 plus experimental WH-1000XX, XM5 and XM4 | 4,252 automated checks. Live XM6 listening trial. The other models were checked with simulations and available device reports only. |

Both downloads require Apple silicon and macOS 26 or later. Each release includes a DMG and its SHA-256 checksum. The builds are signed ad hoc and have no Apple notarization. [Download safety](SECURITY.md)

### What changed

We reproduced the issue in simulations of 1.6.1 and 1.7.0. Sonora could request a spoken confirmation for both automatic mode changes. It now distinguishes **Speak-to-Chat enabled** from **speech detected** using the status reported by the headphones. Sonora reads no microphone audio for this feature.

- Active speech cancels queued and playing Sonora prompts. Sonora skips new prompts, releases any temporary audio lowering it started and discards late speech results. Nothing is replayed after the conversation.
- Live readings continue. After the headphones report the end of speech, Sonora checks the status and listening mode again. The voice rule does not set ANC, EQ, volume, mute or the Mac audio route.
- Confirmed manual changes outside a conversation can still trigger prompts. If a device cannot report speech reliably, an external switch to Ambient and its return may both stay silent, including changes made on a phone. Built-in Sony tones and voice guidance are independent.

### Optional listening check

1. In a quiet place, put on the headphones. Make sure your Mac is the active source and uses the same headphones for stereo output. Avoid calls and keep Fala’s Click to Chat idle.
2. Select ANC and make sure Speak-to-Chat is enabled. In **Settings → Sonora announcements**, enable announcements and noise control prompts. Play something at a comfortable level and use **Preview** to check the voice first.
3. After the sample ends, say two or three sentences. Wait quietly for ANC to return. You should hear the room, with no Sonora prompt on entry or return. If the headphones never enter Ambient, the trial is inconclusive. See [Sony’s guide](https://helpguide.sony.net/mdr/2984/v1/en/contents/TP1001858904.html).
4. Restore the settings you changed. Optionally [report a result](https://github.com/donrafau/Sonora/issues/new/choose). Public reports need only the model, versions, whether the change was manual or automatic and what you heard. Omit names, serial numbers, Bluetooth addresses, raw logs and recordings.

### Test scope

A listener used WH-1000XM6 with the local 1.7.1 build. The headphones reported speech before Ambient and reported the end after ANC had returned. The Polish sample was audible and there was no announcement during the automatic change or after it. The public package uses the same executable code with illustrations and a new local signature. We verified the mounted images, copied apps, signatures and checksums separately.

Each suite includes 150 focused assertions covering reordered and missing reports, rapid manual changes, both voice paths, interrupted prompts, disconnection, phone changes, calls and battery thresholds. We checked Fala communication with the running apps. Click to Chat and restoration after an interrupted session used a simulated headset with the Fala client. No new physical Click to Chat trial was run for these builds.

The first standalone system-voice run produced six of seven samples. Three subsequent runs per build produced all 42 samples in memory. An installed system voice is required for that option. The Polish recording used in the live test is bundled separately.

## Polski

**Kiedy słuchawki wykryją mowę i same włączą Ambient, Sonora milczy.** Pomija też zapowiedź automatycznego powrotu do ANC. Speak-to-Chat i komunikaty Sonory mogą pozostać włączone jednocześnie.

| Wybierz wersję na Maca | Słuchawki | Zakres prób |
| --- | --- | --- |
| [1.6.2 (15) · stabilna](https://github.com/donrafau/Sonora/releases/tag/v1.6.2) · [Instalacja](INSTALACJA.md) | WH-1000XM6 | 2628 sprawdzeń automatycznych. Poprawkę przenieśliśmy osobno do wersji dla XM6. Bez odrębnego odsłuchu tej kompilacji na słuchawkach. |
| [1.7.1 (16) · testowa](https://github.com/donrafau/Sonora/releases/tag/v1.7.1) · [Instalacja i testy](TESTY.md) | WH-1000XM6 oraz eksperymentalne WH-1000XX, XM5 i XM4 | 4252 sprawdzenia automatyczne i odsłuch na XM6. Dla pozostałych modeli wykorzystaliśmy wyłącznie symulacje i dostępne zapisy odpowiedzi urządzeń. |

Obie wersje wymagają Maca z układem Apple z serii M i systemu macOS 26 lub nowszego. Do każdego wydania dołączyliśmy DMG i jego sumę SHA-256. Aplikacje mają podpis ad hoc i nie mają poświadczenia Apple. [Bezpieczne pobieranie](SECURITY.md#polski)

### Co się zmieniło

Problem udało się odtworzyć w symulacji wersji 1.6.1 i 1.7.0. Sonora mogła zlecić zapowiedź przy obu automatycznych zmianach trybu. Teraz rozróżnia **włączoną funkcję** i **wykrycie mowy** na podstawie stanu zgłaszanego przez słuchawki. Nie pobiera w tym celu dźwięku z mikrofonu.

- Po wykryciu mowy Sonora przerywa własną zapowiedź, czyści kolejkę i pomija nowe komunikaty. Cofa tylko ściszenie, które sama włączyła. Spóźnione wyniki syntezy mowy odrzuca. Po rozmowie nie odtwarza zaległych komunikatów.
- Odczyty trwają przez całą rozmowę. Po sygnale końca mowy Sonora jeszcze raz sprawdza stan rozmowy i tryb słuchawek. Sama blokada zapowiedzi nie zmienia ANC, korektora, głośności, wyciszenia ani urządzeń audio Maca.
- Poza rozmową nadal możesz usłyszeć potwierdzenie ręcznej zmiany. Jeśli słuchawki nie przekazują pewnej informacji o rozmowie, Sonora może pominąć zmianę na Ambient i powrót również wtedy, gdy przełączysz tryb z telefonu. Sygnały i komunikaty wbudowane w słuchawki Sony działają niezależnie.

### Krótka próba dla chętnych

1. W cichym miejscu załóż słuchawki. Upewnij się, że Mac jest aktywnym źródłem i używa tych samych słuchawek jako wyjścia stereo. Próbę wykonaj poza rozmową telefoniczną i bez aktywnego Click to Chat w Fali.
2. Wybierz ANC i sprawdź, czy Speak-to-Chat jest włączony. W **Ustawieniach → Komunikaty Sonory** włącz ogłaszanie zmian i komunikaty kontroli hałasu. Włącz muzykę przy komfortowej głośności. Kliknij **Odsłuchaj**, żeby sprawdzić głos.
3. Gdy próbka się skończy, powiedz dwa lub trzy zdania. Poczekaj w ciszy na powrót ANC. Powinno być słychać otoczenie, bez zapowiedzi Sonory w obu kierunkach. Jeśli słuchawki w ogóle nie przeszły do Ambient, wynik jest nierozstrzygający. Zobacz [instrukcję Sony](https://helpguide.sony.net/mdr/2984/v1/pl/contents/TP1001860228.html).
4. Przywróć ustawienia zmienione na czas próby. Jeśli chcesz, [zgłoś wynik](https://github.com/donrafau/Sonora/issues/new/choose). W publicznym zgłoszeniu wystarczy model, wersje, informacja o ręcznej lub automatycznej zmianie i opis tego, co było słychać. Pomiń nazwiska, numery seryjne, adresy Bluetooth, pełne logi i nagrania.

### Co sprawdziliśmy

Do odsłuchu użyliśmy WH-1000XM6 i lokalnej wersji 1.7.1. Słuchawki zgłosiły mowę przed włączeniem Ambient, a jej koniec dopiero po przywróceniu ANC. Próbka polskiego głosu była słyszalna. Podczas automatycznej zmiany i po niej nie było zapowiedzi. W publicznej paczce jest ten sam kod wykonywalny, ilustracje i nowy podpis lokalny. Osobno sprawdziliśmy zamontowane obrazy, skopiowane aplikacje, podpisy i sumy kontrolne.

Każdy zestaw zawiera 150 sprawdzeń dotyczących tej poprawki. Obejmują m.in. brakujące sygnały i zmiany ich kolejności, szybkie ręczne przełączenia, oba rodzaje głosu, przerywanie komunikatów, rozłączenie, zmiany z telefonu, połączenia i progi baterii. Potwierdziliśmy komunikację działających aplikacji Sonora i Fala. Click to Chat i przywracanie po przerwaniu sesji sprawdziliśmy z klientem Fali i symulowanymi słuchawkami. Dla tych wydań nie powtarzaliśmy fizycznej próby Click to Chat.

Pierwsza samodzielna próba głosu systemowego dała sześć z siedmiu próbek. W trzech kolejnych próbach każdej wersji powstały w pamięci wszystkie 42 próbki. Ta opcja wymaga zainstalowanego głosu systemowego. Polski głos użyty podczas odsłuchu jest dołączony do aplikacji osobno.
