---
title: "Обработка PDF-файлов с помощью LowCode на C++"
linktitle: "Обработка PDF с помощью LowCode"
type: docs
weight: 220
url: /ru/cpp/lowcode-pdf-processing/
description: "Преобразование, объединение, линеаризация, шифрование и подписание PDF-файлов, извлечение текста, сглаживание полей форм и добавление таблиц с помощью API LowCode на C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Используйте низкоуровневый API C++ для PDF конвертации и обработки."
Abstract: "Узнайте, как настроить входные и выходные файлы, а также запустить PDF операции с Aspose.PDF for C++ низкоуровневыми обработчиками. Примеры охватывают конвертацию DOCX, извлечение текста, приведение форм (form flattening), линеаризацию, шифрование, цифровую подпись, генерацию таблиц и объединение."
---

Пространство имен [Aspose::Pdf::LowCode](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/) предоставляет обработчики для выполнения типовых PDF задач. Создайте обработчик и его параметры, зарегистрируйте пути к входным и выходным файлам с помощью [FileDataSource](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/filedatasource/) и вызовите `Process()`. Извлечение текста возвращает его содержимое через [ResultContainer](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/resultcontainer/).

Добавьте соответствующий исходный код в проект, настроенный с помощью Aspose.PDF for C++, примените свою лицензию и вызовите функцию-пример с путями к вашим файлам. Используйте различные входные и выходные пути, а также создайте выходную директорию перед запуском примера, который записывает файл.

## Преобразование PDF в DOCX

Конвертировать PDF в документ Word, используя формат вывода DOCX.

1. Создайте [DocConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/docconverter/) и [PdfToDocOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/pdftodocoptions/).
2. Установите формат сохранения в `SaveFormat::DocX`.
3. Добавьте путь ввода PDF и путь вывода `.docx`, затем вызовите `Process()`.

```cpp
#include <Aspose.PDF.Cpp/LowCode/DocConverter/DocConverter.h>
#include <Aspose.PDF.Cpp/LowCode/DocConverter/PdfToDocOptions.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void ConvertPdfToDocx(String inputFile, String outputFile)
    {
        auto processor = MakeObject<DocConverter>();
        auto options = MakeObject<PdfToDocOptions>();
        options->set_SaveFormat(SaveFormat::DocX);
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

## Извлечение текста из PDF

Прочитать текст из PDF и вывести каждый результат в консоль.

1. Создайте [TextExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/textextractor/) и [TextExtractorOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/textextractoroptions/).
2. Добавьте путь ввода PDF и вызовите `Process()`.
3. Выполните итерацию по коллекции результатов и выведите каждый результат с помощью `ToString()`.

```cpp
#include <Aspose.PDF.Cpp/LowCode/TextExtractor/TextExtractor.h>
#include <Aspose.PDF.Cpp/LowCode/TextExtractor/TextExtractorOptions.h>
#include <Aspose.PDF.Cpp/LowCode/ResultContainer.h>
#include <Aspose.PDF.Cpp/LowCode/IOperationResult.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>
#include <system/console.h>
#include <system/collections/list.h>
namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void ExtractPdfText(String inputFile)
    {
        auto processor = MakeObject<TextExtractor>();
        auto options = MakeObject<TextExtractorOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));

        // Text extraction returns text through the result collection.
        auto results = processor->Process(options);
        for (const auto& result : results->get_ResultCollection())
        {
            Console::WriteLine(result->ToString());
        }
    }
}
```

## Преобразование всех полей формы PDF в статическое содержимое

Сгладить каждое поле в заполненной форме PDF, чтобы её визуальный вид стал частью содержимого страницы.

1. Создайте [FormFlattener](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/formflattener/) и [FormFlattenAllFieldsOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/formflattenallfieldsoptions/).
2. Добавьте заполненную форму PDF и путь к выходному файлу PDF.
3. Вызовите `Process()` для сохранения сглаженной формы.

```cpp
#include <Aspose.PDF.Cpp/LowCode/FormFlattener/FormFlattener.h>
#include <Aspose.PDF.Cpp/LowCode/FormFlattener/FormFlattenAllFieldsOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void FlattenFormFields(String inputFile, String outputFile)
    {
        auto processor = MakeObject<FormFlattener>();
        // Use a PDF containing filled form fields as input.
        auto options = MakeObject<FormFlattenAllFieldsOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

## Линеаризация PDF

Подготовить PDF для поэтапной загрузки, сохранив его линеаризованную копию.

1. Создайте [Optimizer](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/optimizer/) и [OptimizeOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/optimizeoptions/).
2. Добавьте пути к входному и выходному PDF-файлам.
3. Вызовите `Process()` для записи линеаризованного PDF.

```cpp
#include <Aspose.PDF.Cpp/LowCode/Optimizer/Optimizer.h>
#include <Aspose.PDF.Cpp/LowCode/Optimizer/OptimizeOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void OptimizePdf(String inputFile, String outputFile)
    {
        auto processor = MakeObject<Optimizer>();
        // OptimizeOptions requests document linearization.
        auto options = MakeObject<OptimizeOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

## Шифрование PDF с использованием AES-256

Защитить PDF паролями владельца и пользователя и ограничить права пользователей с помощью предустановки ForbidAll.

1. Создайте [Security](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/security/) процессор.
2. Создайте [EncryptionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/encryptionoptions/) с паролями владельца и пользователя, предустановкой привилегий ForbidAll и алгоритмом AES-256.
3. Добавьте пути ввода и вывода PDF, затем вызовите `Process()`.
4. Прочитайте первый результат операции и выведите путь вывода, возвращенный `ToFile()`.

```cpp
#include <Aspose.PDF.Cpp/LowCode/Security/Security.h>
#include <Aspose.PDF.Cpp/LowCode/Security/EncryptionOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <Aspose.PDF.Cpp/LowCode/ResultContainer.h>
#include <Aspose.PDF.Cpp/LowCode/IOperationResult.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileResult.h>
#include <system/string.h>
#include <system/console.h>
#include <system/collections/list.h>
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void EncryptPdf(String inputFile, String outputFile, String ownerPassword, String userPassword)
    {
        auto processor = MakeObject<Aspose::Pdf::LowCode::Security>();
        auto options = MakeObject<EncryptionOptions>(ownerPassword, userPassword,
            Aspose::Pdf::Facades::DocumentPrivilege::get_ForbidAll(),
            Aspose::Pdf::CryptoAlgorithm::AESx256);
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        auto result = processor->Process(options)->get_ResultCollection()->idx_get(0);
        Console::WriteLine(u"Encrypted PDF saved to: " + result->ToFile());
    }
}
```

## Добавление видимой цифровой подписи к PDF

Подписать первую страницу PDF и разместить видимую подпись в указанном прямоугольнике. Использовать PDF, содержащий хотя бы одну страницу, и сертификат формата PFX или P12 с закрытым ключом.

1. Создайте процессор [Signature](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/signature/) и инициализируйте [SignOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/signoptions/) путем к сертификату и паролем.
2. Установите номер страницы на 1, включите видимость подписи и укажите прямоугольник и причину подписания.
3. Добавьте пути входных и выходных PDF, затем вызовите `Process()` для сохранения подписанного PDF.

```cpp
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <Aspose.PDF.Cpp/LowCode/Signature/Signature.h>
#include <Aspose.PDF.Cpp/LowCode/Signature/SignOptions.h>
#include <Aspose.PDF.Cpp/LowCode/IDataSource.h>
#include <system/string.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void SignPdf(String inputFile, String outputFile, String certificateFile, String certificatePassword)
    {
        auto processor = MakeObject<Signature>();
        // Supply a PFX/P12 certificate containing the private key.
        auto options = MakeObject<SignOptions>(certificateFile, certificatePassword);
        options->set_PageNumber(1);
        options->set_Visible(true);
        options->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(50, 50, 250, 120));
        options->set_Reason(u"Document approval");
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

