[← Sonora po polsku](README.pl.md) · [English instructions](INSTALL.md)

# Jak zainstalować Sonorę na Macu

**Sony WH-1000XM6 · Sonora 1.6.2 (15) · macOS 26 lub nowszy**

Korzystasz już z Sonory? [Zaktualizuj bieżącą kopię](#aktualizacja-lub-usunięcie). Wybierz [wersję testową](TESTY.md), jeśli masz WH-1000XX, WH-1000XM5 lub WH-1000XM4. Oba wydania zawierają [poprawkę Speak-to-Chat](SPEAK-TO-CHAT.md#polski).

Potrzebujesz kilku minut i dostępu do Bluetooth. Nie musisz zakładać konta na GitHubie, kupować konta Apple Developer, instalować Xcode ani wpisywać poleceń w Terminalu.

## 1. Sprawdź zgodność

1. Kliknij logo Apple w lewym górnym rogu ekranu. Wybierz **Ten Mac**.
2. Przy pozycji **Układ** szukaj nazwy Apple z serii M, np. M1, M2, M3 lub M4. Ta wersja nie działa na Macach z procesorem Intel.
3. Sprawdź numer macOS. Wymagana jest wersja **26** lub nowsza.
4. Sprawdź nazwę słuchawek. Aplikacja obsługuje nauszny model **WH-1000XM6**. Podobnie nazwane słuchawki douszne WF to inny model.

## 2. Pobierz właściwy plik

[**Pobierz Sonora-1.6.2-arm64.dmg ↓**](https://github.com/donrafau/Sonora/releases/download/v1.6.2/Sonora-1.6.2-arm64.dmg)

Jeśli wolisz znaleźć plik samodzielnie, otwórz [wydanie 1.6.2 na GitHubie](https://github.com/donrafau/Sonora/releases/tag/v1.6.2) i rozwiń **Assets** na dole strony.

| Nazwa na GitHubie | Do czego służy |
| --- | --- |
| **Sonora-1.6.2-arm64.dmg** | Ten plik pobierz. Zawiera aplikację dla Maca. |
| SHA256SUMS.txt | Pozwala [sprawdzić sumę kontrolną](SECURITY.md#polski). |
| Source code (zip) lub (tar.gz) | Automatyczne archiwa dokumentacji i zrzutów. Nie zawierają instalatora. |

Sprawdź, czy zaczynasz pobieranie ze strony `github.com/donrafau/Sonora`. Jeśli źródło pliku budzi wątpliwości, przerwij instalację.

## 3. Skopiuj aplikację

1. Otwórz **Finder**. To ikona z uśmiechniętą twarzą w Docku.
2. Z paska po lewej wybierz **Pobrane**. Jeśli przeglądarka zapisała plik gdzie indziej, otwórz listę pobrań i wybierz **Pokaż w Finderze**.
3. Kliknij dwukrotnie **Sonora-1.6.2-arm64.dmg**. Po sprawdzeniu pliku macOS otworzy okno instalatora. Jeśli okno się nie pokaże, w Finderze pod **Miejsca** kliknij dysk **Sonora**.
4. Chwyć ikonę Sonory po lewej, przeciągnij ją na folder **Aplikacje** po prawej i puść. Folder może nazywać się **Applications**. Poczekaj na zakończenie kopiowania.

   <p align="center"><img src="media/sonora.png" alt="Ikona Sonory" width="70">　→　📁 <strong>Aplikacje</strong></p>

5. Jeśli macOS poprosi o zgodę na kopiowanie do Aplikacji, potwierdź ją w oknie systemowym. Na Macu zarządzanym przez firmę może być potrzebna pomoc administratora.
6. W Finderze kliknij przycisk wysuwania ⏏ obok dysku **Sonora**. Kopia w Aplikacjach pozostaje na Macu.
7. Naciśnij **⇧⌘A** w Finderze, aby otworzyć **Aplikacje**. Dwukrotnie kliknij **Sonora**. Jeśli aplikacja się otworzy, przejdź do sekcji „5. Połącz WH-1000XM6”.

## 4. Gdy Mac nie może zweryfikować dewelopera

To wydanie ma lokalny podpis ad hoc. Nie ma podpisu Developer ID ani poświadczenia Apple. macOS nie może potwierdzić tożsamości wydawcy. Najbezpieczniej zrezygnować z otwierania aplikacji, jeśli masz jakiekolwiek wątpliwości.

> [!WARNING]
> Jeśli Mac wykryje złośliwe oprogramowanie, ostrzega, że aplikacja uszkodzi komputer, zgłasza uszkodzenie pliku albo suma kontrolna się różni, **nie otwieraj aplikacji**. Usuń pobrany plik i sprawdź źródło. Poniższe kroki dotyczą tylko komunikatu o braku weryfikacji wydawcy lub poświadczenia.

Jeżeli plik pochodzi z tego wydania, ufasz wydawcy i świadomie akceptujesz ryzyko, macOS może pozwolić na wyjątek dla tej jednej aplikacji. [Przeczytaj zalecenia Apple](https://support.apple.com/pl-pl/102445).

1. Zamknij ostrzeżenie przyciskiem **Gotowe** lub **OK**, jeśli jest dostępny. Kopia Sonory musi pozostać w folderze Aplikacje.
2. Kliknij **menu Apple → Ustawienia systemowe → Prywatność i ochrona**.
3. Przewiń w dół do sekcji **Ochrona**. Znajdź komunikat wymieniający **Sonorę**.
4. Kliknij **Otwórz mimo to** obok Sonory. W niektórych wersjach systemu najpierw zobaczysz **Otwórz**.
5. Sprawdź nazwę aplikacji, potwierdź otwarcie w kolejnym oknie i w razie potrzeby użyj Touch ID lub hasła Maca w oknie systemowym. Nie podawaj hasła w przeglądarce ani w zgłoszeniu na GitHubie.

**Nie widzisz przycisku?** Ponów próbę uruchomienia z Aplikacji i od razu wróć do Prywatności i ochrony. Przycisk jest dostępny przez ograniczony czas. Jeśli Mac jest zarządzany, skontaktuj się z administratorem. Nie wyłączaj Gatekeepera ani innych zabezpieczeń. [Instrukcja Apple](https://support.apple.com/pl-pl/guide/mac-help/mh40616/mac)

## 5. Połącz WH-1000XM6

1. Gdy macOS zapyta o dostęp Sonory do Bluetooth, wybierz **Zezwól**, jeśli chcesz sterować słuchawkami. Po wcześniejszej odmowie otwórz **Ustawienia systemowe → Prywatność i ochrona → Bluetooth**, włącz Sonorę i uruchom ją ponownie.
2. Włącz słuchawki. Otwórz **Ustawienia systemowe → Bluetooth** i sprawdź, czy Bluetooth jest włączony.
3. **Mac już zna słuchawki?** Kliknij **Połącz** przy WH-1000XM6. Jeśli widzisz status „Połączono”, przejdź do punktu 5 tej listy.
4. **To pierwsze parowanie z tym Makiem?** Nowe słuchawki mogą same wejść w tryb parowania. Jeśli znają już np. telefon, przytrzymaj przycisk Bluetooth na słuchawkach przez około 5 sekund do komunikatu „Pairing” lub podwójnego mignięcia niebieskiej diody. Na Macu kliknij **Połącz** obok **WH-1000XM6**. [Ilustracja przycisku w instrukcji Sony](https://helpguide.sony.net/mdr/2984/v1/pl/contents/TP1001858744.html)
5. Otwórz Sonorę. Zostaw standardową nazwę słuchawek **WH-1000XM6** i poczekaj kilka sekund. Po odczycie pojawią się poziom baterii i aktywny tryb. Kreska oznacza, że słuchawki jeszcze nie potwierdziły wartości.
6. Jeśli muzyka nadal gra z głośników, otwórz **Centrum sterowania → Dźwięk** na pasku menu i wybierz **WH-1000XM6**. Gdy słuchawki były połączone przed startem programu, Sonora zachowuje dotychczasowe wyjście.

## 6. Sprawdź, czy wszystko działa

Kliknij ikonę słuchawek na górnym pasku. Powinien się pojawić panel ze stanem baterii i trybem dźwięku. W **Ustawieniach → Wygląd → Język** możesz wybrać polski lub angielski. Czerwony przycisk zamyka okno, a **⌘Q** kończy działanie programu.

**Brak odczytu mimo połączenia?** Zamknij na chwilę Sony | Sound Connect na telefonie i inne aplikacje sterujące Sony na Macu. Zaczekaj na odświeżenie. Pozostaw parowanie bez zmian. [Więcej rozwiązań](PORADNIK.md)

## Aktualizacja lub usunięcie

- **Aktualizacja.** Zakończ Sonorę przez **⌘Q**, otwórz nowy DMG, przeciągnij aplikację do tego samego folderu co poprzednio i wybierz **Zastąp**. Jeśli poprzednią kopię masz w Aplikacjach swojego konta, zastąp ją właśnie tam. Ustawienia są zapisane osobno. Po aktualizacji macOS może ponownie poprosić o dostęp do Bluetooth.
- **Usunięcie.** Wyłącz w Sonorze start przy logowaniu, jeśli jest włączony. Zakończ aplikację i przenieś ją z Aplikacji do Kosza. Lokalne preferencje mogą pozostać na Macu. Ustawienia zapisane w słuchawkach i parowanie zostaną zachowane.
