<div align="center">

# 👋 Привет, я romamuravey!

**Пишу удобные локальные утилиты, игровые инструменты и QoL-моды для Windows на Python и C++** — без рекламы, без подписок и без лишнего мусора.

![Windows](https://img.shields.io/badge/OS-Windows%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-8b5cf6?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B20-MSVC-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Win32](https://img.shields.io/badge/Win32%20%2F%20WinRT-5c6bc0?style=for-the-badge)

</div>

---

## 🚀 Утилиты для Windows

| Проект | Описание | Стек |
| --- | --- | --- |
| **[✦ DropSort](https://github.com/romamuravey/DropSort)** | **Авто-сортировщик папки «Загрузки»** в реальном времени. Ждёт окончания скачивания, раскладывает файлы по твоим правилам (включая другие диски), кидает кликабельные Windows-уведомления и умеет откатывать переносы (Undo). | `Python` `Tkinter` `Watchdog` `Windows Toasts` |
| **[🎬 ScriptCut](https://github.com/romamuravey/ScriptCut)** | **Редактор сценариев + быстрый плеер для записей OBS.** Мгновенный стриминг тяжёлых видеофайлов (40+ ГБ), скорость до 4x, привязка таймкодов к сценам, телесуфлёр, подсчёт хронометража речи и экспорт нарезки в **DaVinci Resolve (`.edl`)**. | `Python` `FastAPI` `HTML/JS` `HTTP 206` |
| **[🖱️ MouseHub](https://github.com/romamuravey/MouseHub)** | **Профили для доп. кнопок мыши (`F13–F16`).** Переключатель профилей с красивым HUD-оверлеем: *Игры* (не мешает биндам), *Монтаж (DaVinci)* и *QoL* (мгновенный мультимониторный OCR-скриншот текста в буфер + закрепление любого окна поверх всех). | `Python` `Win32 Hooks` `WinRT OCR` `MSS` |

---

## 🎮 Игровые утилиты и моды (Single-Player)

| Проект | Описание | Сборка |
| --- | --- | --- |
| **[🧙 HotA-Earth-Advisor](https://github.com/romamuravey/HotA-Earth-Advisor)** | **Read-Only советник по навыкам для Heroes III: HotA 1.8.x.** Читает героев из памяти без вмешательства в игру, точно воспроизводит ГПСЧ HotA и строит кратчайший маршрут до Магии Земли или любого другого навыка (BFS + «Что если» для Хижины ведьмы). | **[⬇ Скачать .exe](https://github.com/romamuravey/HotA-Earth-Advisor/releases)** · `Python` |
| **[🐱 Kotamon-Mod](https://github.com/romamuravey/Kotamon-Mod)** | **Single-player QoL мод-меню / трейнер для Kotamon.** Внутриигровой оверлей (`F6` / `Insert`), ускорение сбора, бесконечный мешок и выносливость, радиус магнита, умный дроп и авто-апгрейд карт. | **[⬇ Скачать .zip](https://github.com/romamuravey/Kotamon-Mod/releases)** · `C++20` `IL2CPP` |

---

## ⚡ Как установить Python-утилиты

1. Открой нужный репозиторий и нажми **Code → Download ZIP** (распакуй архив).
2. Убедись, что установлен **Python 3.10+** (с галочкой *Add Python to PATH*).
3. Запусти **`install.bat`** (создаст изолированное окружение `.venv` и сам скачает зависимости).
4. Запускай программу через соответствующий **`*.bat`** файл!

*(Для `HotA-Earth-Advisor` и `Kotamon-Mod` готовые `.exe` сборки уже лежат в разделе **Releases** — ничего устанавливать не нужно!)*

---

<div align="center">
<sub>Сделано для удобства на каждый день · Открыто под лицензией MIT</sub>
</div>
