---
title: Rotar páginas PDF en C++
linktitle: Rotar páginas
type: docs
weight: 90
url: /es/cpp/rotate-pages/
description: Establecer la rotación de cada página PDF a 90 grados usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Establecer cada página PDF a rotación de 90 grados en C++
Abstract: Aprenda cómo iterar a través de un documento PDF y establecer la rotación de cada página con Aspose.PDF for C++. El ejemplo asigna una rotación de 90 grados a cada página y guarda el resultado.
---

Establecer la rotación de cada página PDF a 90 grados usando Aspose.PDF for C++

## Establecer todas las páginas a una rotación de 90 grados

El ejemplo establece un valor de rotación absoluto de 90 grados en lugar de añadir 90 grados a la rotación existente.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterar a través de cada [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Establezca Rotate a on90 desde [Rotation](https://reference.aspose.com/pdf/cpp/aspose.pdf/rotation/).
1. Guarde el resultado con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
