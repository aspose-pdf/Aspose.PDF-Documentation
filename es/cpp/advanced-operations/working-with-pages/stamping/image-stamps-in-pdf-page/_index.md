---
title: Agregar sellos de imagen a PDF en C++
linktitle: Sellos de imagen
type: docs
weight: 100
url: /es/cpp/image-stamps-in-pdf-page/
description: Agregar sellos de imagen con posición, tamaño, rotación, opacidad o ajustes de calidad y agregar una imagen de fondo de caja flotante usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Posición y estilo de los sellos de imagen PDF en C++
Abstract: Aprenda cómo configurar la posición, dimensiones, rotación, opacidad y calidad del sello de imagen con Aspose.PDF for C++. Los ejemplos también añaden una imagen de fondo mediante un cuadro flotante.
---

Añada sellos de imagen con posición, tamaño, rotación, opacidad o configuraciones de calidad y añada una imagen de fondo en un cuadro flotante usando Aspose.PDF for C++.

## Añadir un sello de imagen posicionado

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un [ImageStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/imagestamp/) a partir de imageFile.
1. Establezca el modo de fondo, la posición, las dimensiones, la rotación y la opacidad.
1. Llame a [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) en la página 1.
1. Guarde el resultado con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImageStamp.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>

using namespace System;
using namespace Aspose::Pdf;

void AddImageStamp(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto imageStamp = MakeObject<ImageStamp>(imageFile);
    imageStamp->set_Background(true);
    imageStamp->set_XIndent(100);
    imageStamp->set_YIndent(100);
    imageStamp->set_Height(300);
    imageStamp->set_Width(300);
    imageStamp->set_Rotate(Rotation::on270);
    imageStamp->set_Opacity(0.5);

    document->get_Pages()->idx_get(1)->AddStamp(imageStamp);
    document->Save(outputFile);
}
```

## Establecer la calidad del sello de imagen

La configuración de baja calidad puede afectar la apariencia de la imagen. Revise la salida guardada.

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un [ImageStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/imagestamp/) a partir de imageFile.
1. Establezca Calidad a 10.
1. Llame a [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) en la página 1.
1. Guarde el resultado con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImageStamp.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddImageStampWithQualityControl(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto imageStamp = MakeObject<ImageStamp>(imageFile);
    imageStamp->set_Quality(10);
    document->get_Pages()->idx_get(1)->AddStamp(imageStamp);
    document->Save(outputFile);
}
```

## Agregar una imagen de fondo de caja flotante

Esto agrega una caja flotante basada en párrafos en lugar de llamar a AddStamp().

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Seleccione la página 1 y cree un [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) de tamaño 200 por 100.
1. Configure la posición, alineación, texto y borde.
1. Cree un [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) y asígnalo como BackgroundImage.
1. Establezca el color de fondo y añade la caja a los párrafos de la página.
1. Guarde el resultado con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddImageAsBackgroundInFloatingBox(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto page = document->get_Pages()->idx_get(1);
    auto box = MakeObject<FloatingBox>(200.0f, 100.0f);
    box->set_Left(40);
    box->set_Top(80);
    box->set_HorizontalAlignment(HorizontalAlignment::Center);
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Text in Floating Box"));
    box->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Red()));

    auto image = MakeObject<Image>();
    image->set_File(imageFile);
    box->set_BackgroundImage(image);
    box->set_BackgroundColor(Color::get_Yellow());
    page->get_Paragraphs()->Add(box);

    document->Save(outputFile);
}
```
