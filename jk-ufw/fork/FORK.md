# Сборка и сопровождение jk-ufw

Этот репозиторий уже переименован: название, логотипы, тема `jkufw` и виджеты дашборда лежат в исходниках.
Ниже: как собрать установочный образ, как ставить изменения на работающую систему и как забирать исправления
из основного проекта.

## 1. Установочный образ

Нужна машина или виртуалка на FreeBSD 15.1 (amd64): от 4 ядер, 8 ГБ памяти и 60 ГБ диска.

```sh
pkg install -y git
git clone -b stable/26.7 https://github.com/bfg10kkk/JK-UFW.git /usr/core   # этот репозиторий
git -C /usr/core fetch https://github.com/opnsense/core.git 'refs/tags/26.7*:refs/tags/26.7*'   # метки версий
git clone https://github.com/opnsense/tools /usr/tools                       # сборочные инструменты
cd /usr/tools
make update                         # скачает src, ports, plugins; /usr/core уже ваш и останется вашим
make prefetch-base,kernel,packages  # готовые наборы с зеркала, иначе сборка всего займёт сутки
make core-opnsense                  # пересобрать пакет core из этого репозитория
make dvd                            # или vm / serial / vga
make print-IMAGESDIR                # где лежит готовый образ
```

- Метки версий (`26.7.x`) нужны, чтобы сборка вычислила номер версии; без них `make` остановится с ошибкой
  «Did not find appropriate tag». Если метки уже есть в этом репозитории, вторая строка просто ничего не скачает.
- `make core-opnsense` обязателен: в скачанном наборе пакетов core уже помечен как собранный, и без этой
  команды в образ попадёт не переименованный core. Имя цели менять нельзя, это внутреннее имя пакета.
- Не передавайте `NAME=jk-ufw`: от него зависит имя главного пакета, и сборка его не найдёт.
  Готовый файл образа просто переименуйте.
- Если `make` пишет, что версия pkg не совпадает, выполните команду, которую он подсказывает
  (`make -C /usr/ports/opnsense/pkg clean all reinstall`), и повторите.

## 2. Изменения на работающей системе

На установленной системе (по SSH, пункт 8 «Shell»):

```sh
pkg install -y git
git clone -b stable/26.7 https://github.com/bfg10kkk/JK-UFW.git /root/jk-ufw
git -C /root/jk-ufw fetch https://github.com/opnsense/core.git 'refs/tags/26.7*:refs/tags/26.7*'
cd /root/jk-ufw && make upgrade     # собрать пакет из репозитория и сразу установить
```

Если нужно поменять только внешний вид на уже установленной системе, хватит пакета темы:
`sh jk-ufw/install.sh` (подробности в [jk-ufw/README.md](../README.md)).

## 3. Исправления из основного проекта

```sh
git remote add upstream https://github.com/opnsense/core.git   # один раз
git fetch upstream stable/26.7
git merge upstream/stable/26.7
sh jk-ufw/fork/rebrand-core.sh .      # заново применить название к новым и изменённым файлам
git add -A && git commit -m "Merge upstream, reapply jk-ufw branding" && git push
```

Если при слиянии конфликт в файле, который трогает скрипт (например `Mk/version.mk` или `README.md`),
возьмите версию основного проекта (`git checkout --theirs <файл>`), запустите скрипт и закоммитьте.

## 4. Скрипт переименования

`jk-ufw/fork/rebrand-core.sh` можно запускать сколько угодно раз. Настройки в начале скрипта:
`PRODUCT` (название), `WWW` (сайт проекта), `HOLDER` (имя в подвале), `PKGSITE` (свой сервер пакетов),
`CRASHURL` (свой сервер отчётов о сбоях; пока он пуст, отчёты никуда не отправляются, а показываются на странице
System › Firmware › Reporter, чтобы их можно было приложить к issue).
Тему и виджеты он берёт из `jk-ufw/src`, логотипы из `jk-ufw/assets`, документы репозитория из `jk-ufw/fork/repo`.

Что он не трогает и почему:
- **LICENSE, шапки с копирайтом в исходниках и страница Lobby › License.** Лицензия BSD-2-Clause разрешает
  форк, изменения и продажу, но требует сохранять уведомления об авторских правах в исходниках и в документации
  к сборкам. Если их убрать, распространять сборки будет нельзя.
- **Внутренние имена:** пространства имён PHP, каталог `/usr/local/opnsense`, разделы конфигурации, имя пакета,
  адреса зеркал. В интерфейсе их не видно, а переименование сломает систему и слияние с основным проектом.

## 5. Обновления

Пока нет своего сервера пакетов, система берёт обновления с зеркала основного проекта, и обновление пакета
core вернёт старое название в интерфейсе. Поэтому обновляйтесь пересборкой (раздел 1 или 2) или поднимите
свой сервер пакетов со своим ключом подписи и укажите его в `PKGSITE`.

## 6. Все новые функции сразу

Перед установкой обновите систему до последней версии 26.7.x (System › Firmware › Updates или пункт 12 консоли)
и перезагрузитесь. Функции ставят плагины через менеджер пакетов, а он отдаёт их только для актуальной версии:
на устаревшей системе установка плагина не пройдёт или встанет несовместимая версия (защите почты, например, нужна
26.7.9_3 или новее).

Все страницы, мастер настройки, единый вид разделов и виджеты из разделов 7–22 ставятся на работающий экран одной командой (под root),
без пересборки образа:

```sh
fetch -o /tmp/try-all.sh https://raw.githubusercontent.com/bfg10kkk/JK-UFW/stable/26.7/jk-ufw/features/try-all.sh
sh /tmp/try-all.sh                 # или: sh /tmp/try-all.sh <ветка>
sh /tmp/try-all.sh --remove        # убрать всё
```

Скрипт по очереди запускает `try-*.sh` из `jk-ufw/features/`, каждый можно запускать и отдельно.
Обновление core (System › Firmware) перезапишет эти файлы, после него запустите скрипт ещё раз.

## 7. Защита от угроз (IDS/IPS)

Страница **Services › Intrusion Detection › Threat Management** (`/ui/ids/threats`) и виджет дашборда
«jk-ufw: Защита от угроз (IPS)». Это надстройка над встроенным Suricata: режим (выкл / IDS / IPS), интерфейсы,
уровень защиты и категории правил ET open и abuse.ch на одном экране. Режим IPS включает netmap и одну политику
`jk-ufw: block threats`, которая переводит все сработавшие правила включённых наборов из «alert» в «drop».
Старая страница с полными настройками осталась на месте, кнопка «Расширенные».

