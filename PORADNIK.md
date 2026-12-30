[← Sonora po polsku](README.pl.md) · [Instalacja](INSTALACJA.md) · [English guide](GUIDE.md)

# Jak sterować słuchawkami Sony WH-1000XM6 na Macu

## Pasek menu i skróty

Kliknij ikonę słuchawek, aby sprawdzić baterię, źródło dźwięku, głośność i redukcję hałasu. Prawy przycisk otwiera główne okno. Gdy zabraknie miejsca na ikonę, uruchom Sonorę z Aplikacji i sprawdź **Ustawienia → Pasek menu**. Przytrzymaj ⌘ i przeciągnij ikonę, aby zmienić jej położenie. Możesz to zrobić osobno dla obu stanów połączenia.

| Skrót w Sonorze | Działanie |
| --- | --- |
| ⌘1 · ⌘2 · ⌘3 · ⌘4 | Dźwięk · Korektor · Urządzenie · Statystyki |
| ⌘, | Ustawienia |
| ⌘R | Ponowny odczyt ustawień |
| ⌘0 · ⌃⌘F | Otwarcie okna · Pełny ekran |
| ⌘W · ⌘Q | Zamknięcie okna · Zakończenie aplikacji |

W **Ustawieniach → Po podłączeniu** osobno włączysz podgląd, automatyczny wybór wyjścia XM6 i zachowanie dotychczasowego mikrofonu. Jeśli macOS wybierze mikrofon słuchawek, Sonora spróbuje przywrócić poprzedni. Po rozłączeniu może wrócić do wcześniejszego wyjścia, o ile jest dostępne i nie zmieniono go ręcznie. Reguły dotyczą kolejnego połączenia, gdy aplikacja działa.

Podgląd i ostrzeżenie o jakości mogą znikać po 5, 8, 12 lub 20 sekundach. Kursor nad okienkiem zatrzymuje odliczanie. Kliknij ×, żeby zamknąć okienko.

## Dźwięk

