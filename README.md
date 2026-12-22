# OpenWrt для Cudy TR3600 v1

**Русский** | [English](README.en.md)

Сборка OpenWrt 25.12.7 для Cudy TR3600 v1 (MT7987B, Wi-Fi 7), в которой есть всё нужное для
[podkop](https://github.com/itdoginfo/podkop). В официальных релизах OpenWrt этого роутера пока нет.

> **Статус:** на реальном устройстве ещё не проверена. Только для ревизии v1. Прошивка на свой страх и риск.

## Что внутри

- OpenWrt из официального репозитория, зафиксирован тег `v25.12.7`
- Поддержка TR3600 из [openwrt#25860](https://github.com/openwrt/openwrt/pull/25860)
- Исправление WAN на линке 1 Гбит/с, как в [openwrt#25996](https://github.com/openwrt/openwrt/pull/25996)
- Исправление Wi-Fi, из-за которого клиенты не подключались после перезапуска, из [mt76](https://github.com/openwrt/mt76/commit/da2c90d2)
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

## Сборка

Прошивка компилируется из официальных исходников OpenWrt, чужие готовые сборки не используются.
Запустить **Build firmware** на вкладке Actions. Пакеты перечислены в [`config`](config),
изменения исходников лежат в [`patches`](patches).

## Благодарности

- Chukun Pan: поддержка TR3600
- Felix Fietkau: исправление Wi-Fi
- [OpenWrt](https://github.com/openwrt/openwrt)

Проект не связан с Cudy и OpenWrt. Лицензия: [GPL-2.0](LICENSE).