Файлы: `src/opnsense/mvc/app/controllers/OPNsense/IDS/ThreatsController.php`,
`src/opnsense/mvc/app/views/OPNsense/IDS/threats.volt`, `src/opnsense/mvc/app/models/OPNsense/JkUfw/Menu/Menu.xml`
(пункт меню в отдельном файле, чтобы не конфликтовать с основным проектом), `src/opnsense/www/js/widgets/JkUfwThreats.js`.

Попробовать на работающем экране без пересборки образа (под root):

```sh
fetch -o /tmp/try-ids.sh https://raw.githubusercontent.com/bfg10kkk/JK-UFW/stable/26.7/jk-ufw/features/try-ids.sh
sh /tmp/try-ids.sh                 # или: sh /tmp/try-ids.sh <ветка>
sh /tmp/try-ids.sh --remove        # убрать
```

Для IPS отключите аппаратную разгрузку (Interfaces › Settings: CRC, TSO, LRO) и перезагрузитесь. В VirtualBox
подходят адаптеры Intel PRO/1000 и virtio-net.

## 8. Устройства в сети

Страница **Lobby › Devices** (`/ui/jkufw/devices`), в стиле раздела Clients из UniFi. Список собирается из таблиц
ARP и NDP, аренд Kea и Dnsmasq и Host Discovery (если включён): имя, производитель по MAC, адреса, сеть, аренда,
когда устройство впервые и последний раз замечено. Скорость скачивания и отдачи по каждому устройству берётся из
iftop на локальных интерфейсах раз в 10 секунд. Виджет дашборда «jk-ufw: Устройства» ведёт на эту страницу.

В один клик:
- **Заблокировать.** MAC и текущие IP устройства попадают в псевдонимы `jkufw_block_mac` и `jkufw_block_ip`,
  одно плавающее правило `jk-ufw: blocked devices` (создаётся при первой блокировке) закрывает им всё, кроме
  обращений к самому экрану (DNS, DHCP, веб-интерфейс). Открытые соединения устройства сбрасываются.
- **Ограничить скорость.** Для устройства создаются два канала шейпера `jk-ufw limit <MAC> down|up` и два правила
  на его локальном интерфейсе. Если устройство потом получит другой IP, нажмите «Изменить», чтобы обновить правила.

Файлы: `src/opnsense/mvc/app/controllers/OPNsense/JkUfw/DevicesController.php`,
`src/opnsense/mvc/app/views/OPNsense/JkUfw/devices.volt`, `src/opnsense/mvc/app/models/OPNsense/JkUfw/ACL/ACL.xml`,
`src/opnsense/mvc/app/models/OPNsense/JkUfw/Menu/Menu.xml`.

Попробовать на работающем экране без пересборки образа (под root):

```sh
fetch -o /tmp/try-devices.sh https://raw.githubusercontent.com/bfg10kkk/JK-UFW/stable/26.7/jk-ufw/features/try-devices.sh
sh /tmp/try-devices.sh                 # или: sh /tmp/try-devices.sh <ветка>
sh /tmp/try-devices.sh --remove        # убрать
```

## 9. VPN для удалённого доступа (WireGuard + QR-код)

Страница **VPN › WireGuard › Remote Access** (`/ui/wireguard/remote`). Надстройка над встроенным WireGuard:
кнопка «Включить VPN» создаёт сервер `jkufw_vpn` (сеть 10.66.0.0/24, UDP 51820), открывает порт на WAN,
разрешает трафик клиентов (правила `jk-ufw VPN: …` на группе WireGuard) и добавляет исходящий NAT для выхода
в интернет. Если исходящий NAT был в режиме «автоматический», он переключается на «гибридный»: автоматические
правила остаются, к ним добавляется одно наше. Дальше «Добавить устройство» создаёт ключи и показывает QR-код
для приложения WireGuard и файл `.conf` для компьютера. Устройства можно отключать и удалять, у каждого видно,
в сети ли оно и сколько трафика прошло. Сервер и устройства обычные, их видно и на старой странице
(кнопка «Расширенные»).

QR-код рисует `qrcode.js` (MIT, Kazuhiko Arase), он уже входит в core, отдельная библиотека не нужна.

Если экран стоит за другим роутером (WAN с адресом 192.168.x.x, как в VirtualBox), страница об этом
предупредит: на том роутере нужно пробросить UDP 51820 на экран и указать внешний IP или имя DDNS.

Файлы: `src/opnsense/mvc/app/controllers/OPNsense/Wireguard/RemoteController.php`,
`src/opnsense/mvc/app/views/OPNsense/Wireguard/remote.volt`, пункт меню в
`src/opnsense/mvc/app/models/OPNsense/JkUfw/Menu/Menu.xml`.

Попробовать на работающем экране без пересборки образа (под root):

```sh
fetch -o /tmp/try-vpn.sh https://raw.githubusercontent.com/bfg10kkk/JK-UFW/stable/26.7/jk-ufw/features/try-vpn.sh
sh /tmp/try-vpn.sh                 # или: sh /tmp/try-vpn.sh <ветка>
sh /tmp/try-vpn.sh --remove        # убрать страницу (сервер и правила остаются)
```

## 10. Блокировка стран (карта)

Страница **Firewall › Country Blocking** (`/ui/firewall/geoblock`) и виджет дашборда «jk-ufw: Блокировка стран».
Страны выбираются кликом по карте мира или в списке по регионам, направление: входящие, исходящие или в обе стороны.
Под капотом это обычные средства: GeoIP-алиас `jkufw_geoblock` и два плавающих правила блокировки
`jk-ufw: geoblock in` / `jk-ufw: geoblock out` (видны в Firewall › Rules, пишут в журнал).

Нужна база MaxMind GeoLite2: бесплатная регистрация на maxmind.com, ключ вставляется прямо на странице,
база скачивается сразу и дальше обновляется сама. Свой адрес базы тоже можно вставить вместо ключа.

