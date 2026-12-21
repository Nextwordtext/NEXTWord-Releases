# NEXTOffice Lite

**[Скачать последнюю версию](https://github.com/Nextwordtext/NEXTWord-Releases/releases/latest)** · [Что нового](#что-нового) · [Установка и обновления](INSTALL.md) · [Team](INSTALL.md#чаты-и-встречи-team) · [Организации](INSTALL.md#организации-в-next-drive) · [Шаблоны и макеты](MODULES.md) · [English](#english)

В **Word** можно подготовить договор, в **Sheet** рассчитать стоимость проекта, а в **Show** собрать презентацию. Файлы открываются без регистрации и интернета на **Windows, macOS и Linux**. Для совместной работы нажмите **«Предоставить доступ»** в редакторе. В **Team** можно обсудить правки, провести встречу и [подготовить протокол в NEXTWord](INSTALL.md#протокол-встречи-в-team).

![NEXTOffice · Документы, таблицы и презентации для стоматологов и ортодонтов](media/next-office.jpg)

## Скачать

**[NEXTOffice Lite 2.1.59](https://github.com/Nextwordtext/NEXTWord-Releases/releases/tag/v2.1.59)** · [Что нового](#что-нового) · [Все выпуски](https://github.com/Nextwordtext/NEXTWord-Releases/releases)

| Система | Новая установка | Обновление и прежний профиль |
| --- | --- | --- |
| Windows 10 и 11 · x64 | [Установщик EXE](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.59/NEXTOffice-Lite-2.1.59-Setup-x64.exe) | [Update для 2.1.50–2.1.58, 2.0.2–2.1.41 и тестовых 2.1.42–2.1.46](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.59/NEXTOffice-Lite-2.1.59-Update-x64.exe) · [С NEXTWord 1.4.9–1.4.14](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.59/NEXTWord-Lite-Update-x64.exe) |
| macOS 13+ · Intel и Apple Silicon | [Универсальный ZIP](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.59/NEXTOffice-Lite-2.1.59-macOS-Universal.zip) | [NEXTOffice Lite.app](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.59/NEXTOffice-Lite-2.1.59-macOS-Universal.zip) · [NEXTWord Lite.app](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.59/NEXTWord-Lite-2.1.59-macOS-Migration.zip) |
| Linux Mint 22 · x64 | [NEXTOffice DEB](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.59/next-office-lite_2.1.59_amd64.deb) · [Переносная версия](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.59/NEXTOffice-Lite-2.1.59-Linux-Mint-x64.tar.gz) | [Профиль NEXTOffice](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.59/next-office-lite_2.1.59_amd64.deb) · [Профиль NEXTWord](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.59/next-word-lite_2.1.59_amd64.deb) |

Если приложение уже установлено, сохраните работу и откройте **«Обновления»** на левой панели Word или Sheet. При ручной установке на Mac выберите архив с тем же именем приложения, которое видите в «Программах». Пакеты DEB для Linux поддерживают автоматические обновления. При ручной установке сохраните прежнее имя пакета. [Как выбрать пакет и сохранить библиотеку](INSTALL.md)

## Что нового

### NEXTOffice Lite 2.1.59

**Исправили печать многостраничных DOCX и PDF.** В окне принтера вместо документа мог появиться пустой лист. Теперь NEXTOffice ждёт, пока подготовятся все страницы, шрифты и изображения. Если открыть печать во время разметки, повторно нажимать кнопку не нужно.

- **Word и PDF.** В печатном виде Word использует уже подготовленные страницы документа. Для PDF уменьшили объём временных данных при подготовке изображений.
- **Sheet.** Выберите весь лист или диапазон, укажите ориентацию и проверьте результат в предпросмотре. В этом окне можно нажать **Ctrl+P**, чтобы перейти к системной печати.
- **Show.** В открытой презентации нажмите **Ctrl+P** или **⌘P** на Mac. Каждый слайд займёт отдельную страницу.

### Работа с NEXT AI

**NEXT AI сохраняет черновик при изменении размера окна.** В Word, Sheet и Show можно начать писать команду, развернуть окно и продолжить с того же места. Панель остаётся открытой, а текст и выделение в поле ввода сохраняются.

Изменение размера окна не отправляет команду и не расходует дневной лимит. Если вы уже нажали **«Выполнить»**, помощник продолжит ждать ответ. В Word можно развернуть окно и во время сравнения правок.

### Сохранение файлов

**В Word, Sheet и Show все форматы собраны в меню «Сохранить».** Откройте документ, нажмите **«Сохранить»** на левой панели, выберите формат, затем укажите имя файла и папку. Отдельную кнопку «Экспорт» убрали.

| Редактор | Что выбрать |
| --- | --- |
| Word | В первой строке доступны **DOCX, PDF, ODT и TXT**. Ниже есть другие форматы и **ODT с паролем**. У открытого PDF свой вариант сохранения в PDF. |
| Sheet | **XLSX** для всей книги с формулами. **CSV** или **TSV** для видимых значений активного листа. Для PDF откройте **«PDF и печать»**, проверьте страницы и нажмите **«Сохранить PDF»**. |
| Show | **.nextshow** для продолжения работы, **PPTX** для PowerPoint. В том же меню доступны ODP, автономный HTML, PDF, изображения и видео. |

**Ctrl+Shift+S** открывает выбор формата. **Ctrl+S** сохраняет документ в рабочем формате. На Mac используйте **⌘** вместо Ctrl. В Show сочетание **Ctrl+S** сохраняет проект .nextshow.

В Windows исправили ошибку, из-за которой окно выбора файла могло оказаться за редактором. При сохранении PDF из Word сохраняется размер страницы, а в Show — пропорции слайда 16∶9. В macOS для создания PDF из Word и Show выберите сохранение в PDF в системном окне печати.

### Сравнение правок NEXT AI в Word

Откройте текст в Word и выберите **NEXT AI → Оформить → Выполнить**. Перед принятием правки вы увидите две страницы рядом. Слева останется оригинал, справа появится предложение NEXT AI. Редактор выравнивает соответствующие абзацы, когда находит в них общий текст.

| Пометка | Что она означает |
| --- | --- |
| Зелёный текст | Слова совпадают в обеих версиях |
| Красное зачёркивание слева | Эти слова предложено убрать |
| Красное подчёркивание справа | Эти слова предложено добавить |
| Красная черта на полях | Изменилась структура текста, например абзац стал заголовком или пунктом списка |

**Исправили ошибку со шрифтом.** Если документ начинался с заголовка, после нажатия «Принять» обычные абзацы могли стать крупными и жирными. Теперь заголовки сохраняют свой стиль, а основной текст остаётся обычного размера. Цветные пометки видны только при сравнении и в файл не попадают.

Для Word, Sheet и Show доступно суммарно до 20 запросов NEXT AI в сутки на аккаунт. Остаток виден в панели и обновляется в 00:00 UTC. Если сервер отклонит неполный или некорректный ответ, дневной остаток сохранится. У протоколов встреч отдельный лимит. Доступ зависит и от общего бюджета сервера. Локальное редактирование доступно без аккаунта и интернета.

### NEXT AI в открытом документе

Откройте файл, войдите в **Next Drive** и нажмите **NEXT AI** на верхней панели. Введите свою команду или выберите пример и нажмите **«Выполнить»**. Предложенные изменения появятся прямо в документе.

| Редактор | Что выделить | Пример команды |
| --- | --- | --- |
| **Word** | Абзац или весь текст | «Сократи письмо до трёх абзацев. Сохрани даты и имена» |
| **Sheet** | Ячейку или диапазон | «Исправь опечатки в названиях. Сохрани порядок строк» |
| **Show** | Текстовый блок или текущий слайд | «Сделай заголовок короче. Оставь число и единицу измерения» |

Проверьте результат и выберите **«Принять»**, **«Уточнить»** или **«Отклонить»**. Принятую правку можно отменить. В меню **«⋯»** можно создать отдельный файл, например, превратить текст Word в план презентации.

**Какие данные отправляются.** После запуска команды сервис Team передаёт задание и выбранные данные в DeepSeek. Без выделения в Word это весь доступный текст документа, в Show — текст текущего слайда без заметок докладчика. В Sheet передаются адреса и содержимое выделенных ячеек, включая формулы. Уберите личные и конфиденциальные сведения перед отправкой. Проверяйте факты и расчёты.

### Протокол встречи в NEXTWord

**От обсуждения к списку задач.** По расшифровке разговора в Team модель DeepSeek Flash готовит конспект на русском языке с решениями, задачами, сроками и открытыми вопросами.

1. **На встрече.** Организатор выбирает **«Протокол» → «Запросить согласие»**. Расшифровка начнётся, когда согласятся все участники, включая гостей.
2. **Перед отправкой.** Завершите звонок или остановите расшифровку. Проверьте текст, удалите лишние сведения, подтвердите отправку в DeepSeek и нажмите **«Создать резюме»**. Вместо расшифровки звонка можно вставить готовый текст.
3. **В NEXTWord.** Когда звонок завершён и ответ готов, конспект сам откроется в отдельной вкладке «Протокол встречи» с датой. Сверьте имена и сроки, внесите правки и экспортируйте документ в DOCX. Другие вкладки останутся открытыми.

На **Windows x64** при наличии GigaAM речь обрабатывается на компьютере организатора. Если GigaAM недоступен, в том числе на **macOS и Linux**, Team может предложить облачный режим. С согласия участников он передаёт фрагменты речи через сервер NEXTOffice в DeepSeek во время встречи. Для создания резюме вы отдельно подтверждаете отправку текста.

[Как подготовить протокол, проверить лимит и сохранить расшифровку](INSTALL.md#протокол-встречи-в-team)

### Видеозвонки и напоминания в Team

**Напоминания после запуска.** Работайте в Word, Sheet или Show. После входа в Next Drive и разблокировки ключей NEXTOffice сам загрузит календарь. Открывать вкладку Team при каждом запуске больше не нужно. В **Team → Напомнить** выберите «За 1 час», «За 15 минут» или оба варианта. Для напоминаний оставьте приложение запущенным.

**Видео во время разговора.** Когда вы открываете чат, смотрите список участников или переключаетесь между сеткой и докладчиком, Team сохраняет подключение к видеопотокам. Новые сообщения появляются без перерисовки всей переписки.

**Размытие фона.** При лёгком и сильном размытии ореол вдоль волос стал менее заметным. Team обрабатывает фон отдельно и чаще уточняет контур при движении. Перед подключением сравните оба режима в поле **«Фон камеры»**. Во время звонка это же меню доступно по стрелке рядом с камерой.

<details>

<summary>Проверка видеозвонков в 2.1.52</summary>

**Как проверяли.** В тесте с двумя участниками за 50 переключений панелей и раскладки число повторных подключений видео снизилось со 100 до 0. Основной поток интерфейса был занят 323 мс вместо 719 мс. Это медианы трёх прогонов в Edge на одном ПК с Windows. Результаты зависят от устройства.

В отдельном десятиминутном звонке два клиента обменивались зашифрованным видео и звуком на одном ПК с виртуальными камерами и микрофонами. Восьмичасовую встречу со сменой состава от 2 до 15 человек проверяли в симуляции с ускоренными часами.

</details>

### Чаты и встречи в Team

Обсудите с коллегой правки к документу, пока он открыт на экране. Войдите в Next Drive и нажмите **Team** рядом с Word, Sheet и Show. В Windows можно нажать **Alt+4**.

- **Личная переписка.** В разделе **Чаты → Личные** выберите коллегу, с которым у вас есть общий файл или папка. Отправьте сообщение или стикер.
- **Обсуждение документа.** В разделе **Чаты → Файлы** выберите документ. Переписку видят его участники.
- **Встреча.** Выберите **«Новая встреча»** или **«Запланировать»**. Во время разговора можно свернуть Team в плавающее окно и продолжить работу в редакторе.
- **Приглашение.** Вставьте полную ссылку через **«Войти по ссылке»** или выберите **«Открыть встречу»** в сообщении чата.

**В комнате 15 мест**, включая подключённого организатора. Одной ссылки достаточно для всей группы. На запланированную встречу можно войти за 15 минут до начала и до её окончания. Если все места заняты, дождитесь выхода одного из участников.

**Гости без аккаунта NEXTOffice** могут открыть ссылку в браузере с поддержкой сквозного шифрования аудио и видео. В ссылке есть ключ встречи. Отправляйте её целиком и только приглашённым. Если она попала к посторонним, отзовите её и создайте новую. Доступ к файлам выдаётся отдельно. Team работает в пилотном режиме. Используйте тестовые данные без сведений о пациентах.

### Возможности редакторов, добавленные в 2.1.41

- **Word** снова печатает из окна предпросмотра. Улучшены нумерация по разделам DOCX и загрузка словаря правописания. В Windows x64 можно задать до 200 замен слов и фраз для локальной диктовки на GigaAM v4.
- **PDF** лучше распознаёт таблицы с небольшими разрывами границ. При экспорте правок поиск по тексту сохраняется для большего числа начертаний. В отдельных случаях, например с Georgia в нашем тесте, текст сохраняется изображением.
- **Sheet** получил 29 новых функций. Теперь в каталоге **180 функций**. Например, `NETWORKDAYS` считает рабочие дни, а `ISOWEEKNUM` определяет номер недели по ISO. Ускорены пересчёт больших диапазонов и подготовка XLSX к сохранению после точечной правки.
- **Show** быстрее собирает сложные слайды и раньше освобождает элементы длинных презентаций. В Linux с WebKitGTK добавлена потоковая запись длинного видео. Для коротких записей и экспорта без потоковой записи остаётся предел 480 МиБ.
- **Next Drive** ждёт указанное сервером время, когда запросы списка документов отправляются слишком часто. Пауза действует только для текущего профиля.
- **Анимация** персонажа в скафандре использует текстуру меньшего размера. Все 56 кадров сохранены.

[Чаты и встречи](INSTALL.md#чаты-и-встречи-team) · [29 функций Sheet из 2.1.41](INSTALL.md#как-проверить-таблицу-после-обновления)

<details>

<summary>Результаты испытаний 2.1.40 и 2.1.41</summary>

Эти замеры относятся к версиям 2.1.40 и 2.1.41.

| Задача | 2.1.40 | 2.1.41 |
| --- | --- | --- |
| Sheet · Пересчёт 100 000 строк | 127,0 мс | 59,8 мс |
| Sheet · Пересчёт 500 000 строк | 614,9 мс | 292,0 мс |
| Sheet · Подготовка XLSX после одной правки в 500 000 строк | 1 376,2 мс | 907,4 мс |
| Show · Открытие PPTX с видео 24 МиБ | 25,9 мс | 25,3 мс |
| Show · Открытие PPTX с видео 500 МиБ | 26,2 мс | 29,3 мс |

Медианы трёх прогонов каждой версии в Edge на одном компьютере с Windows. Для XLSX измеряли пересчёт `SUM`, `COUNT`, `MIN` и `MAX` по одному числовому столбцу и подготовку файла в памяти без записи на диск. В Show измеряли открытие презентации со встроенным видео. На других файлах результаты могут отличаться.

Отдельно проверяли вход 15 гостей в независимых сеансах Edge с выключенными камерами и микрофонами. Шестнадцатый гость смог войти только после выхода одного из участников. Зашифрованные аудио и видео проверили на двух гостях с тестовыми устройствами. Нагрузку от 15 одновременных видеопотоков не измеряли.

</details>

## Организации в Next Drive

В Word или Sheet откройте **Next Drive → Организации**. Для каждого проекта можно создать рабочее пространство со своими папками и участниками. Личные файлы остаются на вашем диске. В рабочее пространство попадают только те материалы, которые вы туда добавили или подключили к синхронизации.

Например, в папке «Открытие кабинета» руководитель видит весь проект, сотрудники редактируют план работ, а приглашённый подрядчик комментирует одну смету. Чтобы дать доступ только к смете, выберите **«Ещё» → «Права на документ»**. Проверьте, какие права уже действуют через группы и родительские папки.

- **Сотрудники и гости.** Приглашайте коллег по почте или загрузите список адресов из CSV или XLSX. После подтверждения корпоративного домена можно создавать аккаунты сотрудников. Пароль задаёт сам сотрудник.
- **Права на папки и документы.** Выберите, кому разрешить просмотр, комментирование или редактирование. Выдать доступ можно отдельному сотруднику, группе или всем сотрудникам. Для временного доступа укажите дату и время окончания.
- **На компьютере.** Подключите рабочую папку с доступными подпапками в Windows, macOS или Linux. В Windows можно также создать папку прямо в корне диска Next Drive. Она появится на главной и сначала будет доступна только вам.
- **Аккаунт.** В «Почта и доступ → Вход и устройства» можно подключить второй фактор и завершить сеансы на других устройствах. Единый вход доступен при настроенном провайдере.

[Как создать организацию](INSTALL.md#организации-в-next-drive) · [Как подключить папки на компьютере](INSTALL.md#синхронизация-папок-организации)

## Примеры работы

### Автоматизация в NEXTSheet

Если вы добавляете строки в таблицу заказов, запишите расчёт суммы один раз. При вводе количества или вставке новых строк **Sheet** сможет подставлять формулу в нужные ячейки. [Попробовать на примере заказа](INSTALL.md#макросы-в-nextsheet)

- **Запускать при вводе.** В меню **Сервис → Макросы** задайте диапазон одного столбца. Sheet покажет, какие ячейки изменятся. Правило работает для относительного макроса, который выполняет действия в одной строке.
- **По строкам.** Выделите несколько строк и повторите расчёт для каждой. Результат можно отменить одним действием.
- **Редактор шагов.** Меняйте порядок действий, удаляйте их и исправляйте значения или формулы отдельных ячеек. Можно записать сортировку с заголовком, удаление дубликатов и очистку лишних пробелов.
- **Личные макросы.** Сохраните копию в библиотеке на устройстве, чтобы использовать её в другой книге. В XLSX и Next Drive передаются результаты работы. Сами макросы остаются в локальном профиле.

[![В настройках макроса изменение A3:A10 запускает запись формул в C3:C10](media/sheet-macros.png)](media/sheet-macros.png)

### Открытие PDF

Откройте PDF через меню NEXTOffice или перетащите его в окно Show. Документ откроется в **просмотрщике Word**. Чтобы продолжить работу над презентацией, вернитесь в Show.

- Для редактирования PDF с текстовым слоем выберите **«Текстовая копия»**. В меню **«Шрифт»** доступны гарнитура, кегль, цвет и маркер. В меню **«Абзац»** можно изменить отступ и ширину строки. [Пошаговая инструкция](INSTALL.md#открытие-pdf)
- В текстовой копии скана выберите **«Распознать строки для правки»**. Поддерживаются русский и английский языки. Проверьте цифры, имена и фон вокруг исправленного текста.
- В **Next Drive** выберите фильтр **PDF**. Если для текущей версии сохранён исходный файл, Word откроет его локальную копию. При загрузке без оригинала сохраняются только изображения страниц.
- Старые документы, которые сохранились только в виде слайдов, могут открываться в Show. Чтобы получить доступ к исходному тексту, откройте оригинальный PDF.

### Таблицы XLSX

В узких столбцах номера телефонов могли переноситься на вторую строку, а границы ячеек перекрывали цифры. Теперь **Sheet** подбирает размер текста и при необходимости увеличивает высоту строки. При смене масштаба исходные размеры строк в файле сохраняются.

[![Пример XLSX в Sheet. Номера телефонов и коды с ведущими нулями видны целиком, а длинная задача занимает две строки.](media/sheet-xlsx.png)](media/sheet-xlsx.png)

- **Телефоны и коды.** Текст и числовые маски Excel сохраняют ведущие нули. Например, значение `32` с маской `000000` выглядит как `000032`. У целых чисел в формате без дробной части больше нет лишнего «,00».
- **Оформление.** Sheet точнее показывает проценты, денежные суммы, даты и время, учитывает цвета темы, выравнивание и форматы строк и столбцов.
- **Печать и PDF.** При разбиении на страницы редактор учитывает переносы текста и высоту объединённых ячеек.
- **Сохранение.** Если в книге есть примечания, ссылки или колонтитулы, откройте **«Особенности XLSX»** в строке состояния. Там перечислены элементы, которые могут не отображаться в Sheet, но сохраняются при правке отдельных ячеек. Если потребуется упрощённая копия с риском потерь, Sheet запросит подтверждение.

### Боковые панели

**В Sheet** на зелёной панели слева находятся **Сохранить**, **Next Drive**, **Аккаунт** и **Тема**. Для сохранения книги откройте её и выберите **«Сохранить» → XLSX**.

**В Show** команда «Сохранить» и переключатель темы находятся на оранжевой панели. Кнопки Next Drive и аккаунта из Show убраны. Чтобы пригласить коллег или проверить права, нажмите **«Предоставить доступ»** на ленте.

| Sheet · План продаж | Show · Стратегия роста |
| --- | --- |
| [![Зелёная панель Sheet с кнопкой Next Drive](media/sheet-rail.png)](media/sheet-rail.png) | [![Оранжевая панель Show и кнопка «Предоставить доступ» на ленте](media/show-rail.png)](media/show-rail.png) |

### Next Drive

**Как открыть общую презентацию.** Переключитесь в Word или Sheet, нажмите **Next Drive** и выберите презентацию. Она откроется в Show.

Перетащите документ с компьютера в **Next Drive** или прямо на общую папку. В Word, Sheet и Show можно открыть рабочую копию на другом компьютере под тем же аккаунтом. Для повторного открытия приложение использует локальный кэш и сверяет изменения с сервером. Неизменённые фото и видео загружаются из кэша, пока они в нём доступны. [Как продолжить передачу после обрыва связи](INSTALL.md#как-продолжить-передачу-файла)

![Контурная кнопка Next Drive на синей панели Word и команда «Предоставить доступ» на ленте](media/shared-controls.png)

| Что хотите сделать | Куда нажать |
| --- | --- |
| Найти общие документы | **Next Drive** слева в Word или Sheet |
| Создать документ или папку | **Next Drive → Создать**. При создании общей папки добавьте коллег через «Участники папки» |
| Загрузить документы с компьютера | **Загрузить с диска** или перетащить файлы. Перед отправкой проверьте папку назначения и список участников |
| Войти, выйти или узнать свой публичный код | **Аккаунт** под кнопкой Next Drive в Word или Sheet |
| Поделиться открытым файлом | **Предоставить доступ** на ленте. В узком окне кнопка называется **Доступ** |
| Проверить права на общую копию | Та же кнопка покажет права на документ или участников папки |

**Папки организации.** В Windows подключите диск Next Drive. В приложении откройте рабочую папку и выберите «Проводник» в Windows или «Синхронизация папок» в macOS и Linux. Нажмите «Синхронизировать всё дерево». Состав папок зависит от ваших прав. [Пошаговая инструкция](INSTALL.md#синхронизация-папок-организации)

**Windows.** В Next Drive можно выбрать букву диска или [настроить синхронизацию локальной папки](INSTALL.md#next-drive-в-проводнике). Состояние видно в трее. При синхронизации передаётся исходный файл целиком, включая скрытые листы, комментарии и метаданные. Для выборочной загрузки используйте окно Next Drive и проверьте флажок «Сохранить оригинал для скачивания».

**Перед установкой** сохраните документы. Если в трее работает Next Drive, дождитесь завершения синхронизации и выберите «Выйти из NEXTOffice». Новый установщик проверяет доступ к файлам до замены программы.

**Интерфейс.** На узкой панели подписи команд сменяются значками. В тёмной теме Word подстраивает цвет чёрного текста на экране, сохраняя его при экспорте. Расширен английский перевод ленты, окон доступа и библиотеки Next Drive.

**Зелёный глобус** на вкладке и рядом с названием отмечает документ, подключённый к Team. Если связь прервалась, глобус становится серым. Открыть файл могут только участники с правами доступа.

При отправке через «Предоставить доступ» локальный файл останется на компьютере. Выберите папку или личный раздел и подтвердите отправку общей копии. [Как настроить доступ](INSTALL.md#совместная-работа)

В Word для Windows x64 диктовка работает локально на **GigaAM v4**. [Как начать диктовать](INSTALL.md#диктовка-в-windows)

## Презентации и папки

### NEXTShow · Видео в общей презентации

Начиная с **2.1.18** коллеги могут смотреть встроенные ролики прямо на слайдах. Откройте презентацию, проверьте воспроизведение и выберите **«Предоставить доступ»**. Для работы всей группой укажите общую папку. При отправке вы увидите, сколько мегабайт передано, общий объём и процент выполнения.

![Отправка презентации с видео в общую папку NEXTOffice Team](media/team-video.png)

Видео и аудио шифруются на устройстве и загружаются частями. При редактировании текста тот же ролик повторно не пересылается. Если видео подключено по ссылке, сначала вставьте файл в презентацию. Для общей копии с вложениями всем участникам нужна версия **2.1.18 или новее**. [Подробнее об отправке и ограничениях](INSTALL.md#презентации-с-вложениями)

### NEXTShow · Закрытие вкладок

![Три вкладки NEXTShow с кнопками закрытия](media/show-tabs.png)

Нажмите **×** рядом с названием презентации. Вкладки сохранят свой порядок, а закрытую презентацию можно снова открыть из библиотеки. После закрытия последней вкладки Show откроет список презентаций.


### NEXTOffice Team · Общие папки

Представьте, что команда открывает новый кабинет. В Word вы записываете решения со встречи, в Sheet ведёте смету, а в Show готовите презентацию. Положите эти три файла в одну папку. Коллеги, которым вы открыли доступ, увидят и следующие добавленные документы.

![Общая папка «Новый кабинет» с тремя участниками, презентацией, сметой и протоколом встречи](media/team-folder.png)

1. Для папок нужна версия 2.1.17 или новее. Для презентаций с вложениями нужна 2.1.18 или новее. В Word или Sheet откройте «Аккаунт» и войдите в Team. Для нового аккаунта подтвердите почту.
2. Нажмите **Next Drive → «Создать папку»**. В разделе **«Участники папки»** укажите почту коллеги и его публичный код. Сверьте код с коллегой по независимому каналу.
3. Выберите **просмотр**, **комментирование** или **редактирование**. Владелец управляет доступом, редакторы могут добавлять документы.
4. Откройте локальный файл, вернитесь в папку и нажмите **«Добавить документ»**. Владельцем общей копии станет владелец папки. Для отдельного файла по-прежнему доступна команда **«Создать общую копию»**.

В обычной общей папке участники получают доступ ко всем её документам, истории и комментариям. В организации для отдельного файла можно задать свои правила. В истории видно, кто и когда вносил правки. Прошлый вариант можно восстановить. При отзыве доступа приложение меняет ключи папки и документов. Уже сохранённые у получателя копии остаются у него.

**Team работает в пилотном режиме.** Используйте тестовые данные без сведений о пациентах. Сохраните личный резервный код отдельно и никому не передавайте. [Вход, восстановление доступа и ограничения Team](INSTALL.md#совместная-работа)

### NEXTSheet · 24 шаблона таблиц

В Sheet откройте меню документов и нажмите **«Шаблоны»** или используйте **Ctrl+Shift+N**. Выберите раздел или введите, например, «выручка». Щелчок по миниатюре создаст отдельную книгу. Замените числа в «Заказе», и формулы пересчитают суммы.

[![Галерея Sheet с примерами заполнения бюджета, заказа, сметы и графика смен](media/sheet-templates.png)](MODULES.md#шаблоны-sheet)

[Все 24 шаблона по разделам](MODULES.md#шаблоны-sheet) · [Шаблоны Word](MODULES.md#шаблоны-word) · [48 медицинских тем Show](MODULES.md#медицинские-презентации)

## Три редактора в работе

Откройте DOCX, XLSX или PPTX из файлового менеджера. Приложение сразу выберет подходящий редактор. Вкладки сохраняют порядок и сужаются при нехватке места. Команда «Создать» открывает новый файл в текущем редакторе. В меню библиотеки можно скрыть запись из списка или перейти к исходному файлу.

| NEXTWord | NEXTSheet | NEXTShow |
| --- | --- | --- |
| [![Окно текстового редактора](media/desktop-word.png)](media/desktop-word.png) | [![Таблица и диаграмма](media/desktop-sheet.png)](media/desktop-sheet.png) | [![Редактор слайдов](media/desktop-show.png)](media/desktop-show.png) |

### NEXTWord · Документы и PDF

Начните с [шаблона](MODULES.md#шаблоны-word) или пустой страницы. Используйте стили, оглавление, изображения с обтеканием, таблицы и формулы. Возвращайтесь к черновикам и прошлым версиям.

![Пример фотопротокола и пояснений в NEXTWord](media/word.png)

- **Форматы.** Открывайте DOCX и ODT, импортируйте Apple Pages. При преобразовании сложная вёрстка может измениться.
- **PDF.** В режиме «Текстовая копия» можно исправить строку и изменить оформление отдельного слова. Для сканов потребуется распознавание. Шрифты могут отличаться. [Как править ячейки и что сохраняется при экспорте](INSTALL.md#как-изменить-текст-и-оформление-в-pdf)
- **Правописание.** Доступны русские и английские словари, включая медицинские и стоматологические термины.
- **Диктовка в Windows x64.** Нажмите «Диктовать» на ленте. GigaAM v4 распознаёт русский и английский на компьютере. Полный установщик включает модель. После обновления может понадобиться однократная загрузка 242 МБ. На macOS и Linux диктовка в этой версии недоступна.

### NEXTSheet · Расчёты и макросы

Открывайте XLSX, CSV и TSV. Для нескольких листов используйте XLSX. В каталоге **180 функций**. Нажмите **Shift+F3** для поиска по русскому или английскому названию. [Как составить список цен и найти товар по коду](INSTALL.md#как-проверить-таблицу-после-обновления)

![Расчёт стоимости материалов в NEXTSheet](media/sheet.png)

- В разделе «Сервис» запишите макрос с относительными или абсолютными адресами и повторите действия на новом диапазоне. Запись хранится в локальной библиотеке. В экспорт XLSX и общую копию она не входит.
- Постройте диаграмму по выделенным ячейкам. Удалить её можно кнопкой на самой диаграмме, вернуть — через Ctrl+Z.
- Выделите диапазон и нажмите «В презентацию», чтобы перенести данные на слайд.

### NEXTShow · Презентации

Соберите слайды из [124 макетов](MODULES.md#124-макета-слайдов) или откройте готовую презентацию. В разделе «Медицина» есть **восемь направлений по шесть тем**. Каждую можно открыть в обычном или анимированном варианте. Для ортодонтии также предусмотрены [10 готовых сценариев](MODULES.md#готовые-презентации).

![Слайды для консультации в NEXTShow](media/show.png)

- **Сравнение «Было / Стало».** Добавьте два снимка с одного ракурса и перемещайте границу между ними. Совместите снимки заранее.
- **Оформление.** Редактируйте текст прямо на слайде. Цвет фона можно применить к одному слайду или ко всей презентации. Для удаления слайда наведите курсор на миниатюру или откройте её контекстное меню.
- **Звук.** В разделе «Вставка» выберите «Аудио и видео». В списке дорожек укажите нужную запись, задайте громкость и нажмите «Применить».
- **Видео в PPTX.** Нажмите на ролик в редакторе или во время показа. Доступны пауза, звук и перемотка. Воспроизведение зависит от кодеков системы. Замечания к файлу доступны по кнопке «Импорт».
- **Сохранение.** Для дальнейшей работы сохраните проект в `.nextshow`. Для PowerPoint экспортируйте `.pptx`. Если вы исправили только текст в исходном PPTX, экспортируйте его сразу после правки, чтобы сохранить исходные объекты и видео. При пересборке слайдов часть эффектов и объектов может измениться.

## Оформление и помощь

Через значок маскота выберите персонажа, режим отрисовки и при желании включите «Погоду». Эффекты подбираются по местному прогнозу. [Геопозиция, диктовка и работа с файлами](INSTALL.md#частые-вопросы)

Шаблоны помогают оформить материал. Клиническое содержание проверяет специалист. Локальные проекты NEXTShow хранятся в профиле без шифрования. Перед передачей проверьте фотографии, подписи, заметки и метаданные.

[Сообщить об ошибке или предложить улучшение](https://github.com/Nextwordtext/NEXTWord-Releases/issues/new). Укажите версию приложения, систему, формат файла и шаги для воспроизведения. Обсуждения публичные. Используйте только вымышленные данные.

Здесь публикуются официальные сборки, описания выпусков и демонстрационные материалы NEXTOffice. Исходный код приложений хранится отдельно.

## English

**[Download the latest NEXTOffice Lite release](https://github.com/Nextwordtext/NEXTWord-Releases/releases/latest)** · [Installation and updates](INSTALL.md#english) · [Template gallery](MODULES.md#english) · [Report an issue](https://github.com/Nextwordtext/NEXTWord-Releases/issues/new)

NEXTOffice Lite brings Word, Sheet and Show together on Windows, macOS and Linux. Work offline without an account. To collaborate, share a copy from the editor and open Team to discuss changes, host a meeting and [prepare minutes in NEXTWord](INSTALL.md#meeting-minutes-in-team).

### [NEXTOffice Lite 2.1.59](https://github.com/Nextwordtext/NEXTWord-Releases/releases/tag/v2.1.59)

**Fixed blank print previews for multi-page DOCX and PDF files.** NEXTOffice waits for pages, fonts and images to load before opening the print dialog. If you start printing during pagination, you only need to press Print once.

- **Word and PDF.** In print view, Word reuses the pages you see on screen. PDF printing uses less temporary data when preparing page images.
- **Sheet.** Preview the whole sheet or a selected range and check the orientation. Press **Ctrl+P** in the preview to open the system print dialog.
- **Show.** Press **Ctrl+P** or **⌘P** on Mac in an open presentation to print one slide per page.

### Working with NEXT AI

**NEXT AI keeps your draft when you resize the window.** In Word, Sheet and Show, you can start typing a prompt, maximize the window and pick up where you left off. The panel stays open and keeps your text and selection.

Resizing the window does not submit a request or use your daily allowance. If you already selected **Run**, NEXT AI keeps waiting for the result. In Word, you can also maximize the window while comparing edits.

### Saving files

**All file formats in Word, Sheet and Show are under Save.** Open a document, select **Save** in the sidebar, choose a format, then choose a filename and folder. This replaces the separate Export button.

| Editor | Which format to choose |
| --- | --- |
| Word | The first row offers **DOCX, PDF, ODT and TXT**. More formats and **password-protected ODT** are below. An open PDF has its own PDF-only menu. |
| Sheet | Choose **XLSX** for the entire workbook with formulas. **CSV** and **TSV** save visible values from the active sheet. To create a PDF, choose **PDF and print**, review the pages and select **Save PDF**. |
| Show | Choose **.nextshow** to continue editing or **PPTX** for PowerPoint. The same menu offers ODP, standalone HTML, PDF, images and video. |

**Ctrl+Shift+S** opens the format menu. **Ctrl+S** saves in the working format. On Mac, use **⌘** instead of Ctrl. In Show, **Ctrl+S** saves a .nextshow project.

On Windows, we fixed a problem that could hide the file dialog behind the editor. PDF files keep the page size set in Word and the 16∶9 slide proportions in Show. On macOS, use the system print dialog to save a PDF from Word or Show.

### Compare NEXT AI edits side by side in Word

Open a document and choose **NEXT AI → Format → Run**. Before you accept, Word shows the original on the left and the suggested version on the right. Word aligns corresponding paragraphs when it finds matching text.

| Mark | Meaning |
| --- | --- |
| Green text | The words match in both versions |
| Red strikethrough on the left | Suggested deletion |
| Red underline on the right | Suggested addition |
| Red line in the margin | A change in structure, such as a paragraph becoming a heading or list item |

**Fixed a formatting issue.** When a document started with a heading, accepting an edit could make ordinary paragraphs large and bold. Headings now keep their style and body text stays at its regular size. Comparison marks appear only during review and stay out of the saved document.

Word, Sheet and Show share up to 20 NEXT AI requests per account per day. The panel shows how many remain. The allowance resets at 00:00 UTC. Incomplete or invalid responses rejected by the server leave the allowance unchanged. Meeting summaries have a separate limit. Both features share the server budget. Local editing works offline without an account.

### NEXT AI in the open document

Open a file, sign in to **Next Drive** and select **NEXT AI** on the ribbon. Type an instruction or choose an example, then select **Run**. Review the changes directly in your document.

| Editor | Selection | Example instruction |
| --- | --- | --- |
| **Word** | A passage or the full text | “Shorten the letter to three paragraphs. Keep the dates and names.” |
| **Sheet** | A cell or range | “Correct spelling in the labels. Keep the row order.” |
| **Show** | A text box or the current slide | “Shorten the heading. Keep the number and its unit.” |

Choose **Accept**, **Revise** or **Discard**. You can undo an accepted edit. Use **⋯** to create a separate file, such as a slide outline from a Word document.

**What gets sent.** When you run an instruction, Team sends the task and selected content to DeepSeek. Without a selection, Word uses the full available document text and Show uses the current slide text without speaker notes. Sheet sends the selected addresses and cell contents, including formulas. Remove sensitive data before submitting. Check facts and calculations.

### Meeting minutes in NEXTWord

**Turn a Team conversation into editable minutes.** DeepSeek Flash drafts a summary in Russian with decisions, action items, deadlines and open questions.

1. **During the call**, the organizer selects **Протокол** (Meeting minutes) and requests consent. Transcription starts once everyone agrees, including guests.
2. **Before sending**, end the call or stop transcription. Check the text, remove sensitive details, confirm that you want to send it to DeepSeek and select **Создать резюме** (Create summary). You can also paste an existing transcript.
3. **In NEXTWord**, the summary opens automatically in a separate, dated tab once the call has ended and the response is ready. Check names and deadlines, edit the text and export it as DOCX. Your other tabs stay open.

On **Windows x64** with GigaAM available, speech recognition runs on the organizer’s computer. If GigaAM is unavailable, including on **macOS and Linux**, Team may offer cloud transcription. With everyone’s consent, this sends speech clips through the NEXTOffice server to DeepSeek during the call. Sending text for a summary requires a separate confirmation.

[Preparing minutes, checking limits and saving the transcript](INSTALL.md#meeting-minutes-in-team)

### Video calls and reminders in Team

**Reminders at startup.** Start working in Word, Sheet or Show. Once you’re signed in to Next Drive and your keys are unlocked, NEXTOffice loads your calendar automatically. You no longer need to open Team after each launch. Select the bell in Team to set a reminder one hour before a meeting, 15 minutes before, or both. Keep NEXTOffice running to receive reminders.

**Video during calls.** Team keeps video streams connected when you open the chat, check the participant list or switch between grid and speaker views. New messages appear without redrawing the conversation.

**Background blur.** Light and strong blur now produce less of a halo around hair. Team processes the background separately and updates the outline more often as you move. Compare the two settings in the camera preview before joining, or use the arrow beside the camera button during a call.

<details>

<summary>Video call tests in 2.1.52</summary>

**How we tested.** During 50 panel and layout changes in a two-person call, the number of video reattachments fell from 100 to zero. The interface’s main thread was busy for 323 ms, down from 719 ms. These are medians of three runs in Edge on one Windows PC. Results vary by device.

In a separate ten-minute call, two clients exchanged encrypted audio and video locally using virtual microphones and cameras. We also simulated an eight-hour meeting with a test clock and a changing roster of 2 to 15 people.

</details>

### Chats and meetings in Team

Discuss a document while it is open. Sign in to Next Drive and choose **Team** next to Word, Sheet and Show. On Windows, you can also press **Alt+4**.

- **Direct messages.** Open the personal chats tab and choose a colleague who shares a file or folder with you. Send a message or a sticker.
- **Document discussions.** In the file chats tab, choose a shared document. Its participants can read the discussion.
- **Meetings.** Start a meeting now or schedule one in the calendar. Switch to the floating call window to keep working in the editors.
- **Invitations.** Select the link icon and paste the complete invitation link, or open the meeting directly from the chat message.

**A meeting holds up to 15 people**, including the host when connected. You can send the same link to the whole group. Guests can join from 15 minutes before the scheduled start until the meeting ends. If the room is full, a seat opens as soon as someone leaves.

**Guests without a NEXTOffice account** can open the link in a browser that supports end-to-end encryption for audio and video. The link includes the meeting key. Share the full link privately with invitees. Revoke it and create a new one if it reaches anyone else. File access requires a separate invitation. Team is in pilot testing. Use sample data without patient information.

### Editor features introduced in 2.1.41

- **Word** can print from preview again. DOCX section numbering and spelling dictionary loading have improved. On Windows x64, local GigaAM v4 dictation supports up to 200 custom word and phrase corrections.
- **PDF** detects more tables with small gaps in their borders. More font styles keep edited text searchable after export. Some text can still become an image, as Georgia did in our test.
- **Sheet** adds 29 functions, bringing the total to **180 functions**. Try `NETWORKDAYS` to count workdays or `ISOWEEKNUM` for ISO week numbers. Recalculating large ranges and preparing an XLSX file for saving after a single edit are faster.
- **Show** builds complex slides faster and releases elements of long decks sooner. On Linux with WebKitGTK, long video exports can now stream to disk. The 480 MiB limit still applies to short recordings and exports without streaming.
- **Next Drive** waits for the interval specified by the server when document list requests arrive too frequently. Only the current profile pauses.
- **Animation** uses a smaller texture for the astronaut while retaining all 56 frames.

[Meetings and reminders](INSTALL.md#team-chats-and-meetings) · [Installation and the 29 Sheet functions added in 2.1.41](INSTALL.md#english)

<details>

<summary>Test results for 2.1.40 and 2.1.41</summary>

These results cover versions 2.1.40 and 2.1.41.

| Task | 2.1.40 | 2.1.41 |
| --- | --- | --- |
| Sheet · Recalculate 100,000 rows | 127.0 ms | 59.8 ms |
| Sheet · Recalculate 500,000 rows | 614.9 ms | 292.0 ms |
| Sheet · Prepare a 500,000-row XLSX after one edit | 1,376.2 ms | 907.4 ms |
| Show · Open a PPTX with a 24 MiB video | 25.9 ms | 25.3 ms |
| Show · Open a PPTX with a 500 MiB video | 26.2 ms | 29.3 ms |

These are medians of three runs per version in Edge on one Windows PC. The XLSX tests recalculated `SUM`, `COUNT`, `MIN` and `MAX` on one numeric column and prepared the workbook in memory, excluding disk writes. The Show tests measured opening a deck containing an embedded video. Results may vary with other files.

In a separate test, 15 guests joined in independent Edge sessions with cameras and microphones off. A sixteenth guest could join only after someone left. We tested encrypted audio and video with two guests using test devices. We did not measure 15 simultaneous video streams.

</details>

### Organizations in Next Drive

Create a workspace per project, invite employees and guests, and grant view, comment or edit access to individuals, groups or all employees. Set an expiration date or choose **More → File permissions** for a single document. Personal files remain separate.

In Word or Sheet, open **Next Drive → Organizations**, select a workspace and choose a folder. On Windows, connect a drive first and select **File Explorer**. On macOS and Linux, select **Folder sync**. Choose **Sync entire folder tree** to include the subfolders you can access. [Setup and permissions](INSTALL.md#english)

### Working with files

**NEXTSheet automation.** Open **Tools → Macros** to edit steps, repeat a calculation across selected rows, or run a single-row relative macro when you enter or paste data in a column range. Star a macro to reuse it in another workbook on this device. Only the results are shared through XLSX and Next Drive. [Try it with a sample order](INSTALL.md#english).

**Word** opens PDF files in the **Word PDF viewer**, including when you open a file from Show or drop it onto the presentation window. Switch back to Show to resume your presentation.

**Next Drive** has a PDF icon and filter. Word opens a local copy of the original if it is available for the current revision. Uploads without the original preserve page images only. Older files stored as slides may still open in Show.

**Sheet** fits phone numbers into narrow columns and expands rows for wrapped text on screen and in print. Text and number masks retain leading zeros. Sheet also handles more date, time and currency formats. Select **XLSX details** in the status bar to see which workbook features are preserved when you edit individual cells.

**Navigation.** The Word and Sheet sidebars list **Save**, **Next Drive**, **Account** and **Theme** in the same order. To open a shared presentation, select it in Next Drive in Word or Sheet. It opens in Show, where the orange sidebar has Save and Theme. Use **Share** on the ribbon in any editor to share a copy or check access. A green globe marks a connected Team document. Only authorized users can open it.

**Windows sync.** Connect a drive letter or choose a local folder in Next Drive. Create a folder at the root of the virtual drive and it appears on the Next Drive home screen. Only you can access it until you add participants. Synced files include the full original, including hidden sheets and metadata. Wait for sync to finish and exit NEXTOffice from the tray before updating. On smaller screens, hover over an icon to see the command name.

**Team presentations** can include video and audio. Each participant needs version 2.1.18 or later to open these copies. Embed linked files first. The app encrypts attachments on your device and displays transfer progress. You can close Show tabs with **×** and reopen presentations from your library.

**Shared folders.** In a standard shared folder, owners can grant view, comment or edit access to existing and future documents, including their history and comments. Editors can add documents. Folders without attachments work from version 2.1.17. Team is a pilot. Use fictional examples without patient data. Keep your personal recovery code private.

- **NEXTWord** supports DOCX, ODT, local drafts, editable PDF text copies, and Russian and English spelling. Local GigaAM v4 dictation is available on Windows x64.
- **NEXTSheet** supports XLSX, CSV, TSV, 180 functions, charts and local macros with editable steps and automatic runs on edit. Choose a template by its preview or search for a column heading.
- **NEXTShow** includes 124 slide layouts and 48 medical topics across eight specialties. Each topic has a static and an animated version. Compare photos, play embedded PPTX video, save an editable `.nextshow` project or export a PowerPoint copy. Playback depends on system codecs.
