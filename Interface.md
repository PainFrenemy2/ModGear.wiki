# Интерфейс, лаунчер, CEF

Полная редакция (**ModGear**).

> ⚠️ Сначала отметьте, что игрок зашёл с лаунчера — иначе кастомные функции ему не шлются:
> ```pawn
> SetPlayerLauncherStatus(playerid, true);   // вызывать первым
> ```

## Игрок / лаунчер

| Натив | Описание |
|---|---|
| `SetPlayerLauncherStatus(playerid, bool:status)` | отметить вход с лаунчера. **Вызывать первым** |
| `GetPlayerLauncherStatus(playerid)` | 1 — игрок с лаунчером |
| `SetPlayerCollisionStatus(playerid, bool:status)` | столкновения с игроками вкл/выкл |

## Сервер / HUD

| Натив | Описание |
|---|---|
| `UpdateInfoHudGtaSa(ServerNumber, const ServerName[], const ServerProject[], const ServerType[], ServerFlag, ServerLogo, XPayday, playerid = -1)` | данные сервера на худе; `playerid = -1` — всем |

## CEF

| Натив | Описание |
|---|---|
| `InterfaceCef(playerid, index, type)` | настройка интерфейса: `index` — `Custom_*`, `type` — значение |
| `ShowCef(playerid, const event[])` | выполнить JS-событие в интерфейсе |
| `ShowCefMobile(playerid, arg_1, arg_2, const event[])` | то же для мобильного клиента |
| `ShowSelectCef(playerid, browzerid, bool:status)` | курсор в окне интерфейса вкл/выкл |
| `ShowYouTubeVideoPhone(playerid, params[])` | видео YouTube в телефоне (ссылка или id) |
| `HideYouTubeVideoPhone(playerid)` | убрать видео из телефона |

## Теги и чат

| Натив | Описание |
|---|---|
| `ShowPlayerTag(playerid, const nametag[], bool:status)` | значок над ником (имя из `/models/icons.txd`) |
| `SetPlayerChatRoom(playerid, type, bool:status)` | вкладка чата `CHAT_MOD_*` |
| `UpdateInfoHotKey(playerid, type, const nameKey[] = "null")` | клавиша в подсказке `HOT_KEY_*` |

**`CHAT_MOD_*`:** `VIP(0)`, `ORG(1)`, `ORG_NONRP(2)`, `FAMILY(3)`, `NONRP(4)`, `SHOUT(5)`, `WHISPER(6)`, `WORK(7)`

**`HOT_KEY_*`:** `RADIO(0)`, `FRACTION_RADIO(1)`, `FAMILY_RADIO(2)`, `INTERACTION(3)`, `PHONE(4)`

## Аттачи (аксессуары)

| Натив | Описание |
|---|---|
| `SetPlayerAttachedObjectEx(playerid, index, bool:create, modelid, bone, ...offsets/rot/scale, materialcolor1, materialcolor2)` | аксессуар, слоты 0-9 |
| `RemovePlayerAttachedObjectEx(playerid, index)` | снять |
| `IsPlayerAttachedObjectSlotEx(playerid, index)` | 1 — слот занят |
| `EditAttachedObjectEx(playerid, index)` | редактор аксессуара |

Колбэк редактора — стандартный `OnPlayerEditAttachedObject`.

## Прочее

| Натив | Описание |
|---|---|
| `ConvertedStringInt(&key_1, &key_2, &key_3, const text[])` | строка → 3 числа (для БД) |
| `ConvertedIntString(key_1, key_2, key_3, const text[])` | 3 числа → строка |
