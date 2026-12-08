---
title: "Преобразование PDF/A в стандартный PDF в C++"
linktitle: "Преобразование PDF/A в PDF"
type: docs
weight: 120
url: /ru/cpp/convert-pdfa-to-pdf/
description: "Удалите информацию о соответствии PDF/A и сохраните стандартный PDF-документ на C++ с использованием Aspose.PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Удалите информацию о соответствии PDF/A и сохраните обычные PDF-файлы на C++"
Abstract: "Изучите, как открыть существующий PDF/A документ и удалить его информацию о соответствии с помощью Aspose.PDF for C++. Пример использует API документа для сохранения результата как обычный PDF."
---

Используйте Aspose.PDF for C++ для удаления информации о соответствии PDF/A из существующего PDF/A документа и сохранения результата как обычный PDF. Ниже приведен пример, использующий API документа вместо специфичного для формата варианта загрузки.

## Удаление информации о соответствии PDF/A

Открыть PDF/A документ и удалить его информацию о соответствии PDF/A перед сохранением.

Данная операция удаляет информацию о соответствии PDF/A. Она не конвертирует документ в другой архивный PDF стандарт.

1. Откройте файл PDF/A как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Вызовите [RemovePdfaCompliance()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/removepdfacompliance/).
1. Сохраните выходной файл с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertPDFAtoPDF(String path_infile, String path_outfile)
	{
		auto document = MakeObject<Document>(path_infile);
		// Remove PDF/A compliance information
		document->RemovePdfaCompliance();
		// Save updated document
		document->Save(path_outfile);
	}
}
```
