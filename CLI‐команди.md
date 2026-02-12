# CLI-команди

> Можна використовувати `pyqtier` або скорочений варіант `pqr`.

| Команда                                   | Опис                                                                                               |
|--------------------------------------------|-----------------------------------------------------------------------------------------------------|
| `pyqtier startproject <name>`              | Створити новий проект. `<name>` — назва директорії або `.` для поточної                             |
| `pyqtier designer`                         | Відкрити Qt Designer                                                                                |
| `pyqtier convertui [filename] [--autorc]`  | Конвертувати `.ui` файли в `.py`. Без аргументів — всі файли. `--autorc` — також конвертувати `.qrc` |
| `pyqtier convertqrc [filename]`            | Конвертувати `.qrc` файли в `_rc.py`                                                                |

## Приклади

```bash
# Створити проект
pyqtier startproject my_app

# Створити проект в поточній директорії
pqr startproject .

# Відкрити Qt Designer
pqr designer

# Конвертувати всі UI файли + ресурси
pqr convertui --autorc

# Конвертувати конкретний файл
pqr convertui main_window_interface.ui

# Конвертувати ресурси
pqr convertqrc resources.qrc
```

---

[<< Швидкий старт](Швидкий-старт) | [Архітектура проекту >>](Архітектура-проекту)