Файлы: `src/opnsense/mvc/app/controllers/OPNsense/Firewall/GeoblockController.php`,
`src/opnsense/mvc/app/views/OPNsense/Firewall/geoblock.volt`, `src/opnsense/www/js/jkufw-worldmap.js`
(контуры стран Natural Earth 1:110m, общественное достояние), `src/opnsense/www/js/widgets/JkUfwGeoblock.js`,
`src/opnsense/mvc/app/models/OPNsense/JkUfw/{Menu/Menu.xml,ACL/ACL.xml}`.

Попробовать на работающем экране без пересборки образа (под root):

```sh
fetch -o /tmp/try-geoblock.sh https://raw.githubusercontent.com/bfg10kkk/JK-UFW/stable/26.7/jk-ufw/features/try-geoblock.sh
sh /tmp/try-geoblock.sh                 # или: sh /tmp/try-geoblock.sh <ветка>
sh /tmp/try-geoblock.sh --remove        # убрать
```

## 11. Фильтр контента и родительский контроль

Страница **Firewall › Content Filter** (`/ui/jkufw/parental`) и виджет дашборда «jk-ufw: Родительский контроль».

- **Фильтрация** — надстройка над списками блокировки Unbound DNS: уровни «Базовый / Семейный / Строгий» и категории
  (реклама, мошенники, 18+, казино, обход фильтра, соцсети, пиратство), свои списки «всегда блокировать / разрешать»,
  профили для групп устройств по IP (в Unbound побеждает самый точный профиль), безопасный поиск,
  запрет сторонних DNS (порты 53 и 853 только к роутеру), статистика и проверка сайта.
- **Расписание и пауза** — модель `OPNsense/JkUfw/Parental`. При сохранении для каждого устройства создаются
  псевдоним `jkufw_<id>` (MAC или IP), расписание `jkufw_<id>` (часы, когда интернет разрешён) и два плавающих правила
  с пометкой `[jk-ufw]`: pass по расписанию и reject после него. Когда расписание заканчивается, OPNsense убирает pass
  и сбрасывает его соединения; при паузе соединения устройства сбрасываются сразу. Расписание проверяется кроном
  каждые 15 минут. Эти объекты пересоздаются при каждом сохранении, руками их не меняйте.

Файлы: `controllers/OPNsense/JkUfw/{ParentalController.php,Api/ParentalController.php}`,
`models/OPNsense/JkUfw/{Parental.xml,Parental.php,ACL/ACL.xml,Menu/Menu.xml}`, `views/OPNsense/JkUfw/parental.volt`,
`www/js/widgets/JkUfwParental.js`.

Попробовать на работающем экране (под root):

```sh
fetch -o /tmp/try-parental.sh https://raw.githubusercontent.com/bfg10kkk/JK-UFW/stable/26.7/jk-ufw/features/try-parental.sh
sh /tmp/try-parental.sh            # или: sh /tmp/try-parental.sh <ветка>
sh /tmp/try-parental.sh --remove   # убрать (сначала удалите устройства на странице)
```

Фильтр работает, только если включён Unbound и устройства используют роутер как DNS (по умолчанию так и есть).

## 12. Уведомления в Telegram

Страница **System › Settings › Notifications** (`/ui/jkufw/notify`): угрозы из IDS/IPS, пропадание и
возврат интернета, входы в веб-интерфейс и неудачные попытки. Как получить токен бота, настроить и проверить:
[jk-ufw/features/notify.md](../features/notify.md).

## 13. Гостевая сеть

Страница **Services › Captive Portal › Guest Network** (`/ui/captiveportal/guest`) и виджет дашборда
«jk-ufw: Гостевая сеть». Один экран вместо пяти разделов: новая VLAN на существующем порту (или свободный порт,
или готовый интерфейс), адрес шлюза, DHCP через Dnsmasq, изоляция от локальной сети, страница входа (без пароля,
по ваучеру или по учётной записи, с правилами пользования), скорость на одно устройство, длительность сеанса и
список подключённых гостей с кнопкой «Отключить».

Что создаётся (всё через штатные API, найти можно по имени `jk-ufw guest`):
- VLAN и интерфейс `GUEST` со статическим адресом;
- диапазон DHCP в Dnsmasq (если служба включена; иначе DHCP настраивается вручную);
- псевдоним `jkufw_private` (частные сети) и три правила на интерфейсе: запрет к самому экрану, запрет к частным
  сетям, разрешение в интернет. DNS и сама страница входа разрешены автоматически правилами портала;
- два канала шейпера с маской по адресу (у каждого устройства своя полоса) и два правила к ним;
- зона Captive Portal с шаблоном `jkufw_guest`. В шаблоне лежит только `jkufw.json` с текстами страницы, а сама
  страница входа (`src/opnsense/scripts/captiveportal/htdocs_default`) общая для всех зон и обновляется вместе с core.

Выключатель «Включена» отключает зону и правило доступа в интернет: гости остаются в своей сети, но без интернета.
Кнопка «Удалить гостевую сеть» убирает всё перечисленное, кроме псевдонима.

Файлы: `src/opnsense/mvc/app/controllers/OPNsense/CaptivePortal/GuestController.php`,
`src/opnsense/mvc/app/views/OPNsense/CaptivePortal/guest.volt`, `src/opnsense/mvc/app/models/OPNsense/JkUfw/Menu/Menu.xml`,
`src/opnsense/www/js/widgets/JkUfwGuest.js`, страница входа в `jk-ufw/src/opnsense/scripts/captiveportal/htdocs_default`
(скрипт переименования копирует её в core).

Попробовать на работающем экране без пересборки образа (под root):

```sh
fetch -o /tmp/try-guest.sh https://raw.githubusercontent.com/bfg10kkk/JK-UFW/stable/26.7/jk-ufw/features/try-guest.sh
sh /tmp/try-guest.sh                 # или: sh /tmp/try-guest.sh <ветка>
sh /tmp/try-guest.sh --remove        # убрать
```

В VirtualBox для проверки удобнее «Свободный порт»: добавьте виртуальной машине третий адаптер (Internal Network)
и подключите к той же внутренней сети вторую машину-гостя. Для VLAN нужен коммутатор или точка доступа с тегами.

## 14. Мастер первой настройки

