# 🚀 ImmortalWrt 6.18 Ultra-RAM для Xiaomi Redmi AX5 (256 МБ ОЗУ)

Максимально облегчённая и оптимизированная сборка **ImmortalWrt** на свежем ядре **Linux 6.18.x** (на базе репозитория `VIKINGYFY/immortalwrt`, ветка `owrt`) для роутера **Xiaomi Redmi AX5 (256 МБ RAM / 128 МБ NAND, Qualcomm IPQ6000)**.

Конфигурация `.github/workflows/Ax5_256_ultra.yml` создана для получения максимального запаса свободной оперативной памяти (~180–195 МБ физической ОЗУ + 160 МБ ZRAM) и стабильной работы **Wi-Fi 6**, **Podkop (`sing-box`)**, **zapret2** и **AmneziaWG 3.1**.

---

## ✂️ Что вырезано и отключено (освобождение ОЗУ и Flash)

* **Тяжёлый стек Qualcomm NSS:** Полностью вырезаны модули `kmod-qca-nss-drv-*`, `kmod-nss-*`, `nss-wifi-drv`, `nss-firmware`, `qca-ppe-qos` и режим `ATH11K_NSS_SUPPORT` (оставлен только лёгкий драйвер коммутатора `kmod-qca-nss-dp` для работы гигабитных проводных портов).
* **Мёртвые резервы памяти и дампы в Device Tree:**
  * Урезаны зарезервированные окна памяти NSS (`0x01000000` и `0x00400000` → `0x00100000`) при полном сохранении 85 МБ области радиопроцессора Q6 (`0x05500000`).
  * Отключены узлы `nss@`, `nss-crypto@` и аварийные дампы радиомодуля `m3_dump` / `q6_etr_dump`.
* **Неиспользуемые драйверы USB и файловых систем (+11 МБ ОЗУ):** Так как у Redmi AX5 отсутствует USB-порт, вырезаны `kmod-usb-*`, `usb-storage`, `usb-serial`, `vfat`, `exfat`, `ntfs` и `nls`.
* **Тяжёлые библиотеки и лишние пакеты:**
  * Громоздкий `wpad-openssl` заменён на компактный **`wpad-basic-mbedtls`** (+4–5 МБ ОЗУ).
  * Удалены медленный `uhttpd`, `luci-light`, `openvpn`, конфликтующий `ath11k-firmware-ipq6018`, PCI-модули `ath11k-pci` / `mhi-bus` и лишние встроенные плагины (`luci-app-router-tool`, `fullconenat-sonic`).
* **Стек IPv6 и отладка ядра:** Отключены `odhcp6c`, `odhcpd-ipv6only`, `ip6tables`, отладочные таблицы `KALLSYMS` / `DEBUG_INFO`, а также заблокирован IPv6 на уровне ядра и DNS (`filter_aaaa=1`).

---

## ➕ Что добавлено в прошивку

* **Родной профиль железа `redmi_ax5`:** Официальные калибровки платы `ipq-wifi-redmi_ax5` и совместимая прошивка радиомодуля `ath11k-firmware-ipq6018-ddwrt` с принудительным профилем памяти `256M`.
* **Быстрый веб-интерфейс на русском языке:**
  * Многопоточный веб-сервер **Nginx** (`luci-nginx` + `nginx-ssl`).
  * Современная тема **Argon** (`luci-theme-argon` + `luci-app-argon-config`) с эффектом матового стекла (`blur=10`, `transparency=0.5`) и предустановленной русской локализацией.
* **VPN и шифрованный DNS:**
  * **AmneziaWG 3.1** (`kmod-amneziawg`, `amneziawg-tools`, `luci-proto-amneziawg`).
  * **ZeroTier** (`zerotier`, `luci-app-zerotier`) с отложенным перезапуском на 20 секунд после загрузки.
  * **DNS-over-HTTPS (`https-dns-proxy`):** Яндекс DoH (`127.0.0.1:5053`) и Comss.one DoH (`127.0.0.1:5054`) с принудительным перехватом DNS-запросов (`Intercept-DNS`).
