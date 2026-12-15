---
title: "Прикрепление счёта ZUGFeRD в формате XML к PDF"
linktitle: "Прикрепление ZUGFeRD к PDF"
type: docs
weight: 10
url: /ru/cpp/attach-zugferd/
description: "Прикрепите счет-фактуру XML к PDF на C++, настройте метаданные связанного файла и преобразуйте документ в PDF/A-3A."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Прикрепите счет-фактуру XML с метаданными связанного файла на C++"
Abstract: "Изучите, как встроить существующий счет-фактуру XML в PDF с помощью Aspose.PDF for C++. Настройте MIME-тип вложения и связь с файлом, затем преобразуйте документ в PDF/A-3A."
---

Встроите существующий XML счет-фактуру в PDF с помощью Aspose.PDF for C++. В примере задается MIME-тип вложения и связь с файлом, добавляется XML в документ и преобразуется результат в PDF/A-3A.

## Прикрепление счёта-фактуры в формате XML и преобразование документа в PDF/A-3A

Предоставьте существующий PDF счет-фактуру и его XML данные. Настройте проект на включение и связывание Aspose.PDF for C++, и создайте выходную директорию перед выполнением функции.

1. Откройте источник PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) с путем к файлу XML и описанием.
1. Установите тип MIME на text/xml для [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/).
1. Установите [AFRelationship](https://reference.aspose.com/pdf/cpp/aspose.pdf/afrelationship/) в значение Alternative.
1. Добавьте вложение с [EmbeddedFileCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/) с помощью ключа factur.
1. Получите путь журнала конвертации из пути выходного файла.
1. Вызовите [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) с [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/), установленным на PDF_A_3A, и [ConvertErrorAction](https://reference.aspose.com/pdf/cpp/aspose.pdf/converterroraction/), установленным на Delete.
1. Сохраните выходной PDF с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).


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
