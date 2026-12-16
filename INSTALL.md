[NEXTOffice Lite](README.md) · [Скачать последнюю версию](https://github.com/Nextwordtext/NEXTWord-Releases/releases/latest) · [English](#english)

# Установка и обновления NEXTOffice Lite

Инструкция для [версии 2.1.29](https://github.com/Nextwordtext/NEXTWord-Releases/releases/tag/v2.1.29). Word, Sheet и Show устанавливаются вместе. Для локальной работы регистрация не нужна. [Вход в Team и общие папки](#совместная-работа)

**Перед обновлением** сохраните открытые файлы и экспортируйте важные черновики. Если вы уже работали с Team, убедитесь, что сохранили личный резервный код. При ручном обновлении закройте приложение полностью.

## Макросы в NEXTSheet

В версии **2.1.29** можно настроить расчёт суммы заказа при вводе количества. Попробуйте на новой пустой книге.

1. Введите в A2 количество, например 2, а в B2 цену, например 350. Выберите A2.
2. Откройте **Сервис → Записать макрос → Относительные ссылки**. Выберите C2, введите `=A2*B2` и нажмите Enter.
3. Нажмите индикатор записи внизу таблицы и назовите макрос «Сумма заказа». Если нужно, измените формулу или порядок шагов.
4. Нажмите **Запускать при вводе** и укажите `A3:A100`. Проверьте, что результат запишется в `C3:C100`. Макрос может заменить имеющиеся там значения. Нажмите **Сохранить**.
5. Введите 350 в B3 и 2 в A3. В C3 должна появиться формула `=A3*B3` с результатом **700**. Можно вставить сразу несколько строк в A и B.

В **Сервис → Макросы → Изменить** можно отключить правило **При вводе**. Оно действует только на локальный ввод, выбор из списка и вставку в заданный диапазон одного столбца. Для автозапуска и команды **По строкам** подходят относительные макросы с действиями в одной строке. Если выполнение прервётся с ошибкой, Sheet отменит шаги макроса и сохранит введённые данные.

Чтобы перенести макрос в другую книгу, нажмите звезду в списке макросов. В другой книге откройте **Сервис → Макросы → Личные макросы → В эту книгу**. Проверьте шаги и сохраните копию. Правила запуска и сочетания клавиш задаются отдельно.

Записанные значения могут содержать личные данные. Макросы хранятся в локальном профиле. Другие участники общей книги увидят результаты изменений. При экспорте в XLSX сами макросы не включаются в файл. NEXTSheet не выполняет код VBA, Office Scripts или Apps Script и не запускает макросы по расписанию.

## Открытие PDF в версии 2.1.28

Выберите «Открыть» в NEXTOffice и укажите файл PDF. Даже если вы работаете в Sheet или Show, документ откроется в просмотрщике Word. Текст из исходного PDF можно выделить и скопировать, если в файле есть текстовый слой.

В Next Drive выберите фильтр **PDF**. Для новых загрузок с пометкой «Изображения страниц» доступно только изображение каждой страницы. Чтобы сохранить текстовый слой при загрузке, включите сохранение оригинала. В общей папке участники с доступом к документу смогут скачать исходник со всеми его метаданными.

Если старый файл в Next Drive открывается как презентация, проверьте, сохранился ли оригинал PDF. Более ранние версии могли преобразовать страницы в слайды. Откройте исходный PDF с диска, если он у вас есть.

## Как проверить таблицу после обновления

Откройте исходный XLSX в Sheet и проверьте столбцы с телефонами и кодами. Например, код `000032` может храниться как текст или как число `32` с маской `000000`. Если в исходнике осталось только число без маски, узнать количество пропущенных нулей невозможно.

При правке отдельных ячеек сохраните книгу в XLSX, чтобы оставить исходные примечания, ссылки и колонтитулы. Список таких элементов доступен по кнопке **«Особенности XLSX»** в строке состояния. Если Sheet предлагает упрощённую копию, сохраните её под другим именем и сравните с оригиналом.

## Обновление из приложения

1. В Word или Sheet нажмите «Обновления» на левой панели и выберите «Проверить обновления».
2. Если загрузка в фоне выключена, нажмите «Загрузить обновление». В окне видны проценты и объём скачанного пакета.
3. Дождитесь проверки пакета. Нажмите «Установить и перезапустить» или закройте приложение и запустите его снова. После запуска проверьте номер версии в окне обновлений.

Если программа не находит установленную копию или обновление прерывается, выберите ручную установку ниже. Оставьте прежний профиль, чтобы сохранить доступ к локальной библиотеке.

## Windows 10 и 11 x64

**Если запущен Next Drive**, дождитесь окончания синхронизации. В области уведомлений возле часов нажмите значок Next Drive правой кнопкой и выберите **«Выйти из NEXTOffice»**. В версиях до 2.1.25 крестик мог оставить программу работающей в фоне. Когда установщик попросит освободить файлы, после выхода нажмите «Повторить». Не пропускайте заблокированные файлы.

Начиная с 2.1.25 установщик может предложить закрыть NEXTOffice перед обновлением. Если сохранение прервалось, вернитесь в приложение и проверьте открытые документы.

| Что установлено | Какой файл открыть |
| --- | --- |
| Первая установка | [NEXTOffice Lite 2.1.29 · Setup](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.29/NEXTOffice-Lite-2.1.29-Setup-x64.exe) |
| NEXTOffice Lite 2.0.2–2.1.28 | [Обновление до 2.1.29 · Update](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.29/NEXTOffice-Lite-2.1.29-Update-x64.exe) |
| NEXTWord Lite 1.4.9–1.4.14 | [Переход с NEXTWord Lite](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.29/NEXTWord-Lite-Update-x64.exe) |

Для работы требуется Microsoft Edge WebView2 Runtime. Если пакет Update просит выбрать папку, укажите каталог с прежним приложением и WebView2Loader.dll. При первой установке используйте Setup. В установщике можно выбрать ассоциации файлов. По умолчанию отмечены все 35 поддерживаемых форматов. Выбор можно изменить.

## macOS 13 и новее

Оба ZIP подходят для Intel и Apple Silicon. Откройте «Программы» в Finder с помощью **⇧⌘A** и посмотрите, как называется приложение.

| Приложение в «Программах» | Что скачать |
| --- | --- |
| Первая установка или `NEXTOffice Lite.app` | [Универсальный ZIP NEXTOffice Lite](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.29/NEXTOffice-Lite-2.1.29-macOS-Universal.zip) |
| `NEXTWord Lite.app`, в том числе после перехода с 1.4.11 | [ZIP с прежним профилем NEXTWord](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.29/NEXTWord-Lite-2.1.29-macOS-Migration.zip) |

1. Выйдите из редактора через **⌘Q**. Закрытие окна может оставить процесс запущенным.
2. Распакуйте ZIP. Перетащите приложение в «Программы» через Finder. При обновлении замените приложение с тем же именем.
3. Запустите его из «Программ» и проверьте версию. При запуске с образа диска или из временной папки macOS установщик может не суметь заменить приложение.

**Если на 2.0.7–2.0.9 кнопка установки не реагирует**, выполните ручную замену через Finder по инструкции выше. Если у вас NEXTWord Lite 1.4.9–1.4.14, для его старого механизма обновления также доступен [архив TAR.GZ](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.29/NEXTWord-Lite-macOS.app.tar.gz). Профили NEXTWord и NEXTOffice хранятся отдельно.

## Linux Mint 22 x64

- **Первая установка или профиль NEXTOffice.** Установите [next-office-lite 2.1.29](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.29/next-office-lite_2.1.29_amd64.deb) через менеджер пакетов. При переходе с 2.0.6 один раз установите DEB вручную. Запускайте приложение из меню «Офис».
- **Прежний профиль NEXTWord.** Используйте [next-word-lite 2.1.29](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.29/next-word-lite_2.1.29_amd64.deb), чтобы сохранить расположение локальной библиотеки.

Начиная с 2.0.7 доступна проверка из приложения. Если кнопка недоступна или используется резервный режим WebKit, закройте редактор и вручную установите соответствующий пакет. Библиотеки Electron и WebKit хранятся отдельно.

## Проверка пакета

Встроенный установщик проверяет подпись обновления и контрольную сумму. В Windows используется самоподписанный сертификат. Сборки macOS подписаны локально без нотариального заверения Apple. Система может показать предупреждение. Скачивайте приложение из [официального раздела Releases](https://github.com/Nextwordtext/NEXTWord-Releases/releases).

## Next Drive в Проводнике

В Windows откройте Word или Sheet. На левой панели нажмите **«Аккаунт»**, войдите и выберите **Next Drive**.

- **Диск.** Нажмите «Подключить диск», выберите свободную букву и подтвердите. В Проводнике появятся «Мой диск», «Общие папки» и «Доступные мне». Подключение при входе в Windows можно отключить.
- **Своя папка.** Выберите «Проводник», проверьте путь, выберите папку или введите его вручную и нажмите «Включить синхронизацию». Для каждой общей папки подключение настраивается отдельно.
- **Без сети.** Для файла с оригиналом в меню «Ещё» выберите «Хранить на этом ПК» и дождитесь подтверждения. «Освободить место» оставляет файл в облаке. Для совместной работы нужно подключение к серверу.
- **Состав файла.** В синхронизируемых папках передаются полные исходники, в том числе скрытые листы и метаданные. В общей папке их могут скачать участники с доступом. Проверьте содержимое до подключения.
- **Ограничения.** Синхронизируются DOCX, XLSX, PPTX, NEXTSHOW, ODT, RTF, CSV, TSV, MD, TXT и PDF. Помещайте файлы непосредственно в «Мой диск» или выбранную папку. Произвольные вложенные каталоги и файлы в корне виртуального диска не синхронизируются. Удаление локального файла оставляет серверную копию.

Синхронизация работает, пока запущен NEXTOffice и выполнен вход. На macOS и Linux откройте Next Drive в Word или Sheet.

## Совместная работа

Для загрузки с компьютера откройте **Next Drive → Загрузить с диска** или перетащите файлы в окно Next Drive. Выберите папку и проверьте, кому доступен её состав. Если нужен исходный файл, включите «Сохранить оригинал для скачивания». Редактирование рабочей копии и хранение исходника выполняются отдельно.

**Первый вход.** На левой панели Word или Sheet нажмите «Аккаунт» и выберите «Создать аккаунт». Введите имя, адрес электронной почты, пароль от 12 символов и код из письма. Если у вас уже есть аккаунт с логином, войдите в него и выберите «Привязать почту». При обычном обновлении в том же профиле сохраняется действующий сеанс.

**Сохраните личный резервный код.** Он нужен для расшифровки данных на новом устройстве. Код из письма позволяет подтвердить почту, но сам по себе не открывает зашифрованные документы. Для приглашений предназначен отдельный **публичный код участника** из раздела «Мой аккаунт».

### Как поделиться открытым файлом

1. Выберите нужную вкладку в Word, Sheet или Show. Справа на ленте нажмите **«Предоставить доступ»** или **«Доступ»** в узком окне.
2. Для локального файла укажите название. Выберите личный раздел для отдельного доступа или папку для всей группы. Проверьте, кому станет доступна копия, и нажмите **«Отправить копию на сервер»**.
3. Если вы владеете отдельным документом, укажите почту и публичный код участника, выберите права и нажмите **«Выдать доступ»**. Для документа в общей папке доступом управляет владелец папки. Изменение состава группы касается всех файлов в ней.
4. Чтобы снова открыть общую копию, нажмите **Next Drive** в Word или Sheet и выберите документ. В её вкладке и у названия появится зелёный глобус. Серый означает, что связь с Team прервана. Перед закрытием проверьте статус синхронизации.

Повторное нажатие кнопки доступа в подключённом документе откроет сведения о доступе. Участник без прав владельца увидит «Общий доступ».

**Как создать папку для группы**

1. Для общих папок нужна версия 2.1.17 или новее. Откройте Next Drive → «Создать папку».
2. Для каждого участника укажите почту и публичный код. Сверьте код с коллегой по независимому каналу. Назначьте просмотр, комментирование или редактирование.
3. Владелец и редакторы могут добавлять документы. Владелец папки управляет общими копиями и составом группы. Когда нужен доступ к одному файлу, используйте «Создать общую копию» вне папки.
4. Для переноса документа из «Мои» сначала отзовите отдельные разрешения на него. Вместе с файлом в папку попадут история версий и комментарии. Все участники группы получат к ним доступ.
5. Чтобы исключить коллегу, откройте список участников папки и нажмите «Отозвать». Ключи доступа изменятся, но ранее полученные копии останутся у пользователя. Удалить можно только пустую папку. Учитываются и документы в корзине.

**Если забыли пароль.** Нажмите «Забыли пароль?» и подтвердите почту. Сохраните прежний личный код для расшифровки файлов. Если доступа к почте нет, выберите «Нет доступа к почте» и используйте личный резервный код. Если код потерян, но на одном устройстве сохранился доступ к документам, создайте новый в разделе «Мой аккаунт» → «Участники» → «Резервный код». Если нет ни личного кода, ни устройства с действующим ключом, расшифровать документы невозможно.

### Презентации с вложениями

1. Обновите NEXTOffice у всех участников до **2.1.18 или новее**.
2. Откройте файл в Show. Для встроенного ролика проверьте воспроизведение на слайде. Для файла по внешней ссылке добавьте сам файл через **«Вставка» → «Аудио и видео»**.
3. Нажмите **«Предоставить доступ»** на ленте Show. Если доступ нужен всей группе, выберите общую папку. Для индивидуального доступа создайте отдельную копию и выдайте права выбранным участникам.
4. Нажмите **«Отправить копию на сервер»**. Дождитесь завершения отправки. Во время загрузки отображаются переданный объём и проценты.
5. Коллега выбирает презентацию в Next Drive на панели Word или Sheet. Она открывается в Show, где можно запустить видео. Воспроизведение зависит от кодеков на его компьютере.

**Что входит в общую копию.** Show передаёт слайды, объекты, заметки, встроенное видео и аудио. Внешние файлы автоматически не загружаются. Приложение шифрует вложения до отправки. Простая правка текста не требует повторной передачи видео.

**Ограничения пилотной версии.** Для тестирования используйте примеры без данных пациентов. Вложения презентации вместе с историей версий могут занимать до 512 МиБ. Для самого документа и каждого пакета изменений действует отдельный лимит 16 МиБ. Проверьте скрытые строки и столбцы в Sheet. Локальные записи макросов остаются на устройстве.

**Как закрыть презентацию.** Нажмите **×** на вкладке Show. Если вкладки сжались, наведите курсор на нужную. В библиотеке останется локальная копия. Закрытие вкладки не удаляет общую копию из Team.

## Частые вопросы

**Как отредактировать PDF?**

В Word выберите «Текстовая копия». Исправьте отдельные строки и экспортируйте копию. Для сканов потребуется распознавание. Шрифт может отличаться. Изменённые страницы экспортируются как изображения с текстовым слоем, электронная подпись оригинала на копию не переносится.

**Где найти шаблоны таблиц?**

В Sheet откройте список документов и нажмите «Шаблоны» или используйте Ctrl+Shift+N. Поиск учитывает названия и заголовки столбцов. [Каталог шаблонов](MODULES.md#шаблоны-sheet)

**Как сохранить макрос?**

В Sheet выберите «Сервис» → «Записать макрос». Выберите относительные или абсолютные адреса, выполните действия на листе и нажмите «Завершить запись». Дайте макросу имя. Записи доступны через «Макросы» в локальной книге. В XLSX и общую копию они не переносятся. Скрипты Google Apps Script и VBA не исполняются.

**Как показать встроенное видео в PPTX?**

Откройте файл в Show и нажмите на ролик. Есть пауза, звук и перемотка. «Скрыть видео» позволяет редактировать объекты под ним. Для возврата нажмите «Показать видео». На слайде доступно до восьми вложений. Внешние ссылки автоматически не загружаются.

Для обмена удобен MP4 с H.264. Воспроизведение MOV, WebM, MKV и AVI зависит от кодеков системы. Если кодек недоступен, сохраните исходный ролик отдельно. Для GIF используется первый кадр, для TIFF первая страница. Большим файлам требуется достаточно оперативной памяти.

**Как включить погоду?**

На Mac при первом включении разрешите приложению использовать геопозицию. Для изменения разрешения откройте «Системные настройки» → «Конфиденциальность и безопасность» → «Службы геолокации». Включите службу и доступ для установленного приложения, затем вернитесь в редактор. Если геопозиция остаётся недоступной, проверьте Wi-Fi и выключите и снова включите погоду.

Нажмите на значок маскота и включите «Погоду». Приложение запросит геопозицию. Пока функция включена, оно будет запрашивать [местный прогноз](https://open-meteo.com/) раз в 20 минут, передавая координаты с округлением до 0,1°. Данные о пыли предоставляет CAMS. При отсутствии геопозиции или прогноза, а также при системном ограничении анимации эффекты не показываются.

**Как добавить медицинские термины?**

В Word откройте «Сервис» → «Документ и версии» → «Обновить базовый словарь». Если у вас есть пакет словарей RU/EN, выберите его ZIP целиком и нажмите «Установить базу». Личные слова хранятся отдельно. Вернуть штатный словарь можно в том же окне.

### Диктовка в Windows

Диктовка доступна в Word для Windows 10 и 11 x64.

1. Поставьте курсор в нужное место и нажмите «Диктовать».
2. В полной установке модель уже есть. После обновления может начаться загрузка [GigaAM v4](https://huggingface.co/ai-babai/gigaam-v4-onnx/tree/b383b237364db47ff2e0682cde51be5396c97b7b/ctc-e2e) с Hugging Face (242 МБ). Если загрузка прервётся, нажмите «Диктовать» для продолжения. После проверки файла нажмите кнопку ещё раз.
3. Разрешите доступ к микрофону и говорите по-русски или по-английски. Язык определяется автоматически. Для окончания записи нажмите «Остановить». Чтобы отменить диктовку, нажмите Esc. Максимальное время записи за один раз составляет две минуты.

Распознавание работает на компьютере без интернета. Звук не передаётся на сервер. Проверьте названия, медицинские термины и числа перед сохранением текста. На macOS и Linux в этом выпуске диктовка недоступна.

**Как перенести материал в слайды?**

Откройте текст в Word или выделите диапазон в Sheet и нажмите «В презентацию». После редактирования сохраните проект как `.nextshow`. Для передачи в PowerPoint экспортируйте отдельную копию `.pptx`.

**Как подготовить пример для обратной связи?**

Создайте тестовый документ с вымышленными данными. В [сообщении об ошибке](https://github.com/Nextwordtext/NEXTWord-Releases/issues/new) укажите систему, версию, шаги, ожидаемый и фактический результат. Не прикладывайте медицинские документы и фотографии пациентов.


## English

**[Download NEXTOffice Lite 2.1.29](https://github.com/Nextwordtext/NEXTWord-Releases/releases/tag/v2.1.29)** · [Latest release](https://github.com/Nextwordtext/NEXTWord-Releases/releases/latest) · [Template gallery](MODULES.md#english)

Save open files and export important drafts before updating. In the Word or Sheet sidebar, open **Updates** and check for updates. Let the download and verification finish, then install and restart. For a manual upgrade, quit the app first and keep the same profile.

- **Windows 10 and 11 x64.** Use [Setup](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.29/NEXTOffice-Lite-2.1.29-Setup-x64.exe) for a new installation, [Update](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.29/NEXTOffice-Lite-2.1.29-Update-x64.exe) for NEXTOffice 2.0.2–2.1.28 or [the NEXTWord migration package](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.29/NEXTWord-Lite-Update-x64.exe) for NEXTWord 1.4.9–1.4.14. WebView2 Runtime is required.
- **macOS 13+ on Intel and Apple Silicon.** Press ⌘Q. Match the app name in Applications with the [NEXTOffice ZIP](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.29/NEXTOffice-Lite-2.1.29-macOS-Universal.zip) or [NEXTWord ZIP](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.29/NEXTWord-Lite-2.1.29-macOS-Migration.zip). Extract the archive, replace the app in Applications and open it there. Use this manual procedure if the install button in 2.0.7–2.0.9 does not respond.
- **Linux Mint 22 x64.** Choose the [NEXTOffice DEB](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.29/next-office-lite_2.1.29_amd64.deb) or [NEXTWord DEB](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.29/next-word-lite_2.1.29_amd64.deb) for your existing profile. Install the NEXTOffice DEB manually once when upgrading from NEXTOffice 2.0.6.

**Dictation on Windows x64.** In Word, place the cursor and select **Dictate**. Setup includes GigaAM v4. After an update, the first use may download the 242 MB model from Hugging Face. Select **Dictate** again when verification finishes. Allow microphone access and speak in Russian or English for up to two minutes. Press Esc to cancel. Audio stays on your computer. This feature is unavailable on macOS and Linux in this release.

**Next Drive on Windows.** Connect a drive letter or select a folder in File Explorer. Sync transfers entire files, including hidden sheets and metadata. To work offline, choose More → Always keep on this PC. Deleting a local file leaves its server copy intact. Before updating, wait for sync to finish and select Exit NEXTOffice in the tray menu.

**Try macros in NEXTSheet 2.1.29.** In a blank workbook, put 2 in A2 and 350 in B2. Select A2, start recording a macro with relative references in **Tools**, enter `=A2*B2` in C2, and stop recording. Name it, select **Run on edit**, and set the input range to `A3:A100`. Check that the output range `C3:C100` is empty before saving. Enter 350 in B3 and 2 in A3. C3 should now show 700.

**Each row** repeats a single-row relative macro across selected rows. Star a macro to reuse it via **Personal macros → Add to workbook**. Set shortcuts and edit rules separately. Macros stay on the device. Only their results are included in XLSX and shared documents. VBA, Office Scripts, Apps Script and scheduled execution are not supported.

**PDF in 2.1.28.** Choose Open in Word, Sheet or Show to view a PDF in Word. In Next Drive, use the PDF filter. To preserve the text layer when uploading, keep the original. People with access to the document can then download the original, including its metadata. Older files saved only as slides may still open in Show.

**XLSX in 2.1.27.** Open the original workbook to check phone numbers and identifiers. Sheet displays leading zeros stored as text or specified by a number mask. It cannot recover zeros already removed from a number without a mask. Open **XLSX details** in the status bar to review preserved features. If prompted to save a simplified copy, use a different name and compare the result with the original.

**Sharing.** In Word or Sheet, select Account on the left to sign in, then Next Drive to browse shared files and folders. Selecting a presentation opens it in Show. Share on the ribbon opens options for the active tab. Confirm before uploading a local copy. A green globe marks a connected Team file. A gray globe means the connection has stopped. Folder membership applies to all documents in the folder.

**Presentations with media.** Update all participants to 2.1.18 or later. In Show, embed any externally linked files, then create a shared copy in Team. Select a shared folder to grant the entire group access. The app encrypts embedded video and audio on your device and shows upload progress. Attachment storage is 512 MiB per presentation including previous versions. The document and each edit batch have a separate 16 MiB limit. Playback depends on system codecs. Close a Show tab with **×** to keep a copy in the local library.

**Team folders.** All participants need version 2.1.17 or later. Verify your email, store your personal recovery code privately and give colleagues only the public participant code. Permissions cover every document in the folder, including version history and comments. Use test data only during the pilot.

The editor checks update signatures. Windows may warn about an unrecognized publisher and macOS builds are not notarized by Apple. Please use the official [GitHub releases](https://github.com/Nextwordtext/NEXTWord-Releases/releases).
