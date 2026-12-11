---
title: Eliminar la información de cumplimiento de PDF/UA en C++
linktitle: Convertir PDF/UA a PDF
type: docs
weight: 130
url: /es/cpp/convert-pdfua-to-pdf/
description: Eliminar la información de cumplimiento de PDF/UA de un documento existente y guardar el resultado.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exportar PDF/UA a PDF usando C++
Abstract: Abrir un documento PDF/UA, eliminar su información de cumplimiento y guardarlo como PDF. Esta operación no elimina por sí misma todas las etiquetas del documento.
---

Eliminar la información de cumplimiento de PDF/UA de un documento existente y guardar el resultado.

Configure el SDK de Aspose.PDF for C++ antes de ejecutar estas funciones. Pase un archivo de entrada existente y una ruta de destino con permisos de escritura; cree primero los directorios de salida necesarios. Cada función es un ejemplo independiente, y sus opciones no se transfieren a otros ejemplos.

## Eliminar la información de cumplimiento de PDF/UA

Llame a RemovePdfUaCompliance() antes de guardar. Eliminar la información de cumplimiento no elimina por sí mismo todas las etiquetas del documento.

1. Abra el documento de entrada PDF/UA.
1. Llame a [Document::RemovePdfUaCompliance()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/removepdfuacompliance/).
1. Guarde el resultado como PDF.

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

## Guías de conversión relacionadas

- [PDF Conversión](/pdf/es/cpp/converting/)

