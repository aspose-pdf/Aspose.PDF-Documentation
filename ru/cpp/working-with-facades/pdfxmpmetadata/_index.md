---
title: "Управление XMP-метаданными PDF в C++"
linktitle: "Класс PdfXmpMetadata"
type: docs
weight: 130
url: /ru/cpp/pdfxmpmetadata-class/
description: "Добавление, обновление, удаление и чтение XMP-свойств, а также регистрация пользовательского пространства имен метаданных с помощью Aspose.PDF for C++."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Чтение и настройка XMP-свойств PDF в C++"
Abstract: "Использование PdfXmpMetadata для записи стандартных и пользовательских XMP-свойств и регистрации пространства имен. Пример-компаньон выполняет чтение ожидаемых свойств и записывает текстовый отчет."
---

Использование [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/) для добавления, обновления, удаления и чтения XMP-свойств, а также регистрации пользовательского пространства имен метаданных.

Пример чтения ожидает стандартных и пользовательских ключей, записанных с помощью AddXmpMetadata. Его outputFile представляет собой текстовый отчет, а не измененный PDF.

Фрагменты кода представляют собой независимые примеры функций со своими подключаемыми модулями SDK и пространствами имен примеров. Настройте SDK Aspose.PDF for C++, предоставьте входные ресурсы, на которые ссылается пример, и укажите пути для записи вывода. В примерах сохраняются имена полей источника, индексы страниц, координаты и параметры.

## Рабочие процессы PdfXmpMetadata

- [Добавление XMP-метаданных](#add-xmp-metadata)
- [Получение XMP-метаданных](#get-xmp-metadata)

## Добавление XMP-метаданных {#add-xmp-metadata}

Задание стандартных меток времени и инструмента создания, удаление ModifyDate, регистрация и обновление пользовательского свойства.

1. Создайте [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Добавление XMP-свойства с помощью [PdfXmpMetadata::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/add/).
1. Удаление XMP-свойства с помощью [PdfXmpMetadata::Remove()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/remove/).
1. Зарегистрируйте пользовательское пространство имен с помощью [PdfXmpMetadata::RegisterNamespaceURI()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/registernamespaceuri/).
1. Обновите значение метаданных с помощью [PdfXmpMetadata::idx_set()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/idx_set/).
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

## Получение XMP-метаданных {#get-xmp-metadata}

Прочитайте ожидаемые стандартные и пользовательские ключи XMP, выведите их и создайте текстовый отчет.

1. Создайте [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Прочитайте значение метаданных с помощью [PdfXmpMetadata::idx_get()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/idx_get/).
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
