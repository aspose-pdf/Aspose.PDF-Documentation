---
title: Convertir PDF/A a PDF estándar en C++
linktitle: Convertir PDF/A a PDF
type: docs
weight: 120
url: /es/cpp/convert-pdfa-to-pdf/
description: Eliminar la información de cumplimiento de PDF/A y guardar un documento PDF estándar en C++ usando Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Eliminar la información de cumplimiento de PDF/A y guardar PDFs regulares en C++.
Abstract: Aprenda cómo abrir un documento PDF/A existente y eliminar su información de cumplimiento con Aspose.PDF for C++. El ejemplo usa la API de Document para guardar el resultado como un PDF regular.
---

Utilice Aspose.PDF for C++ para eliminar la información de cumplimiento de PDF/A de un documento PDF/A existente y guardar el resultado como un PDF regular. El siguiente ejemplo usa la API de Document en lugar de una opción de carga específica del formato.

## Eliminar información de cumplimiento PDF/A

Abra un documento PDF/A y elimine su información de cumplimiento PDF/A antes de guardar.

Esta operación elimina la información de cumplimiento PDF/A. No convierte el documento a otro estándar de archivo PDF.

1. Abra el archivo de entrada PDF/A como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Llame a [RemovePdfaCompliance()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/removepdfacompliance/).
1. Guarde el archivo de salida con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
