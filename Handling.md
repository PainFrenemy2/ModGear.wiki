# Хендлинг

Управление физикой машин из файла (`handling.cfg`-подобный). Полная редакция.

| Натив | Описание |
|---|---|
| `Handling_Load(const file[] = MODGEAR_HANDLING_FILE)` | загрузить файл; возвращает число машин или -1 |
| `Handling_GetParam(const name[], const field[], &Float:value)` | параметр машины из файла |
| `Handling_SetParam(const name[], const field[], Float:value)` | изменить параметр в загруженном файле |
| `SetVehicleHandling(carid, const field[], Float:value)` | поставить машине параметр |
| `GetVehicleHandling(carid, const field[], &Float:value)` | 0 — параметр не задавали |
| `SetVehicleHandlingFromCfg(carid, const name[])` | хендлинг машины из файла (напр. `"BUGDIVO"`) |
| `CopyVehicleHandling(fromcarid, tocarid)` | скопировать хендлинг с машины на машину |
| `ResetVehicleHandling(carid)` | сбросить |

## Пример

```pawn
public OnGameModeInit()
{
    new count = Handling_Load();       // загрузить handling-файл
    printf("Хендлинг: %d машин", count);
    return 1;
}

// применить профиль из файла к машине
SetVehicleHandlingFromCfg(carid, "BUGDIVO");

// точечно поменять один параметр
SetVehicleHandling(carid, "fMaxVelocity", 250.0);
```
