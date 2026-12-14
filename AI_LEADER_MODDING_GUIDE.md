# Гайд и шаблон для разработки лидеров в Leaders Plus (Unciv / Civ V G&K)

## 0. КЛЮЧЕВЫЕ ПРАВИЛА

НИКОГДА не открывай Building.json полностью. фетчи только те строки, что я назваю.(например 400-520).
Uniques довольно узкий, и в нем часто нет чистых строк для реализаций моих предложенных механик. Это легко лечится тем что можно обходить через новые здания/ресурсы и лесенки строк на проверку каждого здания/ любого обьекта.

## 1. Структура проекта и базовые правила
- **Рабочая директория мода:** `C:\MyProjects\Leaders-Plus\jsons\`
- **Основные файлы:**
  - `Buildings.json` — здания лидеров, скрытые триггер-/лестничные здания, уникальные здания и проекты-районы.
  - `Units.json` — уникальные и модифицированные юниты.
  - `UnitPromotions.json` — скрытые и особые повышения.
  - `TileImprovements.json` — уникальные улучшения и тегированные базовые улучшения.
  - `TileResources.json` — бонус-флаги лидеров (`"Bonus"`) и лимитирующие квоты (`"Strategic"`).
  - `GlobalUniques.json` — глобальные эффекты, применяемые ко всем державам (например, дебаффы противников).
  - `translations\Russian.properties` — локализация названий и текстов `replacementTextForUniques`.
- **Важно для extension-мода (`Civ V - Gods & Kings`):**
  Если переопределяется ванильный объект (юнит `Minuteman`, улучшение `Mine`, `Quarry`, `Lumber mill`, здание `Market`), нужно полностью перенести все его базовые поля из `Civ V - Gods & Kings` (`cost`, `strength`, `turnsToBuild`, `techRequired`, `terrainsCanBeBuiltOn`, `uniques`, `shortcutKey` и т.д.), иначе Unciv затрёт их пустыми значениями.

---

## 2. Шаблон лидера

### Здание лидера (`Buildings.json`)
```json
{
  "name": "Leader Title (Leader Name)",
  "uniqueTo": "Civilization",
  "cost": 1,
  "replacementTextForUniques": "[Line 1 description]
[Line 2 description]",
  "uniques": [
    "Unsellable",
    "Only available <without [Leader limit]>",
    "Provides [1] [Leader limit]",
    "Provides [1] [LeaderName bonus]",
    "...рабочие уники...",
    "Destroyed when the city is captured",
    "Triggers a global alert upon build start",
    "Cannot be purchased"
  ]
}
```
> Примечание: в `replacementTextForUniques` перенос строки делается напрямую (каждая строка в отдельных `[...]`), без экранирования, чтобы каждая строка сопоставлялась с отдельным ключом в `translations\Russian.properties`.

### Бонус-флаг лидера (`TileResources.json`)
```json
{
  "name": "LeaderName bonus",
  "resourceType": "Bonus",
  "uniques": ["Will not be displayed in Civilopedia"]
}
```

### Перевод (`translations\Russian.properties`)
```properties
Leader Title (Leader Name) = Название способности (Имя Лидера)
Civilization's leader – Leader Name = Лидер Цивилизации – Имя Лидера
Line 1 description = Описание первой строки
Line 2 description = Описание второй строки
```

---



## 3. Проверенные ограничения Unciv и обходные решения (Workarounds)

### 3.1. Глобальные `Stats` на зданиях игнорируются движком
- В `CivInfoStatsForNextTurn.getGlobalStatsFromUniques()` уник `Stats` (`"[+2 Happiness] <...>"`) на объектах типа `Building` и `Wonder` **пропускается**.
- **Решение:**
  1. Для разового эффекта на империю от здания в столице использовать `StatsPerCity` с фильтром `[in capital]`:
     `"[-4 Happiness] [in capital] <with [Cotton]>"`.

### 3.2. работа от обратного
- В случаях когда есть только одно условие, а нужно реализовать обратное, можно реализовать глобальное, сделав отрицательный бонус в случаае условие. Например:
- В `Conditionals.kt` есть `<on foreign continents>`, но **нет** `<on home continent>` / `<not on foreign continents>`.
- **Боевая мощь на своём континенте:**
  `"[+10]% Strength"` + `"[-10]% Strength <on foreign continents>"` (суммарно даёт `+10%` дома и `0%` на чужом континенте).

### 3.3. Ранний уникальный юнит без базовой технологии
- Чтобы юнит (например, `Minuteman`) открывался по эре для одного лидера и по технологии для остальных:
  - Убрать поле `"requiredTech"` у юнита.
  - Добавить `"Only available <starting from the [Renaissance era]>"` и `"Unavailable <before discovering [Gunpowder]> <without [Washington bonus]>"`.
- В формуле цены покупки за золото (`(30 * prodCost)^0.75`) снижение стоимости производства на `15%` (`"[-15]% production cost"`) даёт ~`-11.5%` цены в золоте; точную скидку добираем через `"[Gold] cost of purchasing [Unit] units [-4]%"`.
- Повышения, выданные через `"All newly-trained [...] units [in all cities] receive the [...] promotion"`, срабатывают как при найме, так и при покупке за золото, и сохраняются при улучшении юнита.

### 3.4. Лимит построек через скрытый стратегический ресурс
- Когда нужно выдать квоту с определённой эры и видеть остаток в верхней панели **только нужному лидеру**:
  1. В `TileResources.json` создаём ресурс с `"resourceType": "Strategic"` (без `revealedBy`) и униками:
     - `"Not shown on world screen <without [Roosevelt bonus]>"`
     - `"Not shown on world screen <before the [Industrial era]>"`
     - `"Will not be displayed in Civilopedia <without [Roosevelt bonus]>"`
  2. На здании лидера: `"Provides [4] [QuotaResource] <starting from the [Industrial era]>"`.
  3. На целевом здании: `"Consumes [1] [QuotaResource]"` (при захвате/разрушении города со `"Destroyed when the city is captured"` квота возвращается).

### 3.5. Районы и особые улучшения через `CreatesOneImprovement`
- У здания: `"Creates a [National Park] improvement on a specific tile"` (здания по умолчанию ограничены 1 на город; этот уник **не** принимает условных модификаторов на себе — условия вешаются на `Only available`).
- В `TileImprovements.json` у такого улучшения:
  - **НЕ ставить** `"Unbuildable"` — иначе `Building.getRejectionReasons` -> `canBuildImprovement` посчитает, что улучшение нельзя разместить ни на одной клетке. Вместо этого просто не указывать `"turnsToBuild"` (значение по умолчанию `-1` запрещает рабочим строить его вручную).
  - При `"Unpillagable"` **не** оставлять `"Pillaging this improvement yields..."` (ошибка валидатора).
  - Чтобы разрешить постройку на лесах/джунглях/болотах/холмах без вырубки леса, указать `"terrainsCanBeBuiltOn": ["Land", "Hill", "Forest", "Jungle", "Marsh"]` и **не** добавлять `"Removes removable features when built"`.
  - Озеро в G&K называется `"Lakes"`, а не `"Lake"`.
  - Бонус за саму клетку с рекой пишется как `"[...] from [River] tiles"` (`ImprovementStatsOnTile`), т.к. `for each adjacent [River]` проверяет соседние клетки у реки, а не текущую.
  - Если нужно ограничить суммарный штраф снизу (не ниже 0), группе штрафных улучшений (`Mine`, `Quarry`, `Lumber mill`) выдаётся общий тег (напр. `"ParkPenalty"`), а на улучшении пишется лесенка `<with [0] to [0] neighboring [ParkPenalty] tiles>`, `<with [1] to [1]...>`, `<with [2] to [2]...>`.

### 3.6. Триггеры с окном ходов и однократным срабатыванием за цикл
- Проверка номера хода: `<when number of [turns] is between [40] and [50]>` (не зависит от скорости игры).
- Чтобы триггер события (например, Золотой век в окне 40–50) не срабатывал дважды за одно окно и ловил как вход в ЗВ, так и уже идущий ЗВ:
  - Дублировать пару триггеров: `<upon entering a Golden Age>` и `<upon turn start> <during a Golden Age>`.
  - На каждый цикл делать скрытое маркер-здание (`Lincoln Debate 40`, ...), а более высокий уровень (`Lincoln Term 2`) ставить **выше** в списке уников с проверкой `<if [Lincoln Term 1] is constructed...>` и `<if [Lincoln Debate W] is not constructed>`.
  - Выдаваемым зданиям (`Lincoln Term 1/2`) ставить `"Destroyed when the city is captured"` и `<with [Lincoln bonus]>` на их бонусах, чтобы при захвате враг не получил эффект.

### 3.7. Жёсткие ограничения Unciv (прямыми униками не делается)
1. **Восстановление влияния на ГГ:** `CityStateInfluenceRecoversTwiceNormalRate` (`"City-State Influence recovers at twice the normal rate"`) — строго булевый **x2**, без параметра числа (6x сделать нельзя).
2. **Дополнительные слоты специалистов:** `Building.newSpecialists()` читает статическое поле JSON `specialistSlots` без учёта уников. Обход: авто-выдача дублирующих зданий со специалистами при постройке базовых (`Market` -> скрытый дубль с 1 слотом торговца и т.д.).
3. **Подсчёт числа религий в городе:** движок отслеживает только мажоритарную религию (`<in cities with a [major] religion>`), не количество религий в городе.
4. **Потеря города с проверкой населения:** `TriggerUponLosingCity` вызывается без `city` в `GameContext` — нельзя отфильтровать потерю города с `10+` населения (триггер срабатывает на потерю любого города).
5. **Урон против «ранее принадлежавших нам» городов:** у `CityCombatant` нет фильтра по прошлому владельцу города.
6. **Покупка религиозных зданий за золото:** `"May buy [{Faith} {Buildings}] buildings with [Gold] [in all cities]"` обходит `Unbuildable` даже без принятого верования; для ограничения «1 покупка на город» нужен маркер-ресурс запрета, выдаваемый каждым таким зданием в городе (`Consumes` / условие без ресурса).

---

## 4. Запланированные правки (очередь после Америки)
1. **Австрия (Мария Терезия):** добавить к военным триггерам (15 и 5 ходов) `"City-State Influence recovers at twice the normal rate"` (максимум движка 2x вместо 6x).
2. **Нидерланды:**
   - **Вильгельм Оранский:** `+1` Счастья в городах с мажоритарной религией; `+2` Золота за связанный город с религией до основания религии; `-1` Веры и `+3` Золота со святилищ/религиозных зданий (учитывая содержание); покупка религиозных зданий за Золото с Ренессанса с городским ресурсом-блокиратором повторной покупки (вера не блокируется).
   - **Вильгельмина:** лесенка дублирующих зданий-специалистов при постройке зданий со специалистами + `+1 Gold` за специалиста + `+25%` ОВИ в городах с 10+ населения; «Сопротивление» при потере *любого* города — длительность **5 ходов**, без бонуса против ранее потерянных городов.
   - **Ян Питерсзоон Кун:** проверить в движке работу `ConditionalNearTiles` (радиус `[1000]`) с фильтром клетки-люкса+улучшения на дружественной территории + проверку выбранной компании (Land/Navy) и отсутствия люкса в казне.
