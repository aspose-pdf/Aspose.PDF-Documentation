---
title: Преобразование файлов PDF в приложении Qt Widgets
linktitle: Преобразование PDF в Qt
type: docs
weight: 10
url: /ru/cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/
description: "Используйте элементы управления Qt Widgets для интерфейса преобразователя и Aspose.PDF for C++ для сохранения PDF-файлов в формате DOCX, XLSX или PDF/A-2b."
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
---

Пример `pdf-cpp-qt-converter` демонстрирует, как использовать Qt и Aspose.PDF for C++ в одном приложении с минимальной связностью. Qt Widgets предоставляет настольный интерфейс для выбора PDF, выбора формата вывода и отчета о результатах. Aspose.PDF открывает выбранный PDF, преобразует его в DOCX, XLSX или PDF/A-2b и сохраняет результат рядом с исходным файлом.

Обработчик кнопки связывает две части. Он считывает выбранный путь и формат из элементов управления Qt, а затем использует API Aspose.PDF для обработки документа.

## 1. Сборка конвертера

Используйте Qt 5 или Qt 6 с компонентами (Widgets) и [Общие требования к сборке](/pdf/ru/cpp/work-with-pdf-documents-in-qt/#before-you-begin).

### Настройка цели Qt

В `CMakeLists.txt` укажите CMake версии 3.16 и C++17. Включите `CMAKE_AUTOUIC`, чтобы CMake генерировал `ui_dialog.h` из `dialog.ui`, и включите `CMAKE_AUTOMOC`, чтобы сгенерировался мета-объектный код для объявления `Q_OBJECT` в `dialog.h`. В образце также включен `CMAKE_AUTORCC` для файлов ресурсов Qt. [CMake Qt integration](https://cmake.org/cmake/help/v3.28/manual/cmake-qt.7.html)

Первый вызов `find_package()` выбирает Qt 6 или Qt 5 и устанавливает `QT_VERSION_MAJOR`. Второй загружает виджеты для этой версии. Соберите `SimplePdfConverter` из `main.cpp`, `dialog.cpp`, `dialog.h` и `dialog.ui`, затем свяжите его с `Qt${QT_VERSION_MAJOR}::Widgets`. В настольной версии Linux образец использует `qt_add_executable()` для Qt 6 и `add_executable()` для Qt 5. Для Qt 6 `MANUAL_FINALIZATION` откладывает финализацию до вызова `qt_finalize_executable()` в конце файла. [Qt target creation and finalization](https://doc.qt.io/qt-6/qt-add-executable.html)

### Подключение Aspose.PDF SDK

После создания цели задайте пути к заголовочным файлам и библиотекам относительно каталога проекта образца. В комплекте SDK для Linux x86-64 имеются две разделяемые библиотеки. Свяжите библиотеку Aspose.PDF и среду выполнения CodePorting, а также добавьте оба каталога заголовочных файлов, чтобы пути к подключаемым файлам, таким как `<Aspose.PDF.Cpp/Document.h>` и `<system/exception.h>`, разрешались корректно.

~~~cmake
set(ASPOSE_PDF_INCLUDE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/include")
set(ASPOSE_PDF_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libAspose.PDF.Cpp_x86_64_libstdcpp_libc2.27.so")
set(ASPOSE_PDF_TRANSLATOR_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libcodeporting.translator.cs2cpp.framework_x86_64_libstdcpp_libc2.23.so")
~~~

Образец проверяет наличие `Document.h` и обеих библиотек во время конфигурации и останавливается с ошибкой, указывая отсутствующий файл или каталог. Затем он добавляет пути включения, связывает библиотеки и устанавливает `BUILD_RPATH` в каталог `lib/` образца, чтобы исполняемый файл в дереве сборки мог найти встроенные библиотеки во время выполнения.

~~~cmake
target_include_directories(SimplePdfConverter PRIVATE
    "${ASPOSE_PDF_INCLUDE_DIR}"
    "${ASPOSE_PDF_INCLUDE_DIR}/asposecpplib"
)

target_link_libraries(SimplePdfConverter PRIVATE
    "${ASPOSE_PDF_LIBRARY}"
    "${ASPOSE_PDF_TRANSLATOR_LIBRARY}"
)

set_target_properties(SimplePdfConverter PROPERTIES
    BUILD_RPATH "${CMAKE_CURRENT_SOURCE_DIR}/lib"
)
~~~

Откройте оболочку в корневой директории проекта‑образца и выполните сборку.

~~~bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
~~~

## 2. Настройка диалогового окна конвертера

В `main.cpp` создайте `QApplication`, отобразите `Dialog` и запустите цикл обработки событий. В Qt Designer откройте `dialog.ui`, чтобы увидеть окно **Simple PDF Converter**. В верхней части расположено поле со статусом только для чтения, а ниже — редактируемое поле **Path**. Элемент **Browse** располагается справа ниже поля пути. Три варианта формата размещены в стеке слева, а **Convert** находится под ними.

| Управление | Имя объекта Qt Designer | Назначение |
| --- | --- | --- |
| Поле состояния только для чтения | `lineEdit_2` | Показывает, готов ли ввод, указанный путь или ошибка. |
| Поле **Path** | `lineEdit` | Принимает указанный путь или путь, выбранный через **Browse**. |
| Кнопка **Browse** | `pushButton` | Открывает средство выбора файлов PDF. |
| **to DOCX**, **to XLSX**, **to PDF/A** | `radioButton`, `radioButton_2`, `radioButton_3` | Выбирает формат вывода. При открытии окна по умолчанию выбран формат DOCX. |
| Кнопка **Convert** | `pushButton_2` | Запуск преобразования. Кнопка отключена при запуске. |

Конструктор вызывает `ui->setupUi(this)` для создания элементов управления. Qt автоматически связывает сигнал `clicked` каждой кнопки с соответствующим частным слотом в `dialog.h` с помощью `on_<object_name>_<signal_name>()`. При переименовании кнопки в Qt Designer соблюдайте согласованность имён объектов и слотов. [Qt automatic slot connections](https://doc.qt.io/qt-6/qmetaobject.html#connectSlotsByName)

### Обработка нажатия кнопки Browse

`on_pushButton_clicked()` открывает **Select a PDF file** в домашней директории пользователя с фильтром `*.pdf`. Когда пользователь выбирает файл, обработчик копирует его путь в `lineEdit`. Отмена возвращает пустой путь, поэтому текущее значение поля сохраняется.

~~~cpp
void Dialog::on_pushButton_clicked()
{
    QString filePath = QFileDialog::getOpenFileName(
        this,
        tr("Select a PDF file"),
        QDir::homePath(),
        tr("PDF files (*.pdf)")
        );
    if (!filePath.isEmpty()) {
        ui->lineEdit->setText(filePath);
    }
}
~~~

Независимо от того, вводит ли пользователь путь вручную или выбирает его через **Browse**, изменение поля вызывает `validateInputFile()` через его сигнал `textChanged`. Проверка отсекает пробелы в пути, проверяет, что путь указывает на существующий файл, и сравнивает расширение файла с `pdf` без учета регистра. Диалоговое окно обновляет состояние и включает **Convert** только после прохождения всех этих проверок.

## 3. Преобразование и сохранение выбранного PDF

### Проверка входного файла и выбор пути сохранения

1. В `Dialog::on_pushButton_2_clicked()` снова прочитайте и удалите пробелы из текущего пути. Проверьте наличие пустого пути, отсутствия файла или расширения, отличного от `.pdf`. Это позволяет выявить изменения, такие как перемещение файла после активации кнопки **Convert**. В случае ошибки запишите причину в `lineEdit_2` и завершите выполнение.
2. Прочитайте состояние выбранной радиокнопки и определите расширение `docx`, `xlsx` или `pdf`. Если ни один вариант не выбран, отобразите сообщение об ошибке и завершите выполнение.
3. Используйте `QFileInfo::completeBaseName()` и исходный каталог для сборки `<base>_convert.<extension>`. Например, выбор **to PDF/A** для `report.v2.pdf` приведет к созданию `report.v2_convert.pdf` рядом с входным файлом.

~~~cpp
const QString outputPath = sourceInfo.dir().filePath(
    QStringLiteral("%1_convert.%2").arg(sourceInfo.completeBaseName(), outputExtension));
~~~

### Выполнение выбранного преобразования

Как только обработчик Qt получит путь к входному файлу, путь к выходному файлу и формат, загрузите исходный файл в объект Aspose.PDF `Document` внутри блока `try`. Вспомогательная функция `toSystemString()` преобразует пути Qt в строки Aspose, используя кодировку UTF-8. Для форматов DOCX или XLSX передайте соответствующие параметры сохранения в `Document::Save()`. Для PDF/A-2b вызовите `Document::Convert()` перед сохранением.

~~~cpp
auto document = System::MakeObject<Aspose::Pdf::Document>(toSystemString(sourcePath));

if (ui->radioButton->isChecked()) {
    auto options = System::MakeObject<Aspose::Pdf::DocSaveOptions>();
    options->set_Format(Aspose::Pdf::DocSaveOptions::DocFormat::DocX);
    document->Save(toSystemString(outputPath), options);
} else if (ui->radioButton_2->isChecked()) {
    auto options = System::MakeObject<Aspose::Pdf::ExcelSaveOptions>();
    options->set_Format(Aspose::Pdf::ExcelSaveOptions::ExcelFormat::XLSX);
    document->Save(toSystemString(outputPath), options);
} else {
    const QString logPath = outputPath + QStringLiteral(".log.xml");
    const bool converted = document->Convert(
        toSystemString(logPath),
        Aspose::Pdf::PdfFormat::PDF_A_2B,
        Aspose::Pdf::ConvertErrorAction::Delete);
    if (!converted) {
        ui->lineEdit_2->setText(tr("Error: PDF/A conversion failed. See %1").arg(logPath));
        return;
    }

    document->Save(toSystemString(outputPath));
}
~~~

Для PDF/A, `ConvertErrorAction::Delete` позволяет SDK удалять содержимое, которое не может быть преобразовано. Журнал преобразования записывается в `<output>.log.xml`. Если `Convert()` возвращает `false`, обработчик отображает путь к журналу и возвращает управление до сохранения PDF.

Если при загрузке, преобразовании или сохранении возникает Aspose.PDF или стандартное исключение C++ обработчик отображает сообщение об исключении в поле состояния и возвращает управление. После успешного сохранения отображается `Success:` с последующим указанием пути вывода.

## 4. Запуск и проверка результатов

~~~bash
./build/SimplePdfConverter
~~~

1. Нажмите **Browse** и выберите PDF в каталоге с правом записи, например `report.pdf`.
2. Выберите **to DOCX**, затем нажмите **Convert**. Проверьте поле состояния и откройте `report_convert.docx`.
3. Повторите действия с **to XLSX** и **to PDF/A**. Проверьте наличие файлов `report_convert.xlsx`, `report_convert.pdf` и журнала преобразования в PDF/A с именем `report_convert.pdf.log.xml`.

[Вернуться к разделу о работе с PDF в Qt](/pdf/ru/cpp/work-with-pdf-documents-in-qt/)
