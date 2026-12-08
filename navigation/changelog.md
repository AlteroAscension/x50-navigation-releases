# X50 Navigation 0.15.135

- Обновлена политика автолимитера под быстрый режим `FastHold` платы ESP32-C5: расчётное время шага по умолчанию снижено с 600 до 250 мс (нижний порог 200 мс), дистанция заблаговременного снижения сокращена примерно вдвое.
- Все операции автолимитера через свойства `X50 Can Lim` теперь полностью пишутся в журнал поездки (`TripJournal`): запросы (`can_lim_property_request`), квитанции (`can_lim_property_receipt`), переходы фактического `0x28A` (`can_lim_observed`), решения политики (`can_lim_policy`) и ошибки/сбросы (`can_lim_fault`).
- Сохранены все улучшения 0.15.134 (200 мс обновление приборки IPK и 72 фоновых дорожных отрезка).


- Magisk module versionCode: 212
- SHA-256: `448bf9e0c868b6063d57390764fccf2b6d45b411b11cdfdd901e1037277c8557`
- Module ZIP: https://raw.githubusercontent.com/AlteroAscension/x50-navigation-releases/main/navigation/releases/navigation-v0.15.135-can-lim-fasthold/x50-navigation-magisk-0.15.135-can-lim-fasthold.zip
