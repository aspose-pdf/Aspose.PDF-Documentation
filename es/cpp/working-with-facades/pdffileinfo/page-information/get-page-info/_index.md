---
title: Obtener información de la página en C++
linktitle: Obtener información de la página
type: docs
weight: 10
url: /es/cpp/get-page-info/
description: Obtener información de la página en C++ con la fachada PdfFileInfo en Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Obtener información de la página con la fachada PdfFileInfo
Abstract: Imprimir ancho, altura y rotación de la página 1.
---

Use [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) para esta tarea. Los ejemplos a continuación conservan el código original en C++ y los pasos de la Referencia de API.

## Obtener información de la página

Imprimir ancho, altura y rotación de la página 1.

1. Cree [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) con la ruta de entrada PDF.
1. Lea el ancho de la página con [PdfFileInfo::GetPageWidth()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpagewidth/).
1. Lea la altura de la página con [PdfFileInfo::GetPageHeight()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpageheight/).
1. Lea la rotación de la página con [PdfFileInfo::GetPageRotation()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpagerotation/).
1. Cierre la fachada con [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`.
1. Imprima los resultados o los mensajes de diagnóstico mostrados en el ejemplo.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_FileInfo
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetPageInformation(String inputFile)
{
    auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
    std::cout << "Page Width: " << pdfInfo->GetPageWidth(1) << std::endl;
    std::cout << "Page Height: " << pdfInfo->GetPageHeight(1) << std::endl;
    std::cout << "Page Rotation: " << pdfInfo->GetPageRotation(1) << std::endl;
    pdfInfo->Close();
}
} // namespace  Facades::Examples::PDF_FileInfo
```
