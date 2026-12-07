---
title: Leer y cambiar el tamaño de página de PDF en C++
linktitle: Cambiar tamaño de página
type: docs
weight: 30
url: /es/cpp/change-page-size/
description: Leer las dimensiones de página de PDF, comparar rectángulos con y sin rotación, y establecer un tamaño de página usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Inspeccionar las dimensiones de PDF y establecer el tamaño de página en C++
Abstract: Aprenda a leer las dimensiones de página PDF y comparar los rectángulos de página con y sin rotación usando Aspose.PDF for C++. El ejemplo de redimensionamiento establece las dimensiones de la primera página.
---

Lea las dimensiones de página PDF, compare los rectángulos con y sin rotación, y establezca un tamaño de página usando Aspose.PDF for C++.

## Leer el tamaño de la primera página

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Seleccione la página 1 y llame a [GetPageRect()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/getpagerect/) con true.
1. Imprima el ancho y la altura de [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageSize(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto rectangle = document->get_Pages()->idx_get(1)->GetPageRect(true);
    std::cout << rectangle->get_Width() << " : " << rectangle->get_Height() << std::endl;
}
```

## Compare el tamaño de la página con la rotación.

El cambio de rotación se realiza solo en la memoria; esta función no guarda un PDF.

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Establezca la rotación de la página 1 a on90 usando [Rotation](https://reference.aspose.com/pdf/cpp/aspose.pdf/rotation/).
1. Llame a [GetPageRect()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/getpagerect/) con false y imprima las dimensiones.
1. Llame a [GetPageRect()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/getpagerect/) con true y imprima las dimensiones.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageSizeRotation(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto page = document->get_Pages()->idx_get(1);
    page->set_Rotate(Rotation::on90);
    auto rectangle = page->GetPageRect(false);
    std::cout << rectangle->get_Width() << " : " << rectangle->get_Height() << std::endl;
    rectangle = page->GetPageRect(true);
    std::cout << rectangle->get_Width() << " : " << rectangle->get_Height() << std::endl;
}
```

## Establecer el tamaño de la primera página

Las dimensiones están en PDF puntos. Esto cambia la geometría de la página; no escala explícitamente el contenido existente de la página.

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Seleccione el primer [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) y imprimir sus dimensiones de la caja de página.
1. Llame a [SetPageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/setpagesize/) con ancho 597.6 y altura 842.4.
1. Imprima las dimensiones de la caja de página resultante.
1. Guarde el resultado con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)..

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SetPageSize(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto page = document->get_Pages()->idx_get(1);
    std::cout << "Before set" << std::endl;
    std::cout << "CropBox: " << page->get_CropBox()->get_Width() << " x " << page->get_CropBox()->get_Height() << std::endl;
    std::cout << "TrimBox: " << page->get_TrimBox()->get_Width() << " x " << page->get_TrimBox()->get_Height() << std::endl;
    std::cout << "ArtBox: " << page->get_ArtBox()->get_Width() << " x " << page->get_ArtBox()->get_Height() << std::endl;
    std::cout << "BleedBox: " << page->get_BleedBox()->get_Width() << " x " << page->get_BleedBox()->get_Height() << std::endl;
    std::cout << "MediaBox: " << page->get_MediaBox()->get_Width() << " x " << page->get_MediaBox()->get_Height() << std::endl;
    page->SetPageSize(597.6, 842.4);
    std::cout << "After set" << std::endl;
    std::cout << "CropBox: " << page->get_CropBox()->get_Width() << " x " << page->get_CropBox()->get_Height() << std::endl;
    std::cout << "TrimBox: " << page->get_TrimBox()->get_Width() << " x " << page->get_TrimBox()->get_Height() << std::endl;
    std::cout << "ArtBox: " << page->get_ArtBox()->get_Width() << " x " << page->get_ArtBox()->get_Height() << std::endl;
    std::cout << "BleedBox: " << page->get_BleedBox()->get_Width() << " x " << page->get_BleedBox()->get_Height() << std::endl;
    std::cout << "MediaBox: " << page->get_MediaBox()->get_Width() << " x " << page->get_MediaBox()->get_Height() << std::endl;
    document->Save(outputFile);
}
```
