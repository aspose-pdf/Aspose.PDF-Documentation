---
title: "Обработка PDF-файла, созданного в Qt, на C++"
linktitle: "Обработка PDF-файлов из Qt"
type: docs
weight: 20
url: /ru/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/
description: Постобработайте PDF, созданный QPdfWriter из Qt, с помощью Aspose.PDF for C++ для сохранения отдельных копий PDF/A-3a и зашифрованных AES‑256.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Создание архивной и зашифрованной копий PDF в Qt"
Abstract: "Запишите временный PDF с помощью QPdfWriter и создайте из него два файла — архивную копию PDF/A-3a и копию с шифрованием AES-256. Проверьте соответствие архивному формату и права доступа к зашифрованному файлу."
---

Пример `pdf-cpp-qt-integration` показывает, как добавить постобработку к рабочему процессу генерации PDF, который уже использует Qt. Qt рисует страницу с помощью `QPainter` и записывает временный PDF с помощью `QPdfWriter`. После того как Qt завершит запись, Aspose.PDF for C++ открывает PDF по его пути к файлу и сохраняет две копии: одну, конвертированную в PDF/A-3a для архивирования, и одну, зашифрованную с помощью AES-256.

## 1. Сборка примера интеграции

Используйте Qt 6.9 или более позднюю версию с Core, Gui и плагином платформы offscreen, а также учитывайте [общие требования к сборке](/pdf/ru/cpp/work-with-pdf-documents-in-qt/#before-you-begin). Исходный код вызывает `QPdfWriter::setAuthor()`, который был добавлен в Qt 6.9. [Справка Qt по классу QPdfWriter](https://doc.qt.io/qt-6/qpdfwriter.html)

### Настройка цели Qt

В `CMakeLists.txt` укажите требования к сборке — CMake 3.16 и C++17. Первый вызов `find_package()` ищет Qt 6 или Qt 5 и задает `QT_VERSION_MAJOR`. Второй загружает Core и Gui для этой версии. Выберите комплект Qt 6.9 или новее, чтобы собрать пример как указано. Core предоставляет классы временных файлов, пути и журналирования. Gui предоставляет `QGuiApplication`, `QPdfWriter` и `QPainter`.

```cmake
find_package(QT NAMES Qt6 Qt5 REQUIRED COMPONENTS Core Gui)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Core Gui)
```

### Добавление SDK Aspose.PDF

Пример указывает `AsposePdfSdkDir` на корень проекта и определяет пути к двум разделяемым библиотекам для Linux x86-64 в каталоге `lib/`. CMake останавливается на этапе конфигурации, если какая‑либо библиотека отсутствует. Интерфейсная цель `AsposePdfSdk` передаёт каталоги заголовков SDK и CodePorting, а также библиотеки в `SimplePdfIntegration`, когда исполняемый файл связывается с ней. Так все настройки SDK задаются в одной цели CMake. [Интерфейсные библиотеки CMake](https://cmake.org/cmake/help/latest/command/add_library.html#interface-libraries)

```cmake
add_library(AsposePdfSdk INTERFACE)
target_include_directories(AsposePdfSdk INTERFACE
    "$<BUILD_INTERFACE:${AsposePdfSdkDir}/include>"
    "$<BUILD_INTERFACE:${AsposePdfSdkDir}/include/asposecpplib>"
)
target_link_libraries(AsposePdfSdk INTERFACE
    "${AsposePdfLibrary}"
    "${CodePortingLibrary}"
)

add_executable(SimplePdfIntegration
    main.cpp
)
target_link_libraries(SimplePdfIntegration PRIVATE
    Qt${QT_VERSION_MAJOR}::Core
    Qt${QT_VERSION_MAJOR}::Gui
    AsposePdfSdk
)
```

Свойство `BUILD_RPATH` исполняемого файла указывает на каталог `lib/` проекта. Если вы установите пример, правила установки разместят исполняемый файл и совместно используемые библиотеки в стандартных каталогах бинарных файлов и библиотек платформы. `INSTALL_RPATH` определяет расположение установленных библиотек относительно исполняемого файла.

В корневом каталоге проекта выполните конфигурацию и сборку исполняемого файла.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

## 2. Создание временного PDF-файла в Qt

В `main.cpp` установите `QT_QPA_PLATFORM` в значение `offscreen` перед созданием `QGuiApplication`. Консольное приложение инициализирует классы отрисовки Qt без отображения, запускает шаги обработки в `main()` и завершает работу.

Откройте `QTemporaryFile` в системном временном каталоге. Qt заменяет `XXXXXX` в шаблоне уникальным значением. Если открыть не удалось, запишите ошибку в журнал и завершите работу со статусом `1`. Сохраните сгенерированное имя файла и закройте дескриптор файла, чтобы `QPdfWriter` мог открыть тот же путь. Объект `QTemporaryFile` остаётся в области видимости, чтобы удалить файл, когда `main()` вернётся. [Справка Qt по классу QTemporaryFile](https://doc.qt.io/qt-6/qtemporaryfile.html)

```cpp
qputenv("QT_QPA_PLATFORM", "offscreen");
QGuiApplication app(argc, argv);

QTemporaryFile temporaryPdf(QDir::temp().filePath("simple-pdf-integration-XXXXXX.pdf"));
temporaryPdf.setAutoRemove(true);
if (!temporaryPdf.open())
{
    qCritical() << "Failed to create temporary PDF file.";
    return 1;
}

const QString temporaryPdfPath = temporaryPdf.fileName();
temporaryPdf.close();
```

Передайте временный путь в `QPdfWriter`. Установите размер страницы A4, разрешение 300 DPI, а также заголовок и автора документа. Проверьте, что объект painter активен, прежде чем рисовать пример текста шрифтом Arial размером 16 пунктов. Вызовите `painter.end()`, чтобы завершить запись, прежде чем Aspose.PDF откроет файл.

```cpp
QPdfWriter writer(temporaryPdfPath);
writer.setPageSize(QPageSize(QPageSize::A4));
writer.setResolution(300);
writer.setAuthor("Aspose User");
writer.setTitle("Demo PDF");

QPainter painter(&writer);
if (!painter.isActive())
{
    qCritical() << "Failed to initialize PDF writer.";
    return 1;
}

painter.setFont(QFont("Arial", 16));
painter.drawText(200, 200, "Generated from a Qt 6 Console App!");
painter.end();
```

## 3. Преобразование PDF-файла из Qt в PDF/A-3a

Сформируйте оба пути вывода из текущего рабочего каталога. Используйте `toSystemString()` для преобразования путей Qt в тип SDK `System::String`. Вызовите `convertToPdfA3a()` с временным путём PDF и путём для `converted_pdfa_3a.pdf`.

Вспомогательная функция открывает источник как Aspose.PDF `Document` и передаёт `PDF_A_3A` в `PdfFormatConversionOptions`. Если `Convert()` сообщает об ошибке, функция фиксирует её и возвращает `false`, а `main()` завершается со статусом `1`. После успешного преобразования функция сохраняет архивную копию и возвращает `true`.

```cpp
bool convertToPdfA3a(const System::String &sourcePath,
                     const System::String &outputPath)
{
    auto pdfaDocument = System::MakeObject<Aspose::Pdf::Document>(sourcePath);
    auto pdfaOptions = System::MakeObject<Aspose::Pdf::PdfFormatConversionOptions>(
        Aspose::Pdf::PdfFormat::PDF_A_3A);

    if (!pdfaDocument->Convert(pdfaOptions))
    {
        qCritical() << "PDF/A 3a conversion failed.";
        return false;
    }

    pdfaDocument->Save(outputPath);
    return true;
}
```

## 4. Сохранение отдельной зашифрованной копии

После того как архивная копия сохранена, `main()` вызывает `createEncryptedPdf()` с путём к исходному временному PDF-файлу и путём для `encrypted.pdf`. Вспомогательная функция открывает источник как новый `Document`, применяет настройки шифрования и сохраняет результат. Это сохраняет архивную копию доступной для проверки PDF/A.

```cpp
void createEncryptedPdf(const System::String &sourcePath,
                        const System::String &outputPath,
                        const System::String &ownerPassword)
{
    auto encryptedDocument = System::MakeObject<Aspose::Pdf::Document>(sourcePath);
    auto forbidAll = Aspose::Pdf::Facades::DocumentPrivilege::get_ForbidAll();
    encryptedDocument->Encrypt(
        System::String(""),
        ownerPassword,
        forbidAll,
        Aspose::Pdf::CryptoAlgorithm::AESx256,
        false);
    encryptedDocument->Save(outputPath);
}
```

Вызов `Encrypt()` использует `AESx256` и предустановку прав `ForbidAll`. Пустой пароль пользователя позволяет файлу открываться без запроса, а `Demo!123` — это пароль владельца примера. Финальный `false` является значением опции `usePdf20`. Последующий `Save()` записывает зашифрованный файл.

Если любой из шагов обработки бросает стандартное исключение C++, `main()` регистрирует его сообщение и возвращает статус `1`. Когда оба сохранения успешны, приложение выводит их пути и возвращает статус `0`.

## 5. Запуск и проверка результатов

Из корня образцового проекта запустите исполняемый файл в записываемом рабочем каталоге.

```bash
cd build
./SimplePdfIntegration
```

1. Убедитесь, что в консоли указаны пути к обоим выходным файлам. Если преобразование PDF/A завершится неудачей, программа завершится до создания зашифрованной копии.
2. Откройте `converted_pdfa_3a.pdf` и убедитесь, что он содержит текст, отрисованный Qt. Чтобы проверить соответствие файла стандарту PDF/A-3a с помощью veraPDF, запустите `verapdf --flavour 3a converted_pdfa_3a.pdf`.
3. Откройте `encrypted.pdf` и изучите его свойства безопасности в читателе PDF, который отображает шифрование и права доступа.

В Linux команда `pdfinfo encrypted.pdf` из пакета Poppler выводит `algorithm:AES-256` и показывает, что печать, копирование, редактирование и аннотации запрещены. Временный исходный PDF-файл удаляется при закрытии программы.

[Вернуться к разделу «Работа с PDF в Qt»](/pdf/ru/cpp/work-with-pdf-documents-in-qt/)
