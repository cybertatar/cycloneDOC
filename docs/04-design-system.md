# 04 · Дизайн-система: токены, цвет, типографика и компоненты

**Ссылки на Figma:** [Foundations](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt?node-id=163-344) · [Icons (SSOT)](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt?node-id=49-2) · [UI Kit (Components & Slots)](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt?node-id=43-2) · [Component Passports](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt?node-id=149-2)

---

## 1. Архитектура токенов: 5 коллекций, 181 переменная

Вся дизайн-система построена на Figma Variables без единого жёстко зашитого цвета внутри UI Kit. Архитектура следует стандартам EightShapes (Nathan Curtis) и Figma Design Systems:

| Коллекция | Уровень | Режимы (Modes) | Переменных | Роль в системе |
| :--- | :--- | :--- | :--- | :--- |
| **`brand`** | Tier 1 (Primitives) | `Value` | **55** (42 цвета, 11 чисел) | Сырая палитра примитивов (6 шкал) и базовые шаги. Никогда не привязывается к UI напрямую. |
| **`alias`** | Tier 2 (Aliases) | `Value` | **57** (42 цвета, 15 чисел) | Ролевые алиасы (`primary`, `neutral`, `success`, `warning`, `danger`, `telegram`), отделяющие палитру от семантики. |
| **`mapped`** | Tier 3 (Semantic) | `Light`, `Dark` | **48** (34 цвета, 14 чисел) | Семантические роли UI (`bg/*`, `text/*`, `icon/*`, `fill/*`). Переключение темы происходит одной коллекцией. |
| **`responsive`** | Adaptive Type | `Desktop`, `Mobile` | **12** | Адаптивная типографика и высоты строк для десктопа и мобильных экранов. |
| **`platform`** | Multi-Platform | `macOS`, `Web`, `Windows`, `Android` | **9** | Платформенная геометрия: радиусы окон/карточек/контролов, ширина сайдбара и инспектора, высота тулбара, минимальная высота тач-цели и флаг `show-traffic-lights`. |

---

## 2. Цветовая система и аудит WCAG 2.2 AA

### Полная палитра и 100% наследование
- **42 примитива `brand`** разложены по 6 шкалам: `Neutral`, `Indigo (Primary)`, `Emerald (Success)`, `Amber (Warning)`, `Red (Danger)`, `Telegram`.
- **Все 34 семантических цвета `mapped`** распределены по 6 логическим группам:
  1. *Поверхности и слои (7):* `bg/page`, `bg/sidebar`, `bg/inspector`, `bg/surface`, `bg/surface-selected`, `bg/control`, `bg/track`.
  2. *Действия и состояния (8):* `bg/action/primary` (+ hover), `bg/action/secondary` (+ hover), `bg/action/soft`, `bg/action/telegram` (+ hover), `text/action/primary`.
  3. *Прогресс и индикаторы (3):* `fill/accent`, `fill/success`, `fill/warning`.
  4. *Статусы (6, 3 пары):* `bg/status/*` + `text/*` для `success`, `warning`, `danger`.
  5. *Текст и иерархия (4):* `text/primary`, `text/secondary`, `text/tertiary`, `text/on-color`.
  6. *Иконки (6):* `icon/primary`, `icon/secondary`, `icon/on-color`, `icon/action/primary`, `icon/success`, `icon/warning`.

На странице [Foundations](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt?node-id=163-374) каждая карточка показывает живой сплит Light/Dark, HEX и точную цепочку наследования `alias → brand`, считанную напрямую из Figma Variables.

### Пройденный аудит доступности (WCAG 2.2 AA)
Все 42 рабочие цветовые пары в Light и Dark Mode проверены на контрастность `>= 4.5:1`. Во время аудита были найдены и исправлены 3 проблемных токена, причём фикс был внесён честно через всю пирамиду `brand → alias → mapped`:
- `bg/action/telegram` → `#137AB2` (`palette/telegram/600`), контраст с белым текстом **4.72:1 (AA)**.
- `bg/action/primary` (Dark) → `#5257EC` (`palette/indigo/550`), контраст с белым текстом **5.34:1 (AA)**.
- `text/action/primary` (Dark на `bg/action/soft`) → `#A5B4FC` (`palette/indigo/300`), контраст **6.16:1 (AA)**.

---

## 3. Типографика (`Onest` + `JetBrains Mono`)

- **`Onest`** отвечает за весь русскоязычный и англоязычный интерфейс: чистая кириллица, спокойный характер, отличная читаемость в мелких кеглях.
- **`JetBrains Mono`** используется для скоростей (`14.8 МБ/с`), объёмов (`18.4 / 28.6 ГБ`), процентов, путей на диске и шорткатов (`⌘K`, `Ctrl+K`), чтобы цифры не «прыгали» при обновлении в реальном времени.
- **Строгая 4px-сетка `line-height`:** все строки кратны `4px` (`16`, `20`, `24`, `28`, `32`).
- **Мобильное правило инпутов:** поля ввода на мобильных экранах имеют кегль `>= 16px`, чтобы iOS Safari не делал автоматический зум при фокусе.

---

## 4. Иконки (SSOT): 46 векторных компонентов

Страница [Icons (SSOT)](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt?node-id=49-2) содержит **46 компонентных иконок `24×24`** в 6 категориях:
1. Действия и управление (8)
2. Навигация и виды (8)
3. Файлы, диски и медиа (8)
4. Сеть, VPN и шеринг (8)
5. Системные и UI (8)
6. Платформы и системные контролы: Windows и Android (6)

Все иконки построены на единой сетке (`stroke 1.75px`, `round caps/joins`, `constraints: SCALE`) и привязаны к `mapped/icon/primary`, поэтому автоматически адаптируются под светлую и тёмную темы.

---

## 5. UI Kit (53 компонента с Figma Slots) и Component Passports

Страница [UI Kit](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt?node-id=43-2) построена по принципам Atomic Design с использованием нативных **Figma Slots**:
- **Атомы (12) и Молекулы (19):** кнопки, бейджи, инпуты, свитчеры, чекбоксы, радио-карточки, баннеры (`Alert Banner`), прогресс-бары, строки настроек, чипы фильтров, карточки торрентов и табличные строки.
- **Композируемые организмы (15):** `App Sidebar`, `Inspector Panel`, `Data Table`, `Window Toolbar` (с булевым свойством `Show Settings`), `Window Status Bar`, `Modal Shell` (с `Show Close` и `FILL`-слотами), `Bottom Sheet Shell`, `Popover Shell`, `Menu Popover`, `Surface Card`.
- **Платформенные компоненты (7):** `Win Title Bar` (с логотипом Cyclone), `Server Switcher`, `Mobile Header`, `Mobile Bottom Bar`, `Android Status Bar` (обёртка над официальным Google Material 3 `Building Blocks/status-bar`, перепривязанным к `mapped/text/primary`), `M3 Top App Bar`, `M3 FAB`.

На отдельной странице [Component Passports](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt?node-id=149-2) сгенерированы **53 паспорта компонентов** с живым масштабированным превью, списком реальных `componentPropertyDefinitions`, привязанных переменных `boundVariables` и правилами использования.
