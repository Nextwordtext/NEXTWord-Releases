[NEXTOffice](README.md) / Установка и обновления · [English](#english)

# Как выбрать сборку

[Загрузки по системам](README.md#скачать) · [Все выпуски](https://github.com/Nextwordtext/NEXTWord-Releases/releases)

## Windows 10 и 11 x64

Для новой установки скачайте [установщик NEXTOffice Lite 2.0.17](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.0.17/NEXTOffice-Lite-2.0.17-Setup-x64.exe). Требуется Microsoft Edge WebView2 Runtime.

Чтобы обновить установленную версию, сохраните документы и откройте «Обновления» на левой панели. Для ручного обновления закройте редактор, скачайте пакет для своей версии и укажите папку установленной программы.

- [NEXTOffice Lite 2.0.2–2.0.16 → 2.0.17](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.0.17/NEXTOffice-Lite-2.0.17-Update-x64.exe)
- [NEXTWord Lite 1.4.9–1.4.14 → NEXTOffice Lite 2.0.17](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.0.17/NEXTWord-Lite-Update-x64.exe)

## macOS 13 и новее

**Если установлен NEXTWord Lite 1.4.9–1.4.14**, сохраните важные черновики в файлы. Полностью закройте приложение через ⌘Q. Перенесите его в «Программы» и откройте оттуда. При запуске с образа диска или из временной папки App Translocation старая версия блокирует установку. Откройте «Обновления» → «Проверить обновления». В 1.4.11 кнопка «Обновление 2.0.17» открывает окно. Если фоновая загрузка выключена, нажмите в нём «Скачать обновление», а после проверки подписи — «Установить и перезапустить».

**Если видны только «Проверить обновления» и сообщение «Для установки скачайте новую версию»**, редактор не распознал установленную копию. Повторная проверка не запустит загрузку. Через Finder откройте «Программы» (⇧⌘A) и запустите редактор именно оттуда. Если осталась только кнопка проверки или загрузка прерывается, закройте программу, распакуйте [обновление для NEXTWord, TAR.GZ](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.0.17/NEXTWord-Lite-macOS.app.tar.gz) и замените прежнее приложение в «Программах». Запустите его оттуда и проверьте версию в разделе «Обновления». Имя файла `NEXTWord Lite.app` и идентификатор прежнего профиля сохранены для совместимости.

**Если в 2.0.7–2.0.9 кнопка «Установить и перезапустить» не срабатывает**, сохраните работу и нажмите ⌘Q. Проверьте имя приложения в «Программах». Для NEXTWord Lite.app скачайте [ZIP с прежним профилем](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.0.17/NEXTWord-Lite-2.0.17-macOS-Migration.zip). Для NEXTOffice Lite.app выберите универсальный ZIP ниже. Распакуйте и замените приложение с тем же именем, затем откройте его из «Программ».

**Для новой установки или обновления NEXTOffice Lite.app** распакуйте [универсальный ZIP](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.0.17/NEXTOffice-Lite-2.0.17-macOS-Universal.zip) и перенесите NEXTOffice Lite в «Программы». Этот вариант использует отдельный профиль. Оба архива подходят для Intel и Apple Silicon.

## Linux Mint 22 x64

**Если установлен NEXTWord Lite 1.4.9–1.4.14**, сохраните важные черновики в файлы. В обычном режиме откройте «Обновления» → «Проверить». Если кнопка недоступна или вы работаете в резервном режиме WebKit, закройте программу и установите [DEB для перехода с NEXTWord](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.0.17/next-word-lite_2.0.17_amd64.deb) через менеджер пакетов. Этот пакет сохраняет имя приложения и адрес локальной библиотеки прежнего редактора.

В версиях 2.0.7–2.0.9 откройте «Обновления» и подтвердите установку. Для ручного обновления выбирайте тот же DEB, который использовали при установке.

**Для новой установки и перехода с NEXTOffice Lite 2.0.6** установите [DEB NEXTOffice Lite 2.0.17](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.0.17/next-office-lite_2.0.17_amd64.deb) вручную. Если вы запускали переносную версию 2.0.6, после установки откройте редактор из меню «Офис». Профили NEXTWord и NEXTOffice, а также библиотеки Electron и WebKit хранятся отдельно.

Начиная с 2.0.7 проверка обновлений доступна из приложения. Перед установкой редактор проверяет подпись выпуска и контрольную сумму пакета. В 2.0.17 проверенный пакет устанавливается при следующем запуске. Можно установить его сразу по кнопке «Установить и перезапустить».

## Почему система показывает предупреждение

Редактор проверяет цифровую подпись пакета обновления. Проверка издателя самой операционной системой выполняется отдельно. У доступных сборок нет общедоверенного сертификата издателя Windows или нотариального заверения Apple. При запуске может появиться предупреждение. Скачивайте файлы из официального раздела [Releases](https://github.com/Nextwordtext/NEXTWord-Releases/releases).

## Частые вопросы

**Как включить погоду?**

На Mac при первом включении разрешите приложению использовать геопозицию. Для изменения разрешения откройте «Системные настройки» → «Конфиденциальность и безопасность» → «Службы геолокации». Включите службу и доступ для установленного приложения, затем вернитесь в редактор. Если геопозиция остаётся недоступной, проверьте Wi-Fi и выключите и снова включите погоду.

Нажмите на значок маскота и включите «Погоду». Приложение запросит геопозицию. Пока функция включена, оно будет запрашивать [местный прогноз](https://open-meteo.com/) раз в 20 минут, передавая координаты с округлением до 0,1°. Данные о пыли предоставляет CAMS. При отсутствии геопозиции или прогноза, а также при системном ограничении анимации эффекты не показываются.

**Как устанавливаются обновления?**

В 2.0.17 окно обновлений показывает проценты и объём скачанного пакета. После полной загрузки и проверки подписи обновление применяется при следующем запуске. Чтобы управлять загрузкой, откройте «Обновления» → «Настройки» → «Загрузка в фоне».

**Как добавить медицинские термины?**

В NEXTWord Lite откройте «Сервис» → «Документ и версии» → «Обновить базовый словарь». Если у вас есть пакет словарей RU/EN, выберите его ZIP целиком и нажмите «Установить базу». Личные слова хранятся отдельно. Вернуть штатный словарь можно в том же окне.

**Как надиктовать текст?**

В NEXTOffice Lite 2.0.17 откройте Word на Windows 10 или 11 x64.

1. Поставьте курсор в нужное место и нажмите «Диктовать».
2. В полной установке модель уже есть. После обновления может начаться загрузка [GigaAM v4](https://huggingface.co/ai-babai/gigaam-v4-onnx/tree/b383b237364db47ff2e0682cde51be5396c97b7b/ctc-e2e) с Hugging Face (242 МБ). Если загрузка прервётся, нажмите «Диктовать» для продолжения. После проверки файла нажмите кнопку ещё раз.
3. Разрешите доступ к микрофону и говорите по-русски или по-английски. Язык определяется автоматически. Для окончания записи нажмите «Остановить». Чтобы отменить диктовку, нажмите Esc. Максимальное время записи за один раз составляет две минуты.

Распознавание работает на компьютере без интернета. Звук не передаётся на сервер. Проверьте названия, медицинские термины и числа перед сохранением текста. На macOS и Linux в этом выпуске диктовка недоступна.

**Как перенести материал в слайды?**

В сборке с тремя редакторами откройте текст в Word или выделите диапазон в Sheet и нажмите «В презентацию». После редактирования сохраните проект как `.nextshow`. Для передачи в PowerPoint экспортируйте отдельную копию `.pptx`.

**Как подготовить пример для обратной связи?**

Создайте тестовый документ с вымышленными данными. В [сообщении об ошибке](https://github.com/Nextwordtext/NEXTWord-Releases/issues/new) укажите систему, версию, шаги, ожидаемый и фактический результат. Не прикладывайте медицинские документы и фотографии пациентов.

## English

**Dictation on Windows x64.** In Word, place the cursor and select **Dictate**. Setup includes GigaAM v4. After an update, the first use may download the 242 MB model from Hugging Face. Select **Dictate** again when verification finishes. Allow microphone access and speak in Russian or English for up to two minutes. Press Esc to cancel. Audio stays on your computer. This feature is unavailable on macOS and Linux in this release.

[Choose your download](README.md#скачать). Check the release notes for the modules included on your platform. NEXTWord Lite 1.4.14 is the standalone word processor.

- **Windows x64** — use the Setup executable for a new installation. Existing installations can check for updates in the sidebar. For manual updates, choose the NEXTOffice update for versions 2.0.2–2.0.16 or the NEXTWord update for versions 1.4.9–1.4.14.
- **macOS 13+** — if installation stalls, quit with ⌘Q and choose the [NEXTWord ZIP](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.0.17/NEXTWord-Lite-2.0.17-macOS-Migration.zip) to keep your NEXTWord profile or the universal ZIP for a separate NEXTOffice profile. Extract the archive and move the app to Applications.
- **Linux Mint 22 x64** — choose the [NEXTWord migration package](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.0.17/next-word-lite_2.0.17_amd64.deb) to keep your existing profile. For new installs or NEXTOffice 2.0.6, install the [NEXTOffice DEB](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.0.17/next-office-lite_2.0.17_amd64.deb) manually once. In-app updates are supported starting with 2.0.7.

The editor checks update signatures. Windows may warn about an unrecognized publisher and macOS builds are not notarized by Apple. Please use the official [GitHub releases](https://github.com/Nextwordtext/NEXTWord-Releases/releases).
