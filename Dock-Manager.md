`PyQtierDockManager` — менеджер док-віджетів на базі бібліотеки PyQtAds. Дозволяє створювати складні інтерфейси з панелями, які можна переміщувати, табувати, ховати.

## Базове використання

```python
# app/widgets/main_window.py
from pyqtier.widgets import PyQtierMainWindow, PyQtierDockManager
from PyQtAds import ads


class MainWindow(PyQtierMainWindow):
    def setup_view(self):
        # Створення dock manager
        self.dock_manager = PyQtierDockManager(
            self.view.main_frame, style="dark"
        )

        # Додавання панелей
        self.dock_manager.add("Графік", self.plot_widget, ads.CenterDockWidgetArea)
        self.dock_manager.add("Панель", self.control_widget, ads.LeftDockWidgetArea)
        self.dock_manager.add("Лог", self.log_widget, ads.BottomDockWidgetArea)

        # Додавання доків у вкладку існуючого дока
        self.dock_manager.add("Таблиця", self.table_widget, into="Графік")

        # Меню "Вид"
        self.view_menu = self.view.menubar.addMenu("Вид")
        self.dock_manager.create_view_menu(self.view_menu)

    def _save_additional_state(self):
        self.settings.setValue("docks", self.dock_manager.save_state())

    def _restore_additional_state(self):
        if state := self.settings.value("docks"):
            self.dock_manager.restore_state(state)
```

## Області розміщення

```python
ads.LeftDockWidgetArea      # Ліва панель
ads.RightDockWidgetArea     # Права панель
ads.TopDockWidgetArea       # Верхня панель
ads.BottomDockWidgetArea    # Нижня панель
ads.CenterDockWidgetArea    # Центр
```

## Конструктор

```python
PyQtierDockManager(parent, style="dark", **flags)
```

- `parent` — батьківський віджет
- `style` — тема: `"dark"`, `"light"` або власний CSS
- `**flags` — перевизначення конфігурації

**Автододавання в layout:** Якщо `parent` вже має layout, dock manager автоматично додається в нього.

```python
# PyQtierMainWindow - достатньо (layout є)
self.dock_manager = PyQtierDockManager(self.view.main_frame)

# Свій віджет без layout - потрібно вручну
self.dock_manager = PyQtierDockManager(my_widget)
my_layout.addWidget(self.dock_manager)
```

### Конфігурація за замовчуванням

```python
CONFIG_DEFAULTS = {
    'OpaqueSplitterResize': True,
    'XmlCompressionEnabled': False,
    'DockAreaHasTabsMenuButton': False,
    'DockAreaHasUndockButton': False,
    'HideSingleCentralWidgetTitleBar': True,
    'MiddleMouseButtonClosesTab': True,
}
```

Перевизначення:

```python
dock_manager = PyQtierDockManager(parent, DockAreaHasUndockButton=True)
```

## Управління доками

```python
# Перевірка стану
self.dock_manager.is_open("Графік")      # True/False

# Показати/сховати
self.dock_manager.show("Графік")
self.dock_manager.hide("Панель")
self.dock_manager.toggle("Лог", show=True)

# Масові операції
self.dock_manager.show_all()
self.dock_manager.hide_all()

# Отримання інформації
self.dock_manager.get("Графік")           # CDockWidget
self.dock_manager.all_docks()             # {"Графік": CDockWidget, ...}
self.dock_manager.get_names()             # ["Графік", "Панель", "Лог"]
self.dock_manager.open_names()            # Список відкритих
self.dock_manager.closed_names()          # Список закритих
```

## Довідка методів

| Метод                           | Опис                                    |
|---------------------------------|-----------------------------------------|
| `add(name, widget, area, into)` | Додати док                              |
| `get(name)`                     | Отримати док за назвою                  |
| `is_open(name)`                 | Чи відкритий                            |
| `show(name)`                    | Показати                                |
| `hide(name)`                    | Сховати                                 |
| `toggle(name, show)`            | Перемкнути                              |
| `show_all()`                    | Показати всі                            |
| `hide_all()`                    | Сховати всі                             |
| `all_docks()`                   | Словник всіх доків `{name: CDockWidget}` |
| `get_names()`                   | Список назв всіх доків                  |
| `open_names()`                  | Список назв відкритих доків             |
| `closed_names()`                | Список назв закритих доків              |
| `save_state()`                  | Зберегти стан (JSON)                    |
| `restore_state(json)`           | Відновити стан                          |
| `set_style(style)`              | Змінити тему                            |
| `create_view_menu(menu)`        | Додати пункти в меню                    |

## Теми

```python
# При створенні
dock_manager = PyQtierDockManager(parent, style="dark")   # Темна тема
dock_manager = PyQtierDockManager(parent, style="light")  # Світла тема

# Зміна на ходу
dock_manager.set_style("light")

# Кастомний CSS
dock_manager.set_style("ads--CDockAreaTitleBar { background: #333; }")
```

## Оптимізація продуктивності

Оновлюйте тільки видимі доки:

```python
def on_data_received(self, data):
    if self.dock_manager.is_open("Графік"):
        self.plot_widget.update(data)
```

---

[<< Система сповіщень](Система-сповіщень) | [Кастомні віджети >>](Кастомні-віджети)
