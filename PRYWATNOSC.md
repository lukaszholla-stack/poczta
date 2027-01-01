# Polityka prywatności programu Velmont Mail by LukaHo

Obowiązuje od 28 grudnia 2026. English version below.

Velmont Mail to klient poczty dla Windows. Działa na Twoim komputerze. Autor nie prowadzi żadnego serwera dla tego programu i nie dostaje Twoich wiadomości, haseł, kontaktów ani statystyk. W programie nie ma reklam ani śledzenia.

## Z czym łączy się program

- **Twoja skrzynka pocztowa**: pobieranie, porządkowanie i wysyłanie wiadomości, które zlecasz.
- **Wyszukiwanie serwera poczty**: przy dodawaniu skrzynki program pyta o ustawienia spis Thunderbirda i serwery Twojej domeny. Wysyła tylko domenę (część adresu po @).
- **Google**: tylko gdy sam klikniesz logowanie lub połączenie (szczegóły niżej).
- **Microsoft** obsługuje logowanie do Outlooka i Hotmaila. Po połączeniu z Exchange Online program odczytuje profil i pocztę oraz wysyła wybrane wiadomości przez Microsoft Graph. Książkę adresową łączysz osobno.
- **Microsoft i CardDAV** udostępniają kontakty, gdy połączysz książkę adresową. Zapisanie nowego lub zmienionego wpisu wysyła go do wybranej usługi.
- **KSeF (Ministerstwo Finansów)**: pobieranie Twoich faktur, gdy podasz token.
- **GitHub**: sprawdzanie i pobieranie nowych wersji programu.
- **Mozilla (twórca Firefoksa)**: pobranie słownika do tłumaczenia, gdy sam o to poprosisz. Tłumaczy Twój komputer; treść wiadomości nigdzie nie jest wysyłana.
- **Obrazy z internetu w wiadomościach**: są zablokowane, dopóki nie zgodzisz się na ich pokazanie.

## Dane z konta Google

Program prosi tylko o to, czego używasz:

- **Gmail** (`https://mail.google.com/`): czytanie, wysyłanie, przenoszenie i oznaczanie wiadomości w programie.
- **Kalendarz** (`calendar.events`): pokazywanie, dodawanie, zmienianie i usuwanie wydarzeń, które wybierzesz.
- **Zdjęcie i adres konta** (`userinfo.profile`, `userinfo.email`): zdjęcie konta jako ikona skrzynki, gdy logujesz się przez Google albo sam klikniesz „Pobierz zdjęcie konta”. W przypadku Microsoftu program prosi o `User.Read` i pobiera tylko zdjęcie.
- **Kontakty, tylko odczyt** (`contacts.readonly`, `contacts.other.readonly`): zdjęcia nadawców przy wiadomościach.
- **Książka adresowa** wymaga osobnej zgody na odczyt adresu konta (`userinfo.email`) i dostęp do kontaktów (`contacts`). Program pobiera kontakty do podpowiedzi i zapisuje na koncie wpisy, które dodasz lub zmienisz. Nie usuwa kontaktów z serwera.

Dane przechodzą bezpośrednio między Twoim komputerem a Google. Autor ich nie widzi. Nie są sprzedawane, przekazywane innym, używane do reklam ani do uczenia sztucznej inteligencji.