* **Полный набор зависимостей для обхода блокировок:** `dnsmasq-full`, `kmod-nft-tproxy`, `kmod-nft-socket`, `kmod-nft-queue`, `libnetfilter-queue`, `luajit`, `curl`, `ca-certificates`, `coreutils-base64`, `unzip`, `ppp-mod-pppoe`.
* **Фирменные системные скрипты:**
  * `/usr/bin/force-zram160` — принудительный **ZRAM 160 МБ** со сжатием **`zstd`**.
  * `/usr/bin/led-watchdog` — скрипт ночной «тихой индикации» светодиодов.
  * `/etc/nftables.d/ttl.nft` — фиксация исходящего **`TTL = 65`**.
  * Готовые списки доменов/подсетей (`/etc/zapret-youtube.list`, `/etc/zapret-telegram.list`) и 5 кнопок быстрого управления в LuCI.

---

## 🌟 Какие возможности получает роутер

* **Полноценный Wi-Fi 6 (802.11ax) на 5 ГГц и 2,4 ГГц:** Поддержка современного шифрования **WPA2/WPA3-SAE** и бесшовного роуминга **802.11r** (`usteer`).
* **Повышенная производительность CPU и сети:** Автоматическое масштабирование частоты 4 ядер Cortex-A53 до **1,51 ГГц** (`schedutil`), балансировка прерываний по ядрам (`irqbalance`) и алгоритм контроля перегрузок **TCP BBR**.
* **Защита от нехватки памяти и износа Flash:**
  * Ограничение таблицы соединений `nf_conntrack_max=8192` и сокращённый таймаут TCP (`3600` с) экономят ~10 МБ несжимаемой памяти ядра.
  * База статистики трафика **nlbwmon** перенесена в оперативную память (`/tmp/nlbw-db`), а кэш очищается каждые 6 часов по расписанию.
* **Ночной режим светодиодов:** При наличии интернета (`ping 77.88.8.8`) все индикаторы полностью гаснут и не мешают ночью, а при потере связи автоматически загорается жёлтый/оранжевый светодиод.
* **Автовосстановление интернета:** Служба **Watchcat** проверяет доступность `77.88.8.8` каждые 30 секунд и автоматически перезапускает интерфейс `WAN` при зависании соединения.
* **Управление обходом блокировок в 1 клик** (*Система → Пользовательские команды*):
  1. `1. Установить Podkop (Sing-box)`
  2. `2. Автоподбор стратегии Zapret2`
  3. `3. QUIC: Отключить (для YouTube)`
  4. `4. QUIC: Включить`
  5. `5. Обновить списки доменов в Zapret2`

---

## 🛠️ Сборка и установка

1. **Сборка:** Откройте вкладку **Actions** → выберите **`Build ImmortalWrt 6.18 Ultra-RAM Xiaomi Redmi AX5...`** (`Ax5_256_ultra.yml`) → нажмите **Run workflow** и скачайте артефакт **`Redmi-AX5-256MB-UltraRAM-6.18`**.
2. **Прошивка (поверх OpenWrt / ImmortalWrt):** Распакуйте файл `...-redmi_ax5-squashfs-sysupgrade.bin`, загрузите в `/tmp/firmware.bin` роутера и выполните по SSH:
   ```sh
   sysupgrade -n -v /tmp/firmware.bin
   ```
   *(При переходе со старого идентификатора платы `xiaomi,ax1800` добавьте ключ принудительной установки: `sysupgrade -n -F -v /tmp/firmware.bin`).*
3. **Расширение памяти под пакеты (`mtd20` → `/opt`, +34 МБ):** После перезагрузки выполните по SSH:
   ```sh
   ubiformat /dev/mtd20 -y && ubiattach -p /dev/mtd20 && ubimkvol /dev/ubi1 -N opt_data -m
   mkdir -p /opt && mount -t ubifs /dev/ubi1_0 /opt
   sed -i '/exit 0/i ubiattach -p /dev/mtd20 2>/dev/null && mount -t ubifs /dev/ubi1_0 /opt 2>/dev/null' /etc/rc.local
   ```
