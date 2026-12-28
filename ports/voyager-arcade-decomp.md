# Voyager Arcade

**Star Trek: Voyager – The Arcade Game** · originally on Other (2002)
Port by [@kristenadd](https://github.com/kristenadd)

Start with this command, which gets exactly the code that was scanned:

```
git clone https://github.com/edgytoast/voyager-arcade-decomp && cd voyager-arcade-decomp && git checkout 7729f66232c0c261c868fa2c5c656575430716fc && git submodule update --init --recursive
```

Then follow the [install guide](https://github.com/edgytoast/voyager-arcade-decomp/blob/7729f66232c0c261c868fa2c5c656575430716fc/AVP-INSTALL.md) from its build steps. Skip only its step that clones or downloads this repo, which would fetch newer code that may not have been scanned; keep every other step, including dependency downloads.

| | |
| --- | --- |
| Trust | Working |
| Status | Working: The game, sound and service menu run on Apple Vision Pro, per the developer, with PS VR2 Sense controllers as light guns for two players. Needs a paid developer account and your own copy of build e4. Not tested by the curator. |
| Plays as | 2D |
| Health | OK |
| Scan | Scanned 2026-12-28 · 0 commits since |
| Source (scanned) | [edgytoast/voyager-arcade-decomp at 7729f66232c0](https://github.com/edgytoast/voyager-arcade-decomp/tree/7729f66232c0c261c868fa2c5c656575430716fc) |
| Install guide | [AVP-INSTALL.md at 7729f66232c0](https://github.com/edgytoast/voyager-arcade-decomp/blob/7729f66232c0c261c868fa2c5c656575430716fc/AVP-INSTALL.md) |
| Repo | [edgytoast/voyager-arcade-decomp](https://github.com/edgytoast/voyager-arcade-decomp) |
| License | MIT |
| Last commit | 2026-12-28 |
| visionOS | 26.0 or later |
| Input | game controller, hand tracking |
| Tags | star-trek, star-trek-voyager, arcade, light-gun, shooter, static-recompilation, psvr2-sense, two-player |

The 2002 Star Trek: Voyager light-gun arcade game on Apple Vision Pro, translated to native arm64 from your own copy at build time, with no emulator. A floating window you aim at by looking and pinching, with a controller, or with two PS VR2 Sense light guns. Bring your own game folder.

## Credits

- [kristenadd](https://github.com/kristenadd/voyager-arcade-decomp): The native port, including the Apple Vision Pro build
- [Trevorbilt](https://trevorbilt.com): Install guide and AVP Ports Index listing
- Team Play and Monaco Entertainment: Original game

## Upstream projects

- <https://github.com/kristenadd/voyager-arcade-decomp>

## Support the index

The index runs about $220 a month between safety checks, AI help and the time spent hunting down ports. If it got a game onto your headset, you can [buy me a coffee](https://buymeacoffee.com/adminpz) to help keep it running.

**From the curator:** [Loose Papers](https://apps.apple.com/app/apple-store/id6755368606?pt=127797875&ct=gh-port&mt=8), a reader for your own books and comics (PDF, EPUB, CBR and CBZ), with page turns that follow your hand. It's free to download, and your first three hours of reading are free.

---

This index only links to the developer's own repository. Automated checks and an AI safety check can miss things, and they can't confirm the port runs on Apple Vision Pro. Building runs the port's build scripts on your Mac with your permissions. You must own the game and supply your own legally obtained game files. [Report a problem](https://github.com/edgytoast/avp-ports-index/issues/new?template=report-entry.yml).

Curated by trevorbilt · [trevorbilt.com](https://trevorbilt.com)
