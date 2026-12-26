# relapse-host-autoload

PS5 exploit host by **Edigax**, powered by [Wobkot](https://github.com/ufm42/wobkot) (Relapse) with built-in **AppCache offline caching** — PS5 firmware **3.00 – 13.60** (including **10.60** and **11.40**, and works offline once cached).

One page, one button, one outcome:

```
Jailbreak  ->  relapse chain (WebKit bug + kernel exploit + elfldr on 127.0.0.1:9021)
           ->  automatically sends the PS5 WebKit Autoloader installer to 9021
           ->  done. nothing else happens
```

The autoloader installer is [itsPLK's PS5 WebKit Autoloader](https://github.com/itsPLK/ps5-webkit-autoloader). It opens the browser to cache the autoloader page and creates a **WebKit Autoloader** app on the homescreen — after that you launch the jailbreak from the homescreen shortcut and no longer need this page: **reboot once after a successful install, then launch WebKit Autoloader from the homescreen.**

## Hosting

Static site — hosted free on GitHub Pages.

**Live page:** <https://edigax.github.io/relapse-host-autoload/>
**Short URL:** <http://tiny.cc/relapse>

### Use it on a PS5 (quick steps)

1. On the PS5, open this page in **Settings → User's Guide** (via DNS redirect) or WebKit browser — the **Cache** pill automatically caches the host via **AppCache** (`cache.appcache`) so subsequent launches work offline.
2. Wait until the **Cache** pill shows `Ready offline` (optional on first run; required before disconnecting network).
3. Press **Jailbreak** and don't touch the console. Once `elfldr` starts on `127.0.0.1:9021`, the host automatically sends `wkal-installer.elf`, which creates the **WebKit Autoloader** app on the homescreen. Reboot once and launch it from there.

## Files

| path | purpose |
| --- | --- |
| `index.html` | landing page: firmware readout, AppCache status pill + jailbreak button |
| `relapse.html` | run page: Wobkot Relapse chain, then auto-sends the autoloader installer |
| `cache.appcache` | HTML5 AppCache manifest covering pages, `src/` scripts, and `payloads/` for offline launches |
| `src/` | latest upstream `ufm42/wobkot` WebKit/kernel modules (`3.00 – 13.60`) |
| `payloads/elfldr-ps5-1360.elf` | ELF loader the kernel handoff brings up on port 9021 |
| `payloads/kexp_2026_05_25.bin` | kernel shellcode for the kexp handoff |
| `payloads/wkal-installer.elf` | vendored WebKit Autoloader installer (stable filename) |
| `payloads/wkal-manifest.json` | version + sha256 of the vendored installer |
| `LICENSE` | GPL-3.0 — license of the vendored WebKit Autoloader installer, kept so redistribution is compliant |
| `.github/workflows/update-autoloader.yml` | daily cron: pulls the latest **stable** WebKit Autoloader release from itsPLK, bumps the vendored ELF + manifest, and refreshes `cache.appcache` |

## Notes

- The `src/` exploit runtime matches upstream `ufm42/wobkot` (`a1d5b0a`+ offline Relapse fix included); custom host handoff lives in `relapse.html` (auto-sending `wkal-installer.elf` instead of a payload menu).
- Both `index.html` and `relapse.html` reference `manifest="cache.appcache"`, allowing PS5 WebKit to cache the full host locally for offline use.
- The workflow tracks stable releases only — pre-releases (e.g. `v0.7.0-prerelease-2`) are ignored. Manual trigger available (`workflow_dispatch`).
- For questions about the autoloader's own options (`autoload.txt`, Payload Manager), see the [upstream readme](https://github.com/itsPLK/ps5-webkit-autoloader#how-to-use).

## Credits

- **Host by [Edigax](https://github.com/Edigax)** — this hosted build (gradient UI, AppCache offline caching, autoloader auto-send)
- **[ufm42](https://github.com/ufm42)** — [Wobkot](https://github.com/ufm42/wobkot)
- **[soniciso1](https://github.com/soniciso1)** & contributors — [Relapse](https://github.com/soniciso1/relapse)
- **[itsPLK](https://github.com/itsPLK)** — [PS5 WebKit Autoloader](https://github.com/itsPLK/ps5-webkit-autoloader) (GPL-3.0; the vendored installer ELF is distributed with source link + license notice)
- **[jordyidk](https://github.com/jordyidk)** — [slopkit / Poops](https://github.com/jordyidk/slopkit)
- **[john-tornblom](https://github.com/john-tornblom)** — [ps5-payload-sdk](https://github.com/ps5-payload-dev/sdk) and [elfldr](https://github.com/ps5-payload-dev/elfldr)
- Full scene credit list on the landing page.

---

## Support My Work

If this project helped you or saved you time, you can support ongoing development and hardware testing:

| 🇮🇳 India | 🌍 International |
| :---: | :---: |
| <a href="https://buymeachai.ezee.li/Edigax"><img src="https://buymeachai.ezee.li/assets/images/buymeachai-button.png" height="44" alt="Buy Me A Chai (India)" /></a> | <a href="https://buymeacoffee.com/amithedigax"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" height="44" alt="Buy Me A Coffee (International)" /></a> |
| **[Buy Me A Chai](https://buymeachai.ezee.li/Edigax)** &mdash; For Indian users | **[Buy Me A Coffee](https://buymeacoffee.com/amithedigax)** &mdash; For International users |

---

## Disclaimer

For research and development purposes only, on consoles you own. The developers are not responsible for any damage, data loss, or consequences resulting from the use of this software.
