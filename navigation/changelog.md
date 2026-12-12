# X50 Navigation 0.15.137

Добавлен прямой транспорт автолимитера через встроенный CAN ГУ (`x50_hu_can_svc`, порт `127.0.0.1:17502`) напрямую в ЭБУ двигателя EMS (`31 01 F0 10` с компенсацией +5% по приборке) без внешнего модуля `X50 Can Lim`. При активном маршруте и включённом автолимитере `X50 Navigation` автоматически берёт приоритет через `nav_claim`, а без маршрута уступает автоустановке из `X50 MCU`. Сохранены все функции `0.15.136` (включая обложки треков и миникарту IPK).


- Magisk module versionCode: 214
- SHA-256: `6e83b750be66e4af95948cea8f8126ad3d7812b35f5b846a722721e57be9c605`
- Module ZIP: https://raw.githubusercontent.com/AlteroAscension/x50-navigation-releases/main/navigation/releases/navigation-v0.15.137-hu-can-lim/x50-navigation-magisk-0.15.137-hu-can-lim.zip
