# Аудио / радио

Аудиостримы, привязанные к машине, игроку или точке (колонка). Источник — прямые mp3-ссылки или **YouTube** (конвертируется в mp3 на сервере).

## Медиасервер

Для YouTube-ссылок нужен медиасервер внутри плагина — включается один раз:

```pawn
Media_Init(7777);          // порт медиасервера; host можно не указывать
```

| Натив | Описание |
|---|---|
| `Media_Init(port = 7780, const host[] = "")` | запустить медиасервер; `host` — внешний IP для ссылок (пусто — узнать самому) |
| `Media_GetTitle(const url[], dest[], size = 128)` | название по ссылке; 1 — готово, 0 — ещё узнаём |

Нужны `yt-dlp` и `ffmpeg` рядом с сервером (см. [[Installation]]). Без них прямые mp3 играют, а YouTube — нет (в логе предупреждение).

## Функции звука

| Натив | Описание |
|---|---|
| `Audio_AttachStreamToVehicle(vehicleid)` | создать поток на машине |
| `Audio_AttachStreamToPlayer(playerid)` | создать поток на игроке |
| `Audio_CreateStreamAtPos(Float:x, Float:y, Float:z, Float:radius = 50.0)` | звук в точке (колонка) |
| `Audio_UpdateAudioStreamID(audioID, const urlmp3[], playtime = 0, bool:loop = true)` | задать/сменить ссылку (mp3 или YouTube); `loop` — по кругу |
| `Audio_GetVehicleStreamID(vehicleid)` | audioID машины или -1 |
| `Audio_GetPlayerStreamID(playerid)` | audioID игрока или -1 |
| `Audio_GetStreamTime(audioID)` | секунд с начала трека |
| `Audio_GetDuration(audioID)` | длина трека в секундах, -1 — ещё неизвестна |
| `Audio_GetTitle(audioID, dest[], size = 128)` | название трека; 1 — готово, 0 — ещё узнаём |
| `Audio_SetStreamTime(audioID, time)` | перемотать |
| `Audio_IsStreamPlaying(audioID)` | 1 — играет |
| `Audio_StopStream(audioID)` | пауза |
| `Audio_PlayStream(audioID)` | продолжить |
| `Audio_DestroyStream(audioID)` | удалить поток |
| `forward OnAudioStreamFinished(audioID)` | трек дошёл до конца (при `loop = false`) |

## Зацикливание

По умолчанию `loop = true` — трек играет по кругу. `loop = false` — в конце стоп и вызов `OnAudioStreamFinished`.

## Примеры

```pawn
// Радио в машину (YouTube)
new a = Audio_AttachStreamToVehicle(vehicleid);
Audio_UpdateAudioStreamID(a, "https://youtu.be/VIDEOID");

// Трек игроку, один раз
new p = Audio_AttachStreamToPlayer(playerid);
Audio_UpdateAudioStreamID(p, "https://site/track.mp3", 0, false);

// Колонка на месте
new s = Audio_CreateStreamAtPos(X, Y, Z, 40.0);
Audio_UpdateAudioStreamID(s, "https://youtu.be/VIDEOID");
```

> Скачанные с YouTube треки кешируются в `scriptfiles/modgear_media`; повторно играют мгновенно. Кеш чистится сам при превышении 500 МБ.
