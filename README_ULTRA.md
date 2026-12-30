# 🚀 ImmortalWrt 6.18 Ultra-RAM для Xiaomi Redmi AX5 (256 МБ ОЗУ)

[![Build Status](https://shields.io)](.github/workflows/Ax5_256_ultra.yml)
[![Kernel](https://shields.io)](#)
[![Target](https://shields.io)](#)
[![Wi-Fi 6](https://shields.io)](#)

Максимально облегчённая и оптимизированная сборка **ImmortalWrt** на ядре **Linux 6.18.x** (исходники [`VIKINGYFY/immortalwrt`](https://github.com), ветка `owrt`) для роутера **Xiaomi Redmi AX5 (256 МБ RAM / 128 МБ NAND, Qualcomm IPQ6000)**.

Сборка очищена от тяжёлого стека NSS, неиспользуемых USB-драйверов и отладочных дампов ядра, что высвобождает дополнительную оперативную память для стабильной работы **Wi-Fi 6**, **Podkop (`sing-box`)**, **zapret2** и **AmneziaWG 3.1**.

---

## ⚡ Ключевые особенности сборки

### 🧠 Оптимизация памяти и железа (Ultra-RAM)
* **Родной профиль платы `redmi_ax5`:** Используются штатные калибровки `ipq-wifi-redmi_ax5` и прошивка радиомодуля `ath11k-firmware-ipq6018-ddwrt` без конфликтующих PCI-модулей (`-kmod-ath11k-pci`).
* **Освобождение физической ОЗУ:**
  * Урезаны зарезервированные окна памяти NSS (`0x01000000` и `0x00400000` → `0x00100000`) при полном сохранении 85 МБ области радиопроцессора Q6 (`0x05500000`).
  * Отключены аварийные дампы радиомодуля (`m3_dump`, `q6_etr_dump`) и узлы `nss@` / `nss-crypto@` в Device Tree.
  * Вырезаны все модули `qca-nss-drv`, `nss-wifi-drv`, `qca-ppe-qos` и режим `ATH11K_NSS_SUPPORT` (оставлен только лёгкий драйвер коммутатора `kmod-qca-nss-dp` для гигабитных портов Ethernet).
  * Удалены все драйверы USB-накопителей, картридеров, модемов и файловых систем (`usb-storage`, `usb-serial`, `vfat`, `exfat`, `ntfs`, `nls`).
  * Тяжёлый `wpad-openssl` заменён на компактный **`wpad-basic-mbedtls`** (с сохранением **WPA2/WPA3-SAE** и быстрого роуминга **802.11r**).
* **ZRAM и процессор:**
  * Принудительный **ZRAM 160 МБ** со сжатием **`zstd`** (`/usr/bin/force-zram160`).
  * Автоматическое масштабирование частоты 4 ядер Cortex-A53 до **1,51 ГГц** (`schedutil`) и распределение прерываний (`irqbalance`).
  * Ограничение таблицы сессий `nf_conntrack_max=8192` и хранение базы статистики `nlbwmon` в RAM (`/tmp/nlbw-db`) для защиты NAND-флеш от износа.

### 🎨 Быстрый интерфейс на русском языке
* **Веб-сервер Nginx:** Многопоточный `luci-nginx` + `nginx-ssl` вместо стандартного `uhttpd`.
* **Тема Argon:** Полупрозрачный интерфейс с эффектом матового стекла (`blur=10`, `transparency=0.5`) и предустановленным русским языком (`luci.main.lang='ru'`).

### 🛡️ VPN, шифрованный DNS и обход блокировок
* **AmneziaWG 3.1** (`2Grey/awg-openwrt`) и **ZeroTier** (с отложенным стартом на 20 секунд).
* **DNS-over-HTTPS (`https-dns-proxy`):** Яндекс DoH (`127.0.0.1:5053`) + Comss.one DoH (`127.0.0.1:5054`) с принудительным перехватом DNS-трафика (`Intercept-DNS`).
* **Защита от утечек и ограничений операторов:** Полное отключение **IPv6** (`sysctl` + `filter_aaaa=1`), алгоритм **TCP BBR**, автоперезапуск `WAN` при потере пинга до `77.88.8.8` (`watchcat`) и фиксация **`TTL = 65`** через `nftables`.
* **5 кнопок быстрого управления** в меню *Система → Пользовательские команды*:
  1. `1. Установить Podkop (Sing-box)`
  2. `2. Автоподбор стратегии Zapret2`
  3. `3. QUIC: Отключить (для YouTube)`
  4. `4. QUIC: Включить`
  5. `5. Обновить списки доменов в Zapret2`

---

## 🛠️ Сборка и установка

### 1. Сборка в GitHub Actions
1. Перейдите во вкладку **Actions** → выберите **`Build ImmortalWrt 6.18 Ultra-RAM Xiaomi Redmi AX5...`** (`Ax5_256_ultra.yml`).
2. Нажмите **Run workflow** и дождитесь завершения (подхватится кэш `qosmio-2410-ax5-`).
3. Скачайте архив **`Redmi-AX5-256MB-UltraRAM-6.18`** из раздела **Artifacts** и извлеките файл `...-redmi_ax5-squashfs-sysupgrade.bin`.

### 2. Прошивка роутера (поверх OpenWrt / ImmortalWrt)
Загрузите файл прошивки в `/tmp/firmware.bin` на роутере и выполните чистую установку по SSH:
```sh
sysupgrade -n -v /tmp/firmware.bin
```
*(Если текущая прошивка имеет старый идентификатор платы `xiaomi,ax1800`, используйте ключ принудительной прошивки `sysupgrade -n -F -v /tmp/firmware.bin`).*

### 3. Подключение свободного раздела `mtd20` (+34 МБ) в `/opt`
После перезагрузки откройте `https://192.168.1.1` (логин `root`, пароль пустой) и выполните по SSH для расширения памяти под `Podkop` и `zapret2`:
```sh
ubiformat /dev/mtd20 -y && ubiattach -p /dev/mtd20 && ubimkvol /dev/ubi1 -N opt_data -m
mkdir -p /opt && mount -t ubifs /dev/ubi1_0 /opt
sed -i '/exit 0/i ubiattach -p /dev/mtd20 2>/dev/null && mount -t ubifs /dev/ubi1_0 /opt 2>/dev/null' /etc/rc.local
```
