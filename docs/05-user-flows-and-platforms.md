# 05 · Пользовательские сценарии на 4 платформах (90 экранов)

Все экраны собраны исключительно из компонентов UI Kit, подключены к коллекциям Variables (`mapped`, `responsive`, `platform`) и связаны в сквозные User Flows.

Единый принцип для всех платформ: **ни одна модалка и ни один Bottom Sheet не висят в вакууме**. Все диалоги показаны в реальном контексте рабочего окна с затемнением `Scrim 36–42%`.

---

## 1. macOS · User Flow (23 экрана и состояния, 25 связей)

**Ссылка на Figma:** [macOS · User Flow](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt?node-id=86-2)  
**Режимы Variables:** `platform → macOS` (`radius/window: 16px`, `radius/card: 16px`, `radius/control: 8px`, `show-traffic-lights: true`), `responsive → Desktop`.

**Ключевые ветки сценария:**
- **Первый запуск:** Онбординг Шаг 1 (выбор режима VPN Guard) → Онбординг Шаг 2 (папка загрузки и приватность) → `Empty State` с зоной Drag-and-Drop.
- **Главный хаб и виды:** `Cards Light` (хаб), `Cards Dark`, `Gallery View`, `Table View` (стиль macOS Finder без обводок), раскрытый `Inspector Panel` (вкладки `Обзор`, `Файлы`, `Сеть`).
- **Диалоги в контексте (`1392×660` + Scrim 36%):** Добавление торрента (с проверкой места и деревом файлов), Предупреждение VPN Guard, Шеринг в Telegram, Безопасное удаление, Командная палитра (`⌘K`).
- **Настройки и системная интеграция:** Окно настроек (`⌘,`), виджет в строке меню `Menu Bar`, поповеры «Тихий режим» и Multi-Disk, крайние состояния (нехватка места на диске, 0 сидов).

---

## 2. Windows 11 · User Flow (23 экрана и состояния, 25 связей)

**Ссылка на Figma:** [Windows 11 · User Flow](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt?node-id=132-2672)  
**Режимы Variables:** `platform → Windows` (`radius/window: 8px`, `radius/card: 8px`, `radius/control: 4px`, `show-traffic-lights: false`), `responsive → Desktop`.

**Осознанные отличия от macOS (по Microsoft Fluent 2):**
- Нативный `Win Title Bar` с логотипом Cyclone и системными кнопками `Minimize / Maximize / Close`.
- Кнопка Настроек вынесена в `Window Toolbar` (`Show Settings = true`, перед переключателем инспектора), хоткей `Ctrl+,` и поиск `Ctrl+K`.
- **Обратный порядок кнопок в модалках по Fluent 2:** Primary CTA слева, Secondary / Отмена справа (в отличие от macOS и Web).
- Локализация системных путей и терминов: `Диск (C:)`, `Открыть в Проводнике`, `Смотреть в VLC`, системный виджет `System Tray Flyout` вместо Menu Bar.

---

## 3. Web · Desktop & Mobile Flow (29 экранов: 20 Desktop + 9 Mobile)

**Ссылка на Figma:** [Web · Desktop & Mobile Flow](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt?node-id=106-2221)  
**Режимы Variables:** `platform → Web`, переключение `responsive → Desktop` и `responsive → Mobile`.

Страница разделена на две независимые схемы:
1. **Desktop Web Flow (20 экранов):**
   - Экран авторизации на сервере (с отключённой кнопкой закрытия модалки `Show Close = false`).
   - `Server Switcher` в сайдбаре для переключения между удалёнными хостами (например, домашний NAS и VPS).
   - Полный цикл управления раздачами, тёмная тема, настройки через тулбар, модалки в контексте браузерного окна.
2. **Mobile Web Flow (9 экранов):**
   - Адаптивная 4-вкладочная навигация (`Раздачи`, `Память`, `Сеть`, `Настройки`).
   - Тач-цели `>= 44px`, инпуты `>= 16px` (защита от автозума iOS Safari).
   - Контекстные `Bottom Sheet` с кнопками `50/50` (`FILL`).

---

## 4. Android · Material 3 Flow (15 экранов, 14 связей)

**Ссылка на Figma:** [Android · Material 3 Flow](https://www.figma.com/design/oo1zGzE54uH3PNiGmpHLzt?node-id=143-2)  
**Режимы Variables:** `platform → Android` (`radius/window: 24px`, `radius/card: 16px`, `radius/control: 12px`, `target/min-h: 48px`), `responsive → Mobile`.

**Нативные паттерны Android (390×844):**
- Официальный Google Material 3 `Status Bar` (внутренние слои перепривязаны к `mapped/text/primary` для корректного Dark Mode), `M3 Top App Bar` и `M3 FAB +`.
- Все 4 вкладки нижней навигации: `Раздачи` (Light и Dark), `Память` (выбор внутренней памяти и SD-карты), `Сеть` (VPN Guard и лимиты), `Настройки`.
- Мобильные сценарии и edge cases: автоматическая пауза при переходе на 5G / снятии с зарядки, диалог нехватки места с предложением переключиться на SD-карту, системный Share + Snackbar и постоянное уведомление фонового сервиса (`Foreground Service Notification`) в шторке Android.
