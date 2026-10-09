# Тюнинг авто

Только в полной редакции (**ModGear**, не Alfa).

## Детали и слоты

| Натив | Описание |
|---|---|
| `InstallVehicleComponent(carid, slot, component)` | поставить деталь (модель) в слот |
| `GetVehicleInComponentSlot(carid, slot)` | модель в слоте или 0 |
| `GetVehicleInSlotComponent(carid, component)` | в каком слоте стоит деталь, 0 — нигде |
| `RemoveAttachComponent(carid, component)` | снять деталь |

## Внешний вид

| Натив | Описание |
|---|---|
| `SetVinylCustomization(carid, type, color)` | винил 0-17, цвет 0-255 |
| `VehicleToneCustomizer(carid, type, red, green, blue, brigh_size, bool:status = true)` | тонировка стёкол |
| `NeonColorChange(carid, color)` | неон, 0 — выкл |
| `SmokeColorShift(carid, color)` | цвет дыма |
| `SetColorHeadlamp(carid, color)` | цвет фар |
| `SetShotsExhaust(carid, bool:status)` | отстрел из выхлопа |

## Колёса

| Натив | Описание |
|---|---|
| `CustomizeWheelSize(carid, Float:size_wheel = 0.85)` | размер колёс 0.0-1.05 |
| `CustomizeWheelSettings(carid, type, Float:corner_wheel, Float:drop_wheel)` | развал: `type` 0 перед / 1 зад, угол -15..15, вынос -0.1..0.1 |
| `SetVehicleColorWheel(carid, color)` | цвет дисков (только диски лаунчера) |

## Прочее

| Натив | Описание |
|---|---|
| `SetVehicleHidraulics(carid, type)` | гидравлика |
| `InstallNumberVehicle(carid, type, const number[], const region[])` | номер, `type` 0-51 |

## Кастомные модели (колбэки)

Плагин вызывает в моде, когда нужно подменить модель/скин/иконку на кастомную:

| Колбэк | Когда |
|---|---|
| `forward GetCustomVehicle(veh)` | кастомная модель машины |
| `forward GetCustomSkin(skin)` | кастомный скин |
| `forward GetCustomIcon(icon)` | кастомная иконка на карте |

Эти три работают и в **ModGearAlfa**.
