# Справочник функций

Полный список. Подробности — на страницах по темам.

## Игрок / лаунчер · [[Interface]]
- `SetPlayerLauncherStatus(playerid, bool:status)` — **вызывать первым**
- `GetPlayerLauncherStatus(playerid)`
- `SetPlayerCollisionStatus(playerid, bool:status)`

## Сервер / HUD · [[Interface]]
- `UpdateInfoHudGtaSa(ServerNumber, const ServerName[], const ServerProject[], const ServerType[], ServerFlag, ServerLogo, XPayday, playerid = -1)`

## CEF · [[Interface]]
- `InterfaceCef(playerid, index, type)`
- `ShowCef(playerid, const event[])`
- `ShowCefMobile(playerid, arg_1, arg_2, const event[])`
- `ShowSelectCef(playerid, browzerid, bool:status)`
- `ShowYouTubeVideoPhone(playerid, params[])`
- `HideYouTubeVideoPhone(playerid)`

## Теги / чат / аттачи · [[Interface]]
- `ShowPlayerTag(playerid, const nametag[], bool:status)`
- `SetPlayerChatRoom(playerid, type, bool:status)`
- `UpdateInfoHotKey(playerid, type, const nameKey[] = "null")`
- `SetPlayerAttachedObjectEx(...)` / `RemovePlayerAttachedObjectEx(...)` / `IsPlayerAttachedObjectSlotEx(...)` / `EditAttachedObjectEx(...)`

## Тюнинг · [[Vehicle-Tuning]]
- `InstallVehicleComponent` · `GetVehicleInComponentSlot` · `GetVehicleInSlotComponent` · `RemoveAttachComponent`
- `SetVinylCustomization` · `VehicleToneCustomizer` · `NeonColorChange` · `SmokeColorShift` · `SetColorHeadlamp` · `SetShotsExhaust`
- `CustomizeWheelSize` · `CustomizeWheelSettings` · `SetVehicleColorWheel`
- `SetVehicleHidraulics` · `InstallNumberVehicle`

## Хендлинг · [[Handling]]
- `Handling_Load` · `Handling_GetParam` · `Handling_SetParam`
- `SetVehicleHandling` · `GetVehicleHandling` · `SetVehicleHandlingFromCfg` · `CopyVehicleHandling` · `ResetVehicleHandling`

## Медиа · [[Audio]]
- `Media_Init(port = 7780, const host[] = "")`
- `Media_GetTitle(const url[], dest[], size = 128)`

## Звук · [[Audio]]
- `Audio_AttachStreamToVehicle` · `Audio_AttachStreamToPlayer` · `Audio_CreateStreamAtPos`
- `Audio_UpdateAudioStreamID(audioID, const urlmp3[], playtime = 0, bool:loop = true)`
- `Audio_GetVehicleStreamID` · `Audio_GetPlayerStreamID`
- `Audio_GetStreamTime` · `Audio_GetDuration` · `Audio_GetTitle`
- `Audio_SetStreamTime` · `Audio_IsStreamPlaying` · `Audio_StopStream` · `Audio_PlayStream` · `Audio_DestroyStream`

## Видео · [[Video]]
- `Video_Create(objectid, modelid = 7914, Float:distance = 40.0)`
- `Video_Play(videoid, const url[], start = 0, bool:loop = true)`
- `Video_Stop` · `Video_IsPlaying` · `Video_GetTime` · `Video_GetDuration` · `Video_GetTitle` · `Video_SetTime` · `Video_Destroy`

## Прочее · [[Interface]]
- `ConvertedStringInt(&key_1, &key_2, &key_3, const text[])`
- `ConvertedIntString(key_1, key_2, key_3, const text[])`

## Колбэки
- `OnVideoFinished(videoid)` — [[Video]]
- `OnAudioStreamFinished(audioID)` — [[Audio]]
- `GetCustomVehicle(veh)` · `GetCustomSkin(skin)` · `GetCustomIcon(icon)` — [[Vehicle-Tuning]]
