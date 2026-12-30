# Tern for Mac

**One mailbox. Unlimited identities.** Give every address its own inbox and reply from the right one automatically.

Connect your mailbox, then use **Tern → Set Up Inboxes…**. Choose addresses from recent mail or paste a list. Give each domain a sending service or mark it receive-only. Use the same Cloudflare login across authorized domains.

[Download Tern for Apple silicon](https://github.com/lklynet/tern-releases/releases/latest/download/Tern-macOS-arm64.zip) · [All builds](https://github.com/lklynet/tern-releases/releases) · [Tern for Mac](https://lklynet.github.io/tern-releases/)

Tern is a developer preview for **macOS 15 or later**. Unzip the download, move Tern to Applications, and open it. Try **Explore a sample inbox** before connecting a disposable test account. Check the release notes for the Apple signing status. macOS may block previews that haven't been notarized.

**Upgrading from Preview 24 or earlier?** Choose **File → Back Up Library** before updating. The new app uses library format 40. Older previews can’t open the upgraded library.

![Tern showing personal, studio and shop inboxes](docs/inbox-colors.png)

In the regular window, choose **Tern → Check for Updates…** or leave **Automatically Check for Updates** on. Tern checks at launch and hourly. It asks before installing and restarting. No GitHub account is needed.

Each ZIP has a SHA-256 checksum and a detached signature. Tern verifies the signature using its embedded public key before extracting an update. To verify manually, download the ZIP and its `.sig` file into the same folder as [update-public.pem](update-public.pem) and run

```sh
openssl dgst -sha256 -verify update-public.pem -signature Tern-macOS-arm64.zip.sig Tern-macOS-arm64.zip
```
