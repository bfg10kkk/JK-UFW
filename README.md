# jk-ufw

**jk-ufw** — открытый файрвол и маршрутизатор на FreeBSD с современным красно-чёрным интерфейсом:
живой дашборд, меню-полоска с иконками, редактирование в боковой панели и аккуратные формы.

![Дашборд](jk-ufw/screenshots/dashboard-all.png)

## Возможности

- Файрвол с отслеживанием состояний, NAT, шейпинг трафика, несколько WAN с переключением.
- VPN: WireGuard, OpenVPN, IPsec.
- DNS-резолвер с блок-листами, DHCP, NTP, captive portal, высокая доступность (CARP).
- Дашборд из живых виджетов: обзор сети, интернет и шлюзы, защита, порты, система, трафик,
  устройства, DNS, VPN, службы, а также виджеты функций jk-ufw (угрозы, атаки, SD-WAN, устройства, страны, гости и другие).
- Веб-интерфейс с API для всех настроек.

| Меню | Панель редактирования | Вход |
|---|---|---|
| ![](jk-ufw/screenshots/flyout.png) | ![](jk-ufw/screenshots/drawer.png) | ![](jk-ufw/screenshots/login.png) |

## Функции jk-ufw

Собственные страницы jk-ufw поверх стандартных служб системы. Каждая настраивается на одном экране, а под капотом
создаёт обычные правила и настройки, которые видны и в стандартных разделах. Подробное описание каждой функции
находится в [jk-ufw/fork/FORK.md](jk-ufw/fork/FORK.md).

