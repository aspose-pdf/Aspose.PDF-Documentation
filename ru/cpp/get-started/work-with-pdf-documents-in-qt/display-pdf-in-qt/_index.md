---
title: Просмотр созданного PDF в приложении Qt Widgets
linktitle: Просмотр PDF в Qt
type: docs
weight: 30
url: /ru/cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/
description: Создайте таблицу PDF из CSV‑данных с помощью Aspose.PDF for C++, затем загрузите и отобразите сохранённый PDF с Qt.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
---

Пример `pdf-cpp-qt-viewer` передаёт PDF из Aspose.PDF for C++ в Qt. Aspose.PDF создаёт таблицу из CSV‑данных и сохраняет её как PDF. Qt загружает сохранённый файл с помощью `QPdfDocument` и отображает его с помощью `QPdfView` в том же окне, где пользователь выбрал CSV.

## 1. Сборка приложения для просмотра

Используйте Qt 6 с Widgets, Pdf и PdfWidgets и [общие требования к сборке](/pdf/ru/cpp/work-with-pdf-documents-in-qt/#before-you-begin).

### Настройка цели Qt

В `CMakeLists.txt` требуется CMake 3.16 и C++17. Найдите модули Qt 6, используемые просмотрщиком. Widgets предоставляет главное окно, кнопку и диалог выбора файла. Pdf предоставляет `QPdfDocument`, который загружает сохранённый PDF. PdfWidgets предоставляет `QPdfView`, который отображает его.

Вызовите `qt_standard_project_setup()` перед созданием исполняемого файла. Это включает `AUTOMOC` для meta‑object кода Qt и `AUTOUIC` для генерации `ui_mainwindow.h` из формы Designer. Включите точку входа приложения, реализацию окна, заголовок и форму в цель. [Qt project setup reference](https://doc.qt.io/qt-6/qt-standard-project-setup.html)

~~~cmake
find_package(Qt6 REQUIRED COMPONENTS Widgets Pdf PdfWidgets)

qt_standard_project_setup()

qt_add_executable(SimplePdfViewer
    main.cpp
    mainwindow.cpp
    mainwindow.h
    mainwindow.ui
)
~~~

### Подключение Aspose.PDF SDK

Добавьте `include/` для заголовков Aspose.PDF и `include/asposecpplib/` для заголовков среды выполнения CodePorting. Свяжите исполняемый файл с тремя модулями Qt и обеими включёнными общими библиотеками Linux x86-64. В блоке свойств цели `BUILD_RPATH` указывает на `${CMAKE_SOURCE_DIR}/lib`, чтобы исполняемый файл мог найти эти библиотеки, когда вы запускаете его из дерева сборки.

~~~cmake
target_include_directories(SimplePdfViewer PRIVATE
    ${CMAKE_SOURCE_DIR}/include
    ${CMAKE_SOURCE_DIR}/include/asposecpplib
)

target_link_libraries(SimplePdfViewer PRIVATE
    Qt${QT_VERSION_MAJOR}::Widgets
    Qt${QT_VERSION_MAJOR}::Pdf
    Qt${QT_VERSION_MAJOR}::PdfWidgets
    ${CMAKE_SOURCE_DIR}/lib/libAspose.PDF.Cpp_x86_64_libstdcpp_libc2.27.so
    ${CMAKE_SOURCE_DIR}/lib/libcodeporting.translator.cs2cpp.framework_x86_64_libstdcpp_libc2.23.so
)
~~~

Из корня образца проекта настройте и соберите исполняемый файл.

~~~bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
~~~

## 2. Настройка окна просмотра

Откройте `mainwindow.ui` в Qt Designer, чтобы увидеть окно **Simple PDF Viewer**. Центральный виджет размещает кнопку **Create PDF from CSV...** (`createPdfFromCsvButton`) над областью предварительного просмотра (`pdfViewerContainer`). Предпросмотр начинается пустым. Строка состояния внизу отображает путь к сохранённому файлу или сообщение об ошибке.

В `mainwindow.cpp` конструктор создает `QPdfDocument` и `QPdfView`, затем вызывает `ui->setupUi(this)` для создания виджетов из формы. Он размещает представление в контейнере предварительного просмотра без дополнительных отступов, прикрепляет документ, включает прокрутку по страницам и подгоняет каждую страницу под вид. Последний вызов `connect()` связывает сигнал `clicked` кнопки с `onCreatePdfFromCsvClicked()`. [Qt QPdfView reference](https://doc.qt.io/qt-6/qpdfview.html)

~~~cpp
auto *viewerLayout = new QVBoxLayout(ui->pdfViewerContainer);
viewerLayout->setContentsMargins(0, 0, 0, 0);
viewerLayout->addWidget(m_pdfView);

m_pdfView->setDocument(m_pdfDocument);
m_pdfView->setPageMode(QPdfView::PageMode::MultiPage);
m_pdfView->setZoomMode(QPdfView::ZoomMode::FitInView);

connect(ui->createPdfFromCsvButton, &QPushButton::clicked,
        this, &MainWindow::onCreatePdfFromCsvClicked);
~~~

## 3. Загрузка строк CSV и создание таблицы в PDF

Когда пользователь нажимает **Create PDF from CSV...**, `onCreatePdfFromCsvClicked()` открывает диалог **Select CSV file** с фильтрами **CSV files** и **All files**. Если пользователь отменяет действие, обработчик возвращается до чтения или записи файла.

1. Вызовите `LoadCsvRows()` с выбранным путём. Он читает по одной строке за раз, отслеживает самую длинную строку и заполняет более короткие строки пустыми ячейками. Используйте CSV в кодировке UTF-8, по одной записи на строку. Парсер обрабатывает запятые в кавычках и двойные кавычки внутри поля.
2. Если CSV не может быть открыт или пуст, покажите **CSV error** и вернитесь. Помощник `showError()` образца отображает детали как в строке состояния, так и в окне сообщения.
3. Используйте `QFileInfo` для построения пути к PDF в каталоге CSV. `completeBaseName()` сохраняет точки в имени, поэтому `schedule.v2.csv` становится `schedule.v2.pdf`.
4. Передайте разобранные строки, количество столбцов и путь вывода в `CreatePdfWithTable()`. Если генерация или сохранение завершились неудачей, отобразите **PDF creation error** и вернитесь, прежде чем пытаться загрузить файл.

~~~cpp
const QFileInfo csvFileInfo(csvPath);
const QString pdfPath =
    csvFileInfo.absolutePath() + QLatin1Char('/') + csvFileInfo.completeBaseName() + QStringLiteral(".pdf");

if (!CreatePdfWithTable(rows, columnCount, pdfPath, &errorMessage)) {
    showError(tr("PDF creation error"), errorMessage);
    return;
}
~~~

В `CreatePdfWithTable()` создайте документ, добавьте страницу и заполните таблицу из разобранных строк. Пример применяет границы и отступы ячеек, затем закрашивает первую строку и повторяет её на последующих страницах. Таблица добавляется в абзацы страницы, а документ сохраняется через Aspose.PDF.

~~~cpp
auto document = System::MakeObject<Aspose::Pdf::Document>();
auto page = document->get_Pages()->Add();
auto table = System::MakeObject<Aspose::Pdf::Table>();

table->set_ColumnAdjustment(Aspose::Pdf::ColumnAdjustment::AutoFitToWindow);
table->set_Border(System::MakeObject<Aspose::Pdf::BorderInfo>(
    Aspose::Pdf::BorderSide::All, 0.5f, Aspose::Pdf::Color::get_Gray()));
table->set_DefaultCellBorder(System::MakeObject<Aspose::Pdf::BorderInfo>(
    Aspose::Pdf::BorderSide::All, 0.5f, Aspose::Pdf::Color::get_LightGray()));
table->set_DefaultCellPadding(System::MakeObject<Aspose::Pdf::MarginInfo>(4.0, 4.0, 4.0, 4.0));
table->set_RepeatingRowsCount(1);

for (std::size_t rowIndex = 0; rowIndex < rows.size(); ++rowIndex) {
    const QStringList &rowValues = rows[rowIndex];
    auto row = table->get_Rows()->Add();

    if (rowIndex == 0) {
        row->set_BackgroundColor(Aspose::Pdf::Color::get_LightGray());
    }

    for (int columnIndex = 0; columnIndex < columnCount; ++columnIndex) {
        row->get_Cells()->Add(ToSystemString(rowValues.at(columnIndex)));
    }
}

page->get_Paragraphs()->Add(table);
document->Save(ToSystemString(pdfPath));
~~~

## 4. Загрузка сохранённого PDF

После того как `CreatePdfWithTable()` завершится успешно, обработчик клика передаёт сохранённый путь в `QPdfDocument::load()`. Прикреплённый просмотр отображает документ после его загрузки, а строка состояния показывает путь вывода в течение десяти секунд. Если загрузка не удалась, обработчик показывает **PDF viewer error** и сообщает путь к PDF, который уже был сохранён. [Ссылка на Qt QPdfDocument](https://doc.qt.io/qt-6/qpdfdocument.html)

~~~cpp
const QPdfDocument::Error loadError = m_pdfDocument->load(pdfPath);
if (loadError != QPdfDocument::Error::None) {
    showError(tr("PDF viewer error"), tr("The PDF was created, but the viewer could not open it."));
    statusBar()->showMessage(tr("Created PDF at %1").arg(pdfPath), 10000);
    return;
}

statusBar()->showMessage(tr("Created and loaded PDF: %1").arg(pdfPath), 10000);
~~~

## 5. Запуск и проверка результата

~~~bash
./build/SimplePdfViewer
~~~

1. Нажмите **Create PDF from CSV...** и выберите `sample_data/schedule.csv`. Используйте копию с правом записи, если папка с образцами доступна только для чтения.
2. Проверьте, что `schedule.pdf` отображается рядом с CSV и что таблица видна в окне.
3. Попробуйте CSV, достаточно длинный, чтобы занять несколько страниц. Прокрутите вниз и убедитесь, что первая строка повторяется в качестве заголовка таблицы.

[Возврат к работе с PDF‑документами в Qt](/pdf/ru/cpp/work-with-pdf-documents-in-qt/)
