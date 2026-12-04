# zapret-discord-youtube-warp

Неофициальный форк [Flowseal/zapret-discord-youtube](https://github.com/Flowseal/zapret-discord-youtube) на базе **Zapret2 2.0.0**.

Менеджер службы и его интерфейс соответствуют оригинальному Flowseal 2.0.0. Дополнительные WARP и Minecraft-фильтры встроены непосредственно в стратегии и не имеют отдельных переключателей в `service.bat`.

[![Latest release](https://img.shields.io/github/v/release/MAKAKAIglitch/zapret-discord-youtube-warp?display_name=tag)](https://github.com/MAKAKAIglitch/zapret-discord-youtube-warp/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/MAKAKAIglitch/zapret-discord-youtube-warp/total)](https://github.com/MAKAKAIglitch/zapret-discord-youtube-warp/releases)
[![Stars](https://img.shields.io/github/stars/MAKAKAIglitch/zapret-discord-youtube-warp)](https://github.com/MAKAKAIglitch/zapret-discord-youtube-warp/stargazers)

**Загрузка:** [последний релиз](https://github.com/MAKAKAIglitch/zapret-discord-youtube-warp/releases/latest) · [все релизы](https://github.com/MAKAKAIglitch/zapret-discord-youtube-warp/releases) · [ZIP ветки main](https://github.com/MAKAKAIglitch/zapret-discord-youtube-warp/archive/refs/heads/main.zip)

## Что изменено относительно Flowseal 2.0.0

- **WARP UDP:** во всех стратегиях добавлены UDP-порты `500, 1701, 4500, 8095, 2408` в WinDivert port filter и отдельный профиль обработки.
- **Minecraft Java:** добавлен профиль TCP/25565 с фильтрацией по спискам IP/CIDR и доменов.
- **Minecraft domains:** перед запуском стратегии домены из `lists/minecraft-domains.txt` разрешаются в IP и сохраняются в `lists/minecraft-domains-resolved.txt`.
- **Оригинальный service.bat:** меню, управление службой, тесты, обновления и YouTube WS оставлены в стиле оригинального Flowseal.
- **Интерфейс менеджера:** используется оригинальный английский интерфейс Flowseal.

Дополнительные фильтры статические: они включены в стратегии и не переключаются из менеджера.

## Установка

1. Скачайте архив из [последнего релиза](https://github.com/MAKAKAIglitch/zapret-discord-youtube-warp/releases/latest).
2. Распакуйте его в отдельную папку, например `C:\\zapret`.
3. Запустите `service.bat` от имени администратора.
4. Откройте **Run Tests → Standard tests → All configs**, чтобы сравнить стратегии в своей сети.
5. Выберите **Install Service** и установите подходящую стратегию.

Для ручного запуска можно использовать отдельные `general*.bat`. Перед этим остановите установленную службу через **Remove Services**.

## Minecraft Java

Списки находятся в `lists/`:

- `minecraft-servers.txt` — IP-адреса и CIDR-подсети, по одному значению на строку.
- `minecraft-domains.txt` — домены серверов, по одному на строку.
- `minecraft-domains-resolved.txt` — автоматически создаваемый список IP-адресов доменов.

Добавьте адреса или домены в соответствующие файлы. При следующем запуске стратегии домены будут разрешены, а IP-адреса добавлены в профиль TCP/25565.

Текущий профиль ориентирован на стандартный Minecraft Java TCP/25565. Серверы с нестандартными портами требуют отдельного изменения стратегии.

## WARP

В стратегиях постоянно включены дополнительные UDP-порты:

`500, 1701, 4500, 8095, 2408`

Они добавлены в WinDivert port filter и отдельный UDP-профиль. Клиент Cloudflare WARP устанавливается отдельно: [официальная загрузка](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/download/).

## Обновления и источники

- Менеджер службы основан на [Flowseal/zapret-discord-youtube](https://github.com/Flowseal/zapret-discord-youtube).
- Ядро Zapret2 и Lua-компоненты происходят из [bol-van/zapret2](https://github.com/bol-van/zapret2).
- Проверяйте обновления форка на его [странице релизов](https://github.com/MAKAKAIglitch/zapret-discord-youtube-warp/releases).

## Лицензирование

Код форка распространяется по MIT — см. [LICENSE.txt](./LICENSE.txt). Лицензии сторонних компонентов находятся в [THIRD_PARTY_LICENSES](./THIRD_PARTY_LICENSES).
