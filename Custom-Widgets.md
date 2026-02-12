## Кастомні віджети

### ExtendedComboBox

`QComboBox` з автооновленням при відкритті списку.

```python
from pyqtier.widgets import ExtendedComboBox

combo = ExtendedComboBox()
combo.set_refresh_callback(self.refresh_ports)

def refresh_ports(self):
    combo.clear()
    combo.addItems(get_available_ports())
```

Callback викликається автоматично кожного разу, коли користувач відкриває випадаючий список.
