[Sonora](README.md) · [Polski](#polski) · [Credits](#credits)

# Privacy and download safety

## Verify the download

Download [Sonora 1.6.2 (15)](https://github.com/donrafau/Sonora/releases/tag/v1.6.2) from **donrafau/Sonora**. The disk image is `Sonora-1.6.2-arm64.dmg` and is 12,379,721 bytes long.

**SHA-256**

```text
8ad45e273d589359b64daf351f7b582cd9bfb43880540cc035ae780fb78b90d3
```

Optional check for a file in your Downloads folder, using Terminal on macOS.

```sh
shasum -a 256 "$HOME/Downloads/Sonora-1.6.2-arm64.dmg"
```

Compare all 64 characters. A matching checksum confirms that the file matches the published digest. It does not authenticate the developer or guarantee that the app is safe. If the values differ, do not open it. This release has an ad hoc signature and lacks Apple Developer ID signing and notarization. [Apple’s guidance](https://support.apple.com/en-us/102445) · [Installation](INSTALL.md)

[Verify the 1.7.1 preview](TESTING.md) · [Speak-to-Chat test report](SPEAK-TO-CHAT.md#english)

## Data on your Mac

- Speak-to-Chat detection runs on the headphones. Sonora reads status changes over Bluetooth. It needs no microphone access to detect this mode.

- Sonora uses Bluetooth to communicate with your paired WH-1000XM6. It does not require an account or send analytics.
- Your preferences, saved EQ curves, device selections and optional usage counters stay on your Mac. You can turn off saving and reset the counters for a pair in Statistics.
- Device names and media titles can appear on screen. They are excluded from usage statistics. Hide them before sharing your screen.
- The optional call profile and stereo monitor use information about audio routes, format and app activity. Sonora does not record your microphone or conversations. It does not read contacts or phone numbers.
- The optional Fala integration exchanges control state and temporary listening commands locally. The two apps do not exchange Bluetooth addresses, device names or audio recordings.
- Voice prompts play on the Mac. Lowering other audio for prompts uses an optional non-public Core Audio function. Its availability may change with macOS.

## Reporting problems

[Public issues](https://github.com/donrafau/Sonora/issues/new/choose) are suitable for reproducible bugs. Include the versions of macOS, Sonora and headphone firmware, what you tried, the expected result and the actual result. Indicate whether a second device or Fala was active. Remove personal data, Bluetooth addresses, track titles and private device names. Keep raw logs and diagnostic archives off public issues.

For a security concern, use GitHub’s private **Report a vulnerability** option if offered. Otherwise, request a private contact channel without posting sensitive details.

## Polski

### Jak sprawdzić pobrany plik

[Sprawdź wersję testową 1.7.1](TESTY.md) · [Raport Speak-to-Chat](SPEAK-TO-CHAT.md#polski)

Głos wykrywają słuchawki. Sonora odczytuje stan Speak-to-Chat przez Bluetooth. Nie potrzebuje do tego dostępu do mikrofonu Maca.

Pobierz [Sonorę 1.6.2 (15)](https://github.com/donrafau/Sonora/releases/tag/v1.6.2) z **donrafau/Sonora**. Plik `Sonora-1.6.2-arm64.dmg` ma 12 379 721 bajtów. Suma SHA-256 jest podana [na górze tej strony](#verify-the-download) oraz w pliku SHA256SUMS.txt przy wydaniu.

Jeśli chcesz sprawdzić plik w folderze Pobrane, uruchom Terminal i wklej poniższe polecenie. To opcjonalne sprawdzenie.

```sh
shasum -a 256 "$HOME/Downloads/Sonora-1.6.2-arm64.dmg"
```

Porównaj wszystkie 64 znaki. Jeśli wynik jest inny, nie otwieraj pliku. Identyczny wynik oznacza, że plik odpowiada opublikowanej sumie. Sama suma nie potwierdza tożsamości wydawcy ani bezpieczeństwa aplikacji. Ten program ma lokalny podpis ad hoc. Nie ma podpisu Developer ID ani poświadczenia Apple. [Zalecenia Apple](https://support.apple.com/pl-pl/102445) · [Instalacja](INSTALACJA.md)

### Co zostaje na Macu

- Sonora korzysta z Bluetooth do obsługi sparowanych WH-1000XM6. Nie wymaga konta i nie wysyła telemetrii.
- Ustawienia, krzywe korektora, wybrane urządzenia i opcjonalne statystyki pozostają na Macu. W Statystykach można wyłączyć zapisywanie i wyzerować liczniki danej pary.
- Nazwy urządzeń i tytuły nagrań mogą być widoczne na ekranie. Statystyki ich nie zawierają. Przed udostępnieniem ekranu można je ukryć.
- Profil rozmów i monitor stereo korzystają z informacji o urządzeniach, formacie dźwięku i aktywności audio aplikacji. Sonora nie nagrywa mikrofonu ani rozmów i nie odczytuje kontaktów ani numerów telefonów.
- Opcjonalna współpraca z Falą polega na lokalnej wymianie stanu sterowania i poleceń odsłuchu. Aplikacje nie wymieniają adresów Bluetooth, nazw urządzeń ani nagrań.
- Komunikaty głosowe są odtwarzane lokalnie. Przyciszenie innych aplikacji na ten czas wykorzystuje opcjonalną, niepubliczną funkcję Core Audio. Jej dostępność może się zmienić po aktualizacji macOS.

### Zgłoszenie problemu

W [publicznym zgłoszeniu](https://github.com/donrafau/Sonora/issues/new/choose) podaj wersje systemu, Sonory i oprogramowania XM6. Opisz kroki, oczekiwany efekt i rzeczywisty wynik. Dopisz, czy działała Fala lub drugie urządzenie. Usuń dane osobowe, adresy Bluetooth, tytuły i prywatne nazwy urządzeń. Nie dołączaj pełnych logów ani archiwów diagnostycznych.

Jeśli problem dotyczy bezpieczeństwa, skorzystaj z prywatnego zgłoszenia **Report a vulnerability**, gdy jest dostępne. W przeciwnym razie poproś o prywatny kanał kontaktu bez publikowania szczegółów.

## Credits

Sonora is an independent project. Sony, WH-1000XM6, DSEE Extreme, Sound Connect, Apple and macOS are names or marks of their respective owners. Mac releases 1.6.2 and 1.7.1 use original headphone illustrations. Product photos in earlier screenshots via [Spark New Zealand](https://www.spark.co.nz/). Polish Sonora voice prompts were created with Sound using an original AI-generated voice.

Niezależna aplikacja dla Sony WH-1000XM6. Nazwy i znaki towarowe należą do ich właścicieli. Wydania 1.6.2 i 1.7.1 na Maca zawierają autorskie ilustracje. Zdjęcia produktu na wcześniejszych zrzutach ekranu pochodzą z katalogu Spark New Zealand. Polski głos Sonory wygenerowano przy użyciu Sound.

**Documentation / Dokumentacja** · [Sony EN](https://helpguide.sony.net/mdr/2984/v1/en/) · [Sony PL](https://helpguide.sony.net/mdr/2984/v1/pl/) · [Apple Core Audio](https://developer.apple.com/documentation/coreaudio) · [Apple IOBluetooth](https://developer.apple.com/documentation/iobluetooth)

**Interoperability references / Materiały dotyczące zgodności** · [SonyHeadphonesClient](https://github.com/mos9527/SonyHeadphonesClient) · [sound-connect](https://github.com/aecca/sound-connect) · [ruimartins23/xm6-control](https://github.com/ruimartins23/xm6-control) · [PrathameshSujgure-git/xm6-control](https://github.com/PrathameshSujgure-git/xm6-control) · [sonyxmctl](https://github.com/jagvaandanzan/sonyxmctl) · [xm-control](https://github.com/elio-bernardinello/xm-control)

The referenced projects are not bundled with Sonora. Wymienione projekty służyły jako materiały porównawcze i nie są częścią aplikacji.
