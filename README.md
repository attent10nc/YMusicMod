<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="YMusicMod: Yandex Music, tuned your way" width="100%">
</picture>

<p align="center">
  <a href="https://github.com/attent10nc/YMusicMod/releases/latest/download/YMusicMod-Setup.exe"><b>Download for Windows</b></a>
  &nbsp;·&nbsp; <a href="https://attent10nc.github.io/YMusicMod/">Website</a>
  &nbsp;·&nbsp; <a href="CHANGELOG.md">Changelog</a>
  &nbsp;·&nbsp; <a href="#русский">Русский</a>
</p>

<p align="center">Windows 10 / 11 · any Yandex Music version · MIT</p>

<br>

<p align="center">
  <img src="assets/screenshots/panel.png" alt="Settings panel" width="100%">
</p>

## Features

Everything lives in one panel: <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Y</kbd> or the tab on the left edge of the window.

- **Visualizer.** Seven GPU modes: wave, glow, bars, mirror, oscilloscope, rings, stars. Above the player or as the whole background.
- **Sound.** Studio processing with profiles, bass, balance, custom speed, slowed, nightcore, 8D, sleep timer.
- **Look.** Photo, GIF, video or a blurred track cover as the background. Any font, your own logo, motion across the whole UI.
- **Fullscreen player.** Background from the cover, a wave around it, a clean mode with lyrics.
- **Discord.** High quality cover, artist photo, year and genre, links to the track and the artist, your own status lines.
- **Stats.** Listening time, favourite hours, top artists and tracks. Stored only on your PC.
- **Settings.** Search, undo with <kbd>Ctrl</kbd>+<kbd>Z</kbd>, quick commands with <kbd>Ctrl</kbd>+<kbd>K</kbd>, automatic backups and restore.

<p align="center">
  <img src="assets/screenshots/mini-player.png" width="480" alt="Mini player">
</p>
<p align="center">The mini player stays on top, never steals focus from a game and hides itself when something runs fullscreen.</p>

## Install

