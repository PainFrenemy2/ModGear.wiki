# Установка

## Что скачивать

В каждом [релизе](https://github.com/PainFrenemy2/ModGear/releases):

| Файл | Для чего |
|---|---|
| `ModGear-SAMP.zip` | сервер **SA-MP**: `plugins/ModGear.dll` / `.so` + `pawno/include/ModGear.inc` |
| `ModGear-openmp.zip` | сервер **open.mp**: `components/ModGear.dll` / `.so` + `qawno/include/ModGear.inc` |
| `ModGear-Server.zip` | готовый тестовый сервер SA-MP — распаковать и запустить `start.bat` |

Для альфы — то же самое с именем `ModGearAlfa`.

## SA-MP

1. Распакуйте `ModGear-SAMP.zip` в папку сервера.
2. В `server.cfg`:
   ```
   plugins ... ModGear          (Linux: ModGear.so)
   bind 0.0.0.0                 (или ваш IP; можно не указывать — плагин сам узнает внешний IP)
   port 7777
   ```
3. В моде: `#include <ModGear>`

## open.mp

1. Распакуйте `ModGear-openmp.zip` в папку сервера (`components/`).
2. В `config.json` можно указать `"network": { "bind": "<IP сервера>" }` (не обязательно).
3. В моде: `#include <ModGear>`

> `bind` — **только IP**. Порт задаётся отдельной строкой `port` (по умолчанию `7777`).

## yt-dlp + ffmpeg (для YouTube и Twitch)

Нужны, только если используете **видео Twitch** или **радио/видео с YouTube** (они обрабатываются на сервере). Для прямых mp3-ссылок, тюнинга, хендлинга, интерфейса — **не нужны**.

Положите две бесплатные программы **рядом с сервером** (или в системный PATH):

**Windows** (`yt-dlp.exe`, `ffmpeg.exe`):
- yt-dlp — https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp.exe
- ffmpeg — https://github.com/BtbN/FFmpeg-Builds/releases/latest/download/ffmpeg-master-latest-win64-gpl.zip → `bin/ffmpeg.exe`

**Linux** (`yt-dlp`, `ffmpeg`, затем `chmod +x`):
- yt-dlp — https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp_linux (переименуйте в `yt-dlp`)
- ffmpeg — https://github.com/BtbN/FFmpeg-Builds/releases/latest/download/ffmpeg-master-latest-linux64-gpl.tar.xz → `bin/ffmpeg`

Включается медиасервер в моде: `Media_Init(7777);` (см. [[Audio]]).

### Кеш

Скачанные с YouTube треки кешируются в `scriptfiles/modgear_media` (`<id>.mp3`). Повторно играют из кеша мгновенно. Кеш чистится сам: при превышении **500 МБ** удаляются самые старые треки.

## Проверка запуска

В логе при старте плагин печатает баннер с версией и строкой **Адрес** — это IP:порт, по которому проверяется доступ (см. [[Access]]).
