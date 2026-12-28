**[Polski](README.md) · English**

# Velmont Mail by LukaHo for Windows

Read several inboxes in one window. Switch from a combined inbox to a single account and its folders, or download selected messages and attachments before a trip. **The application interface is in Polish.** Polish menu labels below match what you will see on screen.

**[Download for Windows x64](https://github.com/lukaszholla-stack/velmont-mail/releases/latest)** · [Release history](https://github.com/lukaszholla-stack/velmont-mail/releases) · [Privacy](PRYWATNOSC.md) · [License](LICENSE.txt)

**Free for personal use only.** Business use, professional use and use on behalf of an employer require separate permission.

![Three accounts, an inbox and a message preview](obrazy/poczta.png)

*Screenshots show the application interface with fictional accounts and sample messages.*

## Install and connect an account

1. Open the [latest release](https://github.com/lukaszholla-stack/velmont-mail/releases/latest). Under **Assets**, download the file ending in **x64-setup.exe**. The app uses `latest.json` for updates.
2. Check that the installer came from this repository. Windows may show an unknown publisher warning because the installer does not have an Authenticode signature. The built-in updater verifies update signatures separately.
3. Run the installer and open the app from Start. Choose a provider or **Inna skrzynka** for another account. Enter your email address and a private label for the account. You can set your outgoing sender name separately.
4. Follow your provider's sign-in instructions. Some providers require an app password when two-step verification is enabled. If automatic setup fails, enter your IMAP and SMTP settings under **Więcej ustawień**.

Already installed? The app checks for updates at startup. To check manually, go to **Ustawienia → O programie**. Review the [license starting with version 0.13.0](LICENSE.txt) before updating.

If version 0.12 closes during an update, download the latest installer from **Assets** and run it manually. First quit the app from the system tray too. Keep the existing installation and account data. Starting with 0.13.3, the app waits for the installer to confirm startup. If an update fails, look for `updater.log` and `update-install.log` in `%LOCALAPPDATA%\VelmontMail`.

## Find a message

Type part of the subject to filter the current list. Press **Enter** to search the mailbox. Try `od:alex` for the sender, `temat:invoice` for a subject or `po:2026-01-01` for a date. **Ctrl + K** opens the command menu.

Choose **Załączniki** to browse attachments or **Miejsce** to see which messages take up the most space. Expand a conversation to see previous replies and respond below the last message.

## Make each account easy to recognise

Drag one account tile onto another to reorder them. In **Ustawienia → Skrzynki**, choose **Zmień ikonę i kolor**. Use an initial, one of 20 icons and six colours, or a PNG, JPEG or WebP image up to 10 MB.

![Account icon and colour picker with a custom image option](obrazy/ikony.png)

Under **Ustawienia → Wygląd**, choose from 12 light and 12 dark themes. Select **Jak w Windows** to follow your system settings. You can change the accent colour independently.

![The inbox with the dark forest theme](obrazy/noc.png)

<details>
<summary>Preview all 24 themes</summary>

![Theme gallery and colour swatches](obrazy/motywy.png)

</details>

## Read mail offline

Go to **Ustawienia → Ogólne → Biblioteka offline**. Choose an account, expand **Foldery i limit miejsca**, select the folders and click **Pobierz wybrane foldery**. The default limit is 1024 MB per account. Repeat the download to include new mail.

![Choose folders and storage limits, then search offline](obrazy/offline.png)

Search downloaded message text, subjects, addresses, folder names and attachment names. Search does not cover the contents of attached documents. Deleting a message on the server or lowering the limit does not remove existing library copies.

## Outlook archives, contacts and Exchange

Open these tools from the welcome screen or **Ustawienia → Ogólne**.

| Tool | Getting started |
|---|---|
| Archiwa Outlooka | Close Outlook. Copy the path to a backup PST or OST file in File Explorer, then paste it into the import window. An OST file may contain only part of the mailbox. |
| Książka adresowa | Choose Google, Microsoft or CardDAV. Click **Synchronizuj** to fetch changes. Click **Zapisz na serwerze** to create a contact or update a first name, last name or primary email address. |
| Exchange Online | Enter your email and Microsoft application ID. Browse folders, read mail, save attachments or send a plain-text message to one recipient in a separate window. |

Microsoft Graph needs delegated permissions. Mail uses `User.Read`, `Mail.Read` and `Mail.Send`. Contacts use `User.Read` and `Contacts.ReadWrite`. Register a desktop client with `http://localhost` as its redirect URI. Your administrator may need to approve access. Google contacts require a separate consent step. For CardDAV, enter the full HTTPS address book URL, username and app password.

**Version 0.13.0 limitations**. Closing the address book or Exchange window ends that session. The Outlook importer is a reading tool. Keep your original archive. Corrupted items, some embedded attachments and large messages may be skipped. Test a small sample before relying on an import.

## Privacy and licensing

The app connects directly to the services you select. Windows encrypts library data for your user account. See the [privacy policy](PRYWATNOSC.md) for permissions and removal instructions.

This repository distributes the Windows installer and documentation. The application is closed source. The [Polish license](LICENSE.txt) prohibits copying proprietary code or protected portions of it outside the permitted scope. You may share a link to the official release.

Outlook file support uses [mailcraft-pst from MailCraft](https://github.com/ZIDAN44/mailcraft/tree/v0.46.0/crates/pst) under the [MIT license](MailCraft-LICENSE.txt). Third-party components retain their own licenses.

