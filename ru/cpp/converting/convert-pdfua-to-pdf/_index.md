---
title: "Удаление информации о совместимости PDF/UA в C++"
linktitle: "Преобразование PDF/UA в PDF"
type: docs
weight: 130
url: /ru/cpp/convert-pdfua-to-pdf/
description: "Удалите информацию о совместимости PDF/UA из существующего документа и сохраните результат."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Экспорт PDF/UA в PDF с использованием C++"
Abstract: "Откройте документ PDF/UA, удалите его информацию о совместимости и сохраните как PDF. Эта операция сама по себе не удаляет все теги документа."
---

Удалите информацию о совместимости PDF/UA из существующего документа и сохраните результат.

Настройте SDK Aspose.PDF for C++ перед запуском этих функций. Передайте существующий входной файл и путь назначения, который можно записывать; создайте любые необходимые выходные директории заранее. Каждая функция является независимым примером, и ее параметры не распространяются на другие примеры.

## Удаление информации о соответствии PDF/UA

Вызовите RemovePdfUaCompliance() перед сохранением. Удаление информации о соответствии само по себе не удаляет все метки документа.

1. Откройте входной PDF/UA документ.
1. Вызовите [Document::RemovePdfUaCompliance()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/removepdfuacompliance/).
1. Сохраните результат как PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfUaToPdf(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	document->RemovePdfUaCompliance();
	document->Save(outputFile);
}
}
```

## Связанные руководства по конвертации

- [Конвертация PDF](/pdf/ru/cpp/converting/)
