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



---

## Збереження стану вікон

PyQtier автоматично зберігає та відновлює стан вікон через `QSettings`.

### Що зберігається автоматично

- **Геометрія вікна** — позиція та розмір
- **Стан QMainWindow** — позиції toolbar'ів, dock'ів

### Налаштування через config

```python
# config.py
COMPANY_SHORT_NAME = "MyCompany"
APP_SHORT_NAME = "MyApp"
```

Ці значення використовуються як ключі в системному реєстрі (Windows) або конфігурації (Linux/Mac) для збереження стану.

### Додаткове збереження стану

Для збереження кастомного стану (наприклад, dock manager) перевизначте методи:

```python
class MainWindow(PyQtierMainWindow):
    def _save_additional_state(self):
        """Викликається при закритті вікна."""
        self.settings.setValue("docks", self.dock_manager.save_state())
        self.settings.setValue("theme", self.current_theme)

    def _restore_additional_state(self):
        """Викликається при відкритті вікна."""
        if state := self.settings.value("docks"):
            self.dock_manager.restore_state(state)
        self.current_theme = self.settings.value("theme", "dark")
```

---

## Singleton

Утилітарний клас для реалізації паттерну Singleton:

```python
from pyqtier.extra import Singleton


class AppState(Singleton):
    def __init__(self):
        self.data = {}

# Завжди один екземпляр
state1 = AppState()
state2 = AppState()
assert state1 is state2

# Або через класовий метод
state = AppState.get_instance()
```

---

## Залежності

### Основні

| Пакет | Версія | Опис |
|-------|--------|------|
| PyQt5 | >= 5.15.9 | GUI фреймворк |
| pyqt5-plugins | >= 5.15.9.2.3 | Плагіни PyQt5 |
| pyqt5-tools | >= 5.15.9.3.3 | Інструменти PyQt5 |
| click | >= 8.1.7 | CLI фреймворк |
| colorama | >= 0.4.6 | Кольоровий вивід в консолі |
| python-dotenv | >= 1.0.1 | Завантаження .env файлів |
| PyQtAds | >= 3.8.1 | Dock-менеджер |
| qt5-tools | >= 5.15.2.1.3 | Qt Designer |
| qt5-applications | >= 5.15.2.2.3 | Qt додатки |

### Опціональні (протоколи)

| Extra            | Пакет                           | Версія   | Опис                               |
|------------------|---------------------------------|----------|------------------------------------|
| `[serial]`       | pyserial                        | >= 3.5   | Serial/USB зв'язок                 |
| `[can]`          | python-can                      | >= 4.0.0 | CAN bus                            |
| `[modbus]`       | pymodbus                        | >= 3.0.0 | Modbus RTU/TCP                     |
| `[all]`          | pyserial, python-can , pymodbus | -        | Додає всі протокли                 |
| `без параметрів` | -                               | -        | PyQtier без протоколів комунікації |
