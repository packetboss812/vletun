# Сторонние компоненты vRouting для macOS

Это уведомление относится к следующим DMG для Apple Silicon:

- vRouting 1.0.1 — SHA-256 `e81c9d67810dd8be536633ec8cfef164877db74c08a012baba482e42774ce32d`.
- vRouting Xray 1.0.0 — SHA-256 `f4457e87104d732910601e7aa9721547bb84bfc65c66cab544529fb6561405f7`.

## sing-box 1.14.0

Используется как отдельный процесс для TUN и маршрутизации. Copyright © 2022 nekohasekai. Компонент распространяется на условиях GNU GPL версии 3 или любой последующей по выбору получателя.

- [Соответствующий исходный код точной ревизии (архив)](https://github.com/SagerNet/sing-box/archive/0b8995879f29a9b98ee027bc17b75e101445b238.tar.gz)
- [Инструкции и конфигурация upstream-сборки](https://github.com/SagerNet/sing-box/blob/0b8995879f29a9b98ee027bc17b75e101445b238/.github/workflows/build.yml), [Makefile](https://github.com/SagerNet/sing-box/blob/0b8995879f29a9b98ee027bc17b75e101445b238/Makefile)
- [Уведомление разработчика](https://github.com/SagerNet/sing-box/blob/0b8995879f29a9b98ee027bc17b75e101445b238/LICENSE), [полный текст GNU GPLv3](https://www.gnu.org/licenses/gpl-3.0.html)
- [Исходный выпуск SagerNet](https://github.com/SagerNet/sing-box/releases/tag/v1.14.0)

Компонент упакован с локальной подписью. Проверены совпадение всех 41 файловых секций Mach-O и метаданных Go с официальным ARM64-выпуском; после удаления подписей различие ограничено полем размера сегмента `__LINKEDIT` в заголовке. Исходники sing-box не изменялись.

## Xray-core 26.11.9

Используется как отдельный процесс для VLESS/REALITY и VLESS/TLS. Компонент распространяется на условиях Mozilla Public License 2.0.

- [Исходный код точной ревизии (архив)](https://github.com/XTLS/Xray-core/archive/676eaf66f8f05d4d558ee7a74b4736623d3feeb9.tar.gz)
- [Выпуск XTLS](https://github.com/XTLS/Xray-core/releases/tag/v26.11.9), [текст MPL 2.0](https://github.com/XTLS/Xray-core/blob/676eaf66f8f05d4d558ee7a74b4736623d3feeb9/LICENSE)

Xray взят из официального ARM64-архива XTLS и подписан локально при упаковке. Настройки и ключи пользователя не входят в дистрибутив.
