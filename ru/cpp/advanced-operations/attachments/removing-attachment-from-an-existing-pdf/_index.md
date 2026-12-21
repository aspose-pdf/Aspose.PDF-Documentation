---
title: "Удаление вложений из PDF на C++"
linktitle: "Удаление вложений из PDF"
type: docs
weight: 30
url: /ru/cpp/removing-attachment-from-an-existing-pdf/
description: "Удалите один встроенный файл по ключу коллекции или все встроенные файлы из PDF с помощью Aspose.PDF for C++."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Удаление одного или всех встроенных файлов из PDF на C++"
Abstract: "Метод DeleteByKey удаляет один элемент из коллекции встроенных файлов по ключу. Чтобы очистить коллекцию, вызовите Delete без аргументов, а затем сохраните PDF."
---

Чтобы сохранить исходный PDF без изменений, укажите путь к нему в параметре `inputFile`, а в параметре `outputFile` задайте другой путь.

## Удаление одного вложения по ключу

Используйте ключ, который вы указали при добавлении файла. Он может отличаться от имени файла, которое возвращает [FileSpecification::get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/).

1. Откройте `inputFile` с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Вызовите [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/), чтобы получить коллекцию встроенных файлов [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/).
1. Передайте `rfc822.txt` в [DeleteByKey()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/deletebykey/), чтобы удалить запись с этим ключом.
1. Сохраните обновлённый PDF в `outputFile` с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>

void RemoveSingle(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_EmbeddedFiles()->DeleteByKey(u"rfc822.txt");
    document->Save(outputFile);
}
```

## Удаление всех встроенных файлов

1. Откройте `inputFile` с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Вызовите [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/), чтобы получить коллекцию встроенных файлов [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/).
1. Вызовите [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/delete/) без аргументов, чтобы удалить все элементы коллекции.
1. Сохраните обновлённый PDF в `outputFile` с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>

void RemoveAll(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_EmbeddedFiles()->Delete();
    document->Save(outputFile);
}
```

## Другие статьи о вложениях

- [Работа с вложениями PDF](/pdf/ru/cpp/attachments/)
- [Добавление вложения в PDF](/pdf/ru/cpp/add-attachment-to-pdf-document/)
- [Извлечение вложений из PDF](/pdf/ru/cpp/extract-attachment/)
- [Создание портфелей PDF и управление ими](/pdf/ru/cpp/portfolio/)
