# NostrChat Privacy Policy

_Last updated: June 9, 2026_

NostrChat is a messaging client for the open nostr protocol. It is designed so that we, the developer, collect **no data about you whatsoever**.

## What we collect

Nothing. NostrChat has no servers, no accounts, no analytics, no advertising, no crash reporting, and no tracking of any kind. We never see your messages, your contacts, your keys, or your IP address.

## What stays on your device

- **Your private key**, generated on your device and stored in the iOS Keychain. It never leaves your device unless you explicitly export it.
- **Your message history**, cached locally so your conversations load instantly.

Deleting the app deletes this local data (your key may persist in the iOS Keychain per Apple's standard behavior until you sign out within the app first).

## What leaves your device

When you send a message, NostrChat encrypts it on your device (NIP-44: ChaCha20 with HMAC-SHA256 authentication) and wraps it in a NIP-17 "gift wrap" signed by a one-time random key, then publishes it to the **relays you configure** in Settings. Relays are independent third-party servers — by default damus.io, nos.lol, and primal.net, all of which you can remove or replace, including with a relay you run yourself.

Relays cannot read your message content, which is end-to-end encrypted, and cannot see who sent it: a gift-wrapped message reveals only the recipient's public key and an intentionally randomized timestamp. (Incoming messages from older clients using the legacy NIP-04 format additionally reveal the sender's public key to relays — that is a property of the sending client, not of NostrChat.)

## Third parties

NostrChat contains no third-party SDKs. Profile pictures are fetched directly from the URLs your contacts publish in their public nostr profiles.

## Children

NostrChat is not directed at children under 13.

## Changes

If this policy changes, the updated version will be posted at this URL with a new date.

## Contact

Questions: please open an issue on this repository.