При первом входе (и в меню **System › Wizard**, `/ui/core/initial_setup`) открывается мастер jk-ufw: приветствие
и четыре шага: «Интернет» (DHCP, PPPoE или статический адрес), «Локальная сеть» (адрес экрана, раздача адресов, имя),
«Доступ» (пароль root, часовой пояс, язык) и «Защита» (защита от угроз IDS/IPS, фильтры bogons и частных сетей,
DNS-резолвер и DNSSEC), затем сводка и применение. Мастер работает через тот же API, что и исходный
(`/api/core/initial_setup/*`), поэтому проверки и запись настроек не изменились. Защита от угроз включается через
`/api/ids/*` с теми же наборами правил («Рекомендуемый» уровень) и той же политикой `jk-ufw: block threats`, что и
страница Threat Management. Если меняется адрес LAN, мастер в конце показывает новый адрес панели.
Исходный мастер с вкладками остался: `/ui/core/initial_setup?classic`.

Файлы: `src/opnsense/mvc/app/views/OPNsense/Core/jkufw_setup.volt` (новый) и одна правка в
`src/opnsense/mvc/app/controllers/OPNsense/Core/InitialSetupController.php` (выбор шаблона). Если при слиянии
с основным проектом в контроллере будет конфликт, возьмите их версию и верните условие с `classic`.

Попробовать на работающем экране без пересборки образа (под root):

```sh
fetch -o /tmp/try-setup.sh https://raw.githubusercontent.com/bfg10kkk/JK-UFW/stable/26.7/jk-ufw/features/try-setup.sh
sh /tmp/try-setup.sh                 # или: sh /tmp/try-setup.sh <ветка>
sh /tmp/try-setup.sh --remove        # вернуть исходный мастер
```

## 15. Топология сети

Страница **Lobby › Topology** (`/ui/jkufw/topology`), в стиле раздела Topology из UniFi. Карта-дерево: интернет,
шлюз провайдера (с задержкой и потерями), сам экран, его локальные сети (подсеть, VLAN, сколько устройств в сети)
и каждое устройство под своей сетью с именем, IP, MAC и производителем. Карту можно двигать мышью или пальцем и
масштабировать колёсиком или кнопками; поиск подсвечивает найденные устройства, Enter переводит к первому.
Режим «Таблица» показывает то же списком с сортировкой, кнопка CSV выгружает всё в файл для Excel.

Данные берутся из тех же источников, что и на странице «Устройства» (ARP и NDP, аренды Kea и Dnsmasq, Host
Discovery), плюс обзор интерфейсов и состояние шлюзов. Страница только читает, ничего не меняет.

Подробный анализ по нажатию на устройство: все имена и откуда они (запрос DHCP, обратный DNS), тип устройства,
производитель, префикс OUI, тип MAC (заводской или случайный, как у телефонов с приватным адресом Wi-Fi), все
IPv4 и IPv6, сеть и шлюз, как выдан адрес и до когда аренда, когда устройство впервые и последний раз замечено,
из каких таблиц оно известно. Кнопка «Блокировка и скорость» открывает это устройство на странице «Устройства».
По всей сети страница ищет конфликты IP (один адрес у разных MAC), адреса вне подсети своей сети, почти
заполненные подсети, интерфейсы без линка и недоступные шлюзы, и считает устройства по производителям.

Файлы: `src/opnsense/mvc/app/controllers/OPNsense/JkUfw/TopologyController.php`,
`src/opnsense/mvc/app/views/OPNsense/JkUfw/topology.volt`, записи в `src/opnsense/mvc/app/models/OPNsense/JkUfw/ACL/ACL.xml`
и `src/opnsense/mvc/app/models/OPNsense/JkUfw/Menu/Menu.xml`.

Попробовать на работающем экране без пересборки образа (под root):

```sh
fetch -o /tmp/try-topology.sh https://raw.githubusercontent.com/bfg10kkk/JK-UFW/stable/26.7/jk-ufw/features/try-topology.sh
sh /tmp/try-topology.sh                 # или: sh /tmp/try-topology.sh <ветка>
sh /tmp/try-topology.sh --remove        # убрать
```

## 16. Единый вид разделов «Система» и «Интерфейсы»

Все страницы меню **System** (Access, Configuration, Firmware, Gateways, High Availability, Routes, Settings,
Snapshots, Trust, Log Files, Diagnostics) и **Interfaces** (Assignments, Overview, Settings, каждый интерфейс
[WAN]/[LAN]/…, Devices: Bridge/GIF/GRE/LAGG/Loopback/PPP/VLAN/VXLAN, Neighbors, Virtual IPs, Wireless, Diagnostics),
в том числе старые PHP-страницы вроде `system_general.php` и `interfaces.php`, выглядят так же, как страницы jk-ufw
из разделов 7–14:

- шапка с красной иконкой, русским названием, меткой «Система · <группа>» или «Интерфейсы · <группа>» и одной строкой пояснения; исходный
  английский заголовок остаётся мелким шрифтом, чтобы совпадать с документацией и форумами;
- переключатель соседних страниц группы (например, Users · Groups · Privileges · Servers · Tester);
- вкладки страницы в виде сегментов, разделы настроек отдельными карточками с заголовками капсом,
  таблицы как на странице «Устройства», закреплённая внизу панель «Применить», заметки в стиле jk-ufw.

Меняется только внешний вид: идентификаторы, формы, кнопки и API страниц не тронуты. Страницы с собственным
дизайном (Notifications, мастер настройки) пропускаются.

Файлы: `src/opnsense/www/css/jkufw-system.css`, `src/opnsense/www/js/jkufw-system.js` (новые) и по паре строк
в `layouts/default.volt`, `src/www/head.inc`, `src/www/fbegin.inc`, которые подключают их и помечают страницы
раздела классом `jks` сразу после вывода меню (без мигания). Русские названия и пояснения страниц задаются
таблицей `PAGES` в начале `jkufw-system.js`, список разделов меню — `SECTIONS` (туда же добавляется следующий раздел). При слиянии с основным проектом конфликт возможен только в этих
трёх строках: возьмите их версию и верните строки.

Попробовать на работающем экране без пересборки образа (под root). Скрипт дописывает строки в файлы на месте
(копии `*.jkufw-orig`), поэтому подходит к любой сборке 26.7:

```sh
fetch -o /tmp/try-system.sh https://raw.githubusercontent.com/bfg10kkk/JK-UFW/stable/26.7/jk-ufw/features/try-system.sh
sh /tmp/try-system.sh                 # или: sh /tmp/try-system.sh <ветка>
sh /tmp/try-system.sh --remove        # вернуть прежний вид
```

