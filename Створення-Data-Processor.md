# Створення Data Processor

Data Processor — це клас-обробник даних для плагіна. Дозволяє розділити логіку парсингу/серіалізації від логіки зв'язку.

## USB Data Processor

```python
from pyqtier.plugins.usb_plugin import UsbDataProcessor


class MyDataProcessor(UsbDataProcessor):
    def parse(self, data: bytes) -> dict:
        """Розбір вхідних даних з пристрою."""
        return {
            "temperature": int.from_bytes(data[0:2], 'big') / 10,
            "humidity": int.from_bytes(data[2:4], 'big') / 10,
        }

    def serialize(self, data: dict) -> bytes:
        """Серіалізація даних для відправки на пристрій."""
        return bytes([data.get("command", 0x00)])

    # Утиліти
    crc = UsbDataProcessor.calculate_crc(b'\x01\x02\x03')  # CRC16
```

## CAN Data Processor

```python
from pyqtier.plugins.can_plugin import CanDataProcessor


class MyCanProcessor(CanDataProcessor):
    def parse(self, message) -> dict:
        """Обробка CAN-повідомлення."""
        return {
            "id": message.arbitration_id,
            "speed": int.from_bytes(message.data[0:2], 'big'),
            "rpm": int.from_bytes(message.data[2:4], 'big'),
        }

    def serialize(self, data) -> bytes:
        """Серіалізація для відправки."""
        return data.get("command", b'\x00')
```

## Modbus Data Processor

```python
from pyqtier.plugins.modbus_plugin import ModbusDataProcessor


class MyModbusProcessor(ModbusDataProcessor):
    def parse_registers(self, registers, address) -> dict:
        """Обробка прочитаних регістрів."""
        return {
            "temperature": self.to_signed(registers[0]) / 10,
            "pressure": self.registers_to_float(registers[1], registers[2]),
        }

    def parse_coils(self, coils, address) -> dict:
        """Обробка прочитаних coils."""
        return {"relay_1": coils[0], "relay_2": coils[1]}

    def serialize_register(self, value) -> int:
        """Серіалізація одного значення."""
        return int(value * 10)

    def serialize_registers(self, values) -> list:
        """Серіалізація масиву значень."""
        return [int(v * 10) for v in values]
```

## Утиліти конвертації (Modbus)

```python
# Signed/Unsigned
ModbusDataProcessor.to_signed(65535, bits=16)      # -1
ModbusDataProcessor.to_unsigned(-1, bits=16)       # 65535

# Float <-> два регістри
ModbusDataProcessor.registers_to_float(reg_high, reg_low)  # -> float
ModbusDataProcessor.float_to_registers(3.14)               # -> (reg_high, reg_low)

# Int32 <-> два регістри
ModbusDataProcessor.registers_to_int32(reg_high, reg_low)  # -> int
ModbusDataProcessor.int32_to_registers(100000)             # -> (reg_high, reg_low)
```

---

[<< Modbus Plugin](Modbus-Plugin) | [Збереження стану вікон >>](Збереження-стану-вікон)
