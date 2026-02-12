# PyQtier

**PyQtier** — це фреймворк та CLI-інструмент для швидкої розробки десктопних застосунків на базі PyQt5. Надає зручні команди для створення проектів, конвертації UI-файлів, інтеграцію з Qt Designer, систему плагінів для протоколів зв'язку (Serial, CAN, Modbus) та готові рішення з архітектурними патернами.

![screenshot](https://raw.githubusercontent.com/Korzhak/PyQtier/master/docs/img/screenshot_1.png)

---

## Зміст

- [Встановлення](#встановлення)
- [Швидкий старт](#швидкий-старт)
- [CLI-команди](#cli-команди)
- [Архітектура проекту](#архітектура-проекту)
- [Основні класи](#основні-класи)
  - [PyQtierApplicationManager](#pyqtierapplicationmanager)
  - [PyQtierMainWindow](#pyqtiermainwindow)
  - [PyQtierWidgetBase](#pyqtierwidgetbase)
- [Система сповіщень](#система-сповіщень)
- [Dock Manager](#dock-manager)
- [Кастомні віджети](#кастомні-віджети)
- [Плагіни протоколів зв'язку](#плагіни-протоколів-звязку)
  - [USB/Serial Plugin](#usbserial-plugin)
  - [CAN Plugin](#can-plugin)
  - [Modbus Plugin](#modbus-plugin)
- [Створення Data Processor](#створення-data-processor)
- [Збереження стану вікон](#збереження-стану-вікон)
- [Singleton](#singleton)
- [Залежності](#залежності)

---

## Встановлення

### Базове встановлення

```bash
pip install pyqtier
```

### З підтримкою протоколів

```bash
# Serial/USB
pip install pyqtier[serial]

# CAN bus
pip install pyqtier[can]

# Modbus RTU/TCP
pip install pyqtier[modbus]

# Кілька протоколів
pip install pyqtier[serial,modbus]

# Всі протоколи
pip install pyqtier[all]
```

### Вимоги

- Python >= 3.11
- PyQt5 >= 5.15.9

---

## Швидкий старт

### 1. Створення проекту

```bash
pyqtier startproject my_app
```

Або в поточній директорії:

```bash
pyqtier startproject .
```

Це створить повну структуру проекту з готовими шаблонами.

### 2. Редагування інтерфейсу

```bash
pyqtier designer
```

Відкриває Qt Designer для візуального редагування `.ui` файлів.

### 3. Конвертація файлів

```bash
# Конвертувати всі .ui файли та пов'язані .qrc
pyqtier convertui --autorc

# Конвертувати конкретний .ui файл
pyqtier convertui main_window_interface.ui

# Конвертувати ресурси окремо
pyqtier convertqrc resources.qrc
```

### 4. Запуск

```python
from pyqtier import PyQtierApplicationManager
from pyqtier.widgets import PyQtierMainWindow
from app import config
from app.views import Ui_MainWindow


class ApplicationManager(PyQtierApplicationManager):
    def setup_manager(self):
        self.main_window = PyQtierMainWindow(
            view_class=Ui_MainWindow,
            config=config
        )

    def create_behaviour(self):
        self.main_window.view.actionQuit.triggered.connect(self.app.quit)


if __name__ == '__main__':
    am = ApplicationManager()
    am.show_main_window()
```

---

## CLI-команди

> Можна використовувати `pyqtier` або скорочений варіант `pqr`.

| Команда | Опис |
|---------|------|
| `pyqtier startproject <name>` | Створити новий проект. `<name>` — назва директорії або `.` для поточної |
| `pyqtier designer` | Відкрити Qt Designer |
| `pyqtier convertui [filename] [--autorc]` | Конвертувати `.ui` файли в `.py`. Без аргументів — всі файли. `--autorc` — також конвертувати `.qrc` |
| `pyqtier convertqrc [filename]` | Конвертувати `.qrc` файли в `_rc.py` |

---

## Архітектура проекту

Після `pyqtier startproject` створюється така структура:

```
my_app/
├── __init__.py              # ApplicationManager
├── config.py                # Конфігурація (назва компанії, додатку)
├── views/
│   ├── __init__.py
│   ├── templates/
│   │   ├── main_window_interface.ui
│   │   ├── simple_interface.ui
│   │   ├── about_window_interface.ui
│   │   ├── resources.qrc
│   │   └── img/
│   ├── main_window_interface.py     # Згенеровано з .ui
│   ├── simple_interface.py
│   └── about_window_interface.py
└── widgets/
    ├── __init__.py
    ├── main_window.py       # PyQtierMainWindow
    ├── settings_window.py   # PyQtierWidgetBase
    └── about_window.py      # PyQtierWidgetBase
```

**Архітектурний патерн:**
- **Model** — класи даних (SerialModel, CanModel, ModbusModel)
- **View** — UI-класи, згенеровані з `.ui` файлів (`Ui_*`)
- **Controller** — класи-віджети, що наслідують `PyQtierBase`