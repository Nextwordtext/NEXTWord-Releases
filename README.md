# NEXTOffice Lite

**[Скачать последнюю версию](https://github.com/Nextwordtext/NEXTWord-Releases/releases/latest)** · [Что нового](#что-нового) · [Установка и обновления](INSTALL.md) · [Организации](INSTALL.md#организации-в-next-drive) · [Шаблоны и макеты](MODULES.md) · [English](#english)

Документы, таблицы и презентации в одном настольном приложении для **Windows, macOS и Linux**. Работайте с файлами на компьютере без регистрации и интернета. Для совместной работы нажмите **«Предоставить доступ»** на ленте Word, Sheet или Show.

![NEXTOffice · Документы, таблицы и презентации для стоматологов и ортодонтов](media/next-office.jpg)

## Скачать

**[NEXTOffice Lite 2.1.40](https://github.com/Nextwordtext/NEXTWord-Releases/releases/tag/v2.1.40)** · [Что нового](#что-нового) · [Все выпуски](https://github.com/Nextwordtext/NEXTWord-Releases/releases)

| Система | Новая установка | Обновление и прежний профиль |
| --- | --- | --- |
| Windows 10 и 11 · x64 | [Установщик EXE](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.40/NEXTOffice-Lite-2.1.40-Setup-x64.exe) | [С NEXTOffice 2.0.2–2.1.39](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.40/NEXTOffice-Lite-2.1.40-Update-x64.exe) · [С NEXTWord 1.4.9–1.4.14](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.40/NEXTWord-Lite-Update-x64.exe) |
| macOS 13+ · Intel и Apple Silicon | [Универсальный ZIP](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.40/NEXTOffice-Lite-2.1.40-macOS-Universal.zip) | [NEXTOffice Lite.app](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.40/NEXTOffice-Lite-2.1.40-macOS-Universal.zip) · [NEXTWord Lite.app](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.40/NEXTWord-Lite-2.1.40-macOS-Migration.zip) |
| Linux Mint 22 · x64 | [NEXTOffice DEB](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.40/next-office-lite_2.1.40_amd64.deb) · [Переносная версия](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.40/NEXTOffice-Lite-2.1.40-Linux-Mint-x64.tar.gz) | [Профиль NEXTOffice](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.40/next-office-lite_2.1.40_amd64.deb) · [Профиль NEXTWord](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.1.40/next-word-lite_2.1.40_amd64.deb) |

Если приложение уже установлено, сохраните работу и откройте **«Обновления»** на левой панели Word или Sheet. При ручной установке на Mac выберите архив с тем же именем приложения, которое видите в «Программах». Пакеты DEB для Linux поддерживают автоматические обновления. При ручной установке сохраните прежнее имя пакета. [Как выбрать пакет и сохранить библиотеку](INSTALL.md)

## Что нового

### NEXTOffice Lite 2.1.40 · Пустые ячейки PDF, 15 новых функций Sheet и видео в Show

**Заполните пропуск в таблице PDF.** Откройте PDF в Word и выберите **«Текстовая копия» → «Таблица» → «Распознать таблицу»**. Если редактор нашёл границы пустой ячейки, введите в неё значение и нажмите **«Применить»**. На скане сначала распознайте текст.

**Разделите запись на два столбца.** В Sheet введите в A2 текст `Москва/Север`, а в B2 формулу `=TEXTSPLIT(A2;"/")`. В B2 появится «Москва», в C2 — «Север». Оставьте C2 свободной для результата.

- **Word** лучше сохраняет разные колонтитулы, логотипы и нумерацию в разделах DOCX. В предпросмотре одинаковые страницы используют общую разметку, а номера остаются индивидуальными.
- **PDF** точнее распознаёт светлые границы таблиц. При экспорте совместимых правок кириллица в Times New Roman и Courier New остаётся текстом. Word встраивает нужные символы шрифтов Liberation Serif и Mono. Внешний вид может немного отличаться.
- **Sheet** поддерживает 151 функцию. С помощью `VSTACK` можно поместить второй список под первым, с помощью `HSTACK` — расположить их рядом. Ускорены открытие больших XLSX и сохранение отдельных правок.
- **Show** быстрее открывает презентации с некоторыми встроенными видео. При экспорте видео точнее совпадают звук и смена слайдов. На системах с поддержкой потоковой записи можно сохранить ролик размером больше 480 МиБ.
- **Next Drive** проверяет, успел ли сервер сохранить файл до обрыва связи. Если загрузка завершилась и потерялся только ответ, повторная попытка с тем же файлом не создаёт дубликат. Для этой проверки нужны приложение и сервер Team версии 2.1.40 или новее.
- **Анимация** сохраняет частоту до 30 кадров/с при ходьбе персонажа, движении боковой панели и снегопаде. Уменьшен размер текстуры персонажа. После отключения погоды приложение освобождает память для её отрисовки.

[Примеры новых функций](INSTALL.md#как-проверить-таблицу-после-обновления) · [Как править PDF](INSTALL.md#как-изменить-текст-и-оформление-в-pdf)

<details>
<summary>Сравнение с 2.1.39</summary>

| Действие | 2.1.39 | 2.1.40 |
|---|---:|---:|
| Открыть XLSX с 25 000 строк и четырьмя столбцами разных типов | 593 мс | 123 мс |
| Подготовить тот же XLSX к сохранению после одной правки | 829 мс | 262 мс |
| Открыть XLSX со 100 000 чисел в одном столбце | 126 мс | 86 мс |
| Пересчитать сумму, количество, минимум и максимум в числовом столбце | 105 мс | 119 мс |
| Открыть PPTX со встроенным видео объёмом 24 МиБ | 118 мс | 26 мс |

Медианы трёх прогонов каждой версии на одном ПК с Windows в Edge. Измеряли обработку в памяти без записи на диск. На числовом столбце пересчёт четырёх функций занял больше времени. Результат зависит от содержимого файла и компьютера.

В отдельной проверке экспорта 12 слайдов по секунде отклонение последнего звукового сигнала сократилось с 273 до 15 мс. Локальный сервер Team обработал 1000 одновременных запросов списка документов за 1,30 с против 2,02 с в 2.1.39. По сети время ответа может отличаться.

</details>

[Что изменилось в 2.1.39](https://github.com/Nextwordtext/NEXTWord-Releases/releases/tag/v2.1.39)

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

**В Sheet** кнопки расположены так же, как в Word. На зелёной панели слева откройте **Next Drive**, **Аккаунт**, **Тему** или **Экспорт**. Экспорт доступен при открытой книге.

**В Show** переключатель темы и экспорт презентации находятся на оранжевой панели. Кнопки Next Drive и аккаунта из Show убраны. Чтобы пригласить коллег или проверить права, нажмите **«Предоставить доступ»** на ленте.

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

Открывайте XLSX, CSV и TSV. Для нескольких листов используйте XLSX. В каталоге **151 функция**. Нажмите **Shift+F3** для поиска по русскому или английскому названию. [Как составить список цен и найти товар по коду](INSTALL.md#как-проверить-таблицу-после-обновления)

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

NEXTOffice Lite is a desktop suite for Windows, macOS and Linux. Open and edit local files offline without an account. Sign in to NEXTOffice Team when you want to share a copy.

### [What's new in 2.1.40](https://github.com/Nextwordtext/NEXTWord-Releases/releases/tag/v2.1.40)

**Fill in a blank PDF cell.** Open the PDF in Word and choose **Editable copy → Table → Detect table**. If Word detects the borders of an empty cell, enter a value and choose **Apply**. For a scan, recognize the text first.

**Split one entry into two columns.** In Sheet, enter `London/North` in A2 and `=TEXTSPLIT(A2,"/")` in B2. The formula puts “London” in B2 and “North” in C2. Leave C2 empty for the result.

- **Word** better preserves headers, footers, logos and page numbers across DOCX sections. Print preview reuses layouts while keeping page numbers separate.
- **PDF** detects faint table borders more reliably. Supported edits in Times New Roman and Courier New keep Cyrillic text searchable. Word embeds the required characters from Liberation Serif and Mono, so the appearance may differ slightly.
- **Sheet** now has 151 functions. Use `VSTACK` to append a second list below the first, or `HSTACK` to place them side by side. Opening large XLSX files and saving individual edits is faster.
- **Show** opens some presentations with embedded video faster. Exported video keeps sound more closely aligned with slide changes. Systems with streaming file support can save video exports larger than 480 MiB.
- **Next Drive** checks whether the server saved a file before a connection dropped. When only the acknowledgement was lost, retrying with the same file avoids a duplicate. This check requires version 2.1.40 or later of both the app and the Team server.
- **Animation** still runs at up to 30 fps for walking mascots, the sidebar and snow. Walking mascots use a smaller texture. Turning the weather effect off releases its drawing surfaces.

<details>
<summary>Comparison with 2.1.39</summary>

In Edge on one Windows PC, opening an XLSX file with 25,000 rows and four columns of mixed data took 123 ms, down from 593 ms. Preparing that file for saving after a single edit took 262 ms, down from 829 ms. For one column of 100,000 numbers, opening took 86 ms, down from 126 ms. Recalculating `SUM`, `COUNT`, `MIN` and `MAX` on that column took longer, rising from 105 to 119 ms. Opening a PPTX with a 24 MiB video took 26 ms, down from 118 ms. These are medians of three runs per version, excluding disk writes.

In a separate export test with 12 one-second slides, the last audio cue was off by 15 ms, down from 273 ms. A local Team server handled 1,000 concurrent document list requests in 1.30 s, down from 2.02 s. Network response times may vary.

</details>

### Organizations in Next Drive

Create a workspace per project, invite employees and guests, and grant view, comment or edit access to individuals, groups or all employees. Set an expiration date or choose **More → File permissions** for a single document. Personal files remain separate.

In Word or Sheet, open **Next Drive → Organizations**, select a workspace and choose a folder. On Windows, connect a drive first and select **File Explorer**. On macOS and Linux, select **Folder sync**. Choose **Sync entire folder tree** to include the subfolders you can access. [Setup and permissions](INSTALL.md#english)

### Working with files

**NEXTSheet automation.** Open **Tools → Macros** to edit steps, repeat a calculation across selected rows, or run a single-row relative macro when you enter or paste data in a column range. Star a macro to reuse it in another workbook on this device. Only the results are shared through XLSX and Next Drive. [Try it with a sample order](INSTALL.md#english).

**Word** opens PDF files in the **Word PDF viewer**, including when you open a file from Show or drop it onto the presentation window. Switch back to Show to resume your presentation.

**Next Drive** has a PDF icon and filter. Word opens a local copy of the original if it is available for the current revision. Uploads without the original preserve page images only. Older files stored as slides may still open in Show.

**Sheet** fits phone numbers into narrow columns and expands rows for wrapped text on screen and in print. Text and number masks retain leading zeros. Sheet also handles more date, time and currency formats. Select **XLSX details** in the status bar to see which workbook features are preserved when you edit individual cells.

**Navigation.** The Word and Sheet sidebars list **Next Drive**, **Account**, **Theme** and **Export** in the same order. To open a shared presentation, select it in Next Drive in Word or Sheet. It opens in Show, where the orange sidebar has Theme and Export. Use **Share** on the ribbon in any editor to share a copy or check access. A green globe marks a connected Team document. Only authorized users can open it.

**Windows sync.** Connect a drive letter or choose a local folder in Next Drive. Create a folder at the root of the virtual drive and it appears on the Next Drive home screen. Only you can access it until you add participants. Synced files include the full original, including hidden sheets and metadata. Wait for sync to finish and exit NEXTOffice from the tray before updating. On smaller screens, hover over an icon to see the command name.

**Team presentations** can include video and audio. Each participant needs version 2.1.18 or later to open these copies. Embed linked files first. The app encrypts attachments on your device and displays transfer progress. You can close Show tabs with **×** and reopen presentations from your library.

**Shared folders.** In a standard shared folder, owners can grant view, comment or edit access to existing and future documents, including their history and comments. Editors can add documents. Folders without attachments work from version 2.1.17. Team is a pilot. Use fictional examples without patient data. Keep your personal recovery code private.

- **NEXTWord** supports DOCX, ODT, local drafts, editable PDF text copies, and Russian and English spelling. Local GigaAM v4 dictation is available on Windows x64.
- **NEXTSheet** supports XLSX, CSV, TSV, 151 functions, charts and local macros with editable steps and automatic runs on edit. Choose a template by its preview or search for a column heading.
- **NEXTShow** includes 124 slide layouts and 48 medical topics across eight specialties. Each topic has a static and an animated version. Compare photos, play embedded PPTX video, save an editable `.nextshow` project or export a PowerPoint copy. Playback depends on system codecs.
