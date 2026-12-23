# KnoxModsParity

<img src="docs/assets/KnoxModsParity-README.svg" alt="KnoxModsParity" width="128">

[![Project Zomboid — B42.23](https://img.shields.io/badge/Project%20Zomboid-B42.23-876f49)](https://store.steampowered.com/app/108600/Project_Zomboid/)
[![ZombieBuddy](https://img.shields.io/badge/Java-ZombieBuddy-2563eb)](https://github.com/zed-0xff/ZombieBuddy)
[![CI](https://github.com/Duby67/KnoxModsParity/actions/workflows/ci.yml/badge.svg?branch=develop)](https://github.com/Duby67/KnoxModsParity/actions/workflows/ci.yml)
[![MITNC-1.0](https://img.shields.io/badge/license-MITNC--1.0-7c3aed)](LICENSE)
![Steam Workshop — скоро](https://img.shields.io/badge/Steam%20Workshop-%D0%A1%D0%BA%D0%BE%D1%80%D0%BE-171a21?logo=steam&logoColor=white)

Java-мод для Project Zomboid, предназначенный для диагностики и устранения расхождений модов между клиентом и сервером. Основа модификации движка — [ZombieBuddy](https://github.com/zed-0xff/ZombieBuddy).

## Задачи

- Определять точную причину ошибок `File doesn't exist on the client`, `File doesn't exist on the server` и несовпадения контрольных сумм.
- Сопоставлять фактически выбранные Lua-файлы и другие проверяемые игрой ресурсы: Mod ID, Workshop ID, относительный путь и контрольную сумму.
- Отличать изменение порядка обхода файлов от настоящего отсутствия файлов, различий содержимого, конфликтов путей и версий модов.
- Устранять воспроизведённые ложные несовпадения, сохраняя порядок загрузки модов, приоритет переопределений и проверку целостности.
- Помогать восстановить конкретный несовпадающий мод без переустановки всей коллекции. Автоматическое восстановление рассматривается после диагностики.

## Ограничения

`DoLuaChecksum` остаётся включённым. Реальные расхождения по-прежнему должны препятствовать подключению. Мод не отключает античит, не подменяет игровые файлы чужими версиями и не добавляет игровые механики.

Первая целевая версия игры — Build 42.23; целевые платформы — Windows и Linux. Совместимость с версией игры, ZombieBuddy, Console Fixes и MinidoracatJavaPatchFor42 предстоит проверить.

## Установка

Проект на этапе исследования. Устанавливаемого пакета и релиза в Steam Workshop пока нет.

## Разработка

- [Структура и подход к разработке](docs/DEVELOPMENT.md).
- [Участие в проекте](docs/CONTRIBUTING.md).
- [План разработки](docs/TODO.md), [история изменений](docs/CHANGELOG.md).
- [Выпуск](docs/RELEASING.md), [безопасность](docs/SECURITY.md).

## Лицензия

[MITNC-1.0](LICENSE) применяется к собственным материалам проекта. Права на Project Zomboid, ZombieBuddy и сторонние моды остаются у их правообладателей.
