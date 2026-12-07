# YuHideInfo

Клиентский мод для Minecraft 1.21.11 (Fabric), который скрывает IP-адрес сервера
в полях ввода, пока вы сами не решите его показать.

## Что делает мод

- В экране **«По адресу»** (`DirectConnectScreen`) и в экране **добавления/изменения
  сервера** (`AddServerScreen`) рядом с полем IP появляется квадратная кнопка 16×16.
- По умолчанию адрес отображается звёздочками (`*`). Нажатие на кнопку показывает
  настоящий IP, повторное нажатие снова скрывает его.
- Настоящий текст поля никогда не подменяется: при подключении и сохранении сервера
  используется реальный адрес.
- Состояние сбрасывается в «скрыто» при каждом открытии экрана.

## Сборка

Требования: JDK 21+.

```bash
gradlew build
```

Готовый мод появится в `build/libs/yuhideinfo-1.0.0.jar`.
Положите его в папку `mods` вместе с Fabric Loader и Fabric API.

## Версии

- Minecraft: 1.21.11
- Yarn: 1.21.11+build.3
- Fabric Loader: 0.20.1 (в `fabric.mod.json` минимум 0.18.2)
- Fabric API: 0.141.6+1.21.11
- Fabric Loom: 1.15.5 (`net.fabricmc.fabric-loom-remap`)
- Gradle: 9.4.0


> This project is licensed under the DLB Non-Commercial License 1.0. See the LICENSE file for details.
