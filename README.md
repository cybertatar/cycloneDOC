# Cyclone: документация продуктового дизайн-процесса

**Cyclone** — кроссплатформенный BitTorrent-клиент нового поколения для **macOS**, **Windows 11**, **Web (Desktop + Mobile)** и **Android (Material 3)**.

Этот репозиторий фиксирует полный путь создания продукта: от анализа рынка и продуктовых гипотез до дизайн-системы на Figma Variables, 90 экранов на 4 платформах и разбора инженерно-дизайнерских решений. Материалы собраны так, чтобы на их основе можно было без потерь собрать портфолийный кейс для [tyncherov.design](https://tyncherov.design).

- **Автор:** Даниил Тынчеров, продуктовый дизайнер
- **Основной файл в Figma:** [Cyclone · Figma Design File](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt)

---

## Ключевые цифры системы

| Слой | Объём | Детали |
| :--- | :--- | :--- |
| **Платформы** | **4** | macOS, Windows 11 (Fluent 2), Web (Desktop + Mobile), Android (Material 3) |
| **Экраны и состояния** | **90** | macOS (23), Windows 11 (23), Web Desktop (20) + Mobile Web (9), Android (15) |
| **Figma Variables** | **181** | 5 коллекций: `brand` (55), `alias` (57), `mapped` (48), `responsive` (12), `platform` (9) |
| **Цветовая система** | **42 + 34** | 42 примитива `brand` (6 шкал) и 34 семантических роли `mapped` (Light & Dark, WCAG 2.2 AA) |
| **Иконки (SSOT)** | **46** | Векторные компоненты `24×24`, `SCALE`, 100% привязка к переменным |
| **UI Kit и паспорта** | **53** | Атомы, молекулы, композируемые организмы с нативными Figma Slots + 53 паспорта |
| **Страницы в Figma** | **15** | 4 логические группы с нативными разделителями |

---

## Навигация по документации

Документация выстроена в хронологическом и логическом порядке работы над проектом:

1. [01 · Исследование, рынок и гипотезы](docs/01-discovery-and-research.md)
   Проблема категории, аудит конкурентов (qBittorrent, Transmission, VueTorrent, Fragments, LibreTorrent, µTorrent), сегменты и JTBD, матрица фич и ключевые дифференциаторы (`VPN Guard` и `Share to Telegram`).
2. [02 · Информационная архитектура и вайрфреймы](docs/02-ia-and-architecture.md)
   Принцип Progressive Disclosure, трёхпанельный десктоп, адаптация навигации под 4 ОС, переходы между состояниями и входы в настройки.
3. [03 · Бренд, логотип, иконки приложений и обложка](docs/03-brand-and-identity.md)
   Нейминг Cyclone, геометрия знака, проблема микромасштабирования фавикона `16×16` и решение через `outlineStroke()`, апп-иконки под 4 ОС и эволюция обложки файла.
4. [04 · Дизайн-система: токены, цвет, типографика и компоненты](docs/04-design-system.md)
   Пятиколлекционная архитектура Variables, 100% наследование `brand → alias → mapped`, аудит WCAG 2.2 AA, типографика `Onest` + `JetBrains Mono`, 46 иконок, 53 компонента с Figma Slots и паспорта.
5. [05 · Пользовательские сценарии на 4 платформах](docs/05-user-flows-and-platforms.md)
   Карта всех 90 экранов: macOS, Windows 11 (Fluent 2), Web Desktop + Mobile Web и Android (Material 3). Реальные платформенные отличия без «одинакового веб-окна».
6. [06 · Инженерные и дизайн-решения (Design Log)](docs/06-decisions-and-iterations.md)
   Изнанка процесса: отказ от обводок (`zero borders`) и Spacer-фреймов, оптическое выравнивание, поломки Auto Layout и слотов, честные фиксы контраста и структура Figma-файла.
7. [07 · План кейса для портфолио](docs/07-portfolio-case-outline.md)
   Готовый каркас повествования для [tyncherov.design](https://tyncherov.design): структура секций, акценты для продуктовых команд и список скриншотов из Figma.

---

## Карта страниц в Figma

Файл организован в 4 группы с нативными разделителями Figma:

- **Обложка:** [Cover](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt?node-id=153-12)
- **Исследование и продукт:**
  [Задача](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt?node-id=0-1) ·
  [Анализ рынка](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt?node-id=1-2) ·
  [Фичи и приоритизация](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt?node-id=1-3) ·
  [JTBD, сценарии и гипотезы](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt?node-id=1-4) ·
  [ИА и вайрфреймы](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt?node-id=7-2)
- **Дизайн-система:**
  [Brand, Logo & App Icons](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt?node-id=151-2) ·
  [Foundations](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt?node-id=163-344) ·
  [Icons (SSOT)](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt?node-id=49-2) ·
  [UI Kit (Components & Slots)](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt?node-id=43-2) ·
  [Component Passports](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt?node-id=149-2)
- **Платформы и флоу:**
  [macOS · User Flow](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt?node-id=86-2) ·
  [Windows 11 · User Flow](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt?node-id=132-2672) ·
  [Web · Desktop & Mobile Flow](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt?node-id=106-2221) ·
  [Android · Material 3 Flow](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt?node-id=143-2)
