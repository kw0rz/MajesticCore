<div align="center">

# ⚡ Majestic Core

**Современный административный биндер для GTA 5 RP (Majestic RP)**

[![Version](https://img.shields.io/badge/version-2.4.0-FF1654?style=for-the-badge)](https://github.com/kw0rz/MajesticCore/releases)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![PySide6](https://img.shields.io/badge/UI-PySide6-41CD52?style=for-the-badge&logo=qt&logoColor=white)](https://doc.qt.io/qtforpython-6/)
[![Platform](https://img.shields.io/badge/OS-Windows%2010%2F11-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/kw0rz/MajesticCore)

[📥 Скачать последний релиз](https://github.com/kw0rz/MajesticCore/releases) · [🐛 Сообщить о баге](https://github.com/kw0rz/MajesticCore/issues)

</div>

---

## ✨ Возможности

- **⚡ Умные триггеры (608 встроенных):** автоопределение раскладки (`RU ↔ EN`), автоматическое склонение текста по полу персонажа, подстановка переменных (`%dis%`, `%gadis%`, `%zgadis%`, `%Dimension%`), импорт/экспорт в JSON.
- **⚖ Система разбора тикетов:** очередь жалоб по ссылкам, встроенный **Редактор правил**, конструктор наказаний (`Demorgan`, `Warn`, `Ban`, `Hardban`, `Gunban`, `Mute`) с автоформатированием времени (`ЧЧ:ММ`), автоматическим переносом команд в **Выдачу** и копированием готового отчёта.
- **➤ Массовая выдача:** построчная отправка команд в чат GTA5 с настраиваемой паузой, прогресс-баром и автоматической остановкой при сворачивании игры.
- **⌨ Бинды и Быстрые ответы:** запись любых сочетаний клавиш по одному нажатию, поддержка `{Left N}`, `{Enter}`, `{F5}` и автосохранение всех изменений.
- **⚑ Ивенты и ТП-серии:** быстрые серии телепортов и спавна авто (Стрелы, AR, Дерби, Вышибалы) с защитой от срабатывания вне окна `GTA5.exe` + фам-таймеры.
- **◎ Автокликер и Оверлей:** клик-сквозной оверлей счётчика репортов поверх игры и встроенный кликер ЛКМ (`hold` / `toggle`).
- **✦ Кастомизация:** 14 встроенных тем (включая фирменную тему **Majestic**), создание и импорт своих тем, выбор шрифта, масштаба и тихий звук наведения как в лаунчере.
- **↻ Автообновление:** встроенная проверка и установка обновлений прямо из [GitHub Releases](https://github.com/kw0rz/MajesticCore/releases).

---

## 🚀 Установка и запуск

### Вариант 1: Готовый EXE (рекомендуется)
1. Скачайте последний `MajesticCore.exe` на странице [Releases](https://github.com/kw0rz/MajesticCore/releases).
2. Запустите файл и пройдите быструю первичную настройку.

### Вариант 2: Запуск из исходников
```cmd
git clone https://github.com/kw0rz/MajesticCore.git
cd MajesticCore
py -m pip install -r requirements.txt
py main.py
```

---

## 📦 Сборка в единый EXE

Запустите `build.bat` в корне проекта — PyInstaller автоматически соберёт автономный файл `dist\MajesticCore.exe` со всеми ресурсами.

---

## 🗂 Структура проекта

```text
MajesticCore/
├── main.py                  # Точка входа
├── build.bat                # Сборка в единый .exe
├── config/
│   ├── settings.py          # Конфигурация и статистика
│   └── themes.py            # Темы и генератор стилей QSS
├── core/
│   ├── win32_input.py       # Win32 ввод, раскладки и проверка GTA5
│   ├── triggers.py          # Движок хотстрингов
│   ├── binds.py             # Глобальные бинды и быстрые ответы
│   ├── actions.py           # Вход, ТП-серии, фам-таймеры
│   ├── issue.py             # Массовая выдача команд
│   ├── clicker.py           # Автокликер для GTA5
│   ├── tickets.py           # Хранилище тикетов и правил
│   └── updater.py           # Автообновление через GitHub Releases
├── ui/                      # Интерфейс PySide6 (главное окно, оверлей, попап, вкладки)
└── data/                    # База триггеров, правил, быстрых ответов и звук наведения
```