Функции, у которых в последней колонке стоит номер PR, проверены на работающем экране, но ещё не слиты в основную
ветку `stable/26.7`. Их ставят из ветки PR (см. [ниже](#поставить-функцию-из-открытого-pr)). Остальные уже в основной
ветке и ставятся одной командой `try-all.sh`.

### Защита

| Функция | Где в меню | Что делает | Где код |
|---|---|---|---|
| **Защита от угроз (IDS/IPS)** | Services › Intrusion Detection › Threat Management | Обнаружение или блокировка атак (Suricata), уровни защиты и категории угроз, журнал событий, виджет | основная ветка, `try-ids.sh` |
| **Защита от атак** | Firewall › Attack Protection | Защита от DDoS (лимиты на адрес, чёрный список, SYN cookies, график атак), списки угроз (IoC), экспорт журналов в SIEM (CEF, JSON, syslog), виджет | [PR #16](https://github.com/bfg10kkk/JK-UFW/pull/16), `try-ddos.sh` |
| **Антивирус и песочница** | Firewall › Antivirus & Sandbox | Проверка веб-загрузок на лету (прокси + ClamAV), файлы из почты, FTP, SMB и HTTP через IDS, репутация хешей, песочница CAPEv2/Cuckoo/VirusTotal, блок-лист хешей | [PR #13](https://github.com/bfg10kkk/JK-UFW/pull/13), `try-av.sh` |
| **Контроль приложений** | Firewall › Application Control | Распознаёт около 60 приложений (Telegram, TikTok, YouTube, игры, торренты, VPN, удалённый доступ, ИИ) по имени сервера в TLS/QUIC, протоколу и сигнатурам, блокирует выбранные и показывает, какое устройство чем пользуется. В фильтре контента добавляет проверку HTTPS по имени сайта и блокировку DNS через HTTPS и QUIC | [PR #15](https://github.com/bfg10kkk/JK-UFW/pull/15), `try-appcontrol.sh` |
| **Фильтр контента и родительский контроль** | Firewall › Content Filter | Блокировка рекламы, мошенников, 18+ и других категорий, расписание интернета для детских устройств | основная ветка, `try-parental.sh` |
| **Блокировка стран** | Firewall › Country Blocking | Выбор стран на карте мира, входящие, исходящие или оба направления (GeoIP), виджет | основная ветка, `try-geoblock.sh` |
| **Защита сайтов (WAF)** | Firewall › Web Protection (WAF) | Проверка запросов к сайтам внутри сети: SQL-инъекции, XSS, обход каталогов, опасные загрузки, сканеры (nginx + NAXSI) | [PR #14](https://github.com/bfg10kkk/JK-UFW/pull/14), `try-waf.sh` |
| **Защита почты** | Services › Mail Protection | Почтовый шлюз перед вашим сервером: антиспам, антивирус, опасные вложения, фишинг (Postfix + rspamd + ClamAV) | [PR #14](https://github.com/bfg10kkk/JK-UFW/pull/14), `try-mail.sh` |

### Сеть

| Функция | Где в меню | Что делает | Где код |
|---|---|---|---|
| **Устройства в сети** | Lobby › Devices | Все клиенты сети с именем, производителем и скоростью, блокировка и ограничение скорости в один клик | основная ветка, `try-devices.sh` |
| **Топология сети** | Lobby › Topology | Карта сети от интернета до каждого устройства: имя, IP, MAC, производитель, подробный анализ, поиск конфликтов адресов | [PR #10](https://github.com/bfg10kkk/JK-UFW/pull/10), `try-topology.sh` |
| **SD-WAN** | Lobby › SD-WAN | Несколько провайдеров как один: проверка каждого канала, резерв или балансировка, маршруты для игр, звонков и устройств, виджет | [PR #12](https://github.com/bfg10kkk/JK-UFW/pull/12), `try-sdwan.sh` |
| **VPN с QR-кодом** | VPN › WireGuard › Remote Access | Удалённый доступ через WireGuard: включается одной кнопкой, телефон подключается по QR-коду | основная ветка, `try-vpn.sh` |
| **Гостевая сеть** | Services › Captive Portal › Guest Network | Отдельная VLAN для гостей со своей страницей входа, изоляцией и ограничением скорости | основная ветка, `try-guest.sh` |

### Управление

| Функция | Где в меню | Что делает | Где код |
|---|---|---|---|
| **Мастер первой настройки** | System › Wizard | Интернет, локальная сеть, пароль и защита за четыре шага | основная ветка, `try-setup.sh` |
| **Уведомления в Telegram** | System › Settings › Notifications | Сообщения об угрозах, пропадании интернета и входах в веб-интерфейс ([настройка](jk-ufw/features/notify.md)) | основная ветка, `try-notify.sh` |
| **Единый вид «Системы» и «Интерфейсов»** | все страницы System и Interfaces | Шапка с иконкой и пояснением, переключатель соседних страниц, карточки, вкладки-сегменты и закреплённая панель «Применить», как на страницах jk-ufw | [PR #11](https://github.com/bfg10kkk/JK-UFW/pull/11), `try-system.sh` |

### Снимки экрана

| Защита от угроз | Защита от атак | Списки угроз (IoC) |
|---|---|---|
| ![](jk-ufw/screenshots/features/threats.png) | ![](jk-ufw/screenshots/features/ddos.png) | ![](jk-ufw/screenshots/features/ioc.png) |

| Экспорт в SIEM | Антивирус и песочница | Отчёт о файле |
|---|---|---|
| ![](jk-ufw/screenshots/features/siem.png) | ![](jk-ufw/screenshots/features/antivirus.png) | ![](jk-ufw/screenshots/features/antivirus-report.png) |

| Контроль приложений | Фильтр контента | Блокировка стран |
|---|---|---|
| ![](jk-ufw/screenshots/features/appcontrol.png) | ![](jk-ufw/screenshots/features/parental.png) | ![](jk-ufw/screenshots/features/geoblock.png) |

| Защита сайтов (WAF) | Защита почты | Устройства |
|---|---|---|
| ![](jk-ufw/screenshots/features/waf.png) | ![](jk-ufw/screenshots/features/mail.png) | ![](jk-ufw/screenshots/features/devices.png) |

| Топология сети | Анализ устройства | Топология: таблица |
|---|---|---|
| ![](jk-ufw/screenshots/features/topology.png) | ![](jk-ufw/screenshots/features/topology-host.png) | ![](jk-ufw/screenshots/features/topology-table.png) |

| SD-WAN | VPN | Гостевая сеть |
|---|---|---|
| ![](jk-ufw/screenshots/features/sdwan.png) | ![](jk-ufw/screenshots/features/vpn.png) | ![](jk-ufw/screenshots/features/guest.png) |

| Страница входа для гостей | Мастер настройки | Уведомления |
|---|---|---|
| ![](jk-ufw/screenshots/features/guest-login.png) | ![](jk-ufw/screenshots/features/setup.png) | ![](jk-ufw/screenshots/features/notify.png) |

| Система › Пользователи | Система › Общие настройки | Интерфейсы › VLAN |
|---|---|---|
| ![](jk-ufw/screenshots/system/users.png) | ![](jk-ufw/screenshots/system/general.png) | ![](jk-ufw/screenshots/system/vlan.png) |

## Установка

Готовый установочный образ собирается из этого репозитория, пошагово: [jk-ufw/fork/FORK.md](jk-ufw/fork/FORK.md).
После установки откройте `https://<адрес LAN>` и войдите как `root`, мастер первой настройки откроется сам.

### Добавить функции на уже установленный экран

> **Сначала обновите систему.** Перед установкой функций обновите прошивку до последней версии 26.7.x
> (System › Firmware › Updates, или пункт 12 «Update from console» в консоли) и перезагрузитесь.
> Функции ставят дополнительные плагины (Suricata, Squid, ClamAV, Postfix, rspamd, nginx и другие), а сервер
> обновлений отдаёт их только для актуальной версии системы. На старой версии плагин не установится или встанет
> несовместимый: например, защите почты нужна версия не ниже 26.7.9_3.

Функции из основной ветки ставятся без пересборки образа одной командой. Под root (консоль, пункт 8 «Shell», или SSH):

```sh
fetch -o /tmp/try-all.sh https://raw.githubusercontent.com/bfg10kkk/JK-UFW/stable/26.7/jk-ufw/features/try-all.sh
sh /tmp/try-all.sh             # поставить всё
sh /tmp/try-all.sh --remove    # убрать всё
```

Каждую функцию можно поставить и отдельно своим скриптом `jk-ufw/features/try-<имя>.sh` из таблиц выше.
Перед установкой сделайте резервную копию настроек (System › Configuration › Backups).
Обновление системы через System › Firmware перезаписывает эти файлы, после него запустите скрипт ещё раз.

### Поставить функцию из открытого PR

Функции с номером PR ставятся из своей ветки: скачайте скрипт из ветки и передайте её имя скрипту, тогда и все
файлы возьмутся оттуда.

| PR | Функция | Ветка | Скрипт |
|---|---|---|---|
| #10 | Топология сети | `claude/project-thread-b4dbb1` | `try-topology.sh` |
| #11 | Единый вид «Системы» и «Интерфейсов» | `claude/project-thread-1tlz62` | `try-system.sh` |
| #12 | SD-WAN | `claude/project-thread-1h6vej` | `try-sdwan.sh` |
| #13 | Антивирус и песочница | `claude/project-thread-bvjavq` | `try-av.sh` |
| #14 | Защита сайтов (WAF) и почты | `claude/project-thread-ikizkr` | `try-waf.sh`, `try-mail.sh` |
| #15 | Контроль приложений | `claude/project-thread-a8lndj` | `try-appcontrol.sh` |
| #16 | Защита от атак | `claude/project-thread-2yq4ll` | `try-ddos.sh` |

Например, для SD-WAN:

```sh
B=claude/project-thread-1h6vej
fetch -o /tmp/try-sdwan.sh https://raw.githubusercontent.com/bfg10kkk/JK-UFW/$B/jk-ufw/features/try-sdwan.sh
sh /tmp/try-sdwan.sh $B            # поставить
sh /tmp/try-sdwan.sh --remove      # убрать
```

После слияния PR функция войдёт в `try-all.sh`, и ставить её отдельно будет не нужно.

## Структура репозитория

| Путь | Что там |
|---|---|
| `src/` | исходники системы и веб-интерфейса, устанавливаются в `/usr/local` |
| `src/opnsense/www/themes/jkufw/` | тема интерфейса jk-ufw (используется по умолчанию) |
| `src/opnsense/www/js/widgets/JkUfw*.js` | виджеты дашборда |
| `jk-ufw/features/` | скрипты установки функций на работающий экран и инструкции |
| `jk-ufw/` | исходники темы, логотипы, скрипт переименования и инструкция по сборке |
| `Mk/version.mk` | название продукта, сайт, правообладатель |

Внутренние имена каталогов и пакетов (например `/usr/local/opnsense`) оставлены как есть: от них зависят
сборка, обновления и совместимость конфигурации.

## Сборка пакета для разработки

```sh
make package     # собрать пакет из текущего состояния репозитория
make upgrade     # собрать и сразу установить на текущую систему
make lint        # проверки синтаксиса
make style       # проверки стиля PHP и Python
```

## Участие

Сообщения об ошибках и идеи: [Issues](https://github.com/bfg10kkk/JK-UFW/issues). Как оформлять изменения: [CONTRIBUTING.md](CONTRIBUTING.md).
Уязвимости: [SECURITY.md](SECURITY.md).

## Лицензия

jk-ufw распространяется по лицензии BSD 2-Clause. Проект основан на открытом исходном коде,
полный список правообладателей и текст лицензии находятся в файле [LICENSE](LICENSE) и на странице
Lobby › License в веб-интерфейсе. Эти уведомления обязательны по условиям лицензии и не удаляются.
