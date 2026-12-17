---
title: "Преобразование PDF-файлов в приложении Qt Widgets"
linktitle: "Преобразование PDF в Qt"
type: docs
weight: 10
url: /ru/cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/
description: "Используйте элементы управления Qt Widgets для интерфейса преобразователя и Aspose.PDF for C++ для сохранения PDF-файлов в формате DOCX, XLSX или PDF/A-2b."
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Создание конвертера PDF в DOCX, XLSX и PDF/A-2b на Qt"
Abstract: "Создать диалог Qt Widgets, который проверяет путь PDF и сохраняет преобразованный файл рядом с оригиналом. Проверьте вывод и просмотрите журнал конвертации, если конверсия PDF/A-2b завершилась неудачей."
---

Пример `pdf-cpp-qt-converter` демонстрирует, как использовать Qt и Aspose.PDF for C++ в одном приложении с минимальной связностью. Qt Widgets предоставляет настольный интерфейс для выбора PDF, выбора формата вывода и отчета о результатах. Aspose.PDF открывает выбранный PDF, преобразует его в DOCX, XLSX или PDF/A-2b и сохраняет результат рядом с исходным файлом.

Обработчик кнопки связывает две части. Он считывает выбранный путь и формат из элементов управления Qt, а затем использует API Aspose.PDF для обработки документа.

## 1. Сборка конвертера

