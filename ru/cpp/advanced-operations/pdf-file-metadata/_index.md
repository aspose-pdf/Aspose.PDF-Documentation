---
title: "Работа с метаданными файла PDF в C++"
linktitle: "PDF — метаданные файла"
type: docs
weight: 200
url: /ru/cpp/pdf-file-metadata/
description: "Чтение и обновление информации о документе PDF, регистрация префиксов пространства имен XMP и установка значений XMP с использованием Aspose.PDF for C++."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Получение и установка свойств PDF-документов и метаданных XMP в C++"
Abstract: "Узнайте, как считывать и обновлять поля автора, заголовка, ключевых слов, дат и прочую PDF информационную информацию с помощью Aspose.PDF for C++. Примеры также демонстрируют регистрацию префикса пространства имен XMP, а также добавление значений метки времени и строк через XmpValue."
---

На этой странице представлены четыре готовых примера: чтение информации из файла, регистрация префикса пространства имен XMP, обновление стандартных свойств и добавление значений XMP.

Используйте [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/) для таких полей, как автор, заголовок, тема, ключевые слова и даты. Используйте [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) для свойств XMP, а значения C++ оборачивайте в [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/).

Настройте проект так, чтобы в него входили и линковались Aspose.PDF for C++, укажите входной PDF и создайте выходные каталоги перед запуском примеров. В сниппетах опущен подключающий файл проекта pdf-file-metadata.h. Функция чтения выводит информацию на экран без сохранения файла; каждая функция записи принимает собственный путь для выходного файла.

## Получение информации из файла PDF

Чтение стандартной информационной части документа и вывод значений без их изменения в PDF.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите доступ к [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/) с помощью метода get_Info().
1. Считать значения Author (Автор), CreationDate (Дата создания), Keywords (Ключевые слова), ModDate (Дата изменения), Subject (Тема) и Title (Заголовок).
1. Выведите значения в консоль.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocumentInfo.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: GetPdfFileInformation(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto docInfo = document->get_Info();

    std::cout << "Author: " << docInfo->get_Author() << std::endl;
    std::cout << "Creation Date: " << docInfo->get_CreationDate().ToString() << std::endl;
    std::cout << "Keywords: " << docInfo->get_Keywords() << std::endl;
    std::cout << "Modify Date: " << docInfo->get_ModDate().ToString() << std::endl;
    std::cout << "Subject: " << docInfo->get_Subject() << std::endl;
    std::cout << "Title: " << docInfo->get_Title() << std::endl;
}
```

## Установка метаданных XMP с префиксом пространства имен

Зарегистрировать префикс xmp для пространства имен Adobe XMP и добавить метку времени модификации.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите доступ к [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) и вызвать [RegisterNamespaceUri()](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) с префиксом xmp и URI пространства имен.
1. Получите текущее значение [DateTimeOffset](https://reference.aspose.com/pdf/cpp/system/datetimeoffset/) и отформатировать его с помощью формата round-trip o (обратного цикла о).
1. Оберните отформатированную метку времени в [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/) и вызовите [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) для xmp:ModifyDate.
1. Сохраните обновлённый PDF с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <iostream>
#include <system/date_time_offset.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Metadata.h>
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: SetPrefixMetadata(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Metadata()->RegisterNamespaceUri(u"xmp", u"http://ns.adobe.com/xap/1.0/");
    document->get_Metadata()->Add(u"xmp:ModifyDate", MakeObject<XmpValue>(DateTimeOffset::get_Now().ToString(u"o")));
    document->Save(outputFile);

    std::cout << "Prefix metadata saved to " << outputFile << std::endl;
}
```

## Установка PDF информацию о файле

Обновите поля информации о документе и сохраните отдельный выходной PDF.

В примере текущее время присваивается как CreationDate, так и ModDate, заменяя любую существующую дату создания. Измените эти присваивания, если необходимо сохранить исходную дату.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и получите доступ к его [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/).
1. Получите текущее время с помощью [DateTime::get_Now()](https://reference.aspose.com/pdf/cpp/system/datetime/).
1. Задайте автора, дату создания, ключевые слова, дату изменения, тему и заголовок.
1. Задайте производителя и создателя.
1. Сохраните PDF с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) и вывести путь к выходному файлу.

```cpp
#include <iostream>
#include <system/date_time.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocumentInfo.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: SetFileInformation(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto docInfo = document->get_Info();
    auto now = DateTime::get_Now();

    docInfo->set_Author(u"Aspose");
    docInfo->set_CreationDate(now);
    docInfo->set_Keywords(u"Aspose.Pdf, DOM, API");
    docInfo->set_ModDate(now);
    docInfo->set_Subject(u"PDF Information");
    docInfo->set_Title(u"Setting PDF Document Information");
    docInfo->set_Producer(u"Custom producer");
    docInfo->set_Creator(u"Custom creator");
    document->Save(outputFile);

    std::cout << "File information saved to " << outputFile << std::endl;
}
```

## Задание значений свойств XMP

Добавить дату создания образца, псевдоним и пользовательское свойство в метаданные PDF.

Пример сохраняет указанное имя xmp:CustomProperty. Интерпретирует его как данные приложения-образца, а не как стандартное свойство XMP.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Доступ к [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) осуществляется через get_Metadata().
1. Оберните текущую [DateTimeOffset](https://reference.aspose.com/pdf/cpp/system/datetimeoffset/) кругового обмена строкой в [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/) и добавьте xmp:CreateDate.
1. Добавьте xmp:Nickname и xmp:CustomProperty, используя [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/) строки.
1. Сохраните обновлённый PDF с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) и выведите выходной путь.

```cpp
#include <iostream>
#include <system/date_time_offset.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Metadata.h>
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: SetXmpMetadata(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Metadata()->Add(u"xmp:CreateDate", MakeObject<XmpValue>(DateTimeOffset::get_Now().ToString(u"o")));
    document->get_Metadata()->Add(u"xmp:Nickname", MakeObject<XmpValue>(u"Nickname"));
    document->get_Metadata()->Add(u"xmp:CustomProperty", MakeObject<XmpValue>(u"Custom Value"));
    document->Save(outputFile);

    std::cout << "XMP metadata saved to " << outputFile << std::endl;
}
```
