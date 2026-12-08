---
title: "Прикрепите ZUGFeRD счет-фактуру XML к PDF"
linktitle: "Прикрепите ZUGFeRD к PDF"
type: docs
weight: 10
url: /ru/cpp/attach-zugferd/
description: "Прикрепите счет-фактуру XML к PDF на C++, настройте метаданные связанного файла и преобразуйте документ в PDF/A-3A."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Прикрепите счет XML с метаданными связанного файла на C++"
Abstract: "Изучите, как встроить существующий счет XML в PDF с Aspose.PDF for C++. Настройте MIME-тип прикрепленного файла и связь с файлом, затем конвертируйте документ в PDF/A-3A."
---

Встроите существующий XML счет в PDF с помощью Aspose.PDF for C++. Пример устанавливает MIME-тип прикрепленного файла и связь с файлом, добавляет XML в документ и конвертирует результат в PDF/A-3A.

## Прикрепите счет XML и конвертируйте в PDF/A-3A

Предоставьте существующий PDF счет и его XML данные. Настройте проект для включения и ссылки на Aspose.PDF for C++, и создайте выходную папку перед запуском функции.

1. Откройте исходный PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) с путем к файлу XML и описанием.
1. Установите тип MIME на text/xml в [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/).
1. Установите [AFRelationship](https://reference.aspose.com/pdf/cpp/aspose.pdf/afrelationship/) на Alternative.
1. Добавьте вложение с [EmbeddedFileCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/) с помощью ключа factur.
1. Получите путь журнала конвертации из пути выходного файла.
1. Вызовите [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) с [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/), установленным на PDF_A_3A, и [ConvertErrorAction](https://reference.aspose.com/pdf/cpp/aspose.pdf/converterroraction/), установленным на Delete.
1. Сохраните выходные данные PDF с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).


```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/AFRelationship.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>

using namespace System;
using namespace Aspose::Pdf;

namespace AttachZugferdExamples
{
	void AttachInvoiceZugferdFormat(System::String inputFile, System::String invoiceFile, System::String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		String description = u"Invoice metadata conforming to ZUGFeRD standard";
		auto fileSpecification = MakeObject<FileSpecification>(invoiceFile, description);

		fileSpecification->set_MIMEType(u"text/xml");
		fileSpecification->set_AFRelationship(AFRelationship::Alternative);
		document->get_EmbeddedFiles()->Add(u"factur", fileSpecification);

		String logPath = outputFile.Replace(u".pdf", u"_log.xml");
		document->Convert(logPath, PdfFormat::PDF_A_3A, ConvertErrorAction::Delete);
		document->Save(outputFile);

		std::cout << "ZUGFeRD invoice attached to " << outputFile << std::endl;
	}
}
```
