[NEXTOffice](README.md) / Установка и обновления · [English](#english)

# Как выбрать сборку

[Загрузки по системам](README.md#скачать) · [Все выпуски](https://github.com/Nextwordtext/NEXTWord-Releases/releases)

## Windows 10 и 11 x64

Для новой установки скачайте [установщик NEXTOffice Lite 2.0.7](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.0.7/NEXTOffice-Lite-2.0.7-Setup-x64.exe). Требуется Microsoft Edge WebView2 Runtime.

Чтобы обновить установленную версию, сохраните документы и откройте «Обновления» на левой панели. Для ручного обновления закройте редактор, скачайте пакет для своей версии и укажите папку установленной программы.

- [NEXTOffice Lite 2.0.2–2.0.6 → 2.0.7](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.0.7/NEXTOffice-Lite-2.0.7-Update-x64.exe)
- [NEXTWord Lite 1.4.9–1.4.14 → NEXTOffice Lite 2.0.7](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.0.7/NEXTWord-Lite-Update-x64.exe)

## macOS 13 и новее

**Если установлен NEXTWord Lite 1.4.9–1.4.14**, сохраните важные черновики в файлы и откройте «Обновления» → «Проверить». Дождитесь загрузки и подтвердите установку. Для ручного перехода закройте программу, распакуйте [архив TAR.GZ](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.0.7/NEXTWord-Lite-macOS.app.tar.gz) и перенесите приложение в «Программы». Имя файла `NEXTWord Lite.app` и идентификатор прежнего профиля сохранены для совместимости.

**Для новой установки или обновления NEXTOffice Lite** распакуйте [универсальный ZIP](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.0.7/NEXTOffice-Lite-2.0.7-macOS-Universal.zip) и перенесите NEXTOffice Lite в «Программы». Этот вариант использует отдельный профиль. Оба архива подходят для Intel и Apple Silicon.

## Linux Mint 22 x64

Установите [пакет DEB](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.0.6/next-office-lite_2.0.6_amd64.deb) через менеджер пакетов или распакуйте [переносной архив](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.0.6/NEXTOffice-Lite-2.0.6-Linux-Mint-x64.tar.gz) в отдельную папку и запустите `./next-office-lite`. Для обновления на Linux скачайте новую версию вручную.

## Почему система показывает предупреждение

Редактор проверяет цифровую подпись пакета обновления. Проверка издателя самой операционной системой выполняется отдельно. У доступных сборок нет общедоверенного сертификата издателя Windows или нотариального заверения Apple. При запуске может появиться предупреждение. Скачивайте файлы из официального раздела [Releases](https://github.com/Nextwordtext/NEXTWord-Releases/releases).

## Частые вопросы

**Как добавить медицинские термины?**

В NEXTWord Lite откройте «Сервис» → «Документ и версии» → «Обновить базовый словарь». Если у вас есть пакет словарей RU/EN, выберите его ZIP целиком и нажмите «Установить базу». Личные слова хранятся отдельно. Вернуть штатный словарь можно в том же окне.

**Как надиктовать текст?**

В отдельном NEXTWord Lite для Windows установите курсор в документ, выберите русский или английский язык и нажмите «Диктовать». При первом запуске нужен интернет для загрузки пакета Whisper. Затем распознавание идёт на компьютере. Для записи нужен доступ к микрофону.

**Как перенести материал в слайды?**

В сборке с тремя редакторами откройте текст в Word или выделите диапазон в Sheet и нажмите «В презентацию». После редактирования сохраните проект как `.nextshow`. Для передачи в PowerPoint экспортируйте отдельную копию `.pptx`.

**Как подготовить пример для обратной связи?**

Создайте тестовый документ с вымышленными данными. В [сообщении об ошибке](https://github.com/Nextwordtext/NEXTWord-Releases/issues/new) укажите систему, версию, шаги, ожидаемый и фактический результат. Не прикладывайте медицинские документы и фотографии пациентов.

## English

[Choose your download](README.md#скачать). Check the release notes for the modules included on your platform. NEXTWord Lite 1.4.14 is the standalone word processor.

- **Windows x64** — use the Setup executable for a new installation. Existing installations can check for updates in the sidebar. For manual updates, choose the NEXTOffice update for versions 2.0.2–2.0.6 or the NEXTWord update for versions 1.4.9–1.4.14.
- **macOS 13+** — choose the TAR.GZ to keep your NEXTWord profile or the universal ZIP for a separate NEXTOffice profile. Extract the archive and move the app to Applications.
- **Linux Mint 22 x64** — use the DEB package or extract the portable archive.

The editor checks update signatures. Windows may warn about an unrecognized publisher and macOS builds are not notarized by Apple. Please use the official [GitHub releases](https://github.com/Nextwordtext/NEXTWord-Releases/releases).