## 17. SD-WAN: несколько провайдеров как один

Страница **Lobby › SD-WAN** (`/ui/jkufw/sdwan`) и виджет дашборда «jk-ufw: SD-WAN». (Разделы 15 и 16 заняты
топологией сети и оформлением меню System.)

- **Каналы.** Каждый IPv4-шлюз (WAN, второй провайдер, LTE-модем) показывается карточкой: задержка, джиттер, потери,
  история проверок, скорость приёма и отдачи, загрузка относительно тарифа. У канала можно задать название, адрес
  проверки (у каждого канала свой, по умолчанию 1.1.1.1, 8.8.8.8, 9.9.9.9…), вес и скорость тарифа.
- **Режимы.** «Резерв»: работает первый канал, при сбое трафик уходит на следующий по порядку и возвращается сам.
  «Балансировка»: все исправные каналы работают вместе, новые соединения делятся по весам; можно держать одного
  клиента на одном канале (sticky). Сбоем считается обрыв, потери или потери и задержка (пороги шлюза).
- **Маршруты трафика.** «Этот трафик через этот канал»: игры, звонки и видеосвязь, VPN, почта, удалённый доступ,
  свои порты, для выбранных устройств и адресов. Можно разрешить запасной путь через другие каналы или запретить его.
- **События.** Последние пропадания и восстановления каналов из журнала шлюзов (`/var/log/gateways`).

Как устроено: модель `OPNsense/JkUfw/Sdwan` хранит выбор пользователя, кнопка «Применить» (`/api/jkufw/sdwan/apply`)
пересоздаёт обычные объекты системы, видимые и в стандартных разделах:

- шлюзы каналов: мониторинг (dpinger) включается, адрес проверки, вес, приоритет по порядку, сброс соединений при сбое;
- группа шлюзов `JKUFW_SDWAN` (по уровню на канал для резерва, все в одном уровне для балансировки) и группа
  `JKUFW_SDWAN_<id>` для каждого маршрута с запасным путём;
- псевдонимы `jkufw_sdwan_local` (частные сети, их трафик не перенаправляется) и `jkufw_sdwan_{s,d,p}_<id>`;
- плавающие правила pass с шлюзом, с пометкой `[jk-ufw sdwan]`, порядковые номера от 50000 (после правил
  родительского контроля): сначала маршруты, потом общее правило «интернет через все каналы»;
- **System › Settings › General › Allow default gateway switching**, чтобы и сам экран (DNS, обновления) уходил на
  живой канал.

Эти объекты пересоздаются при каждом применении, руками их не меняйте. Выключение SD-WAN и «Применить» убирает
группы, псевдонимы и правила; мониторинг шлюзов остаётся включённым.

Файлы: `controllers/OPNsense/JkUfw/{SdwanController.php,Api/SdwanController.php}`,
`models/OPNsense/JkUfw/{Sdwan.xml,Sdwan.php,ACL/ACL.xml,Menu/Menu.xml}`, `views/OPNsense/JkUfw/sdwan.volt`,
`www/js/widgets/JkUfwSdwan.js`.

Попробовать на работающем экране (под root):

```sh
fetch -o /tmp/try-sdwan.sh https://raw.githubusercontent.com/bfg10kkk/JK-UFW/stable/26.7/jk-ufw/features/try-sdwan.sh
sh /tmp/try-sdwan.sh                       # или: sh /tmp/try-sdwan.sh <ветка или хеш коммита>
sh /tmp/try-sdwan.sh --remove              # убрать (сначала выключите SD-WAN на странице и нажмите «Применить»)
```

Скрипт сам переводит имя ветки в хеш коммита и качает файлы по хешу: raw.githubusercontent.com несколько минут
отдаёт старую версию файлов по имени ветки. Меню и права добавляются к уже установленным функциям, а не заменяют их.

Ограничения: только IPv4; гостевую сеть с порталом авторизации не отмечайте (правила SD-WAN стоят раньше портала);
устройства с расписанием родительского контроля в разрешённые часы идут по обычному маршруту, а не по SD-WAN.

## 18. Антивирус и песочница

Страница **Firewall › Antivirus & Sandbox** (`/ui/jkufw/antivirus`). Закрывает пункты «потоковый антивирус» и
«песочница» из требований к NGFW. Два пути проверки и общий блок-лист:

1. **Веб-загрузки на лету.** Прозрачный прокси Squid отдаёт каждый ответ через ICAP в c-icap, тот — в ClamAV.
   Заражённый файл не доходит до компьютера, вместо него страница-предупреждение. Нужны стандартные плагины
   `os-squid`, `os-c-icap`, `os-clamav`: страница ставит их сама при первом включении. Кнопка «Применить» настраивает
   все три плагина, включает прозрачный режим и создаёт перенаправления `jk-ufw AV: ...` (Firewall › NAT ›
   Port Forward) с выбранных сетей: порт 80 → 127.0.0.1:3128, при проверке HTTPS ещё 443 → 3129 (сам экран
   исключён). Для HTTPS нужен свой центр сертификации (System › Trust › Authorities), его сертификат ставится на
   устройства как доверенный; банки и госуслуги вписываются в «Не вскрывать».
2. **Файлы из трафика.** Suricata (страница «Угрозы») вырезает файлы нужных типов из HTTP, SMTP, FTP, SMB и NFS:
   правила `jkufw-av.rules` с `file.magic` + `filestore` и выход `file-store` в шаблоне `suricata.yaml` (включается
   только с этой функцией). Скрипт `scripts/jkufw/av.py` каждую минуту (cron из `plugins.inc.d/jkufw_av.inc`)
   забирает файлы в карантин `/var/db/jkufw/av/files`, проверяет ClamAV (через сокет clamd), по хешу в MalwareBazaar
   и VirusTotal (нужны бесплатные ключи; уходит только хеш) и, если настроено, отправляет в песочницу: своя
   **CAPEv2** или **Cuckoo** по REST API (файлы не покидают сеть) или **VirusTotal** (файл уходит в облако). Отчёт
   песочницы (оценка 0–10, семейство, что делал файл) виден в карточке файла. Зашифрованный трафик (HTTPS, IMAPS)
   так не виден — для веба его закрывает путь 1.

