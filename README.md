# AetheriaRPG

RPG-плагин для Paper 1.21.4 (Java 21, Maven, без NMS и сторонних плагинов-зависимостей).

## Сборка
```
mvn clean package
```
Готовый файл: `target/AetheriaRPG-1.0.0.jar`  -> положить в `plugins/` сервера Paper 1.21.4 (нужна Java 21).

## Управление
- `/rpg` - главное меню (при первом входе открывается выбор класса)
- `F` - способность 1, `Shift+F` - способность 2, `Shift + ЛКМ по воздуху` - способность 3 (или `/rpg cast <1-3>`)
- `/rpg stats [игрок]`, `/rpg reload`, `/rpg setlevel <игрок> <1-100>`, `/rpg addxp <игрок> <n>`,
  `/rpg setclass <игрок> <WARRIOR|MAGE|ARCHER|ASSASSIN>`, `/rpg item <редкость> [уровень] [игрок]`

## Права
- `aetheriarpg.use` (по умолчанию все), `aetheriarpg.admin` (по умолчанию OP)

## Файлы конфигурации (plugins/AetheriaRPG/)
`config.yml`, `classes.yml`, `abilities.yml`, `quests.yml`, `messages.yml`; база данных: `aetheria.db` (SQLite).

## Тестирование на сервере
1. Сервер Paper 1.21.4 + Java 21, положить JAR в `plugins/`, запустить. В консоли должно быть `AetheriaRPG включён.` (SQLite-драйвер уже входит в Paper).
2. Зайти: откроется выбор класса. Выбрать класс, проверить `/rpg stats`.
3. `/rpg setlevel <ник> 25` - открываются все способности; `F`, `Shift+F`, `Shift+ЛКМ по воздуху` (или `/rpg cast 1-3`) - проверить частицы, урон, перезарядку на манекене/мобах.
4. `/rpg item LEGENDARY` - выдать предмет, проверить бонусы характеристик и требование уровня.
5. Убить мобов - опыт на action bar; `/rpg quests` - ежедневные задания; перезайти - данные сохраняются (`plugins/AetheriaRPG/aetheria.db`).
6. Изменить YAML и выполнить `/rpg reload`.
