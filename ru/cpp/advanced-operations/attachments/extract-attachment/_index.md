---
title: "Извлечение вложений из PDF на C++"
linktitle: "Извлечение вложений из PDF"
type: docs
weight: 50
url: /ru/cpp/extract-attachment/
description: "Узнайте, как извлечь файл по имени, просмотреть метаданные и сохранить файл из аннотации вложения PDF на C++."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Сохранение вложений PDF и чтение метаданных файлов на C++"
Abstract: "Найдите файл в коллекции встроенных файлов или сохраните все вложения в каталог. В отдельном примере показано, как извлечь первое вложение на странице 1."
---

Используйте [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) для получения вложений документа. Если файл прикреплён к странице, просмотрите её аннотации.

В параметре `inputFile` укажите путь к исходному PDF. Для `outputFile` укажите путь к файлу, доступному для записи, а для `outputDir` — существующий каталог. Если имена файлов совпадают, следующий файл может перезаписать предыдущий.

## Извлечение вложения по имени

Этот пример сохраняет первое вложение с именем `rfc822.txt` в `outputFile`.

1. Откройте `inputFile` с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Переберите спецификации файлов, которые возвращает [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/).
1. Для каждой записи сравните имя, которое возвращает [FileSpecification::get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/), со строкой `rfc822.txt`.
1. При первом совпадении создайте `outputFile` с помощью [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/). Вызовите [CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/), чтобы скопировать в этот файл содержимое потока, который возвращает [get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/).
1. Вызовите [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) для выходного потока и завершите выполнение функции. Если файл с указанным именем не найден, вызовите исключение `std::runtime_error`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <stdexcept>

using namespace System;
using namespace Aspose::Pdf;

void ExtractSingle(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& file : document->get_EmbeddedFiles()) {
        if (file->get_Name() == u"rfc822.txt") {
            auto output = System::IO::File::Create(outputFile);
            file->get_Contents()->CopyTo(output);
            output->Close();
            return;
        }
    }
    throw std::runtime_error("Attachment 'rfc822.txt' not found in PDF");
}
```

## Извлечение всех вложений и вывод метаданных

Следующий пример сохраняет каждый встроенный файл в `outputDir` и выводит его метаданные в консоль.

1. Откройте `inputFile` с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Вызовите [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) и обработайте каждый объект [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) в коллекции.
1. Получите имя файла с помощью [get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/). Если имя пустое, вызовите [get_UnicodeName()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_unicodename/). Если оба метода возвращают пустую строку или только пробелы, создайте имя, например `attachment_1.bin`.
1. Выведите выбранное имя вместе с описанием из [get_Description()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_description/) и MIME-типом из [get_MIMEType()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_mimetype/).
1. Если [get_Params()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_params/) возвращает объект [FileParams](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/), выведите дату создания, дату изменения и размер с помощью [get_CreationDate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_creationdate/), [get_ModDate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_moddate/) и [get_Size()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_size/).
1. Получите имя файла без пути к каталогу с помощью [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/). Если имя пустое или равно `.` либо `..`, создайте новое имя. С помощью [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) сформируйте путь к файлу в каталоге `outputDir`.
1. Создайте выходной файл с помощью [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/). Вызовите [CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/), чтобы скопировать в файл содержимое потока, который возвращает [get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/). Затем вызовите [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) для выходного потока.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/FileParams.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;

void ExtractAll(String inputFile, String outputDir)
{
    auto document = MakeObject<Document>(inputFile);
    int index = 1;
    for (auto& file : document->get_EmbeddedFiles()) {
        auto name = file->get_Name();
        if (String::IsNullOrWhiteSpace(name)) name = file->get_UnicodeName();
        if (String::IsNullOrWhiteSpace(name)) name = String::Format(u"attachment_{0}.bin", index);
        std::cout
            << "Name: " << name << std::endl
            << "Description: " << file->get_Description() << std::endl
            << "Mime Type: " << file->get_MIMEType() << std::endl;
        if (auto params = file->get_Params()) {
            std::cout << "Creation Date: " << params->get_CreationDate()
                << "\nModification Date: " << params->get_ModDate()
                << "\nSize: " << params->get_Size() << std::endl;
        }
        // Keep embedded paths within the selected output directory.
        name = System::IO::Path::GetFileName(name);
        if (name == u"." || name == u".." || String::IsNullOrWhiteSpace(name))
            name = String::Format(u"attachment_{0}.bin", index);
        auto output = System::IO::File::Create(System::IO::Path::Combine(outputDir, name));
        file->get_Contents()->CopyTo(output);
        output->Close();
        ++index;
    }
}
```

## Извлечение файла из аннотации вложения

Аннотация [FileAttachmentAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/) связывает файл с определённым местом на странице PDF. Чтобы извлечь файл, просмотрите аннотации этой страницы.

Пример обрабатывает только первую страницу. Если на странице есть аннотации разных типов, проверяйте тип каждой аннотации перед вызовом `ExplicitCast`.

1. Откройте `inputFile` с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите коллекцию страниц с помощью [get_Pages()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_pages/) и выберите первую страницу с помощью [PageCollection::idx_get(1)](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/idx_get/).
1. Вызовите [Page::get_Annotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) и переберите элементы коллекции [AnnotationCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/).
1. Используйте `ExplicitCast`, чтобы привести аннотацию к типу [FileAttachmentAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/). Если результат равен null, перейдите к следующей аннотации.
1. Вызовите [get_File()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/get_file/), чтобы получить объект [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/). Передайте результат [get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/) в [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/), чтобы получить имя файла без пути к каталогу.
1. Добавьте префикс `extracted-` к имени и используйте [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) для построения пути в `outputDir`.
1. Создайте выходной файл с помощью [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/). Вызовите [CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/), чтобы скопировать в файл содержимое потока, который возвращает [get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/). Затем вызовите [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) для выходного потока.
1. Завершите выполнение функции после сохранения первого файла. Если цикл закончится без сохранения файла, выведите сообщение.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/FileAttachmentAnnotation.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void ExtractAnnotation(String inputFile, String outputDir)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        auto attachment = ExplicitCast<FileAttachmentAnnotation>(annotation);
        if (!attachment) continue;
        auto file = attachment->get_File();
        auto name = u"extracted-" + System::IO::Path::GetFileName(file->get_Name());
        auto output = System::IO::File::Create(System::IO::Path::Combine(outputDir, name));
        file->get_Contents()->CopyTo(output);
        output->Close();
        return;
    }
    std::cout << "File attachment annotation not found." << std::endl;
}
```

## Другие статьи о вложениях

- [Работа с вложениями PDF](/pdf/ru/cpp/attachments/)
- [Добавление вложения в PDF](/pdf/ru/cpp/add-attachment-to-pdf-document/)
- [Удаление вложений из PDF](/pdf/ru/cpp/removing-attachment-from-an-existing-pdf/)
- [Создание портфелей PDF и управление ими](/pdf/ru/cpp/portfolio/)