- **ANC, Ambient lub Wyłączone.** W trybie Ambient ustaw poziom od 1 do 20, skupienie na głosie, automatykę i jej czułość. Suwak pokazuje ustawienie zgłoszone przez słuchawki. Faktyczne wzmocnienie dźwięków może się zmieniać wraz z otoczeniem.
- **Speak-to-Chat.** Domyślna reguła wyłącza funkcję, gdy jednocześnie działają Ambient i skupienie na głosie. Po powrocie do ANC Sonora przywraca ostatni wybór dla ANC. W **Ustawieniach → Speak-to-Chat** możesz zmienić tę regułę lub przywrócić jej domyślne wartości. Pozostałe tryby kontrolujesz ręcznie.
- **Zapowiedzi podczas rozmowy.** Przy włączonym Speak-to-Chat wciąż usłyszysz potwierdzenie ręcznego wyboru w Sonorze, jeśli komunikaty są aktywne. Gdy słuchawki wykryją mowę, Sonora przerywa zapowiedź i pomija automatyczne przejście do Ambient oraz powrót. Jeśli brakuje informacji o rozmowie, może również pominąć zmianę z telefonu. [Krótka próba i ograniczenia](SPEAK-TO-CHAT.md#polski)
- **Standard i Cinema.** Jeśli nie możesz włączyć DSEE Extreme lub zmienić korektora, spróbuj trybu Standard. Niektóre efekty wzajemnie się wykluczają. Dostępność Muzyki w tle zależy również od konfiguracji asystenta głosowego w Sony | Sound Connect.
- **Korektor.** Zmień wartości dziesięciu pasm i zapisz krzywą na Macu. Sprawdź ją przed kliknięciem **Zastosuj**. Zmienisz profil „Własny” w słuchawkach. Profile „Własny 1” i „Własny 2” pozostaną bez zmian. Jeśli drugie urządzenie zmieni ustawienia, sprawdź nowe wartości.
- **Komunikaty głosowe.** Włącz je w ustawieniach Sonory. Załóż XM6 i upewnij się, że źródłem jest Mac, a wyjściem stereo ta sama para. Podczas rozmów i po zmianie wyjścia aplikacja pomija lub przerywa komunikaty. Przyciszanie innych aplikacji zależy od obsługi przez macOS. Polski głos odtwarza Mac. Oprogramowanie słuchawek pozostaje bez zmian.

## Telefon, telewizor i dwa urządzenia Bluetooth

W Sony | Sound Connect włącz możliwość połączenia z dwoma urządzeniami. Pozostaw Maca połączonego ze słuchawkami. Otwórz **Urządzenie → Połączenia Bluetooth**.

| Przycisk | Co się stanie |
| --- | --- |
| Przełącz | Wybiera urządzenie i pozwala słuchawkom ponownie automatycznie zmieniać źródło. |
| Przypnij | Utrzymuje wybrane źródło do chwili odpięcia. Rozmowa może mieć pierwszeństwo. |
| Rozłącz | Po potwierdzeniu rozłącza wskazane urządzenie z zachowaniem parowania. Połącz je ponownie z poziomu tego urządzenia. |
| Połącz ponownie | Na krótko rozłącza Maca i ponownie łączy go z tą samą parą XM6. Drugie urządzenie pozostaje sparowane. |
| Sterowanie z telefonu → Zwolnij | Oddaje sterowanie telefonowi na dwie minuty z zachowaniem połączenia audio. |

Wstrzymaj odtwarzanie przed zmianą źródła lub rozłączeniem. Dźwięk może przejść na głośniki. Jeśli XM6 pozostają przy poprzednim źródle, zatrzymaj na nim muzykę, przełącz źródło i wznów odtwarzanie na docelowym urządzeniu. Przycisk zasilania wyłącza **słuchawki** po potwierdzeniu. Ponownie włączysz je fizycznym przyciskiem.

Najedź na nazwę kodeka, aby zobaczyć jego opis. Słuchawki podają jeden kodek bieżącego strumienia. Podczas rozmowy lub zmiany źródła może brakować odczytu. Nie wszystkie urządzenia przekazują tytuł utworu.

## Dlaczego dźwięk zmienił się ze stereo na mono?

Gdy aplikacja korzysta z mikrofonu słuchawek, Bluetooth może przejść na tryb rozmowy o niższej jakości. Sonora sprawdza format wyjścia Maca. Nie mierzy zasięgu, zakłóceń radiowych ani formatu dźwięku na telewizorze.

1. Poza rozmową poszukaj ostrzeżenia pod paskiem menu, w panelu ikony lub w oknie Sonory.
2. Jeśli pojawi się przycisk **Użyj mikrofonu MacBooka** lub odpowiednik dla wbudowanego mikrofonu, kliknij go. Zmieni się tylko domyślne wejście Maca.
3. Odczekaj kilka sekund. Jeśli okienko nadal jest widoczne, po wykryciu stereo pokaże potwierdzenie. Gdy inna aplikacja trzyma mikrofon XM6, w jej ustawieniach wybierz mikrofon Maca albo urządzenie systemowe.

<p align="center"><img src="media/menu.png" width="320" alt="Panel Sonory z ostrzeżeniem i przyciskiem wyboru mikrofonu MacBooka"></p>

## Rozmowy na Macu i iPhonie

Wybierz **Urządzenie → Rozmowy i mikrofon → Mikrofon do rozmów**. Mikrofon wbudowany lub USB pomaga zachować stereo. Jeśli to możliwe, ustaw w FaceTime lub innym komunikatorze korzystanie z urządzeń systemowych.

Przy rozmowie na Macu wybierz ręcznie profil rozmowy lub włącz automatyczne wykrywanie dla Telefonu i FaceTime. Automat rozpoznaje aktywność audio na Macu i może się pomylić. Początek rozmowy może zabrzmieć na poprzednim wyjściu. Po zakończeniu Sonora spróbuje przywrócić urządzenia i zachować ręczne zmiany. Przycisk **Przywróć ustawienia Maca** kończy profil ręcznie.

Jeśli odbierasz na iPhonie, wybierz wyjście na telefonie. Mac nie zawsze może przejąć kanał rozmowy zajęty przez inne urządzenie.

## Fala

[Fala](https://github.com/donrafau/Fala/releases/latest) jest osobną, opcjonalną aplikacją. Umieść oba programy w Aplikacjach lub w folderze Aplikacje swojego konta i otwórz je w dowolnej kolejności. W **Ustawieniach → Po podłączeniu** Sonora powinna pokazać „Połączono z Falą”.

1. W Fali wybierz **WH-1000XM6** jako wyjście stereo Maca. Wstrzymaj odtwarzanie na drugim urządzeniu.
2. W sekcji **Click to Chat** wybierz **Otoczenie Sony**. Włącz odsłuch. Fala przyciszy aplikacje, a Sonora ustawi Ambient 20/20 z tymczasowo wyłączoną automatyką i skupieniem na głosie.
3. Zakończ odsłuch lub puść przytrzymany skrót. Sonora spróbuje odtworzyć poprzedni tryb. Ręczna zmiana ma pierwszeństwo. Jeśli rozmowa lub rozłączenie przerwały przywracanie, sprawdź opcje „Przywróć” i „Zostaw obecny” w **Dźwięk → Kontrola hałasu**.

Jeśli Fala ma automatycznie wybierać XM6 po połączeniu, ustaw dla wyjścia **Priorytety** i przenieś słuchawki na początek listy. Tryb **Po odłączeniu** może pozostawić wybrane głośniki po powrocie XM6. Mikrofon ma odrębną regułę. Wybór **Ręcznie** dla danego kierunku pozwala przejąć tę funkcję Sonorze. Profil rozmów ma pierwszeństwo.

## Wygląd, dostępność i bateria

W **Ustawieniach → Wygląd → Liquid Glass** pozostaw wygląd systemowy lub wybierz **Własne** i przesuń suwak. Zwiększony kontrast ogranicza zakres, a zmniejszenie przezroczystości w macOS ma pierwszeństwo. Animacja zatrzymuje się po ukryciu okna i przy ograniczeniu ruchu w systemie. Na dole ustawień jest pięć ikon. Finder zachowuje ikonę domyślną.

**Statystyki** zliczają czas połączenia, noszenia i odtwarzania, kiedy dostępne są dane. Do oszacowania pozostałego czasu pracy po pierwszym spadku baterii potrzeba co najmniej 30 minut i kolejnych czterech punktów procentowych spadku. Ładowanie lub ponowne połączenie może wyzerować prognozę. Możesz wstrzymać zapisywanie lub wyzerować liczniki danej pary.

## Gdy ustawienia przestają się odświeżać

Sprawdź **Prywatność i ochrona → Bluetooth**, nazwę słuchawek i połączenie Maca. Zamknij inne aplikacje sterujące słuchawkami i pozwól Sonorze ponowić odczyt. Możesz też nacisnąć **⌘R**. Jeśli potrzebne jest ponowne połączenie, najpierw wstrzymaj odtwarzanie. Aktualizacje oprogramowania i funkcje zależne od aktywności telefonu pozostają w Sony | Sound Connect.

[Zgłoś problem](https://github.com/donrafau/Sonora/issues/new/choose) · [Prywatność i bezpieczne zgłoszenia](SECURITY.md#polski)
