# X50 Can Lim 0.3.9-fasthold

- Встроена новая прошивка ESP32-C5 с режимом `FastHold` (Уровень 1: удержание ±5 км/ч при |Δ| ≥ 7 + Уровень 2: быстрые шаги ±1 км/ч через +1…15 мс после штатного `0x283` от BCM).
- Добавлен `updateJson` для последующих онлайн-обновлений модуля через Magisk.
- Встроенный образ C5 (`assets/board-c5/flash.bin`) SHA-256: `a4620b4f71aba1717b0d26ea39e72b1fb0a88442bb3469ec3fc22a6cc7770783`

- Magisk module versionCode: 18
- SHA-256: `5483bc38a827cd16cb02bb2613d993c5b10f04bd5c15919b6c08b2aaf7e5c7f8`
- Module ZIP: https://raw.githubusercontent.com/AlteroAscension/x50-navigation-releases/main/can-lim/releases/can-lim-v0.3.9-fasthold/x50-can-lim-magisk-0.3.9-fasthold.zip
