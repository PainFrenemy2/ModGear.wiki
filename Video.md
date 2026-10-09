# Видео на экранах (кинотеатр)

Видео на объекте-экране, как кинотеатр Arizona. Источник — **YouTube**, **Twitch** (канал / VOD / клип) или любая страница.

Клиент рисует видео на объекте из `CreateObject`. Игроку, который отошёл дальше дистанции, видео гаснет; вернулся — включается с того же места.

## Быстрый старт

```pawn
new obj = CreateObject(7914, X, Y, Z, RX, RY, RZ);   // экран
new vid = Video_Create(obj, 7914, 40.0);             // привязать видео к объекту
Video_Play(vid, "https://www.twitch.tv/канал");      // включить
```

## Функции

| Натив | Описание |
|---|---|
| `Video_Create(objectid, modelid = 7914, Float:distance = 40.0)` | экран на объекте (`CreateObject`); возвращает id видео или 0 |
| `Video_Play(videoid, const url[], start = 0, bool:loop = true)` | включить ссылку; `start` — с какой секунды; `loop` — по кругу |
| `Video_Stop(videoid)` | остановить у всех |
| `Video_IsPlaying(videoid)` | 1 — играет |
| `Video_GetTime(videoid)` | сколько секунд идёт, -1 — не играет |
| `Video_GetDuration(videoid)` | длина в секундах, -1 — неизвестна (стрим) или ещё узнаём |
| `Video_GetTitle(videoid, dest[], size = 128)` | название ролика; 1 — готово, 0 — ещё узнаём |
| `Video_SetTime(videoid, seconds)` | перемотать |
| `Video_Destroy(videoid)` | удалить |
| `forward OnVideoFinished(videoid)` | видео дошло до конца (при `loop = false`) |

## Зацикливание

По умолчанию `loop = true` — в конце видео начинается заново. `loop = false` — в конце остановка и вызов `OnVideoFinished`.

```pawn
Video_Play(vid, url, 0, false);   // проиграть один раз
public OnVideoFinished(videoid) { /* ... */ return 1; }
```

## Источники

- **YouTube** — любая ссылка (`watch`, `youtu.be`, `shorts`, `embed`, `live`). Идёт через плеер Arizona.
- **Twitch** — `twitch.tv/<канал>` (эфир), `twitch.tv/videos/<id>` (VOD), `clips.twitch.tv/<слаг>` или `twitch.tv/<канал>/clip/<слаг>` (клип).
- **Любая страница / прямое видео** — ссылка как есть.

## Как работает Twitch

Встроенный браузер игры не умеет H.264 (а Twitch вещает в нём) и не любит плеер Twitch напрямую (CORS, Error #4000, рекламная заставка). Поэтому сервер:

1. берёт поток у Twitch как официальный плеер (без рекламной заставки «Commercial break»);
2. перекодирует его в **WebM/VP8** (открытый кодек, который игра проигрывает) и отдаёт на экран;
3. авто-нормализует громкость.

**Требуется `ffmpeg` и `yt-dlp` рядом с сервером** (см. [[Installation]]). Перекодирование идёт на сервере — это нагрузка на CPU; по умолчанию 720p.

### Качество

По умолчанию **720p**. Высота кадра задаётся третьим параметром `Media_Init` — `480`, `720` или `1080`:

```pawn
Media_Init(7777, "", 480);   // 480p - легче для CPU
Media_Init(7777, "", 1080);  // 1080p - чётче, но тяжелее
```

Чем выше — тем чётче, но больше нагрузка на сервер (перекодирование идёт на CPU, один зритель экрана = один процесс ffmpeg).

## Примеры

```pawn
// Эфир Twitch по кругу
Video_Play(vid, "https://www.twitch.tv/канал");

// YouTube с 30-й секунды, один раз
Video_Play(vid, "https://youtu.be/VIDEOID", 30, false);

// Узнать название
new name[128];
if (Video_GetTitle(vid, name)) printf("Идёт: %s", name);
```
