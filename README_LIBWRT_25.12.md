# Кастомная прошивка для Xiaomi Redmi AX5 (256 МБ RAM) на базе VIKINGYFY/immortalwrt (`owrt`)

Конфигурация GitHub Actions (`.github/workflows/Ax5_256_2410.yml`) для облачной сборки оптимизированной прошивки **OpenWrt / ImmortalWrt** для роутера **Xiaomi Redmi AX5 (256 МБ ОЗУ / 128 МБ NAND, Qualcomm IPQ6000)**.

## Ключевые особенности этой сборки
* **Родной профиль платы `redmi_ax5`:** Используются официальные калибровки Wi-Fi `ipq-wifi-redmi_ax5` из репозитория `VIKINGYFY/immortalwrt` (ветка `owrt`) с отключённым PCI-модулем (`-kmod-ath11k-pci`).
* **Максимальная свободная ОЗУ (~200–220 МБ) и рабочий Wi-Fi 6 (`256M`):**
  * Тяжёлые модули ускорения NSS (`qca-nss-drv`, `qca-nss-ecm`, `qca-mcs`) жёстко вырезаны до и после `make defconfig`, оставлен только лёгкий проводной драйвер `kmod-qca-nss-dp` для работы гигабитных портов Ethernet (`WAN` / `LAN1–LAN3`).
  * В `ipq6018*.dtsi` и `.dts` платы урезаны зарезервированные окна памяти NSS (`0x05500000` и `0x01000000` → `0x00100000`), а узлы `nss@` и `nss-crypto@` переведены в `status = "disabled"`.
  * Профиль памяти Wi-Fi 6 (`ath.mk` и `.config`) зафиксирован в `ATH11K_MEM_PROFILE_256M=y` и `IPQ_MEM_PROFILE_256=y`.
* **Быстрый веб-интерфейс на русском языке:**
  * Вместо стандартного `uhttpd` установлен многопоточный **Nginx** (`luci-nginx` + `nginx-ssl`).
  * Предустановлена тема **Argon** (`luci-theme-argon` + `luci-app-argon-config`) с эффектом матового стекла (`blur=10`, `transparency=0.5`) и русским языком по умолчанию (`luci.main.lang='ru'`).
* **Оптимизация памяти и сети:**
  * Принудительный **ZRAM 160 МБ** со сжатием `zstd` (`/usr/bin/force-zram160` в `rc.local`).
  * Балансировка прерываний по 4 ядрам (`irqbalance`), алгоритм **TCP BBR**, автоперезапуск `WAN` при потере пинга до `77.88.8.8` (`watchcat`) и мониторинг трафика (`nlbwmon`).
  * Фиксация `TTL = 65` через `nftables` (`/etc/nftables.d/ttl.nft`).
* **VPN, DNS и обход блокировок:**
  * **AmneziaWG 3.1** (`2Grey/awg-openwrt`) и **ZeroTier** (с отложенным стартом на 20 секунд в `rc.local`).
  * Шифрованный **DNS-over-HTTPS** (`https-dns-proxy`: Яндекс DoH на порту `5053` и Comss.one DoH на порту `5054`) с принудительным перехватом DNS-запросов (`Intercept-DNS`).
  * Полная блокировка утечек **IPv6** (`disable_ipv6=1` в `sysctl.conf` + `filter_aaaa=1` в `dnsmasq`).
  * Готовые скрипты и кнопки в меню *Система → Пользовательские команды* для установки **Podkop (`sing-box`)**, автоподбора стратегий **zapret2** и управления **QUIC (UDP 443)**.

## Установка и настройка после прошивки
1. Скачайте артефакт **`Redmi-AX5-256MB-Qosmio-24.10-Stable`** из вкладки **Actions** и распакуйте файл `...-squashfs-sysupgrade.bin`.
2. Скопируйте его в `/tmp/firmware.bin` на роутере и выполните чистую установку по SSH (без сохранения старых настроек):
   ```sh
   sysupgrade -n -v /tmp/firmware.bin
   ```
3. После перезагрузки откройте `https://192.168.1.1` (логин `root`, пароль пустой), настройте `WAN` (PPPoE / MAC-адрес) и Wi-Fi 6.
4. Для подключения свободного раздела `mtd20` (+34 МБ) в `/opt` и настройки тихой индикации светодиодов (синий гаснет после загрузки, жёлтый горит только при потере пинга до `77.88.8.8`) выполните по SSH:
   ```sh
   ubiformat /dev/mtd20 -y && ubiattach -p /dev/mtd20 && ubimkvol /dev/ubi1 -N opt_data -m
   mkdir -p /opt && mount -t ubifs /dev/ubi1_0 /opt
   sed -i '/exit 0/i ubiattach -p /dev/mtd20 2>/dev/null && mount -t ubifs /dev/ubi1_0 /opt 2>/dev/null' /etc/rc.local
   ```
