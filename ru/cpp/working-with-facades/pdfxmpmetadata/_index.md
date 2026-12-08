---
title: "Управление PDF метаданными XMP на C++"
linktitle: "Класс PdfXmpMetadata"
type: docs
weight: 130
url: /ru/cpp/pdfxmpmetadata-class/
description: "Добавление, обновление, удаление и чтение свойств XMP и регистрация пользовательского метаданных пространства имен с помощью Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Чтение и настройка PDF свойств XMP на C++"
Abstract: "Используйте PdfXmpMetadata для записи стандартных и пользовательских свойств XMP и регистрации пространства имен. Пример-компаньон читает ожидаемые свойства и записывает текстовый отчет."
---

Используйте [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/) для добавления, обновления, удаления и чтения свойств XMP и регистрации пользовательского метаданных пространства имен.

Пример чтения ожидает стандартные и пользовательские ключи, записанные AddXmpMetadata. Его outputFile — текстовый отчет, а не измененный PDF.

Фрагменты являются независимыми примерами функций с их SDK-включениями и пространствами имен примеров. Настройте Aspose.PDF for C++ SDK, предоставьте входные ресурсы, упомянутые в примере, и выберите путь для записи выходных данных. Примеры сохраняют исходные имена полей, индексы страниц, координаты и параметры.

## Работы с метаданными PdfXmp

- [Добавить метаданные XMP](#add-xmp-metadata)
- [Получить метаданные XMP](#get-xmp-metadata)

## Добавление метаданных XMP {#add-xmp-metadata}

Установить стандартные временные метки и инструмент создателя, удалить ModifyDate и зарегистрировать и обновить пользовательское свойство.

1. Создайте [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/).
1. Привяжите ввод PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Добавьте свойство XMP с [PdfXmpMetadata::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/add/).
1. Удалите свойство XMP с [PdfXmpMetadata::Remove()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/remove/).
1. Зарегистрируйте пользовательское пространство имен с [PdfXmpMetadata::RegisterNamespaceURI()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/registernamespaceuri/).
1. Обновите значение метаданных с [PdfXmpMetadata::idx_set()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/idx_set/).
1. Сохраните полученный PDF с помощью [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>
#include <Aspose.PDF.Cpp/Facades/DefaultMetadataProperties.h>
#include <Aspose.PDF.Cpp/Facades/PdfXmpMetadata.h>
#include <system/date_time_offset.h>
#include <system/string.h>

namespace Facades::Examples::PDF_XmpMetaData
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void AddXmpMetadata(String inputFile, String outputFile)
	{
		auto xmp = MakeObject<PdfXmpMetadata>();
		xmp->BindPdf(inputFile);
		auto timestamp = MakeObject<XmpValue>(DateTimeOffset::get_UtcNow().ToString(u"o"));
		xmp->Add(DefaultMetadataProperties::CreateDate, timestamp);
		xmp->Add(DefaultMetadataProperties::MetadataDate, timestamp);
		xmp->Add(DefaultMetadataProperties::CreatorTool, MakeObject<XmpValue>(u"Creator tool name"));
		xmp->Remove(DefaultMetadataProperties::ModifyDate);
		xmp->RegisterNamespaceURI(u"customNamespace", u"http://www.customNameSpaces.com/ns/");
		xmp->Add(u"customNamespace:UserPropertyName", MakeObject<XmpValue>(u"UserPropertyValue"));
		xmp->idx_set(u"customNamespace:UserPropertyName", MakeObject<XmpValue>(u"UserPropertyValue2"));
		xmp->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_XmpMetaData
```

## Получение метаданных XMP {#get-xmp-metadata}

Прочитайте ожидаемые стандартные и пользовательские ключи XMP, выведите их и создайте текстовый отчет.

1. Создайте [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/).
1. Привяжите ввод PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Прочитайте значение метаданных с [PdfXmpMetadata::idx_get()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/idx_get/).
1. Запишите собранные значения в выходной текстовый файл.

```cpp
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>
#include <Aspose.PDF.Cpp/Facades/DefaultMetadataProperties.h>
#include <Aspose.PDF.Cpp/Facades/PdfXmpMetadata.h>
#include <iostream>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_XmpMetaData
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetXmpMetadata(String inputFile, String outputFile)
{
    auto xmp = MakeObject<PdfXmpMetadata>();
    xmp->BindPdf(inputFile);
    String report;
    for (auto key : {DefaultMetadataProperties::CreateDate, DefaultMetadataProperties::MetadataDate,
                     DefaultMetadataProperties::CreatorTool})
        report += xmp->idx_get(key)->ToString() + u"\n";
    report += xmp->idx_get(u"customNamespace:UserPropertyName")->ToString() + u"\n";
    std::cout << report << std::endl;
    System::IO::File::WriteAllText(outputFile, report);
}
} // namespace Facades::Examples::PDF_XmpMetaData
```
