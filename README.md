# zapret-discord-youtube-warp

Неофициальный форк [Flowseal/zapret-discord-youtube](https://github.com/Flowseal/zapret-discord-youtube) на базе **Zapret2 2.0.0**. В форке сохранены дополнительные профили Cloudflare WARP, Minecraft Java и Secure DNS, а также автоматизация выбора стратегий.

[![Latest release](https://img.shields.io/github/v/release/MAKAKAIglitch/zapret-discord-youtube-warp?display_name=tag)](https://github.com/MAKAKAIglitch/zapret-discord-youtube-warp/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/MAKAKAIglitch/zapret-discord-youtube-warp/total)](https://github.com/MAKAKAIglitch/zapret-discord-youtube-warp/releases)
[![Stars](https://img.shields.io/github/stars/MAKAKAIglitch/zapret-discord-youtube-warp)](https://github.com/MAKAKAIglitch/zapret-discord-youtube-warp/stargazers)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE.txt)

**Загрузка:** [последний релиз](https://github.com/MAKAKAIglitch/zapret-discord-youtube-warp/releases/latest) · [все релизы](https://github.com/MAKAKAIglitch/zapret-discord-youtube-warp/releases) · [ZIP ветки main](https://github.com/MAKAKAIglitch/zapret-discord-youtube-warp/archive/refs/heads/main.zip)

> [!IMPORTANT]
> Это самостоятельная модификация Flowseal, а не официальный релиз Flowseal или Cloudflare. Результат зависит от провайдера, сети и выбранной стратегии. Фильтры WARP, Minecraft и DNS — дополнительные профили этого форка.

## Что входит в проект

- **Zapret2 2.0.0** — новое ядро `winws2.exe`, Lua-библиотеки и обновлённые стратегии Flowseal.
- **24 стратегии** — включая ALT14, FAKE TLS AUTO ALT4 и другие варианты из Flowseal 2.0.0.
- **WARP UDP filter** — переключаемый профиль для UDP-портов `500`, `1701`, `4500`, `8095`, `2408`.
- **Minecraft Java filter** — обработка TCP/25565 по IP/CIDR и доменам из пользовательских списков.
- **Secure DNS filter** — фильтр DoH, DoH3, DoT и DoQ. Включён по умолчанию, отключается отдельно.
- **YouTube WS** — режимы обработки загрузки видео с Googlevideo из Flowseal 2.0.0.
- **AutoHostlist** — автоматическое пополнение отдельного списка доменов.
- **Auto-pick strategy** — необязательная фоновая проверка стратегий в периоды простоя.
- **Русский и английский интерфейс** менеджера `service.bat`.

## Установка

1. Скачайте архив из [последнего релиза этого форка](https://github.com/MAKAKAIglitch/zapret-discord-youtube-warp/releases/latest).
2. Распакуйте его в отдельную папку. Используйте простой путь без кириллицы и специальных символов, например `C:\\zapret`.
3. Запустите `service.bat`. Менеджер запросит права администратора для управления службой и WinDivert.
4. Откройте **Run Tests → Standard tests → All configs**, чтобы сравнить стратегии в вашей сети.
5. Выберите **Install Service** и установите подходящую стратегию.

Для ручной проверки можно запускать отдельные `general*.bat`. Перед ручным запуском остановите установленную службу через **Remove Services**.

## Менеджер service.bat

| Пункт | Назначение |
|---|---|
| **Install Service** | Установить выбранную стратегию Zapret2 как службу Windows |
| **Remove Services** | Остановить службу и процессы Zapret/WinDivert |
| **Check Status** | Проверить службу, WinDivert и процесс `winws2.exe` |
| **Game Filter** | Переключить игровой TCP/UDP-фильтр |
| **IPSet Filter** | Переключить режим `loaded`, `none` или `any` |
| **Auto-Update Check** | Включить или выключить фоновую проверку версии |
| **Replace active fakes** | Выбрать файлы fake для активных UDP-профилей |
| **Update IPSet List** | Загрузить IPSet из официального репозитория Flowseal |
| **Update Hosts File** | Проверить список Hosts из официального репозитория Flowseal |
| **Check for Updates** | Проверить релиз именно этого форка |
| **Run Diagnostics** | Проверить системные условия и конфликты |
| **Run Tests** | Проверить стратегии и DPI-checkers |
| **Custom Fixes** | Настроить WARP, Minecraft, Secure DNS и автоматические функции |
| **YouTube WS** | Выбрать режим YouTube WebSocket |

### Cloudflare WARP

Клиент WARP устанавливается отдельно: [официальная загрузка Cloudflare One Client](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/download/).

Чтобы включить дополнительный профиль:

1. Откройте **Custom Fixes**.
2. Выберите **Toggle WARP UDP ports**.
3. При установленной службе подтвердите её пересборку.

Фильтр охватывает UDP-порты `500`, `1701`, `4500`, `8095` и `2408`. Это дополнительные правила форка, а не полный перечень всех портов WARP.

### Minecraft Java

Списки находятся в `lists/`:

- `minecraft-servers.txt` — IP-адреса и CIDR-подсети.
- `minecraft-domains.txt` — домены серверов.
- `minecraft-domains-resolved.txt` — автоматически полученные IP-адреса.

Добавьте серверы в списки, затем откройте **Custom Fixes → Refresh Minecraft domain IP addresses**. Фильтр применяется к TCP/25565; SRV-записи с нестандартным портом требуют отдельной настройки.

### Secure DNS

Фильтр включён по умолчанию. Управление находится в **Custom Fixes → Toggle secure DNS filter**.

Список DNS-провайдеров: `lists/dns-servers.txt`. Добавляйте только имена хостов, без схемы и пути.

| Протокол | Транспорт |
|---|---|
| DoH | TCP/443 |
| DoH3 | UDP/443 |
| DoT | TCP/853 и TCP/8853 |
| DoQ | UDP/853 |

Фильтрация опирается на имя сервера в TLS ClientHello или QUIC Initial. Соединения без доступного имени SNI и ECH могут не определяться.

### YouTube WS

Режим настраивается в отдельном пункте меню. По умолчанию включён `ws-disorder`. После изменения режима перезапустите стратегию или переустановите службу.

### Автоматические функции

**Auto-pick strategy while idle** выключен по умолчанию. При включении он проверяет стратегии в периоды простоя пользователя, не чаще одного раза в 30 минут, и возвращает прежнюю конфигурацию, если новый вариант не показывает достаточного улучшения.

**AutoHostlist** также выключен по умолчанию. Он использует `lists/hostlist-auto.txt` и может добавлять домены после повторяющихся признаков неудачных соединений.

Обе функции — эвристики. Результаты тестов не гарантируют работу каждого сайта, приложения, игры или туннеля WARP.

## Обновления и источники

- **Check for Updates** проверяет версию и релизы этого репозитория.
- **Update IPSet List** и **Update Hosts File** используют соответствующие данные оригинального Flowseal.
- Для обновления самого форка используйте только его [страницу релизов](https://github.com/MAKAKAIglitch/zapret-discord-youtube-warp/releases).

## Лицензирование

Код форка распространяется по MIT — см. [LICENSE.txt](./LICENSE.txt). Лицензии сторонних компонентов находятся в [THIRD_PARTY_LICENSES](./THIRD_PARTY_LICENSES).

Проект использует [Flowseal/zapret-discord-youtube](https://github.com/Flowseal/zapret-discord-youtube) и [bol-van/zapret2](https://github.com/bol-van/zapret2). Благодарность их разработчикам и участникам.
