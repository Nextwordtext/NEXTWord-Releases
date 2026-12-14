![NEXTOffice · Документы, таблицы и презентации для стоматологов и ортодонтов](media/next-office.jpg)

# NEXTOffice Lite

**[Скачать](#скачать) · [Каталог 124 модулей](MODULES.md) · [Установка и обновления](INSTALL.md) · [English](#english)**

NEXTOffice объединяет три редактора для работы с документами, расчётами и презентациями. Мы создаём их для повседневной работы и уделяем особое внимание задачам стоматологов и ортодонтов.

Представьте, что завтра у вас консультация. В **NEXTWord** вы готовите пояснения к фотографиям. В **NEXTSheet** считаете стоимость материалов. В **NEXTShow** показываете два снимка в одном ракурсе и двигаете границу между ними, чтобы пациент видел, что изменилось.

## Наша цель

Мы хотим сделать NEXTOffice лучшим редактором для подготовки и объяснения сложных материалов. Для нас важны три вещи.

- **Сохранять замысел автора.** При открытии, редактировании и печати страницы должны выглядеть предсказуемо.
- **Избавить от повторного ввода.** Один раз подготовленные текст и расчёты должны легко попадать в презентацию.
- **Оставить контроль над материалами у автора.** Основная работа с файлами должна быть доступна на компьютере без регистрации и постоянного подключения к интернету.

## Скачать

| Система | Что скачать |
| --- | --- |
| Windows 10 и 11 · x64 | [Установщик 2.0.20](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.0.20/NEXTOffice-Lite-2.0.20-Setup-x64.exe) · [Обновление с 2.0.2–2.0.19](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.0.20/NEXTOffice-Lite-2.0.20-Update-x64.exe) |
| macOS 13+ · Intel и Apple Silicon | [Универсальный ZIP 2.0.20](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.0.20/NEXTOffice-Lite-2.0.20-macOS-Universal.zip) · [ZIP для NEXTWord Lite.app](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.0.20/NEXTWord-Lite-2.0.20-macOS-Migration.zip) |
| Linux Mint 22 · x64 | [NEXTOffice 2.0.20, DEB](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.0.20/next-office-lite_2.0.20_amd64.deb) · [Переход с NEXTWord, DEB](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.0.20/next-word-lite_2.0.20_amd64.deb) |

**NEXTOffice Lite** объединяет Word, Sheet и Show на всех трёх платформах. Проверенное обновление устанавливается при следующем запуске.

## Что нового в 2.0.20

Для удаления слайда нажмите корзину при наведении на миниатюру или выберите «Удалить слайд» в меню по правому клику. Для отмены нажмите Ctrl+Z или ⌘Z. Show также распознаёт WebM, MKV, AVI, TIFF, BMP, GIF, SVG и AVIF. Доступность кодеков зависит от системы. Для GIF используется первый кадр, для TIFF первая страница.

- При запуске из файлового менеджера презентации открываются сразу в **Show**, книги XLSX в **Sheet**, текстовые документы в **Word**. Предыдущая вкладка больше не появляется перед выбранным файлом.
- Большие презентации открываются тем же способом, что и из редактора. Мы убрали отдельное ограничение в 96 МБ для презентаций при запуске через систему.
- Show распознаёт встроенные MOV и MP4, читает базовые переходы и эффекты PowerPoint. Воспроизведение зависит от кодеков системы. Если кодек недоступен, можно сохранить исходный ролик отдельно.
- Пустые настройки перехода и слайды с одним видео больше не вызывают ложных предупреждений. Оставшиеся замечания открываются по кнопке **«Импорт»** внизу редактора.

## Видео и сохранение презентаций

**Видеопросмотр в Show.** Откройте PPTX и нажмите на встроенный ролик. Пауза, звук и перемотка доступны в редакторе и при показе. Кнопка «Скрыть видео» позволяет работать с объектами под роликом. Чтобы вернуть плеер, нажмите «Показать видео».

- Для воспроизведения рекомендуем MP4 с H.264. Нужен поддерживаемый системой кодек. На слайде доступно до восьми вложений. Внешние ссылки на видео автоматически не загружаются.
- Сняты лимиты в 180 МБ на презентацию и 32 МБ на видео. Для больших презентаций требуется достаточно оперативной памяти.
- Для сохранения исходного оформления и встроенных роликов после правки текста экспортируйте открытый файл сразу в PPTX. Если изменения требуют пересборки слайдов, Show предупредит о возможных потерях.

**Sheet и Word.** Улучшено открытие и сохранение книг XLSX. В Word для Windows кнопки диктовки переехали на ленту.

## Диктовка и оформление

**Голосовой ввод в Word для Windows.** Поставьте курсор в документ и нажмите **«Диктовать»**. GigaAM v4 автоматически распознаёт русский и английский. Нажмите **«Остановить»**, чтобы закончить запись, или **Esc**, чтобы отменить. Одна запись длится до двух минут.

- Распознавание идёт локально. Аудио остаётся на компьютере.
- Полный установщик Windows включает модель. При обновлении приложения первая диктовка может потребовать загрузки 242 МБ с Hugging Face. Видны прогресс и объём загрузки. После проверки файла нажмите «Диктовать» ещё раз.
- Диктовка доступна в Windows 10 и 11 x64. В этом выпуске на Mac и Linux её нет.

**Погода и маскоты.** Снежинки больше не сплющиваются, снег появляется плавнее. Включите «Погоду» в меню маскота, чтобы видеть эффекты по местному прогнозу. Когда окно неактивно, анимации приостанавливаются.

**Если кнопка установки не работает на Mac 2.0.7–2.0.9**, сохраните документы, закройте приложение через ⌘Q и замените его в «Программах» из ZIP с тем же именем приложения.

**Обновление с NEXTWord Lite 1.4.9–1.4.14.** Сохраните важные черновики в файлы и откройте «Обновления». При сбое проверки закройте редактор и скачайте [обновление для Windows](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.0.20/NEXTWord-Lite-Update-x64.exe), [пакет для Linux](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.0.20/next-word-lite_2.0.20_amd64.deb) или [пакет для Mac с прежним профилем](https://github.com/Nextwordtext/NEXTWord-Releases/releases/download/v2.0.20/NEXTWord-Lite-macOS.app.tar.gz). Универсальный ZIP создаёт отдельный профиль NEXTOffice.

[Все выпуски](https://github.com/Nextwordtext/NEXTWord-Releases/releases) · [Как выбрать файл и установить обновление](INSTALL.md)

## Три редактора в работе

В объединённой версии переключайтесь между редакторами в верхней части окна. Нажмите на снимок, чтобы открыть его в полном размере.

| NEXTWord | NEXTSheet | NEXTShow |
| --- | --- | --- |
| [![Окно текстового редактора](media/desktop-word.png)](media/desktop-word.png) | [![Таблица и диаграмма](media/desktop-sheet.png)](media/desktop-sheet.png) | [![Редактор слайдов](media/desktop-show.png)](media/desktop-show.png) |

### NEXTWord · Документы

Начните с пустой страницы или шаблона. Используйте стили, оглавление, изображения с обтеканием, таблицы и формулы. Миниатюры помогают перейти к нужному листу, а границы страниц показывают, где прервётся текст при печати.

![Демонстрация NEXTWord с фотопротоколом и пояснением к встрече](media/word.png)

- Открывайте DOCX и ODT. Для Apple Pages доступен импорт и просмотр встроенного эскиза, если он есть. При преобразовании сложная вёрстка может меняться.
- Просматривайте PDF в исходной вёрстке и удаляйте лишние страницы.
- Проверяйте русское и английское правописание, добавляйте термины в личный или командный словарь. Для медицины и стоматологии подготовлены дополнительные словари RU/EN.
- Возвращайтесь к черновикам и предыдущим версиям.

### NEXTSheet · Расчёты

Составьте смету, выделите нужные строки и проверьте итог. В примере на экране формула `=СУММ(D2:D5)` складывает расходы по четырём позициям. Все числа в демонстрации условные.

![Демонстрация NEXTSheet с расчётом стоимости материалов](media/sheet.png)

- Открывайте XLSX, CSV и TSV. Для книги с несколькими листами используйте XLSX.
- Найдите одну из 125 функций по названию на русском или английском через **Shift + F3**.
- Постройте диаграмму по диапазону ячеек. В объединённой версии нажмите **«В презентацию»**, чтобы перенести выделенные данные на слайд.

### NEXTShow · Презентации

Соберите презентацию из текста, готового сценария или отдельных слайдов. Для фотопротокола есть рамки с подписями ракурсов. Для сравнения двух визитов используйте макет «Было / Стало» и снимки с одинакового ракурса. Программа не выравнивает фотографии автоматически.

![Демонстрация NEXTShow с последовательностью слайдов для консультации](media/show.png)

**124 модуля** — это отдельные макеты слайдов. **10 сценариев для ортодонтии** — готовые последовательности слайдов для разных задач. В коллекции также есть **9 анимированных серий**.

[![Обложки десяти ортодонтических сценариев NEXTShow](media/orthodontics.jpg)](MODULES.md)

[Посмотреть все макеты и сценарии](MODULES.md)

Сохраните проект в `.nextshow`, чтобы продолжить работу. Для PowerPoint экспортируйте `.pptx`. Текст и простые фигуры можно менять в PowerPoint, а диаграммы и иллюстрации передаются как изображения. Для демонстрации с анимацией доступен автономный показ.

## Материалы и обратная связь

В галерее приведены демонстрационные примеры с сайта NEXT. Шаблоны помогают оформить материал. Клиническое содержание проверяет специалист. Проекты NEXTShow хранятся в локальном профиле без шифрования. Перед передачей проверьте фотографии, подписи, заметки докладчика и метаданные.

[Сообщить об ошибке или предложить улучшение](https://github.com/Nextwordtext/NEXTWord-Releases/issues/new). Укажите версию приложения, систему, формат файла и шаги, после которых возникла проблема. Обсуждения публичные. Для примера используйте только вымышленные данные.

Здесь публикуются официальные сборки, описания выпусков и материалы проекта. Исходный код приложений хранится отдельно.

## English

**NEXTOffice Lite** brings together writing, spreadsheets and presentations. Our goal is to make it the best everyday editor for explaining complex work, with a particular focus on dentistry and orthodontics.

- **NEXTWord** supports rich text, page previews, tables, images, local drafts and Russian and English spelling. Open DOCX and ODT, import Pages documents and review PDF pages. Complex formatting may change during conversion.
- **NEXTSheet** supports XLSX, CSV and TSV, charts and 125 functions. In the combined edition, send a selected range to a slide.
- **NEXTShow** includes [124 slide layouts and 10 orthodontic decks](MODULES.md), photo comparisons and animated presentations. Save the editable project as `.nextshow` or export a PowerPoint copy.

Version 2.0.20 opens files directly in the matching editor, removes the separate 96 MB system launch limit for presentations and recognizes embedded MOV files and basic PowerPoint effects. Use the Import button for compatibility notes.

NEXTShow plays embedded PPTX videos in the editor and during a slide show. Click a video to play it. We recommend MP4 with H.264. The 180 MB presentation limit and 32 MB media limit have been removed. Large files still require sufficient memory. Export directly to PPTX after editing text to preserve original PowerPoint objects. Sheet improves XLSX support. Word for Windows now has dictation controls in the ribbon.

Word on Windows x64 supports local GigaAM v4 dictation. Select **Dictate** to speak in Russian or English. Setup includes the model. After an update, first use may download 242 MB from Hugging Face. Audio stays on your computer. Dictation is unavailable on macOS and Linux in this release. Verified updates install on the next launch. On Mac, if the install button is unresponsive, quit the app and replace it in Applications using the ZIP matching its existing name. Linux Mint 22 x64 has a separate upgrade package for existing NEXTWord profiles. Install the NEXTOffice DEB manually once to upgrade from NEXTOffice 2.0.6. [Downloads](https://github.com/Nextwordtext/NEXTWord-Releases/releases/latest) · [Installation notes](INSTALL.md#english) · [Report an issue](https://github.com/Nextwordtext/NEXTWord-Releases/issues/new)

The templates are for presenting information. NEXTShow projects are stored locally without encryption. Use fictional examples in public reports and never include patient information.
