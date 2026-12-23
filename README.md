## Project Solutions

https://github.com/user-attachments/assets/80b633d8-9043-451a-a84d-d1262d6af5e1

I'm an anonymous developer building a small library of privacy-first apps. There's no company behind this and no name attached to it, just software that keeps your data on your side.

### How the apps work

Every app here is built the same way. Anything that leaves your device is encrypted on it first. There are no accounts and no servers of mine, so either you run your own or the app doesn't need one. Nothing tracks you, and there are no ads. Hidden data like photo metadata gets stripped out.

All of it is free and public. Once you've downloaded an app it's yours, and I can't change it, read what's in it or switch it off. Updates are optional. You don't even need the latest one: old versions stay usable, and the one you have keeps working.

### The apps

| App | What it does | Platform | Version |
|---|---|---|---|
| [Solutions Hub](#solutions-hub) | All the apps on your computer in one window | Windows, Linux | 0.3 beta |
| [Vault](#vault) | A crypto wallet where the keys stay on your computer | Windows, Linux | 1.0 beta |
| [Snicker](#snicker) | Private chat on servers you own | Android, and desktop through Solutions Hub | 0.15 beta |
| [Scrubber](#scrubber) | Removes metadata from photos, videos and documents | Android, and desktop through Solutions Hub | 0.10 beta |
| [Lockbox](#tools-for-solutions-hub) | Locks any file with a password | Windows, Linux, in Solutions Hub | 1.0 |
| [Cipher](#tools-for-solutions-hub) | Scrambles a message so only someone with the password can read it | Windows, Linux, in Solutions Hub | 1.0 |
| [Checksum](#tools-for-solutions-hub) | Checks a download is the real file | Windows, Linux, in Solutions Hub | 1.0 |
| [Authenticator](#tools-for-solutions-hub) | Two-factor sign-in codes kept on your computer | Windows, Linux, in Solutions Hub | 1.0 |
| [Passwords](#tools-for-solutions-hub) | Strong passwords and passphrases, and a strength checker | Windows, Linux, in Solutions Hub | 1.0 |
| [QR](#tools-for-solutions-hub) | Makes QR codes, and reads the one in any picture | Windows, Linux, in Solutions Hub | 1.0 |
| [Splitter](#tools-for-solutions-hub) | Splits a recovery phrase or secret into parts | Windows, Linux, in Solutions Hub | 1.0 |

#### Solutions Hub

A desktop app for Windows and Linux that holds the apps in one window. You add only the ones you want, each from its own tile, and remove them just as easily. One password protects everything it keeps on your computer, it works offline, and it only updates when you ask it to, with every version signed.

It comes with Snicker and Scrubber.

Anyone can also make an app for the hub and share it from GitHub. Each one runs in a sandbox that keeps it away from your chats and files. See the [guide to making apps](https://github.com/Project-Solutions-2026/Solutions-Hub/blob/main/MAKING-APPS.md), or try [Notepad](https://github.com/Project-Solutions-2026/Notepad-Demo). Our own tools for the hub are listed [below](#tools-for-solutions-hub).

[Download](https://github.com/Project-Solutions-2026/Solutions-Hub/releases/latest) · [Repository](https://github.com/Project-Solutions-2026/Solutions-Hub) · [Discussions](https://github.com/Project-Solutions-2026/Solutions-Hub/discussions)

#### Vault

A crypto wallet for Windows and Linux, for Bitcoin, Litecoin, Dogecoin, Ethereum (with USDT and USDC) and Solana. The keys are made on your computer and never leave it, locked with their own password. You can back up the recovery phrase as words or BIP39 numbers, send and receive with QR codes, and use your own node instead of the public servers if you'd like.

Because it looks after money, all of Vault's code is public and open source under the MIT licence, so anyone can read and check it. If you used Vault inside Solutions Hub before, restore your recovery phrase in the new app and everything is the same.

[Download](https://github.com/Project-Solutions-2026/Vault/releases/latest) · [Code and guide](https://github.com/Project-Solutions-2026/Vault) · [Discussions](https://github.com/Project-Solutions-2026/Vault/discussions)

#### Snicker

A chat app for people who don't want their messages living on someone else's servers. You set up your own database (Supabase, Firebase, MongoDB, or a Raspberry Pi at home), hand out a join code, and chat with whoever you invite.

Messages, photos, videos and voice notes are encrypted on the phone before they're sent, so the server only ever holds data it can't read, even if you're the one running it. There's no phone number or email, just a username. Media stays on the phones in an encrypted store, photos have their metadata removed before they go anywhere, and screenshots are blocked inside the app.

You can be on several servers at once, each with its own username, and switch between them from the top of your chats. Notifications tell you which server a message came from, with optional instant notifications through a UnifiedPush app such as ntfy, so no Google services are involved. It also has group chats with owners and moderators, invite codes and QR codes, self-destructing messages, delete for everyone, a way to move everything to a new phone, blocking, and shadow bans for server owners. Link your phone to Solutions Hub and you can use it on your computer too, with the phone paused until you disconnect. The free tiers of Supabase, Firebase and MongoDB are plenty for a group of friends.

[Download](https://github.com/Project-Solutions-2026/Snicker-App/releases/latest) · [Setup guide](https://github.com/Project-Solutions-2026/Snicker-App) · [Discussions](https://github.com/Project-Solutions-2026/Snicker-App/discussions)

#### Scrubber

Photos, videos and documents carry more than most people realise: where a photo was taken, which phone took it, who wrote a document and how long they spent on it. Scrubber shows you what's in a file, strips it out, and gives you a clean copy to share or save.

It has no internet permission at all, so it couldn't upload your files even if it wanted to. Clean copies get random names, because a name like IMG_20261214_183212.jpg gives away the exact time a photo was taken. Your originals aren't touched.

It handles JPEG, PNG, WebP and HEIC photos, MP4, MOV and WebM video, PDFs, and Word, Excel, PowerPoint and OpenDocument files. There's also a blur tool for faces, number plates and text, and a check-only mode if you just want to see what a file gives away. On a computer, it's part of Solutions Hub.

[Download](https://github.com/Project-Solutions-2026/Scrubber-App/releases/latest) · [Repository and metadata guide](https://github.com/Project-Solutions-2026/Scrubber-App) · [Discussions](https://github.com/Project-Solutions-2026/Scrubber-App/discussions)

#### Tools for Solutions Hub

Small apps that run inside Solutions Hub. Each one works offline, never sends anything anywhere, and has all of its code public under the MIT licence. To add one, go to Home in the hub, choose Community app, then Add from GitHub, and paste its link.

- [Lockbox](https://github.com/Project-Solutions-2026/Lockbox) locks any file with a password before you store it or send it. Without the password, the locked file is just noise.
- [Cipher](https://github.com/Project-Solutions-2026/Cipher) scrambles a message with a password, so you can paste it into any chat, email or note and only the person with the password can read it.
- [Checksum](https://github.com/Project-Solutions-2026/Checksum) checks that a download is exactly the file that was published, and tells you in plain words whether it matches.
- [Authenticator](https://github.com/Project-Solutions-2026/Authenticator) keeps your two-factor sign-in codes on your computer, with no account or cloud sync. Backups are encrypted with a password you choose, and accounts can be moved across from Google Authenticator.
- [Passwords](https://github.com/Project-Solutions-2026/Passwords) makes strong random passwords and easy-to-remember passphrases, and shows roughly how long any password would take to guess. Nothing you make or check is saved.
- [QR](https://github.com/Project-Solutions-2026/QR) makes QR codes for links, Wi-Fi and contacts, and reads the QR code in any picture you choose, showing links in full before you open them.
- [Splitter](https://github.com/Project-Solutions-2026/Splitter) splits a recovery phrase or any secret into parts, so any few of them rebuild it and fewer show nothing. Keep the parts in different places, and losing one is no longer a disaster.

Lockbox, Cipher and Authenticator backups all use AES-256-GCM encryption, with the key made from your password. Authenticator's codes are saved inside the hub, encrypted with your hub password.

### A separate project

[Locked Community Channel](https://github.com/Project-Solutions-2026/LockedCommunity) is a separate project, not one of the privacy apps above. It's an invite-only community you host yourself, made as an alternative to chat platforms where posts can end up public or found by search engines. Members join with an invite code, read channels, post where the admin allows it, and reach staff through support tickets.

It isn't end-to-end encrypted, so a community's admin and whoever hosts it can read what's posted. That's why it isn't covered by the promises at the top of this page. Its code is published under the MIT licence, so anyone can check it, run it or change it.

### Support the project

Every app here is free, with no ads and no tracking. If you'd like to help keep them going, you can [donate in Bitcoin](https://github.com/Project-Solutions-2026/.github/blob/main/DONATE.md). It's always optional, and nothing is locked behind paying.

### What's next

More apps are on the way. If there's an app you use every day and wish was private, suggest it under [App requests](https://github.com/Project-Solutions-2026/Project-Solutions-2026/discussions).

Bug reports and ideas for an existing app go in that app's own Discussions. Please never post join codes, server keys or anything personal anywhere public.

*Your privacy. Our priority.*