Вредоносный хеш (при включённой «Блокировать найденное») попадает в блок-лист: ClamAV получает базу
`/var/db/clamav/jkufw-blocked.hsb` (прокси больше не пропустит этот файл), Suricata — правило `filesha256`
со списком `/var/db/jkufw/av/bad-sha256.txt` (в режиме IPS передача файла обрывается, в IDS — только событие).
Файл можно проверить и вручную: перетащить на страницу (до 64 МБ) или вставить MD5 / SHA-1 / SHA-256.

Правка в ядре: `scripts/suricata/installRules.py` не применяет политики к файлам `jkufw-*.rules` — иначе политика
IPS `jk-ufw: block threats` (без фильтра наборов) превратила бы правила извлечения в `drop` и рвала бы все загрузки.

Честные ограничения: настоящий динамический анализ на самом экране невозможен (нужны виртуальные машины Windows),
поэтому песочница — внешняя: своя CAPEv2 на отдельном сервере или облако. Без ключей и песочницы файлы из трафика
проверяет только ClamAV. Крупные файлы (больше лимита) пропускаются без проверки.

Файлы: `src/opnsense/mvc/app/{controllers,models,views}/OPNsense/JkUfw/*Antivirus*`, `antivirus.volt`,
`src/opnsense/scripts/jkufw/av.py`, `src/opnsense/service/conf/actions.d/actions_jkufw_av.conf`,
`src/etc/inc/plugins.inc.d/jkufw_av.inc`, блок в `src/opnsense/service/templates/OPNsense/IDS/suricata.yaml`,
правка `src/opnsense/scripts/suricata/installRules.py`, пункт меню и ACL в `models/OPNsense/JkUfw/{Menu,ACL}`.

Попробовать на работающем экране без пересборки образа (под root):

```sh
fetch -o /tmp/try-av.sh https://raw.githubusercontent.com/bfg10kkk/JK-UFW/stable/26.7/jk-ufw/features/try-av.sh
sh /tmp/try-av.sh                 # или: sh /tmp/try-av.sh <ветка или коммит>
sh /tmp/try-av.sh --remove        # убрать (сначала выключите обе проверки на странице и нажмите «Применить»)
```

Проверка: на компьютере в сети откройте `http://` ссылку на тестовый файл EICAR (например, с сайта eicar.org,
версия по HTTP) — прокси должен показать предупреждение, а в «Последних угрозах» появится запись.

## 19. Контроль приложений и проверка HTTPS

Страница **Firewall › Application Control** (`/ui/jkufw/appcontrol`) и новый блок «Для всей сети» на странице
**Firewall › Content Filter**. Закрывает два пункта требований к NGFW: распознавание приложений (App Control) и
веб-фильтр, который нельзя обойти через свой DNS.

- **Распознавание** работает в штатном Suricata (Services › Intrusion Detection), отдельный DPI-движок не нужен.
  Каталог `scripts/jkufw/appcatalog.json`: 59 приложений в 9 категориях (мессенджеры, соцсети, видео, игры,
  файлообмен, удалённый доступ, VPN, облака, ИИ). Каждое описано именами серверов (поддомены тоже: TLS SNI,
  HTTP Host, QUIC SNI), сетями адресов (Telegram), протоколами Suricata (SSH, RDP, VNC, Telnet, IKE, BitTorrent DHT),
  портами (TeamViewer, AnyDesk, RustDesk, OpenVPN) и сигнатурами пакетов (рукопожатие BitTorrent, WireGuard).
  Номер `n` в каталоге входит в sid правил — не меняйте его у существующих приложений.
- **Применение**: `Api/AppcontrolController::apply` запускает в фоне `scripts/jkufw/appcontrol.py apply`, который пишет
  `/usr/local/etc/suricata/rules/jkufw-appcontrol.rules` (штатный `installRules.py` подхватывает его сам),
  наборы данных `/usr/local/etc/suricata/jkufw/*.lst` + `conf.d/jkufw-appcontrol.yaml` и перезагружает Suricata
  (правила — сигналом USR2, изменённые списки — перезапуском). Заблокированное приложение — правило `drop`, остальные
  при включённой статистике — `alert` без `msg` (не чаще раза в 5 минут на устройство). Без `msg` правила не видят
  политики OPNsense, поэтому политика «все alert → drop» со страницы «Защита от угроз» их не превращает в блокировку.
  Статистика за сутки берётся из `/var/log/suricata/eve.json` по диапазонам sid:
  `97nnkkk` приложения, `98ccxxx` категории сайтов, `9890xxx` DoH, `9899xxx` разрешённые сайты (pass).
- **Нужен IPS** (режим netmap). Страница показывает, если он выключен, работает как IDS или слушает только WAN, и
  включает его на LAN одной кнопкой. На LAN запреты видят адрес каждого устройства; на WAN за NAT — нет. Для IPS
  отключите аппаратную разгрузку (Interfaces › Settings).
- **Проверка HTTPS по имени сайта** (`sni_filter`): категории и свой список «Всегда блокировать» профиля «Вся сеть»
  фильтра контента сверяются с именем сервера в TLS/HTTP/QUIC. Списки те же, что у Unbound (hagezi, oisd), скачиваются
  в `/var/db/jkufw/lists` раз в сутки (крон `jkufw appcontrol.refresh`, 04:35); при ошибке загрузки остаётся прошлая
  копия. Сверяется всё имя и его последние 2, 3 и 4 метки (Suricata `pcrexform` + `dataset:isset`).
  «Всегда разрешать» превращается в правила `pass` и перекрывает всё остальное. Реклама по SNI не проверяется — это
  дело DNS.
- **Блокировка DNS через HTTPS/TLS/QUIC** (`block_doh`): псевдонимы `jkufw_appctl_doh` (70 адресов известных
  резолверов), `jkufw_appctl_dohlist` (общий список dibdot/DoH-IP-blocklists, обновляется раз в сутки),
  `jkufw_appctl_dohports` (443, 853, 8853) и плавающие правила reject с пометкой `[jk-ufw app]` — работают и без IPS.
  Плюс правила IPS по 46 именам DoH-серверов и зоны NXDOMAIN в Unbound для `use-application-dns.net` (Firefox
  сам выключает DoH) и `mask.icloud.com` (iCloud Private Relay) в `/usr/local/etc/unbound.opnsense.d/jkufw-appcontrol.conf`.
