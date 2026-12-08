---
title: "Работа с метаданными файлов PDF в C++"
linktitle: "PDF Метаданные файла"
type: docs
weight: 200
url: /ru/cpp/pdf-file-metadata/
description: "Читать и обновлять информацию о документе PDF, регистрировать префиксы пространств имён XMP и задавать значения XMP с помощью Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Получать и задавать свойства документа PDF и метаданные XMP в C++"
Abstract: "Узнайте, как читать и обновлять поля информации PDF, такие как автор, заголовок, ключевые слова, даты и другие, с помощью Aspose.PDF for C++. В примерах также регистрируется префикс пространства имён XMP и добавляются значения временной метки и строки через XmpValue."
---

Эта страница охватывает четыре приведённых примера для чтения информации о файле, регистрации префикса пространства имён XMP, обновления стандартных свойств и добавления значений XMP.

Используйте [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/) для полей, таких как автор, заголовок, тема, ключевые слова и даты. Используйте [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) для свойств XMP и оборачивайте значения C++ в [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/).

Настройте ваш проект так, чтобы включить и связать Aspose.PDF for C++, предоставить входной PDF и создать каталоги вывода перед вызовом примеров. В фрагментах опущено включение pdf-file-metadata.h, специфичного для проекта. Функция чтения выводит информацию без сохранения файла; каждая функция записи принимает свой собственный путь вывода.

## Получение информации о файле PDF

Прочитать стандартную информацию документа и вывести значения без изменения PDF.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Доступ к его [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/) через get_Info().
1. Прочитайте Author, CreationDate, Keywords, ModDate, Subject и Title.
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

## Установка XMP-метаданных с префиксом пространства имён

Зарегистрировать префикс xmp для пространства имён Adobe XMP и добавить отметку времени изменения.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Обратиться к [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) и вызвать [RegisterNamespaceUri()](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) с префиксом xmp и URI пространства имён.
1. Получите текущий [DateTimeOffset](https://reference.aspose.com/pdf/cpp/system/datetimeoffset/) и отформатировать его в формате round-trip o.
1. Обернуть отформатированную отметку времени в [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/) и вызвать [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) для xmp:ModifyDate.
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

## Установка информации о файле PDF

Обновить поля информации документа и сохранить отдельный вывод PDF.  ZXerAB0024XZ В примере текущее время присваивается как полям CreationDate, так и ModDate, заменяя любую существующую дату создания. При необходимости сохранения оригинальной даты адаптируйте эти присваивания.

Пример присваивает текущее время как CreationDate и ModDate, заменяя любую существующую дату создания. Внесите изменения в эти присваивания, если вам нужно сохранить оригинальную дату.

1. Откройте ввод PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и получите доступ к его [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/).
1. Получите текущее время с помощью [DateTime::get_Now()](https://reference.aspose.com/pdf/cpp/system/datetime/).
1. Установите Author, CreationDate, Keywords, ModDate, Subject и Title.
1. Установите Producer и Creator.
1. Сохраните PDF с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) и выведите путь к результату.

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

## Установка значений свойств XMP

Добавьте примерную дату создания, никнейм и пользовательское свойство к метаданным PDF.

Пример сохраняет предоставленное имя xmp:CustomProperty. Рассматривайте его как данные примерного приложения, а не как стандартное свойство XMP.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите доступ к [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) через get_Metadata().
1. Оберните текущую строку round-trip [DateTimeOffset](https://reference.aspose.com/pdf/cpp/system/datetimeoffset/) в [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/) и добавьте xmp:CreateDate.
1. Добавьте xmp:Nickname и xmp:CustomProperty, используя строки [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/).
1. Сохраните обновлённый PDF с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) и выведите путь к результату.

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
