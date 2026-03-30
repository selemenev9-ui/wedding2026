# Свадьба 2026 — Сайт сравнения вариантов

## Структура папок

```
wedding2026/
├── index.html          ← главная страница
├── images/             ← фото для карточек (опционально)
│   ├── egypt.jpg
│   ├── armenia.jpg
│   ├── georgia.jpg
│   ├── turkey.jpg
│   ├── vietnam.jpg
│   └── srilanka.jpg
├── videos/             ← видео для каждой страны
│   ├── egypt.mp4
│   ├── armenia.mp4
│   ├── georgia.mp4
│   ├── turkey.mp4
│   ├── vietnam.mp4
│   └── srilanka.mp4
└── README.md
```

## Как добавить видео (YouTube заблокирован в РФ!)

### Вариант 1: Скачать с YouTube через yt-dlp (рекомендуется)

1. Установи yt-dlp: https://github.com/yt-dlp/yt-dlp/releases
2. Скачай видео:
```bash
yt-dlp -f "bestvideo[height<=720]+bestaudio/best[height<=720]" --merge-output-format mp4 -o "videos/egypt.mp4" "URL_ВИДЕО"
```
3. Повтори для каждой страны

### Вариант 2: Скачать через онлайн-сервисы
- cobalt.tools — бесплатный, без рекламы, работает с YouTube
- ssyoutube.com, y2mate и т.п.

### Важно по размерам для GitHub Pages:
- GitHub Pages: максимум **100 MB на файл**, лимит репозитория ~1 GB
- Рекомендую сжимать видео до 720p и ~30-60 секунд = примерно 5-15 MB на файл
- Для сжатия: `ffmpeg -i input.mp4 -vf scale=1280:720 -crf 28 -preset slow -an videos/egypt.mp4`
  - `-an` убирает звук (для фоновых видео)
  - `-crf 28` — хорошее сжатие

## Как добавить картинки

Если хочешь свои фото вместо градиентных фоллбэков:
1. Сохрани фото в папку `images/` с именами: egypt.jpg, armenia.jpg, etc.
2. Рекомендуемый размер: 800x600px, JPEG quality 80%
3. Сайт автоматически подхватит их (CSS уже настроен)

Без картинок карточки показывают красивые градиенты — тоже нормально выглядит.

## Как разместить на GitHub Pages

### Шаг 1: Создай репозиторий
1. Зайди на github.com → New Repository
2. Имя: `wedding2026` (или любое)
3. Public (обязательно для бесплатных Pages)
4. Create repository

### Шаг 2: Загрузи файлы
Способ через сайт (без git):
1. В репозитории нажми "Add file" → "Upload files"
2. Перетащи: index.html + папку images/ + папку videos/
3. Commit changes

Способ через git:
```bash
cd wedding2026
git init
git add .
git commit -m "Wedding site"
git remote add origin https://github.com/ТВОЙ_ЮЗЕРНЕЙМ/wedding2026.git
git push -u origin main
```

### Шаг 3: Включи GitHub Pages
1. Settings → Pages
2. Source: Deploy from a branch
3. Branch: main, / (root)
4. Save

### Шаг 4: Готово!
Через 1-2 минуты сайт будет доступен по адресу:
**https://ТВОЙ_ЮЗЕРНЕЙМ.github.io/wedding2026/**

Эту ссылку можно отправить родственникам в России — всё будет работать!

## Что работает без YouTube
- ✅ Видео играет из локальных файлов (папка videos/)
- ✅ Голосование сохраняется в localStorage
- ✅ Картинки с градиентными фоллбэками (не ломаются)
- ✅ Графики, калькулятор, анимации
- ✅ Мобильная версия (бургер-меню)
