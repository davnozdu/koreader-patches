# KOReader user patches

[![GitHub Sponsors](https://img.shields.io/badge/GitHub%20Sponsors-%D0%BE%D1%82%20%245-EA4AAA?labelColor=24292f&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/davnozdu) [![PayPal](https://img.shields.io/badge/PayPal-%D0%BF%D0%BE%D0%B4%D0%B4%D0%B5%D1%80%D0%B6%D0%B0%D1%82%D1%8C%20%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82-00457C?labelColor=0070ba&logo=paypal&logoColor=white)](https://paypal.me/davnozdu) [![ЮMoney](https://davnozdu.github.io/support/badges/yoomoney.svg)](https://yoomoney.ru/to/41001241988579)

Small [user patches](https://koreader.rocks/user_guide/#L2-userpatches) for KOReader. No need to rebuild KOReader.

## Patches

| File | What it does |
|------|--------------|
| `2-network-check-fallback.lua` | KOReader checks for Internet access by resolving only `dns.msftncsi.com`. If your DNS blocks that domain (Pi-hole, AdGuard, some routers and ISPs), KOReader keeps asking you to turn on Wi-Fi even though you're connected. This patch keeps the original check and falls back to a few other hostnames. |
| `2-android-skip-background-repaint.lua` | Android only. While KOReader is minimized, widgets that update on a timer (such as the [Audiobook Read-Along](https://github.com/davnozdu/audiobook.koplugin) highlight) keep re-rendering the page for a window that isn't there (`cannot blit: no window` in logcat). This patch skips those repaints and does one full repaint when you return to the app. |

## Install

Copy the `.lua` files into the `patches` folder of your KOReader data directory, then restart KOReader:

| Platform | Folder |
|----------|--------|
| Android | `/sdcard/koreader/patches/` |
| Kobo | `.adds/koreader/patches/` |
| Kindle | `koreader/patches/` |

You can switch individual patches on or off in **Tools → More tools → Patch management**.

Note: user patches are disabled in the F-Droid build of KOReader.

## Поддержать проект

Проект делается в свободное время и бесплатно. Если он сэкономил вам время — можно отблагодарить:

[![GitHub Sponsors](https://img.shields.io/badge/GitHub%20Sponsors-%D0%BE%D1%82%20%245-EA4AAA?labelColor=24292f&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/davnozdu) [![PayPal](https://img.shields.io/badge/PayPal-%D0%BF%D0%BE%D0%B4%D0%B4%D0%B5%D1%80%D0%B6%D0%B0%D1%82%D1%8C%20%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82-00457C?labelColor=0070ba&logo=paypal&logoColor=white)](https://paypal.me/davnozdu) [![ЮMoney](https://davnozdu.github.io/support/badges/yoomoney.svg)](https://yoomoney.ru/to/41001241988579)

Спонсорство по желанию: код и релизы остаются открытыми для всех.