Korzystanie przez Velmont Mail z informacji otrzymanych z interfejsów API Google jest zgodne z [zasadami dotyczącymi danych użytkownika w usługach interfejsów API Google](https://developers.google.com/terms/api-services-user-data-policy), w tym z wymaganiami ograniczonego użycia (Limited Use).

## Co zostaje na Twoim komputerze

Kopie offline, importowane wiadomości Outlooka z załącznikami oraz kontakty pobrane przez książkę adresową są szyfrowane przez Windows. Import nie zmienia oryginalnego pliku PST ani OST. Usunięcie listu z serwera nie usuwa jego kopii z biblioteki. Po zamknięciu programu możesz usunąć bibliotekę z folderu `%APPDATA%\ProgramPocztowy\biblioteka`, a pobrane podpowiedzi z plików `adresy.dat` i `adresy.bak` w folderze danych.

- Hasła i klucze logowania: w Menedżerze poświadczeń Windows albo zaszyfrowane przez Windows dla Twojego konta.
- Lista skrzynek, ustawienia i pamięć pobranych wiadomości: w folderze danych programu. Pamięć wiadomości, rachunki, szkice i reguły są zaszyfrowane przez Windows dla Twojego konta. Ustawienia i adresy osób, z którymi piszesz (do podpowiedzi), leżą obok bez szyfrowania.

## Jak usunąć dane

- Odłączenie skrzynki w programie usuwa z komputera jej pamięć, klucze logowania, rachunki, szkice i reguły. Wiadomości na serwerze zostają.
- Dostęp do konta Google cofniesz na <https://myaccount.google.com/permissions>.

## Kontakt i zmiany

Adres kontaktowy jest widoczny na ekranie zgody Google. Zmiany tej polityki pojawią się na tej stronie z nową datą.

---

# Privacy policy of Velmont Mail by LukaHo

Effective 28 December 2026.

Velmont Mail is an email client for Windows. It runs on your computer. The author runs no server for it and does not receive your messages, passwords, contacts or usage data. The program has no ads and no tracking.

## What the program connects to

- **Your mailbox**: to fetch, organise and send the messages you ask for.
- **Mail server lookup**: when you add a mailbox, the program asks the Thunderbird directory and your domain's servers for settings. Only the domain (the part after @) is sent.
- **Google**: only when you click to sign in or connect (details below).
- **Microsoft** handles Outlook and Hotmail sign-in. When you connect Exchange Online, Microsoft Graph provides profile and mail access and sends messages at your request. Address book access is separate.
- **Microsoft and CardDAV** provide contacts when you connect an address book. Saving a new or edited entry sends it to the selected service.
- **KSeF (Polish Ministry of Finance)**: to fetch your invoices if you provide a token.
- **GitHub**: to check for and download new versions.
- **Mozilla (maker of Firefox)**: to download a translation dictionary when you ask for it. Translation runs on your computer; message content is never sent anywhere.
- **Remote images in messages**: blocked until you agree to show them.

## Google account data

The program asks only for what you use:

- **Gmail** (`https://mail.google.com/`): reading, sending, moving and labelling messages in the program.
- **Calendar** (`calendar.events`): showing, adding, changing and deleting events you choose.
- **Account photo and address** (`userinfo.profile`, `userinfo.email`): the account photo as the mailbox icon, when you sign in with Google or click to fetch it. For Microsoft the program asks for `User.Read` and downloads only the photo.
- **Contacts, read only** (`contacts.readonly`, `contacts.other.readonly`): sender photos next to messages.
- **Address book** requests separate consent for your account email (`userinfo.email`) and contacts (`contacts`). The app downloads contacts for suggestions and writes entries you create or edit. It does not delete contacts on the server.

Windows encrypts offline copies, imported Outlook mail and attachments, and downloaded address book entries. Import leaves the original PST or OST unchanged. Removing a message from the server does not delete its library copy. After closing the app you can remove the library in `%APPDATA%\ProgramPocztowy\biblioteka` and the downloaded suggestions in `adresy.dat` and `adresy.bak` in the data folder.

Data travels directly between your computer and Google. The author cannot see it. It is not sold, shared with others, used for advertising or used to train artificial intelligence.

Velmont Mail's use of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## What stays on your computer

- Passwords and sign-in keys: in Windows Credential Manager, or encrypted by Windows for your account.
- Mailbox list, settings and the cache of downloaded messages: in the program's data folder. The message cache, bills, drafts and rules are encrypted by Windows for your account. Settings and addresses of people you write to (for suggestions) are stored next to them unencrypted.

## How to delete data

- Disconnecting a mailbox in the program removes its cache, sign-in keys, bills, drafts and rules from the computer. Messages on the server stay.
- You can revoke access to your Google account at <https://myaccount.google.com/permissions>.

## Contact and changes

The contact address is shown on the Google consent screen. Changes to this policy will appear on this page with a new date.