1. You need [Yandex Music for Windows](https://music.yandex.ru/download/).
2. Download [`YMusicMod-Setup.exe`](https://github.com/attent10nc/YMusicMod/releases/latest/download/YMusicMod-Setup.exe) and run it.
3. The installer finds the app, installs the mod and restarts Yandex Music.

If Yandex Music is installed in a non-standard folder, the installer asks for it. Windows may warn about an unknown publisher (the file is not code-signed): click *More info*, then *Run anyway*.

**Updates.** With *Restore the mod after updates* on, a small background process (about 10 MB) waits for Yandex Music to update and puts the mod back a few seconds later. The mod sits next to the app code, so it survives new versions. Inside the app it only edits list settings and brings back the *Upload track* button. If a new version no longer has those places, the mod skips them.

**Uninstall.** Run the installer and click *Uninstall*: the app returns to its original state. Settings and backgrounds stay in `%APPDATA%\YandexMusic\YMusicMod`.

## Hotkeys

| Keys | Action |
|---|---|
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Y</kbd> | settings panel |
| <kbd>Ctrl</kbd>+<kbd>K</kbd> | quick commands |
| <kbd>Ctrl</kbd>+<kbd>Z</kbd> | undo a settings change (in the panel) |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F</kbd> | fullscreen player |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd> | next visualizer mode |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> | beat pulse |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> | next preset |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>N</kbd> | next background |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd> | mini player |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd> | fewer animations |

Global, they work from any window and in games:

| Keys | Action |
|---|---|
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Space</kbd> | play / pause |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>→</kbd> / <kbd>←</kbd> | next / previous track |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>↑</kbd> / <kbd>↓</kbd> | volume |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>L</kbd> | like |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>M</kbd> | show / hide the mini player |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>G</kbd> | ghost mini player: translucent, clicks pass through |

## FAQ

<details>
<summary><b>Is it safe for my account?</b></summary>
<br>
The mod only changes app files on your PC and backs them up first. It never touches your login, password or subscription and sends them nowhere. Track data comes from the same Yandex server the app uses, fonts are downloaded from Google Fonts only if you pick one, and listening stats stay on your PC. All the code is open.
</details>

<details>
<summary><b>No Discord status</b></summary>
<br>
Discord, Settings, Activity Privacy, turn on <i>Share your detected activities</i>. Discord has to run on the same PC.
</details>

<details>
<summary><b>The mini player ignores clicks</b></summary>
<br>
Ghost mode is probably on. Press <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>G</kbd>.
</details>

<details>
<summary><b>The mod is gone after an update</b></summary>
<br>
Run the installer again. To avoid it, keep <i>Restore the mod after updates</i> on.
</details>

<details>
<summary><b>Something broke</b></summary>
<br>
Click <i>Uninstall</i> in the installer and open an <a href="https://github.com/attent10nc/YMusicMod/issues">issue</a> with your Yandex Music version. The report details can be copied in the panel: <i>More</i>, <i>Copy details</i>.
</details>

## Build

Windows and Node.js 18+. The C# compiler already ships with .NET Framework.

```powershell
npm install
npm run build     # dist\YMusicMod-Setup.exe
npm run check     # does the mod fit the installed version
npm run patch     # apply sources directly (close Yandex Music first)
```

```
src/mod/          code injected into the app
src/installer/    installer and background process (C#, WinForms)
scripts/          build
assets/           logo and images
docs/             project website
```

Release: bump `version` in `package.json`, tag `vX.Y.Z` and push. GitHub Actions builds the installer and attaches it to the release.

<br>

---

## Русский

Кастомизация Яндекс Музыки для Windows. Всё в одной панели: <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Y</kbd> или язычок у левого края окна.

[**Скачать для Windows**](https://github.com/attent10nc/YMusicMod/releases/latest/download/YMusicMod-Setup.exe) &nbsp;·&nbsp; [Сайт](https://attent10nc.github.io/YMusicMod/) &nbsp;·&nbsp; [Что нового](CHANGELOG.md)

### Возможности

- **Волна.** Семь режимов на видеокарте: волна, сияние, полосы, зеркало, осциллограф, кольца, звёзды. Над плеером или на весь фон.
- **Звук.** Студийная обработка с профилями, бас, баланс, своя скорость, slowed, nightcore, 8D, таймер сна.
- **Фон и вид.** Фото, GIF, видео или размытая обложка трека. Любой шрифт, свой логотип, анимации всего интерфейса.
- **Плеер на весь экран.** Фон из обложки, волна вокруг неё, чистый режим с текстом песни.
- **Discord.** Обложка в высоком качестве, фото артиста, год и жанр, ссылки на трек и артиста, свои строки статуса.
- **Статистика.** Время, любимые часы, топ артистов и треков. Хранится только у вас.
- **Настройки.** Поиск, отмена по <kbd>Ctrl</kbd>+<kbd>Z</kbd>, быстрые команды по <kbd>Ctrl</kbd>+<kbd>K</kbd>, автокопии и восстановление.
- **Мини-плеер** поверх окон. Не забирает фокус у игры и прячется сам, когда запущено что-то полноэкранное.

### Установка

1. Нужна [Яндекс Музыка для Windows](https://music.yandex.ru/download/).
2. Скачайте [`YMusicMod-Setup.exe`](https://github.com/attent10nc/YMusicMod/releases/latest/download/YMusicMod-Setup.exe) и запустите.
3. Установщик сам найдёт приложение, поставит мод и перезапустит Яндекс Музыку.

<p align="center">
  <img src="assets/screenshots/installer.png" width="520" alt="Установщик">
</p>

Если Яндекс Музыка стоит в нестандартной папке, установщик попросит её указать. Windows может предупредить, что издатель неизвестен (файл не подписан сертификатом): нажмите «Подробнее», затем «Выполнить в любом случае».

**Обновления.** С включённой опцией «Возвращать мод после обновлений» в автозагрузке висит маленький процесс (около 10 МБ). Яндекс Музыка обновилась, и через несколько секунд мод снова на месте. Внутри приложения мод правит только настройки списков и возвращает кнопку «Загрузить трек». Если в новой версии этих мест нет, мод их пропускает.

**Удаление.** Запустите установщик и нажмите «Удалить»: приложение вернётся к исходному виду. Настройки и фоны остаются в `%APPDATA%\YandexMusic\YMusicMod`.

### Горячие клавиши

| Клавиши | Действие |
|---|---|
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Y</kbd> | панель настроек |
| <kbd>Ctrl</kbd>+<kbd>K</kbd> | быстрые команды |
| <kbd>Ctrl</kbd>+<kbd>Z</kbd> | отменить изменение настроек (в панели) |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F</kbd> | плеер на весь экран |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd> | следующий режим волны |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> | пульс под бит |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> | следующий пресет |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>N</kbd> | следующий фон |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd> | мини-плеер |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd> | меньше анимаций |

Из любого окна и в играх:

| Клавиши | Действие |
|---|---|
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Space</kbd> | пауза и воспроизведение |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>→</kbd> и <kbd>←</kbd> | следующий и предыдущий трек |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>↑</kbd> и <kbd>↓</kbd> | громкость |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>L</kbd> | нравится |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>M</kbd> | скрыть или показать мини-плеер |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>G</kbd> | мини-плеер «призрак»: полупрозрачный, клики проходят сквозь |

### Вопросы

<details>
<summary><b>Это безопасно для аккаунта?</b></summary>
<br>
Мод меняет только файлы приложения на вашем компьютере и перед этим делает резервную копию. Логин, пароль и подписку он не трогает и никуда их не отправляет. Данные треков запрашиваются у того же сервера Яндекса, что и в самом приложении, шрифты скачиваются с Google Fonts, только если вы их выбрали, а статистика прослушиваний хранится только у вас. Весь код открыт.
</details>

<details>
<summary><b>Не видно статуса в Discord</b></summary>
<br>
Discord, Настройки, Конфиденциальность активности, «Делиться активностью». Discord должен быть запущен на этом же компьютере.
</details>

<details>
<summary><b>Мини-плеер не реагирует на клики</b></summary>
<br>
Скорее всего включён режим «призрак». Нажмите <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>G</kbd>.
</details>

<details>
<summary><b>Мод пропал после обновления</b></summary>
<br>
Запустите установщик ещё раз. Чтобы так не было, оставьте включённой опцию «Возвращать мод после обновлений».
</details>

<details>
<summary><b>Что-то сломалось</b></summary>
<br>
Нажмите «Удалить» в установщике и создайте <a href="https://github.com/attent10nc/YMusicMod/issues">issue</a> с версией Яндекс Музыки. Сведения для отчёта можно скопировать в панели: раздел «Ещё», «Скопировать сведения».
</details>

### Сборка

Windows и Node.js 18+. Компилятор C# уже есть в системе в составе .NET Framework. Команды те же, что [выше](#build).

## License

[MIT](LICENSE). Not affiliated with Yandex LLC; «Яндекс Музыка» is a trademark of its owner.
Проект не связан с ООО «Яндекс»; «Яндекс Музыка» является товарным знаком правообладателя.
