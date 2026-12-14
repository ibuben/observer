# eXUnity Observer

Программа видеонаблюдения для регистраторов **Xiongmai (XM)** и **Hikvision** по локальному или белому IP: живое видео до 64 камер, архив, скачивание записей в MP4, звук, PTZ, звонок домофона.

В проекте две программы:

- `xm-view` — графическое приложение eXUnity Observer;
- `xm-nvr` — консольная утилита: информация о регистраторе, поиск записей, запись живого видео и архива в файл, диагностика подключения Hikvision.

Работает на **Windows** и **Linux**.

## Что поддерживается

| | Xiongmai (XM) | Hikvision |
| --- | --- | --- |
| Живое видео, H.264 и H.265 | ✓ | ✓ камеры, регистраторы (NVR), домофоны |
| Звук с камер | ✓ | ✓ G.711, AAC, PCM |
| Архив: поиск, перемотка, скорость, звук записи | ✓ | ✓ |
| Скачивание записей в MP4 | ✓ | ✓ |
| PTZ | ✓ | — |
| Журнал событий | ✓ | — |
| Конфигуратор | ✓ | — |
| Домофон: звонок и открытие замка | — | ✓ |

### Подключение Hikvision

- В программе указывается HTTP-порт устройства (обычно `80`): через него идут сведения об устройстве, список камер, поиск и скачивание записей (ISAPI). Видео и звук идут по RTSP на порт `554`. При подключении через белый IP пробросьте оба порта.
- На устройстве должен быть включён ISAPI: Конфигурация → Сеть → Расширенные настройки → Протокол интеграции.
- Чтобы был звук, выберите для потока камеры тип «Видео и аудио» и аудиокодек G.711 или AAC.

## Готовые сборки

