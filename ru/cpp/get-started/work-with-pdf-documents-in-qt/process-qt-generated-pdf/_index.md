---
title: Обработка созданного в Qt PDF на C++
linktitle: Обработка PDF, созданных в Qt
type: docs
weight: 20
url: /ru/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/
description: Постобработайте PDF, созданный QPdfWriter из Qt, с помощью Aspose.PDF for C++ для сохранения отдельных копий PDF/A-3a и зашифрованных AES‑256.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
---

Пример `pdf-cpp-qt-integration` показывает, как добавить постобработку к рабочему процессу генерации PDF, который уже использует Qt. Qt рисует страницу с помощью `QPainter` и записывает временный PDF с помощью `QPdfWriter`. После того как Qt завершит запись, Aspose.PDF for C++ открывает PDF по его пути к файлу и сохраняет две копии: одну, конвертированную в PDF/A-3a для архивирования, и одну, зашифрованную с помощью AES-256.

## 1. Сборка примера

Используйте Qt 6.9 или новее с Core, Gui и плагином платформы offscreen, плюс [Общие требования к сборке](/pdf/ru/cpp/work-with-pdf-documents-in-qt/#before-you-begin). Исходный код вызывает `QPdfWriter::setAuthor()`, который Qt внедрил в версии 6.9. [Qt QPdfWriter reference](https://doc.qt.io/qt-6/qpdfwriter.html)

### Настройка цели Qt

В `CMakeLists.txt` требуется CMake 3.16 и C++17. Первый вызов `find_package()` ищет Qt 6 или Qt 5 и задает `QT_VERSION_MAJOR`. Второй загружает Core и Gui для этой версии. Выберите набор Qt 6.9 или новее, чтобы собрать пример в указанном виде. Core предоставляет классы временного файла, пути и логирования. Gui предоставляет `QGuiApplication`, `QPdfWriter` и `QPainter`.

~~~cmake
find_package(QT NAMES Qt6 Qt5 REQUIRED COMPONENTS Core Gui)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Core Gui)
~~~

### Подключение Aspose.PDF SDK

Образец указывает `AsposePdfSdkDir` на корень проекта и определяет пути к двум включённым в пакет совместным библиотекам Linux x86-64, расположенным под `lib/`. CMake прекращает работу на этапе конфигурации, если какая‑либо из библиотек отсутствует. `AsposePdfSdk` интерфейсный объект передаёт каталоги заголовков SDK и CodePorting, а также библиотеки в `SimplePdfIntegration`, когда исполняемый файл связывается с ним. Это позволяет одной цели содержать все настройки SDK. [CMake interface libraries](https://cmake.org/cmake/help/latest/command/add_library.html#interface-libraries)

~~~cmake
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
~~~

Путь к исполняемому файлу `BUILD_RPATH` указывает на каталог `lib/` проекта. Если вы устанавливаете пример, правила установки помещают исполняемый файл и общие библиотеки в стандартные каталоги бинарных файлов и библиотек платформы. `INSTALL_RPATH` определяет расположение установленных библиотек относительно исполняемого файла.

Из корня примерного проекта настройте и соберите исполняемый файл.

~~~bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
~~~

## 2. Создание временного PDF в Qt

В `main.cpp` установите `QT_QPA_PLATFORM` в значение `offscreen` перед созданием `QGuiApplication`. Консольное приложение инициализирует классы рисования Qt без дисплея, выполняет шаги обработки в `main()` и завершается.

Откройте `QTemporaryFile` в системном временном каталоге. Qt заменяет `XXXXXX` в шаблоне на уникальное значение. Если открытие не удалось, запишите ошибку в журнал и завершите работу со статусом `1`. Сохраните сгенерированное имя файла и закройте дескриптор файла, чтобы `QPdfWriter` мог открыть тот же путь. Объект `QTemporaryFile` остаётся в области видимости, чтобы удалить файл, когда `main()` возвращается. [Qt QTemporaryFile reference](https://doc.qt.io/qt-6/qtemporaryfile.html)

~~~cpp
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
~~~

Передайте временный путь в `QPdfWriter`. Установите размер страницы A4, разрешение 300 DPI, а также заголовок и автора документа. Проверьте, что рисователь активен, прежде чем рисовать примерный текст шрифтом Arial размером 16 пунктов. Вызовите `painter.end()`, чтобы завершить запись перед тем, как Aspose.PDF откроет файл.

~~~cpp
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
~~~

## 3. Преобразование созданного в Qt PDF в PDF/A-3a

Временный PDF является входными данными для обоих шагов постобработки. Постройте оба пути вывода из текущего рабочего каталога. Используйте `toSystemString()` для преобразования Qt‑путей в тип `System::String` SDK, затем вызовите `convertToPdfA3a()` с путем к временному PDF и путем для `converted_pdfa_3a.pdf`.

Помощник открывает источник как Aspose.PDF `Document` и передаёт `PDF_A_3A` в `PdfFormatConversionOptions`. Если `Convert()` сообщает о сбое, помощник фиксирует ошибку и возвращает `false`, а `main()` завершается со статусом `1`. После успешного преобразования помощник сохраняет архивную копию и возвращает `true`.

~~~cpp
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
~~~

## 4. Сохранение отдельной зашифрованной копии

После сохранения архивной копии `main()` вызывает `createEncryptedPdf()` с оригинальным временным путем к PDF и путем к `encrypted.pdf`. Помощник открывает источник как новый `Document`, применяет параметры шифрования и сохраняет результат. Это сохраняет архивную копию доступной для проверки PDF/A.

~~~cpp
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
~~~

Вызов `Encrypt()` использует `AESx256` и предустановку разрешений `ForbidAll`. Пустой пользовательский пароль позволяет открыть файл без запроса, а `Demo!123` является паролем владельца примера. Последний `false` — это значение параметра `usePdf20`. Последующий `Save()` записывает зашифрованный файл.

Если любой из этапов обработки генерирует стандартное исключение C++, `main()` записывает его сообщение и возвращает статус `1`. Когда оба сохранения удаются, приложение выводит их пути и возвращает статус `0`.

## 5. Запуск и проверка результатов

Из корневой папки примера проекта запустите исполняемый файл в записываемом рабочем каталоге.

~~~bash
cd build
./SimplePdfIntegration
~~~

1. Проверьте консоль на наличие сообщения с путями к обоим выходным файлам. Если конверсия PDF/A не выполнится, программа завершится до создания зашифрованной копии.
2. Откройте `converted_pdfa_3a.pdf` и убедитесь, что он содержит текст, отрисованный Qt. Чтобы проверить соответствие PDF/A-3a стандарту veraPDF, запустите `verapdf --flavour 3a converted_pdfa_3a.pdf`.
3. Откройте `encrypted.pdf` и проверьте его свойства безопасности в PDF‑просмотрщике, который отображает шифрование и разрешения.

В Linux Poppler’s `pdfinfo encrypted.pdf` сообщает `algorithm:AES-256` и показывает печать, копирование, редактирование и аннотации как запрещённые. Временный исходный PDF удаляется при выходе программы.

[Вернуться к работе с PDF-документами в Qt](/pdf/ru/cpp/work-with-pdf-documents-in-qt/)
