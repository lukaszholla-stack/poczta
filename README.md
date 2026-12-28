**Polski · [English](README.en.md)**

# Velmont Mail by LukaHo dla Windows

Kilka skrzynek w jednym oknie, po polsku. Możesz czytać wszystkie odebrane wiadomości razem albo wybrać jedną skrzynkę i pracować w jej folderach. Na wyjazd pobierzesz wybrane listy z załącznikami, żeby mieć je pod ręką bez internetu.

**[Pobierz instalator dla Windows x64](https://github.com/lukaszholla-stack/velmont-mail/releases/latest)** · [Co nowego](https://github.com/lukaszholla-stack/velmont-mail/releases) · [Prywatność](PRYWATNOSC.md) · [Licencja](LICENSE.txt)

**Bezpłatnie do użytku prywatnego.** Korzystanie w firmie, w działalności zawodowej lub na potrzeby pracodawcy wymaga odrębnej zgody.

![Trzy skrzynki po lewej, lista wiadomości na środku i otwarty list po prawej](obrazy/poczta.png)

*Wszystkie zrzuty przedstawiają interfejs programu na przykładowych danych. Adresy i korespondencja są fikcyjne.*

## Pierwsze uruchomienie

1. Na [stronie wydania](https://github.com/lukaszholla-stack/velmont-mail/releases/latest) rozwiń **Assets** i pobierz plik z końcówką **x64-setup.exe**. Plik `latest.json` służy wyłącznie do aktualizacji.
2. Sprawdź, czy instalator pochodzi z tego repozytorium. Windows może wyświetlić ostrzeżenie o nieznanym wydawcy. Instalator nie ma podpisu Authenticode. Podpis aktualizacji weryfikuje Velmont Mail.
3. Uruchom instalator i otwórz **Pocztę** z menu Start. Kliknij dostawcę lub **Inna skrzynka**. Podaj adres i nazwę, którą zobaczysz tylko u siebie, np. „Dom”. Nazwę nadawcy dla odbiorców ustawiasz osobno.
4. Zaloguj się zgodnie z instrukcją dostawcy. Przy włączonej weryfikacji dwuetapowej może być potrzebne hasło aplikacji. Jeśli Poczta nie znajdzie serwerów, wpisz ustawienia IMAP i SMTP w **Więcej ustawień**.

Masz już Pocztę lub Velmont Mail? Przy uruchomieniu program sprawdza dostępność aktualizacji. Możesz też otworzyć **Ustawienia → O programie**. Przed aktualizacją zapoznaj się z [warunkami od wersji 0.13.0](LICENSE.txt).

Jeśli wersja 0.12 zamyka się podczas aktualizacji, pobierz najnowszy instalator z **Assets** i uruchom go ręcznie. Zamknij wcześniej program także przy zegarze. Nie odinstalowuj go ani nie usuwaj danych skrzynek. Od wersji 0.13.3 program czeka na potwierdzenie startu instalatora. W razie problemu dzienniki znajdziesz w folderze `%LOCALAPPDATA%\VelmontMail` jako `updater.log` i `update-install.log`.

## Jak szybciej znaleźć wiadomość

Wpisz fragment tematu w polu u góry. Naciśnij **Enter**, aby rozszerzyć wyszukiwanie na skrzynkę. Możesz też użyć filtrów, np. `od:pracownia`, `temat:zaproszenie` lub `po:2026-01-01`. Skrót **Ctrl + K** otwiera listę poleceń.

Jeśli wiesz tylko, że szukasz pliku, otwórz **Załączniki**. W widoku **Miejsce** sprawdzisz, które wiadomości zajmują najwięcej przestrzeni. Przy długiej korespondencji możesz rozwinąć rozmowę i odpowiedzieć pod ostatnim listem.

## Twoje skrzynki, Twoje kolory

Przeciągnij kafelek na miejsce innej skrzynki. W **Ustawienia → Skrzynki** wybierz **Zmień ikonę i kolor**. Do wyboru jest inicjał, 20 ikon, 6 kolorów oraz własne zdjęcie lub logo w formacie PNG, JPG lub WebP do 10 MB.

![Zmiana ikony i koloru skrzynki oraz wybór własnego zdjęcia](obrazy/ikony.png)

W **Ustawienia → Wygląd** znajdziesz 12 jasnych i 12 ciemnych motywów. Możesz też wybrać **Jak w Windows**. Kolor przycisków zmienisz niezależnie od tła.

![Skrzynka w ciemnym motywie Bór](obrazy/noc.png)

<details>
<summary>Zobacz wszystkie 24 motywy</summary>

![Galeria motywów i kolory akcentów](obrazy/motywy.png)

</details>

## Poczta bez internetu

W **Ustawienia → Ogólne → Biblioteka offline** wybierz skrzynkę, rozwiń **Foldery i limit miejsca**, zaznacz foldery i kliknij **Pobierz wybrane foldery**. Domyślny limit to 1024 MB na skrzynkę. Powtórz pobieranie przed wyjazdem, aby dodać nowe listy.

![Wybór folderów, limitu pamięci i wyszukiwanie w bibliotece offline](obrazy/offline.png)

W bibliotece przeszukasz pobrane treści, tematy, adresy, nazwy folderów i załączników. Wyszukiwanie nie obejmuje treści dokumentów w załącznikach. Kopie pozostają na komputerze po usunięciu wiadomości z serwera. Obniżenie limitu nie kasuje istniejących kopii.

## Archiwa Outlooka, kontakty i Exchange

Wszystkie trzy widoki otworzysz w **Ustawienia → Ogólne** lub z ekranu powitalnego.

| Widok | Jak zacząć |
|---|---|
| Archiwa Outlooka | Zamknij Outlooka. W Eksploratorze plików skopiuj ścieżkę do kopii PST lub OST i wklej ją w oknie importu. Program czyta plik lokalnie. OST może zawierać tylko część skrzynki. |
| Książka adresowa | Wybierz Google, Microsoft lub CardDAV. Po połączeniu kliknij **Synchronizuj**, aby pobrać zmiany. Nowy kontakt lub zmiany imienia, nazwiska i głównego adresu wyślesz przyciskiem **Zapisz na serwerze**. |
| Exchange Online | Podaj adres i identyfikator aplikacji Microsoft. W osobnym oknie możesz przeglądać foldery, czytać wiadomości, pobierać załączniki oraz wysyłać wiadomości tekstowe do jednego odbiorcy. |

**Przed połączeniem** sprawdź, czy administrator zezwala na dostęp do Microsoft Graph. Dla poczty potrzebne są uprawnienia delegowane `User.Read`, `Mail.Read` i `Mail.Send`, a dla kontaktów `User.Read` i `Contacts.ReadWrite`. Rejestracja aplikacji klasycznej powinna obsługiwać powrót na `http://localhost`. Google wymaga osobnej zgody na kontakty. Dla CardDAV potrzebujesz pełnego adresu HTTPS książki, loginu i hasła aplikacji.

**Ograniczenia wersji 0.13.0**. Połączenia książki adresowej i Exchange są sesyjne. Zamknięcie ich okna kończy sesję. Import służy do czytania korespondencji i nie zastępuje kopii zapasowej. Zachowaj oryginał. Uszkodzone elementy, niektóre załączniki osadzone i duże wiadomości mogą zostać pominięte. Przed użyciem na ważnych danych sprawdź wynik na małej próbce.

## Prywatność i kod

Program łączy się bezpośrednio z wybranymi usługami. Windows szyfruje bibliotekę dla bieżącego użytkownika. Szczegóły dotyczące danych, uprawnień i usuwania kopii znajdziesz w [polityce prywatności](PRYWATNOSC.md).

Repozytorium udostępnia instalator i dokumentację. **Kod źródłowy Poczty pozostaje zamknięty.** [Licencja](LICENSE.txt) zabrania kopiowania własnego kodu programu i jego chronionych fragmentów poza dozwolonym zakresem. Możesz udostępniać link do oficjalnego wydania.

Do odczytu plików Outlooka używamy [mailcraft-pst z projektu MailCraft](https://github.com/ZIDAN44/mailcraft/tree/v0.46.0/crates/pst) na [licencji MIT](MailCraft-LICENSE.txt). Zewnętrzne składniki zachowują własne licencje.

