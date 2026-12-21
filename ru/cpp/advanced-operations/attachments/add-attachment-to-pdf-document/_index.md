---
title: "Добавление вложения в PDF на C++"
linktitle: "Добавление вложения в PDF"
type: docs
weight: 10
url: /ru/cpp/add-attachment-to-pdf-document/
description: "Узнайте, как встроить документ Word в PDF с помощью Aspose.PDF for C++ и использовать имя файла в качестве ключа коллекции."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Прикрепление документа Word к PDF на C++"
Abstract: "Создайте спецификацию файла, указав путь и описание. Добавьте её в коллекцию встроенных файлов и сохраните обновлённый PDF."
---

Чтобы прикрепить вспомогательный файл к PDF, добавьте его в коллекцию встроенных файлов документа. Передайте путь к исходному PDF в параметре `inputFile` и путь к новому PDF в параметре `outputFile`.

В этом примере к существующему PDF добавляется файл `sample_word.docx`. Поместите документ Word в тот же каталог, что и исходный PDF.

1. Откройте `inputFile` с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите путь к каталогу исходного PDF с помощью [Path::GetDirectoryName()](https://reference.aspose.com/pdf/cpp/system.io/path/getdirectoryname/). Вызовите [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/), чтобы добавить к пути имя файла `sample_word.docx`.
1. Создайте объект [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) с путём к документу Word и описанием.
1. Получите коллекцию [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) с помощью [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/). Вызовите [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/). Передайте имя файла, которое возвращает [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/), в качестве ключа, а спецификацию файла — в качестве значения.
1. Сохраните обновлённый PDF в `outputFile` с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void Add(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto attachment = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_word.docx");
    auto file = MakeObject<FileSpecification>(attachment, u"Sample text file");
    document->get_EmbeddedFiles()->Add(System::IO::Path::GetFileName(attachment), file);
    document->Save(outputFile);
}
```

## Другие статьи о вложениях

- [Работа с вложениями PDF](/pdf/ru/cpp/attachments/)
- [Извлечение вложений из PDF](/pdf/ru/cpp/extract-attachment/)
- [Удаление вложений из PDF](/pdf/ru/cpp/removing-attachment-from-an-existing-pdf/)
- [Создание портфелей PDF и управление ими](/pdf/ru/cpp/portfolio/)
