<div align="center">

<img src="assets/banner.svg" alt="TGdumb — Telegram Restricted Chat & Media Dumper" width="100%" />

<br />
<br />

[![Release](https://img.shields.io/github/v/release/wesiks/tg-chat-dumper?style=for-the-badge&color=2AABEE&logo=github)](https://github.com/wesiks/tg-chat-dumper/releases)
[![.NET](https://img.shields.io/badge/.NET-10.0%20%2F%208.0-512BD4?style=for-the-badge&logo=dotnet)](https://dotnet.microsoft.com/)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-00A86B?style=for-the-badge)](https://github.com/wesiks/tg-chat-dumper/releases)
[![MTProto](https://img.shields.io/badge/Protocol-MTProto%202.0-2CA5E0?style=for-the-badge&logo=telegram)](https://core.telegram.org/mtproto)
[![Author](https://img.shields.io/badge/Author-wesiks-181717?style=for-the-badge&logo=github)](https://github.com/wesiks)

**Прямое извлечение истории сообщений и всех типов медиафайлов из любых диалогов, закрытых групп и каналов Telegram через MTProto — с полным обходом запрета на сохранение и пересылку (`noforwards`).**

[Скачать релиз v2.0.0](https://github.com/wesiks/tg-chat-dumper/releases/latest) · [Возможности](#-возможности) · [Быстрый старт](#-быстрый-старт) · [Конфигурация](#-конфигурация) · [Структура дампа](#-структура-выгрузки)

</div>

---

## ✨ Что нового в v2.0.0

- **Надёжный TUI без падений разметки** — экранированы все динамические имена чатов, путей и статусные метки в `Spectre.Console`.
- **Безопасная остановка по `Ctrl+C`** — прерывание выгрузки аккуратно сохраняет уже собранную переписку в `chat_history.txt`, `chat_history.json` и `dump_summary.txt` без потери прогресса.
- **Атомарная загрузка и докачка** — файлы сначала пишутся во временный `*.part` и переносятся только после полной загрузки, исключая битые файлы при обрывах.
- **Поиск по `@юзернейму`** — поиск чатов корректно работает как с символом `@`, так и без него, а также по названию и `ID`.
- **Читаемый UTF-8 JSON и учёт стикеров** — кириллица в `chat_history.json` сохраняется без `\uXXXX`-экранирования, а в статистику добавлены счётчики стикеров и ошибок загрузки.
- **Живое переключение сессий** — смена аккаунта прямо из главного меню без перезапуска приложения.

---

## 🚀 Возможности

| Функция | Описание |
|---|---|
| **Обход `noforwards`** | Загрузка контента напрямую через серверный бинарный поток MTProto 2.0 (`WTelegramClient`) — клиентские ограничения UI игнорируются |
| **Все категории медиа** | Фотографии в максимальном качестве, видео (`.mp4`), видеосообщения-кружки, голосовые (`.ogg`), музыка (`.mp3`), стикеры и документы без сжатия |
| **Интерактивный TUI** | Навигация стрелками `↑ / ↓`, живой поиск по чатам, дашборд выгрузки в реальном времени со скоростью, прогресс-баром и итоговым отчётом |
| **Атомарная докачка** | Существующие файлы с совпадающим размером пропускаются; прерванные `.part`-файлы автоматически очищаются |
| **Автономный туннель** | Автоопределение локального `TgWsProxy` (`127.0.0.1:1443`) и автоматический запуск/загрузка туннеля на Windows при блокировке прямого подключения |
| **Мульти-аккаунтность** | Работа с несколькими `.session`-файлами в папке `sessions/` с поддержкой облачного пароля 2FA |
| **Двойной экспорт** | Читаемый текстовый транскрипт `chat_history.txt` + структурированный `chat_history.json` + сводка `dump_summary.txt` |

---

## 📦 Быстрый старт

### Вариант 1: Готовый бинарник (рекомендуется)

1. Перейдите на страницу **[Releases](https://github.com/wesiks/tg-chat-dumper/releases/latest)** и скачайте `TgChatDumper.exe` (для Windows x64, .NET не требуется) или архив для Linux x64.
2. Запустите `TgChatDumper.exe`.
3. При первом запуске:
   - Введите имя новой сессии (например, `main`).
   - Авторизуйтесь по номеру телефона и коду из Telegram (поддерживается 2FA).
   - Выберите нужный чат стрелками `↑ / ↓` или через поиск по названию / `@username`.

### Вариант 2: Запуск из исходников

Требуется установленный [.NET SDK](https://dotnet.microsoft.com/) (`.NET 10.0` или сборка с `-p:TargetFramework=net8.0` под `.NET 8.0`).

```bash
git clone https://github.com/wesiks/tg-chat-dumper.git
cd tg-chat-dumper
dotnet run -c Release
```

<details>
<summary>Сборка автономного single-file исполняемого файла вручную</summary>

```bash
# Windows x64 (.NET 10)
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o publish

# Linux x64 (.NET 10)
dotnet publish -c Release -r linux-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o publish-linux
```

</details>

---

## ⚙️ Конфигурация

При первом запуске рядом с программой создаётся файл `config.json`:

```json
{
  "api_id": 2040,
  "api_hash": "b18441a1ff607e10a989891a5462e627",
  "sessions_folder": "sessions",
  "output_folder": "dumps",
  "download_media": true,
  "skip_existing": true,
  "max_file_size_mb": 0,
  "proxy_url": null
}
```

| Параметр | По умолчанию | Описание |
|---|---|---|
| `api_id` / `api_hash` | `2040` / встроенный | Ключи Telegram API (можно также задать через переменные среды `TG_API_ID` и `TG_API_HASH`) |
| `sessions_folder` | `"sessions"` | Папка хранения файлов `.session` |
| `output_folder` | `"dumps"` | Корневая папка для сохранения дампов |
| `download_media` | `true` | Скачивать медиафайлы (`false` — выгружать только текст переписки) |
| `skip_existing` | `true` | Пропускать уже скачанные файлы (режим докачки) |
| `max_file_size_mb` | `0` | Лимит размера одного файла в МБ (`0` — без ограничений) |
| `proxy_url` | `null` | Ссылка MTProxy (`tg://proxy?server=...&port=...&secret=...`) или `null` для автоопределения |

---

## 📂 Структура выгрузки

Для каждого чата создаётся отдельная папка `dumps/<НазваниеЧата_ID>/`:

```text
dumps/
└── ChatTitle_12345678/
    ├── chat_history.txt       # Читаемый транскрипт переписки с тегами ответов и защиты
    ├── chat_history.json      # Полный структурированный JSON-дамп (UTF-8)
    ├── dump_summary.txt       # Итоговая статистика выгрузки
    └── media/
        ├── photos/            # Фотографии в оригинальном качестве
        ├── videos/            # Видеофайлы (.mp4, .mov, .mkv, ...)
        ├── round_video/       # Круглые видеосообщения
        ├── voice/             # Голосовые сообщения (.ogg)
        ├── audio/             # Аудиофайлы и музыка (.mp3, .m4a, ...)
        ├── documents/         # Документы и архивы без сжатия
        └── stickers/          # Стикеры (.webp, .tgs, .webm)
```

---

## 🛡️ Отказ от ответственности

Инструмент предназначен исключительно для личного резервного копирования доступных вам переписок и медиафайлов. Используйте его ответственно и в соответствии с правилами Telegram и законодательством вашей страны.

<div align="center">

Сделано с 💙 для удобного бэкапа Telegram · Автор: **[wesiks](https://github.com/wesiks)**

</div>