Используйте Qt 5 или Qt 6 с модулем Widgets и учитывайте [общие требования к сборке](/pdf/ru/cpp/work-with-pdf-documents-in-qt/#before-you-begin).

### Настройка цели Qt

В `CMakeLists.txt` укажите требования к сборке — CMake 3.16 и C++17. Включите `CMAKE_AUTOUIC`, чтобы CMake генерировал `ui_dialog.h` из `dialog.ui`, и включите `CMAKE_AUTOMOC`, чтобы он генерировал код метаобъекта для объявления `Q_OBJECT` в `dialog.h`. В примере также включён `CMAKE_AUTORCC` для файлов ресурсов Qt. [Интеграция Qt с CMake](https://cmake.org/cmake/help/v3.28/manual/cmake-qt.7.html)

Первый вызов `find_package()` выбирает Qt 6 или Qt 5 и задаёт `QT_VERSION_MAJOR`. Второй загружает Widgets для этой версии. Создайте `SimplePdfConverter` из `main.cpp`, `dialog.cpp`, `dialog.h` и `dialog.ui`, затем свяжите его с `Qt${QT_VERSION_MAJOR}::Widgets`. В настольном Linux пример использует `qt_add_executable()` для Qt 6 и `add_executable()` для Qt 5. Для Qt 6 `MANUAL_FINALIZATION` откладывает финализацию до вызова `qt_finalize_executable()` в конце файла. [Создание и завершение настройки цели Qt](https://doc.qt.io/qt-6/qt-add-executable.html)

### Добавление SDK Aspose.PDF

После создания цели установите пути к заголовочным файлам и библиотекам относительно каталога проекта‑примера. В комплекте Linux x86-64 SDK есть две разделяемые библиотеки. Свяжите библиотеку Aspose.PDF и среду выполнения CodePorting, а также добавьте оба каталога заголовков, чтобы такие включения, как `<Aspose.PDF.Cpp/Document.h>` и `<system/exception.h>`, разрешались.

```cmake
set(ASPOSE_PDF_INCLUDE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/include")
set(ASPOSE_PDF_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libAspose.PDF.Cpp_x86_64_libstdcpp_libc2.27.so")
set(ASPOSE_PDF_TRANSLATOR_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libcodeporting.translator.cs2cpp.framework_x86_64_libstdcpp_libc2.23.so")
```

Пример проверяет наличие `Document.h` и обеих библиотек на этапе конфигурации и останавливается с ошибкой, указывающей отсутствующий файл или каталог. Затем он добавляет пути поиска заголовочных файлов, связывает библиотеки и устанавливает `BUILD_RPATH` в каталог `lib/` примера, чтобы исполняемый файл в дереве сборки мог найти включённые библиотеки во время выполнения.

```cmake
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
```

Откройте оболочку в корневом каталоге проекта‑примера и запустите сборку.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

## 2. Настройка диалогового окна конвертера

В `main.cpp` создайте `QApplication`, покажите `Dialog` и запустите цикл обработки событий. В Qt Designer откройте `dialog.ui`, чтобы увидеть окно **Simple PDF Converter**. Поле состояния только для чтения расположено вверху, под ним находится редактируемое поле **Path**. **Browse** размещено под полем пути справа. Три варианта формата расположены слева, под ними находится **Convert**.

| Контроль | Имя объекта Qt Designer | Назначение |
| --- | --- | --- |
| Поле состояния только для чтения | `lineEdit_2` | Показывает, готов ли ввод, сохранённый путь или ошибка. |
| поле **Path** | `lineEdit` | Принимает введённый путь или путь, выбранный через **Browse**. |
| кнопка **Browse** | `pushButton` | Открывает файловый диалог PDF. |
| **to DOCX**, **to XLSX**, **to PDF/A** | `radioButton`, `radioButton_2`, `radioButton_3` | Выбирает формат вывода. DOCX выбран при открытии окна. |
| кнопка **Convert** | `pushButton_2` | Запускает преобразование. Кнопка отключена при запуске. |

Конструктор вызывает `ui->setupUi(this)` для создания виджетов. Qt автоматически соединяет сигнал `clicked` каждой кнопки с соответствующим приватным слотом в `dialog.h`, используя `on_<object_name>_<signal_name>()`. При переименовании кнопки измените и имя соответствующего слота в Qt Designer. [Автоматическое подключение слотов в Qt](https://doc.qt.io/qt-6/qmetaobject.html#connectSlotsByName)

### Обработка нажатия кнопки Browse

`on_pushButton_clicked()` открывает **Select a PDF file** в домашнем каталоге пользователя с фильтром `*.pdf`. Когда пользователь выбирает файл, обработчик копирует его путь в `lineEdit`. Отмена возвращает пустой путь, поэтому существующее значение поля сохраняется.

```cpp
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
```

Независимо от того, вводит ли пользователь путь вручную или выбирает его через **Browse**, изменение поля вызывает `validateInputFile()` через его сигнал `textChanged`. Валидация обрезает путь, проверяет, что он указывает на существующий файл, и сравнивает суффикс с `pdf` без учёта регистра. Диалог обновляет статус и включает **Convert** только после успешного прохождения этих проверок.

## 3. Преобразование и сохранение выбранного PDF-файла

### Проверка входного файла и выбор пути для сохранения

1. В `Dialog::on_pushButton_2_clicked()` снова прочитайте путь и удалите пробелы по краям. Убедитесь, что путь не пуст, файл существует и его расширение — `.pdf`. Например, пользователь мог переместить файл после того, как кнопка **Convert** стала активной. При ошибке выведите причину в `lineEdit_2` и завершите работу обработчика.
2. Определите, какой переключатель выбран, и выберите расширение `docx`, `xlsx` или `pdf`. Если ни один вариант не выбран, покажите ошибку и вернитесь.
3. Используйте `QFileInfo::completeBaseName()` и исходный каталог для построения `<base>_convert.<extension>`. Например, выбор **to PDF/A** для `report.v2.pdf` создаёт `report.v2_convert.pdf` рядом с исходным файлом.

```cpp
const QString outputPath = sourceInfo.dir().filePath(
    QStringLiteral("%1_convert.%2").arg(sourceInfo.completeBaseName(), outputExtension));
```

### Выполнение выбранного преобразования

Как только обработчик Qt получит путь к входному файлу, путь к выходному файлу и формат, загрузите исходный файл в объект Aspose.PDF `Document` внутри блока `try`. Вспомогательная функция `toSystemString()` преобразует пути Qt в строки Aspose, используя кодировку UTF-8. Для форматов DOCX или XLSX передайте соответствующие параметры сохранения в `Document::Save()`. Для PDF/A-2b вызовите `Document::Convert()` перед сохранением.

```cpp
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
```

При преобразовании в PDF/A `ConvertErrorAction::Delete` позволяет SDK удалять содержимое, которое нельзя преобразовать. Журнал преобразования записывается в `<output>.log.xml`. Если `Convert()` возвращает `false`, обработчик отображает путь к журналу и завершает работу без сохранения PDF.

Если при загрузке, преобразовании или сохранении возникает исключение Aspose.PDF или стандартное исключение C++, обработчик отображает сообщение об исключении в поле состояния и возвращается. После успешного сохранения он выводит `Success:`, за которым следует путь к сохранённому файлу.

## 4. Запуск и проверка результатов

```bash
./build/SimplePdfConverter
```

1. Нажмите **Browse** и выберите PDF в каталоге с правами на запись, например `report.pdf`.
2. Выберите **to DOCX**, затем нажмите **Convert**. Проверьте поле состояния и откройте `report_convert.docx`.
3. Повторите с **to XLSX** и **to PDF/A**. Проверьте наличие `report_convert.xlsx`, `report_convert.pdf` и журнала конверсии PDF/A `report_convert.pdf.log.xml`.

[Вернуться к разделу «Работа с PDF в Qt»](/pdf/ru/cpp/work-with-pdf-documents-in-qt/)
