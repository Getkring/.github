<p align="center">
  <a href="https://getkring.com/en/"><img src="assets/banner.webp" alt="Kring: private location sharing for families. End-to-end encrypted, the server never sees where you are." width="100%"></a>
</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.getkring.app"><b>Google Play</b></a> ·
  <a href="https://apps.apple.com/app/id6835388164"><b>App Store</b></a> ·
  <a href="https://app.getkring.com">Web dashboard</a> ·
  <a href="https://getkring.com/en/">getkring.com</a> ·
  <a href="https://getkring.com/en/security/protocol/">Protocol</a> ·
  <a href="https://getkring.com/en/faq/">FAQ</a>
</p>

---

## Kring in one paragraph

Kring lets families and friends see where everyone is, get a heads-up when someone arrives home or at school, look back
on the day and send an SOS when it matters. Unlike most location apps, **Kring cannot see your location**: every phone
encrypts and signs what it sends with a key that only the members of a circle have, and the Kring server stores and
forwards ciphertext it cannot open. No ads, no trackers, no advertising IDs, and we never sell data.

<p align="center"><img src="assets/screens.webp" alt="Five Kring screens: live map, arrival alert, day timeline, SOS with crash detection, and the privacy screen" width="100%"></p>

## What it does

| Feature | What you get |
| --- | --- |
| **Live map** | Everyone in your circle on one map: walking, cycling, driving, on a train, flying or sailing, with battery level and an honest "last heard" for every dot. |
| **Circles** | Family, partner, friends, a travel group: every circle has its own key. Friends circles share an approximate location (about 2 km) by default. Android and iPhone in one circle. |
| **Places and alerts** | Arrival and departure alerts for home, school, work or the club. The phone detects them itself, so the server never needs to know where those places are. |
| **Your day** | A timeline of trips and stops with distance, speed and steps, and a replayable day recap. |
| **SOS and crash detection** | Hold the button and your whole circle gets your live location, battery and phone number. Crash detection while driving. **Free for everyone, always.** |
| **You stay in control** | Visible, approximate, arrivals only, hidden or paused, per circle. "About me" shows exactly who gets which alert about you. Children see in plain language what their parents see. |
| **Everywhere you are** | Android, iPhone, Wear OS and Apple Watch, CarPlay, and an end-to-end encrypted web dashboard. |

The core is free. [Pro Plus](https://getkring.com/en/features/) adds more circles, more places, longer history and the
3D day recap, and one subscription covers the whole circle. Pro Plus never starts with a trial that turns into a charge.

## How the privacy works

```text
  your phone                          Kring server                      your circle
  ----------                          ------------                      -----------
  location ──► pad + encrypt ──►  stores and forwards  ──► verify signature ──► decrypt
               (circle key)        ciphertext only          (signed roster)     (circle key)
               + Ed25519 signature  it never has the key
```

- **One key per circle, on the phones only.** Locations, places, names and messages are encrypted with
  XChaCha20-Poly1305 under a circle key. The server never receives that key.
- **A signed member list ("kringboek").** Every phone checks who is in the circle against a hash-chained,
  Ed25519-signed roster. The server stores it but cannot write or change it: a device that is quietly added, or a
  server that shows different people different lists, shows up on the phones themselves.
- **New key when someone leaves**, and a fresh key every 30 days. New phones on your number are announced to the circle.
- **Padding** so message sizes say little about what is inside.
- **A signed web dashboard**: every release is signed on a developer machine, the server has no signing key, and the
  browser checks the files against that signature.
- **Own servers and own maps in the EU**, under the GDPR. Map tiles reveal the area you look at, never your position.

What Kring can still see, and what it cannot protect against, is written down plainly in the threat model:
[how encrypted location sharing works](https://getkring.com/en/how-encrypted-location-sharing-works/) ·
[security and protocol](https://getkring.com/en/security/protocol/).

## Source code

The protocol and cryptography (the code that makes the claims above checkable) are being prepared for publication
under a **source-available** licence (FSL-1.1-ALv2, converting to Apache 2.0 after two years). When it is public it
will appear here, with the specification, the threat model and test vectors shared by the Dart, browser, Swift and
Kotlin implementations. Questions in the meantime: **opensource@getkring.com**.

## Security

Found a vulnerability? Please report it privately to **privacy@getkring.com**
([security.txt](https://getkring.com/.well-known/security.txt), [policy](https://github.com/Getkring/.github/blob/main/SECURITY.md)).
Do not open a public issue for it. Design flaws are as welcome as bugs.

## Contact

| For | Write to |
| --- | --- |
| Hello | [hello@getkring.com](mailto:hello@getkring.com) |
| Support | [support@getkring.com](mailto:support@getkring.com) |
| Privacy and security | [privacy@getkring.com](mailto:privacy@getkring.com) |
| Legal | [legal@getkring.com](mailto:legal@getkring.com) |
| Source code and protocol | [opensource@getkring.com](mailto:opensource@getkring.com) |

<sub>Made in the Netherlands. Kring is not affiliated with Apple, Google or any other location app.</sub>