## Добавление таблицы в PDF

Добавить двухколоночную таблицу с одной заголовочной строкой и одной строкой данных в существующий PDF.

1. Создайте [TableGenerator](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tablegenerator/) и [TableOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tableoptions/). Добавить пути ввода и вывода PDF.
2. Вызовите метод AddTable у объекта options, затем используйте [TableBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tablebuilder/) и [TableRowBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tablerowbuilder/) для создания двух строк по две ячейки в каждой.
3. Примените [TableCellBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tablecellbuilder/), чтобы добавить текстовый фрагмент в каждую ячейку, затем вызовите метод Process для сохранения PDF.

```cpp
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/TableGenerator.h>
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/TableOptions.h>
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/Builder/TableRowBuilder.h>
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/Builder/TableCellBuilder.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>
#include <Aspose.PDF.Cpp/Generator/BaseParagraph.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <system/array.h>
namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void AddTableToPdf(String inputFile, String outputFile)
    {
        auto processor = MakeObject<TableGenerator>();
        auto options = MakeObject<TableOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));

        auto table = options->AddTable();
        auto header = table->AddRow();
        header->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Document") }));
        header->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Status") }));

        auto row = table->AddRow();
        row->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Annual report") }));
        row->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Approved") }));
        processor->Process(options);
    }
}
```

## Объединение двух PDF-документов

Объединить два PDF-файла в один. Страницы из первого входного файла будут размещены до страниц из второго.

1. Создайте [Merger](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/merger/) и [MergeOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/mergeoptions/).
2. Добавьте пути PDF ввода в том порядке, в котором должны отображаться их страницы.
3. Добавьте путь PDF вывода и вызовите `Process()` для записи объединённого файла.

```cpp
#include <Aspose.PDF.Cpp/LowCode/Merger/Merger.h>
#include <Aspose.PDF.Cpp/LowCode/Merger/MergeOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void MergePdfDocuments(String firstInputFile, String secondInputFile, String outputFile)
    {
        auto processor = MakeObject<Merger>();
        auto options = MakeObject<MergeOptions>();
        // Input order determines the page order in the merged document.
        options->AddInput(MakeObject<FileDataSource>(firstInputFile));
        options->AddInput(MakeObject<FileDataSource>(secondInputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

Подробнее об [Aspose.PDF для справочника C++ API](https://reference.aspose.com/pdf/cpp/) с полным API.