- **Блокировка QUIC** (`block_quic`): reject UDP 443 из сети (кроме самого роутера). Браузеры переходят на TCP, где имя
  сайта видно.
- **Исключения** (`exempt`): эти адреса не проверяются ни правилами IPS, ни правилами DoH/QUIC.

Ограничения (честно): приложение, которое ходит на общие адреса CDN без своего имени сервера, или браузер с
Encrypted Client Hello (ECH) на сайтах за Cloudflare по SNI не распознать; браузер может переиспользовать уже открытое
HTTP/2-соединение к общему сертификату (например, Google) для соседнего сервиса. Против ECH помогает блокировка DoH
(без него браузеры ECH почти не включают) и категории DNS-фильтра. Tor распознаётся только по сайту и мостам torproject.org,
OpenVPN — по стандартному порту.

Также исправлено: применение расписаний родительского контроля удаляло *все* псевдонимы с префиксом `jkufw_`
(в том числе `jkufw_geoblock`, `jkufw_private` гостевой сети). Теперь только свои (`jkufw_` + 12 hex-цифр).

Файлы: `controllers/OPNsense/JkUfw/{AppcontrolController.php,Api/AppcontrolController.php}`,
`models/OPNsense/JkUfw/{AppControl.xml,AppControl.php}`, `views/OPNsense/JkUfw/appcontrol.volt`,
`scripts/jkufw/{appcatalog.json,appcontrol.py}`, действия в `service/conf/actions.d/actions_jkufw.conf`,
крон в `etc/inc/plugins.inc.d/jkufw.inc`; изменены `parental.volt`, `Parental.php`, `Api/ParentalController.php`.

Попробовать на работающем экране (под root):

```sh
fetch -o /tmp/try-appcontrol.sh https://raw.githubusercontent.com/bfg10kkk/JK-UFW/stable/26.7/jk-ufw/features/try-appcontrol.sh
sh /tmp/try-appcontrol.sh            # или: sh /tmp/try-appcontrol.sh <ветка или коммит>
sh /tmp/try-appcontrol.sh --remove   # убрать (сначала выключите всё на страницах и нажмите «Применить»)
```

Проверка без экрана: `JKUFW_ROOT=/tmp/x python3 appcontrol.py apply` пишет все файлы под `/tmp/x` и не трогает службы;
правила проверены `suricata -T` и прогоном pcap на Suricata 7.0.3 (SNI, HTTP Host, сети адресов, SSH к внешнему и
локальному адресу, BitTorrent, WireGuard, DoH, исключения, разрешённый сайт).

## 20. Защита от атак: DDoS, списки угроз, экспорт в SIEM

Страница **Firewall › Attack Protection** (`/ui/jkufw/ddos`) и виджет дашборда «jk-ufw: защита от атак».
Закрывает пункты требований к NGFW «защита от DDoS-атак», «импорт индикаторов компрометации» и «передача событий
в SIEM». Три вкладки:

**DDoS.** Для выбранных внешних интерфейсов (по умолчанию все интерфейсы со шлюзом) правила пропуска, открытые для
всего интернета (источник «any»), получают лимиты на один адрес: число соединений (`max-src-states`), для TCP ещё
открытые соединения (`max-src-conn`) и скорость новых (`max-src-conn-rate … overload <jkufw_ddos_block>`), на
строгом уровне SYN-прокси. Кто превысил лимит, попадает в таблицу `jkufw_ddos_block`, правило
`[jk-ufw ddos] blocked attackers` первым на интерфейсе отбрасывает его пакеты. Уровни: «Лёгкий», «Обычный»,
«Строгий» и «Свой» (числа вручную), отдельно для каждого интерфейса. Поля, которые пользователь заполнил в правиле
сам, не трогаются; правила с ограниченным источником (офис, партнёры) не трогаются. Общие настройки: pf SYN cookies
(при нагрузке / всегда), адаптивные тайм-ауты (60–120 % размера таблицы), агрессивная очистка, лимит ответов
ICMP/RST (`net.inet.icmp.icmplim`), блокировка bogons, время блокировки, списки «никогда не блокировать» и «всегда
блокировать». Раз в минуту `scripts/jkufw/ddos.py tick` (cron) снимает счётчики pf, снимает блокировку по истечении
времени, держит разрешённые адреса вне таблицы и пишет события («адрес заблокирован», «SYN-флуд», «таблица
заполнена на N %», «атака закончилась») в журнал `/var/log/jkufw/ddos/` (программа `jkufw-ddos`). Страница
показывает состояние (спокойно / повышенная активность / атака), график за 1–24 часа, чёрный список с ручной
блокировкой и освобождением.

**Списки угроз (IoC).** Готовые бесплатные списки (FireHOL Level 1, abuse.ch Feodo Tracker, Emerging Threats,
CINS Army, blocklist.de) или свой по HTTPS, плюс свои индикаторы вручную. Каждый список это алиас URL Table
`jkufw_ioc_<id>` с обновлением по расписанию; правила `[jk-ufw ioc]` (плавающие, все интерфейсы) блокируют трафик
с этих адресов и к ним, с записью в журнал.

**Экспорт в SIEM.** Получатели по syslog UDP/TCP в формате CEF (KUMA, MaxPatrol SIEM, QRadar, ArcSight), JSON
(Elastic, Graylog, Wazuh) или RFC 5424. Шаблон `service/templates/OPNsense/JkUfw/Siem` пишет
`/usr/local/etc/syslog-ng.conf.d/jkufw-siem.conf`: записи filterlog разбираются на поля (действие, направление,
интерфейс, адреса, порты, протокол, правило), срабатывания Suricata на сигнатуру, класс и приоритет. Выбор
потоков: межсетевой экран, IPS, защита от DDoS, входы и изменения настроек, остальное. Кнопка «Проверить»
шлёт тестовое событие.

Всё, что меняет «Применить», записано в модели (`applied`): исходные значения полей правил, системных настроек,
флагов интерфейсов и параметра ядра. Следующее применение сначала возвращает их, затем применяет текущие настройки,
поэтому выключение защиты возвращает конфигурацию в исходный вид (значение, изменённое после этого вручную,
остаётся как есть).

