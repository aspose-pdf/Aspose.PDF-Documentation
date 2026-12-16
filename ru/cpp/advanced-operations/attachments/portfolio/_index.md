---
title: "Создание портфолио PDF и управление ими на C++"
linktitle: "Создание портфолио PDF и управление ими"
type: docs
weight: 20
url: /ru/cpp/portfolio/
description: "Узнайте, как на C++ создать портфолио PDF из файлов Excel, Word и PNG или удалить все файлы из существующего портфолио."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Объединение файлов в портфолио PDF на C++"
Abstract: "Создайте коллекцию и добавьте спецификацию файла с описанием для каждого исходного файла. Узнайте, как удалить все файлы из существующего портфолио и сохранить результат."
---

Портфолио PDF объединяет связанные файлы в одном PDF, сохраняя их исходные форматы. Используйте [Aspose.PDF for C++](https://reference.aspose.com/pdf/cpp/) для создания портфолио или удаления его содержимого.

## Создание портфолио PDF

Поместите `sample_excel.xlsx`, `sample_word.docx` и `sample_image.png` в `inputDir` перед запуском этого примера.

1. Создайте пустой документ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте коллекцию [Collection](https://reference.aspose.com/pdf/cpp/aspose.pdf/collection/) и назначьте её документу с помощью [set_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/set_collection/).
1. Для каждого файла сформируйте путь в каталоге `inputDir` с помощью [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/). Передайте этот путь конструктору [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/).
1. Установите соответствующее описание с помощью [set_Description()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/set_description/).
1. Получите портфолио с помощью [get_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_collection/) и вызовите [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/), чтобы добавить спецификацию файла.
1. После добавления всех трёх файлов сохраните портфолио в `outputFile` с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Collection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void CreatePortfolio(String inputDir, String outputFile)
{
    auto document = MakeObject<Document>();
    document->set_Collection(MakeObject<Collection>());
    const char16_t* names[] = {u"sample_excel.xlsx", u"sample_word.docx", u"sample_image.png"};
    const char16_t* descriptions[] = {u"Excel File", u"Word File", u"Image File"};
    for (int index = 0; index < 3; ++index) {
        auto file = MakeObject<FileSpecification>(System::IO::Path::Combine(inputDir, names[index]));
        file->set_Description(descriptions[index]);
        document->get_Collection()->Add(file);
    }
    document->Save(outputFile);
}
```

## Удаление всех файлов из портфолио PDF

В параметре `inputFile` укажите путь к портфолио PDF из предыдущего примера или к другому существующему портфолио.

1. Откройте портфолио с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Вызовите [get_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_collection/), чтобы получить коллекцию [Collection](https://reference.aspose.com/pdf/cpp/aspose.pdf/collection/) портфолио.
1. Вызовите [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/delete/) без аргументов, чтобы удалить все файлы из портфолио.
1. Сохраните обновлённый PDF в `outputFile` с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Collection.h>

void RemovePortfolioFiles(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_Collection()->Delete();
    document->Save(outputFile);
}
```

## Другие статьи о вложениях

- [Работа с вложениями PDF](/pdf/ru/cpp/attachments/)
- [Добавление вложения в PDF](/pdf/ru/cpp/add-attachment-to-pdf-document/)
- [Извлечение вложений из PDF](/pdf/ru/cpp/extract-attachment/)
- [Удаление вложений из PDF](/pdf/ru/cpp/removing-attachment-from-an-existing-pdf/)