Скачайте архив для своей системы на странице [Releases](https://github.com/ibuben/observer/releases/latest):

- `observer-vX.Y.Z-windows-x64.zip` — Windows 10/11, 64 бит;
- `observer-vX.Y.Z-linux-x64.tar.gz` — Linux x86-64 с glibc 2.31 или новее (Ubuntu 20.04+, Debian 11+, Fedora 32+ и т. п.);
- `exunity-observer_*_amd64.deb` — пакет для Ubuntu 22.04+ и Debian 12+ (amd64).

Распакуйте архив в папку, доступную на запись, и запустите `xm-view` (`xm-view.exe`). Для архива отдельно нужен **ffmpeg** (см. ниже). На Linux он ставится из пакетов, например `sudo apt install ffmpeg`.

### Пакет Ubuntu и Debian

Пакет ставится на Ubuntu 22.04 и новее и на Debian 12 и новее:

```bash
sudo apt install ./exunity-observer_*_amd64.deb
```

Вместе с программой `apt` ставит зависимости. **ffmpeg** 4.2 или новее распаковывает видео и собирает MP4. Окно и звук требуют библиотеки ALSA, X11, Wayland, OpenGL и xkbcommon, плюс `xdg-utils` для открытия папок. Чтобы звук доходил до PulseAudio и PipeWire, в зависимостях есть `libasound2-plugins` или `pipewire-alsa`. Для аппаратного декодирования VA-API пакет предлагает `mesa-va-drivers`: если драйвера нет, картинку считает процессор.

В меню приложений появляется пункт eXUnity Observer. Из терминала запускаются `xm-view` и `xm-nvr`.

Настройки, папка `lang` и снимки пакета лежат в `~/.local/share/exunity-observer` (или в `$XDG_DATA_HOME/exunity-observer`, если переменная задана абсолютным путём). Скачанные записи попадают в `~/Downloads/Observer`. Файлы переводов из `/usr/share/exunity-observer/lang`, включая узбекский, копируются туда при первом запуске; уже изменённые строки сохраняются, новые дописываются.

Собрать пакет из этого репозитория можно так (нужен Rust 1.88 или новее, как для обычной сборки):

```bash
sudo apt install -y build-essential pkg-config libasound2-dev debhelper dpkg-dev
dpkg-buildpackage -us -uc -b
```

Файл `.deb` появляется в каталоге `dist/`. Пакет на странице Releases собран на Ubuntu 22.04: ему достаточно glibc 2.35, поэтому он запускается и на Debian 12, и на более новых Ubuntu.

## Что нужно для работы

- **Rust** 1.88 или новее, ставится через [rustup](https://rustup.rs). Rust из пакетов дистрибутива (`apt install rustc`) обычно слишком старый.
- **ffmpeg** 4.2 или новее — им распаковывается видео и собираются MP4. Программа ищет `C:\ffmpeg\ffmpeg.exe` (только Windows), а если его нет — `ffmpeg` в `PATH`.

## Сборка на Windows

1. Установите [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) с компонентом «Разработка классических приложений на C++».
2. Установите Rust: скачайте и запустите [rustup-init.exe](https://rustup.rs), согласитесь с настройками по умолчанию.
3. Установите ffmpeg: скачайте сборку с [gyan.dev](https://www.gyan.dev/ffmpeg/builds/) и положите `ffmpeg.exe` в `C:\ffmpeg\` или в любую папку из `PATH`.
4. Соберите проект:

   ```powershell
   git clone https://github.com/ibuben/observer.git
   cd observer
   cargo build --release
   ```

5. Готовые файлы лежат в `target\release\`: `xm-view.exe` и `xm-nvr.exe`.

## Сборка на Linux

### 1. Системные пакеты

Для сборки нужны компилятор C (как линковщик), `pkg-config` и заголовки ALSA для звука. Для работы — ffmpeg и обычные библиотеки графического окружения (X11 или Wayland, OpenGL), которые на десктопе обычно уже есть.

**Debian / Ubuntu / Mint:**

```bash
sudo apt update
sudo apt install -y build-essential pkg-config libasound2-dev ffmpeg git curl \
    libxkbcommon-x11-0 libgl1 libegl1
```

**Fedora:** ffmpeg берётся из [RPM Fusion](https://rpmfusion.org/Configuration).

```bash
sudo dnf install -y gcc pkgconf-pkg-config alsa-lib-devel git curl \
    libxkbcommon-x11 mesa-libGL mesa-libEGL
sudo dnf install -y ffmpeg
```

**Arch / Manjaro:**

```bash
sudo pacman -S --needed base-devel pkgconf alsa-lib ffmpeg git libxkbcommon-x11 mesa
```

Если `apt` пишет `Unable to locate package libasound2-dev`, значит, в системе не подключён основной репозиторий Ubuntu (бывает после обновления версии или установки с диска). Проверьте: `grep -rh '^deb ' /etc/apt/sources.list /etc/apt/sources.list.d/` — среди строк должна быть `deb http://...ubuntu... <версия> main`. Для Ubuntu 20.04 его можно добавить так, затем повторить `apt update` и установку:

```bash
sudo tee /etc/apt/sources.list.d/ubuntu-main.list >/dev/null <<'EOF'
deb http://archive.ubuntu.com/ubuntu focal main restricted universe multiverse
deb http://archive.ubuntu.com/ubuntu focal-updates main restricted universe multiverse
EOF
```

### 2. Rust

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
source "$HOME/.cargo/env"
```

Если Rust уже стоит, обновите его: `rustup update`.

### 3. Сборка и запуск

```bash
git clone https://github.com/ibuben/observer.git
cd observer
cargo build --release
./target/release/xm-view
```

Первая сборка занимает несколько минут.

### Ярлык в меню приложений (по желанию)

```bash
mkdir -p ~/.local/bin ~/.local/share/applications ~/.local/share/icons/hicolor/256x256/apps
cp target/release/xm-view target/release/xm-nvr ~/.local/bin/
cp Observer.png ~/.local/share/icons/hicolor/256x256/apps/exunity-observer.png
cat > ~/.local/share/applications/exunity-observer.desktop <<EOF
[Desktop Entry]
Type=Application
Name=eXUnity Observer
Exec=$HOME/.local/bin/xm-view
Icon=exunity-observer
Terminal=false
StartupNotify=true
StartupWMClass=xm-view
Categories=Video;AudioVideo;
EOF
update-desktop-database ~/.local/share/applications >/dev/null 2>&1 || true
```

Имя файла `exunity-observer.desktop` должно совпадать с Wayland `app_id` программы — иначе в доке появится отдельная «шестерёнка» вместо родной иконки. `StartupWMClass=xm-view` нужен для X11.

### Особенности Linux

- **Один экземпляр.** Повторный запуск с ярлыка или из терминала не открывает второе окно, а пытается показать уже работающее.
- **Звук** идёт через ALSA. В системах с PulseAudio или PipeWire он попадает туда через стандартный ALSA-плагин, отдельно ничего настраивать не нужно.
- **Аппаратное ускорение** включается в настройках программы. На Linux ffmpeg сам выбирает VA-API (Intel/AMD), VDPAU или CUDA (NVIDIA). Если ускорение недоступно, например в виртуальной машине, видео распаковывается процессором.
- В виртуальной машине без 3D-ускорения окно рисуется программным OpenGL (Mesa llvmpipe). Это работает, но при большом числе камер будет медленнее.

## Языки интерфейса

Программа говорит по-русски, по-английски и по-узбекски; язык выбирается в разделе «Программа» и меняется сразу, без перезапуска. При первом запуске он берётся по языку системы.

Переводы лежат в папке `lang` рядом с программой (у пакета — в `~/.local/share/exunity-observer/lang`). Русский (`ru.json`) и английский (`en.json`) вшиты в программу: она создаёт эти файлы при первом запуске, а после обновлений дописывает в них новые строки, не трогая ваши правки. Узбекский (`uz.json`, латиница) — внешний файл: он входит в архивы релиза и в пакет (`/usr/share/exunity-observer/lang`, откуда копируется при первом запуске). При сборке из исходников его можно скопировать из папки `lang` репозитория. Каждая строка выглядит так — слева русский оригинал, справа перевод, `{…}` подставляются программой и должны остаться как есть:

```json
"Записей: {count}": "Recordings: {count}"
```

Чтобы сделать свой перевод, скопируйте `en.json` под новым именем (например `de.json`), поменяйте `name` на название языка и переведите значения. Новый язык появится в списке после перезапуска программы или после нажатия «Папка языков». Строки, которых нет в файле, показываются по-английски. Шрифт программы покрывает латиницу, кириллицу и греческий; для китайского, арабского и подобных письменностей понадобится добавить шрифт.

Если хотите поделиться переводом — пришлите его в [Issues](https://github.com/ibuben/observer/issues) или pull request в папку `lang`. Тест `external_language_files_match_the_program` (`cargo test`) проверит, что все строки файла есть в программе и подстановки `{…}` на месте.

В переводах на узбекский для букв oʻ и gʻ используется знак ‘ (U+2018): модификатора ʻ (U+02BB) нет во встроенном шрифте, и он показывался бы квадратиком.

## Где программа хранит данные

В архиве и в своей сборке файлы лежат рядом с `xm-view`, поэтому эта папка должна быть доступна на запись. Пакет Ubuntu/Debian ставит программу в `/usr/bin` и хранит данные в домашнем каталоге.

| Что | Архив и своя сборка | Пакет Ubuntu/Debian |
| --- | --- | --- |
| Настройки и список регистраторов (`xm-settings.json`) | рядом с `xm-view` | `~/.local/share/exunity-observer/` |
| Языковые файлы (`lang/`) | рядом с `xm-view` | `~/.local/share/exunity-observer/lang/` |
| Снимки кадров (`snapshots/`) | рядом с `xm-view` | `~/.local/share/exunity-observer/snapshots/` |
| Скачанные записи | `~/Downloads/Observer` (Windows: `%USERPROFILE%\Downloads\Observer`) | тот же каталог |

Если задана переменная `XDG_DATA_HOME` и в ней абсолютный путь, пакет использует `$XDG_DATA_HOME/exunity-observer`. В `xm-settings.json` пароли от регистраторов хранятся открытым текстом — не выкладывайте этот файл в общий доступ.

## Консольная утилита `xm-nvr`

```bash
# Информация о регистраторе
xm-nvr info --host 192.168.1.10

# Записи канала 1 за сутки
xm-nvr search --host 192.168.1.10 --channel 1 \
    --start "2026-10-06 00:00:00" --end "2026-10-06 23:59:59"

# 30 секунд живого видео с канала 2 в файл
xm-nvr live --host 192.168.1.10 --channel 2 --stream main --seconds 30 --out cam2.h264
```

Порт по умолчанию — `34567`, пользователь — `admin`. Пароль передаётся через `--password` или переменную окружения `XM_PASSWORD`. Полный список параметров: `xm-nvr --help`.

Для Hikvision есть команда диагностики `hik` (порт по умолчанию `80`). Она показывает список камер, весь разговор по RTSP с ответами устройства и что реально приходит в потоке:

```bash
# Модель, прошивка и камеры с номерами каналов
xm-nvr hik --host 192.168.1.20

# 5 секунд живого видео камеры 1: кодек, звук, типы кадров; поток сохраняется в файл
xm-nvr hik --host 192.168.1.20 --channel 1 --seconds 5 --out cam1.h264

# Записи камеры 1 за час, скачивание первой и проверка её воспроизведения
xm-nvr hik --host 192.168.1.20 --channel 1 \
    --start "2026-10-06 10:00:00" --end "2026-10-06 11:00:00" --download first.ps
```