Ограничения: проброс портов с «Pass» / «Register rule» не имеет своего правила, лимиты на него не ставятся (страница
показывает, сколько таких). Защита работает в пределах ширины канала: от атаки, забивающей канал провайдера, спасает
только фильтрация у провайдера.

Файлы: `src/opnsense/mvc/app/{models,controllers,views}/OPNsense/JkUfw/` (`Ddos.*`, `DdosController.php`,
`Api/DdosController.php`, `ddos.volt`), `src/opnsense/scripts/jkufw/ddos.py`,
`src/opnsense/service/conf/actions.d/actions_jkufw_ddos.conf`, `src/etc/inc/plugins.inc.d/jkufw_ddos.inc`,
`src/opnsense/service/templates/OPNsense/JkUfw/Siem/`, `src/opnsense/service/templates/OPNsense/Syslog/local/jkufw_ddos.conf`,
`src/opnsense/www/js/widgets/JkUfwDdos.js`.

Попробовать на работающем экране без пересборки образа (под root):

```sh
fetch -o /tmp/try-ddos.sh https://raw.githubusercontent.com/bfg10kkk/JK-UFW/stable/26.7/jk-ufw/features/try-ddos.sh
sh /tmp/try-ddos.sh                 # или: sh /tmp/try-ddos.sh <ветка или коммит>
sh /tmp/try-ddos.sh --remove        # убрать (сначала выключите защиту на странице и нажмите «Применить»)
```

Если панель открыта через внешний интерфейс (как в VirtualBox за домашним роутером), при включении страница сама
добавит ваш адрес в «Никогда не блокировать». Блокировку bogons на таком интерфейсе не включайте.

## 21. Защита сайтов (WAF)

Страница **Firewall › Web Protection (WAF)** (`/ui/jkufw/waf`). Межсетевой экран веб-приложений для сайтов внутри
сети, открытых в интернет: экран отвечает на их имена на портах 80/443 (обратный прокси) и проверяет каждый запрос
до того, как он дойдёт до сервера. Проверки: SQL-инъекции и XSS (сигнатуры + libinjection), обход каталогов,
подключение чужих файлов (RFI), приёмы обхода защиты, опасные загрузки, известные сканеры уязвимостей. Для каждого
сайта режим «Только наблюдать» (атаки пишутся в журнал, но проходят; удобно первые дни) или «Блокировать».
На странице: атаки за сутки по типам и часам, самые активные адреса, последние запросы с причиной.

Движок не новый: модуль nginx (`os-nginx`) с NAXSI и базовыми правилами `naxsi_core.rules`, страница ставит его
и загружает правила сама. Применение пишет обычные объекты nginx с описанием `jk-ufw waf: <сайт>` (upstream, location
с NAXSI, HTTP-сервер) и правила `[jk-ufw waf]` на выбранных интерфейсах. Объекты nginx, созданные вручную, не трогаются.

Панель управления экрана по умолчанию занимает 443 и 80. Шаг «Перенести панель на 8443» меняет порт панели
(System › Settings › Administration) и отключает её редирект с 80; страница сама откроется по новому адресу.
Проброс портов 80/443 на внутренний сервер (если был) нужно удалить, иначе запросы идут мимо WAF: страница
предупреждает об этом.

Файлы: `src/opnsense/mvc/app/models/OPNsense/JkUfw/{Waf.xml,Waf.php,Publish.php}`,
`src/opnsense/mvc/app/controllers/OPNsense/JkUfw/{WafController.php,Api/WafController.php}`,
`src/opnsense/mvc/app/views/OPNsense/JkUfw/waf.volt`, меню и ACL в `models/OPNsense/JkUfw/{Menu,ACL}`.

```sh
fetch -o /tmp/try-waf.sh https://raw.githubusercontent.com/bfg10kkk/JK-UFW/stable/26.7/jk-ufw/features/try-waf.sh
sh /tmp/try-waf.sh                 # или: sh /tmp/try-waf.sh <ветка>
sh /tmp/try-waf.sh --remove        # убрать (сначала выключите WAF на странице и нажмите «Применить»)
```

## 22. Защита почты

Страница **Services › Mail Protection** (`/ui/jkufw/mail`). Почтовый шлюз перед почтовым сервером внутри сети:
почта из интернета приходит на экран (порт 25), проверяется и только потом передаётся серверу. Проверки: спам
(SPF, DKIM, DMARC, списки блокировки, Bayes), вирусы во вложениях (ClamAV, базы обновляются сами), опасные вложения
(.exe, .js, .vbs, .lnk, .iso, макросы Office и др.), фишинговые ссылки (OpenPhish), отложенная доставка
(greylisting), строгие проверки SMTP. Пороги «пометить как спам» и «отклонить» задаются ползунками. Можно пускать
через шлюз и исходящую почту (в сервере указать экран как smart host). На странице: счётчики, последние письма с
вердиктом и причинами, состояние служб, очередь, версия антивирусных баз.

Работа делается стандартными модулями: `os-postfix` (приём и пересылка по доменам), `os-rspamd` (антиспам, milter),
`os-clamav` (антивирус), `os-redis` (для greylisting); страница ставит недостающие. Применение пишет их настройки
и правило `[jk-ufw mail]` для порта 25. Домены, добавленные в Postfix вручную, не трогаются. Пока rspamd недоступен,
Postfix временно отказывает (tempfail), так что непроверенная почта не проходит, а отправители повторят позже.

В DNS MX-запись домена должна указывать на внешний адрес экрана, имя шлюза совпадать с MX и PTR. Проброс порта 25
на внутренний сервер нужно удалить (страница предупреждает).

Файлы: `src/opnsense/mvc/app/models/OPNsense/JkUfw/{Mail.xml,Mail.php,Publish.php}`,
`src/opnsense/mvc/app/controllers/OPNsense/JkUfw/{MailController.php,Api/MailController.php}`,
`src/opnsense/mvc/app/views/OPNsense/JkUfw/mail.volt`, меню и ACL в `models/OPNsense/JkUfw/{Menu,ACL}`.

```sh
fetch -o /tmp/try-mail.sh https://raw.githubusercontent.com/bfg10kkk/JK-UFW/stable/26.7/jk-ufw/features/try-mail.sh
sh /tmp/try-mail.sh                 # или: sh /tmp/try-mail.sh <ветка>
sh /tmp/try-mail.sh --remove        # убрать (сначала выключите защиту на странице и нажмите «Применить»)
```
