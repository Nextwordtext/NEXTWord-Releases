[NEXTOffice](README.md) / Установка и обновления · [English](#english)

# Как выбрать сборку

[Загрузки по системам](README.md#скачать) · [Все выпуски](https://github.com/Nextwordtext/NEXTWord-Releases/releases)

## Windows 10 и 11 x64

1. Откройте [последний выпуск](https://github.com/Nextwordtext/NEXTWord-Releases/releases/latest) и проверьте версию и состав редакторов.
2. Для новой установки скачайте **NEXTWord-Lite-Setup-x64.exe**. Для работы нужен Microsoft Edge WebView2 Runtime.
3. Если редактор уже установлен, сохраните документы и откройте **«Обновления»** на левой панели. Когда появится новая версия, следуйте подсказкам программы. Для переносной версии может потребоваться ручная установка.

Для ручного обновления используйте файл **NEXTWord-Lite-Update-x64.exe** из нужного выпуска, если это предусмотрено его инструкцией. Закройте редактор и выберите папку установленного приложения. Не используйте пакет обновления для первой установки.

## macOS 13 и новее

Загрузите [NEXTWord Lite 1.4.14](https://github.com/Nextwordtext/NEXTWord-Releases/releases/tag/v1.4.14). Архив с окончанием `macOS-Universal.zip` подходит для Intel и Apple Silicon. Распакуйте его и перенесите приложение в «Программы».

## Linux Mint 22 x64

На [странице NEXTWord Lite 1.4.14](https://github.com/Nextwordtext/NEXTWord-Releases/releases/tag/v1.4.14) выберите пакет `amd64.deb` для установки через менеджер пакетов или распакуйте `linux-mint-x86_64.tar.gz` в отдельную папку для переносного запуска.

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

- **Windows x64** — use the Setup executable for a new installation. Existing installations can check for updates in the sidebar. The Windows file names retain the NEXTWord-Lite prefix for compatibility.
- **macOS 13+** — extract the universal ZIP and move the app to Applications.
- **Linux Mint 22 x64** — use the DEB package or extract the portable archive.

The editor checks update signatures. Windows may warn about an unrecognized publisher and macOS builds are not notarized by Apple. Please use the official [GitHub releases](https://github.com/Nextwordtext/NEXTWord-Releases/releases).
