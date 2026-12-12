---
title: Girar páginas do PDF em C++
linktitle: Girar Páginas
type: docs
weight: 90
url: /pt/cpp/rotate-pages/
description: Definir a rotação de todas as páginas do PDF como 90 graus usando o Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Definir a Rotação de Todas as Páginas do PDF como 90 Graus em C++
Abstract: Saiba como iterar por um documento PDF e definir a rotação de cada página com o Aspose.PDF for C++. O exemplo atribui rotação de 90 graus a todas as páginas e salva o resultado.
---

Definir a rotação de todas as páginas do PDF como 90 graus usando o Aspose.PDF for C++.

## Definir todas as páginas com rotação de 90 graus

O exemplo define um valor absoluto de rotação de 90 graus, em vez de somar 90 graus à rotação existente.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterar por cada [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Defina Rotate como on90 a partir de [Rotation](https://reference.aspose.com/pdf/cpp/aspose.pdf/rotation/).
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>

using namespace System;
using namespace Aspose::Pdf;

void RotatePage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    for (const auto& page : document->get_Pages()) {
        page->set_Rotate(Rotation::on90);
    }
    document->Save(outputFile);
}
```
