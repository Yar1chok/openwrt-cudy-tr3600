# OpenWrt для Cudy TR3600 v1

**Русский** | [English](README.en.md)

Сборка OpenWrt 25.12.7 для Cudy TR3600 v1 (MT7987B, Wi-Fi 7), в которой есть всё нужное для
[podkop](https://github.com/itdoginfo/podkop). В официальных релизах OpenWrt этого роутера пока нет.

![WAN: проверено](https://img.shields.io/badge/WAN-%D0%BF%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%B5%D0%BD%D0%BE-brightgreen)
![Wi-Fi 2,4 ГГц: проверено](https://img.shields.io/badge/Wi--Fi%202%2C4%20%D0%93%D0%93%D1%86-%D0%BF%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%B5%D0%BD%D0%BE-brightgreen)
![Wi-Fi 5 ГГц: проверено](https://img.shields.io/badge/Wi--Fi%205%20%D0%93%D0%93%D1%86-%D0%BF%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%B5%D0%BD%D0%BE-brightgreen)
![podkop: проверено](https://img.shields.io/badge/podkop-%D0%BF%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%B5%D0%BD%D0%BE-brightgreen)
![USB: не проверялся](https://img.shields.io/badge/USB-%D0%BD%D0%B5%20%D0%BF%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D1%8F%D0%BB%D1%81%D1%8F-lightgrey)

> Проверена сборка `v25.12.7-1` на TR3600 v1 (TR3600_EU V1.0), следующие на устройстве ещё не проверены.
> Только для ревизии v1. Прошивка на свой страх и риск.

## Что внутри

- OpenWrt из официального репозитория, зафиксирован тег `v25.12.7`
- Поддержка TR3600 из [openwrt#25860](https://github.com/openwrt/openwrt/pull/25860)
- Исправление WAN на линке 1 Гбит/с, как в [openwrt#25996](https://github.com/openwrt/openwrt/pull/25996)
- Исправление Wi-Fi, из-за которого клиенты не подключались после перезапуска, из [mt76](https://github.com/openwrt/mt76/commit/da2c90d2)
- Исправление медленной загрузки из интернета по Wi-Fi (20–60 Мбит/с) из [mt76#1043](https://github.com/openwrt/mt76/issues/1043),
  начиная со сборки 2
- sing-box и модули ядра для podkop, WireGuard, LuCI на русском и английском

Самого podkop в прошивке нет, он ставится после неё.

## Установка

1. Скачать `Develop_files_for_TR3600.zip` с сайта [Cudy](https://www.cudy.com/cdn/shop/files/Develop_files_for_TR3600.zip)
   и установить прошивку из него через заводскую панель `192.168.10.1`.
2. Открыть `http://192.168.1.1` и установить `*-squashfs-sysupgrade.bin` из Releases **без сохранения настроек**.
3. Подключиться кабелем к порту LAN и открыть `http://192.168.2.1`, пользователь `root`, пароля нет. Задать пароль.
   Wi-Fi по умолчанию выключен.
4. Установить podkop по [его инструкции](https://github.com/itdoginfo/podkop).

Перед прошивкой сверить скачанный файл с `sha256sums`.

### Медленный Wi-Fi в сборке `v25.12.7-1`

В этой сборке нет исправления медленной загрузки. Без перепрошивки помогает порог фрагментации для обоих диапазонов:

```sh
uci set wireless.radio0.frag=2346
uci set wireless.radio1.frag=2346
uci commit wireless
reboot
```

На тестовом роутере скорость выросла с 18–25 до 65–75 Мбит/с, это предел канала. По локальной сети получается около 600 Мбит/с.

## Сборка

Прошивка компилируется из официальных исходников OpenWrt, чужие готовые сборки не используются.
Запустить **Build firmware** на вкладке Actions. Пакеты перечислены в [`config`](config),
изменения исходников лежат в [`patches`](patches).

## Благодарности

- Chukun Pan: поддержка TR3600
- Felix Fietkau: исправления Wi-Fi
- Участники [mt76#1043](https://github.com/openwrt/mt76/issues/1043): исправление скорости Wi-Fi
- [OpenWrt](https://github.com/openwrt/openwrt)

Проект не связан с Cudy и OpenWrt. Лицензия: [GPL-2.0](LICENSE).
