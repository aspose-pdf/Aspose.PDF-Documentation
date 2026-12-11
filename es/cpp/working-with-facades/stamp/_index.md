---
title: Configura PDF sellos de imagen y texto en C++
linktitle: Clase Sello
type: docs
weight: 150
url: /es/cpp/stamp-class/
description: Crear sellos de imagen, página PDF y texto con ubicación, rotación, transparencia y selección de página utilizando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Configurar y aplicar objetos de sello PDF en C++
Abstract: Utilice la fachada Stamp con PdfFileStamp para aplicar imágenes, páginas PDF y texto con formato. Los ejemplos configuran el origen, el tamaño, la rotación, la posición del fondo, la opacidad y las páginas de destino.
---

Use [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) para crear imagen, PDF-página, y sellos de texto con colocación, rotación, transparencia y selección de página.

Estos ejemplos usan Aspose::Pdf::Facades::Stamp. Proporcione el archivo de imagen o sello PDF requerido; el ejemplo de página PDF utiliza la página 1 del origen del sello.

Los fragmentos son funciones de ejemplo independientes con sus inclusiones de SDK y espacios de nombres de ejemplo. Configure el SDK de Aspose.PDF for C++, proporcione los recursos de entrada referenciados por el ejemplo y elija rutas de salida escribibles. Los ejemplos conservan los nombres de los campos de origen, los índices de página, las coordenadas y las opciones.

## Flujos de trabajo de estampado

- [Agregar sello de imagen de fondo](#add-background-image-stamp)
- [Añadir sello de imagen](#add-image-stamp)
- [Añadir página PDF como sello](#add-pdf-page-as-stamp)
- [Añadir sello giratorio a PDF](#add-rotating-stamp-to-pdf)
- [Agregar sello a páginas específicas](#add-stamp-to-specific-pages)
- [Agregar sello de texto con estado de texto](#add-text-stamp-with-text-state)

## Añadir sello de imagen de fondo {#add-background-image-stamp}

Aplicar una estampilla de imagen detrás del contenido de la página con una opacidad de 0.35, rotación de 45 grados, tamaño de 160 por 80 y origen (200, 300).

1. Cree [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) y [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Vincule la imagen del sello con [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/).
1. Establezca es el fondo a través de [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) utilizando los valores de ejemplo.
1. Establezca la opacidad mediante [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) utilizando los valores de ejemplo.
1. Establezca la calidad a través de [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) utilizando los valores de ejemplo.
1. Establezca rotación mediante [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) utilizando los valores de ejemplo.
1. Establezca las dimensiones de la marca de agua de la imagen con [Stamp::SetImageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setimagesize/).
1. Establezca la colocación de la marca con [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Aplique la marca configurada con [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Guarde el PDF resultante con [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
	using namespace System;
	using namespace Aspose::Pdf::Facades;

	void AddBackgroundImageStamp(String inputFile, String imageFile, String outputFile)
	{
		auto pdfStamper = MakeObject<PdfFileStamp>();
		pdfStamper->BindPdf(inputFile);
		auto stamp = MakeObject<Stamp>();
		stamp->BindImage(imageFile);
		stamp->set_IsBackground(true);
		stamp->set_Opacity(0.35f);
		stamp->set_Quality(90);
		stamp->set_Rotation(45.0f);
		stamp->SetImageSize(160, 80);
		stamp->SetOrigin(200, 300);
		pdfStamper->AddStamp(stamp);
		pdfStamper->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_Stamp
```

## Agregar sello de imagen {#add-image-stamp}

Aplicar una marca de agua de imagen con ID 1 en (36, 520).

1. Cree [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) y [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Vincule la imagen de la marca de agua con [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/).
1. Establezca el ID de sello mediante [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) utilizando los valores de ejemplo.
1. Establezca la ubicación de la marca con [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Aplique la marca configurada con [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Guarde el PDF resultante con [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddImageStamp(String inputFile, String imageFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindImage(imageFile);
    stamp->set_StampId(1);
    stamp->SetOrigin(36, 520);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## Añadir página de PDF como sello {#add-pdf-page-as-stamp}

Usar la página 1 de stampPdf como sello en la página 1 del PDF en (36, 250).

1. Cree [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) y [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. Vincule la entrada de PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Vincule la página de PDF de origen con [Stamp::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindpdf/).
1. Establezca el número de página mediante [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) utilizando los valores de ejemplo.
1. Establezca la posición de la marca de agua con [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Aplique la marca configurada con [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Guarde el PDF resultante con [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddPdfPageAsStamp(String inputFile, String stampPdf, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindPdf(stampPdf, 1);
    stamp->set_PageNumber(1);
    stamp->SetOrigin(36, 250);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## Agregar sello giratorio a PDF {#add-rotating-stamp-to-pdf}

Coloque una imagen estampada de 100 por 100 en la página 1, a la mitad del ancho y la altura de la página, y rotela 90 grados.

1. Cree [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) y [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) y [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/).
1. Vincule la imagen del sello con [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/).
1. El conjunto es el fondo a través de [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) usando los valores de ejemplo.
1. Establezca páginas a través de [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) usando los valores de ejemplo.
1. Establezca rotación mediante [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) utilizando los valores de ejemplo.
1. Establezca la posición de la etiqueta con [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Lea el ancho de la página con [PdfFileInfo::GetPageWidth()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpagewidth/).
1. Lea la altura de la página con [PdfFileInfo::GetPageHeight()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpageheight/).
1. Establezca las dimensiones de la marca de agua de la imagen con [Stamp::SetImageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setimagesize/).
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Aplique la marca configurada con [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Guarde el PDF resultante con [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddRotatingStampToPdf(String inputFile, String imageFile, String outputFile)
{
    auto fileInfo = MakeObject<PdfFileInfo>(inputFile);

    auto stamp = MakeObject<Stamp>();

    stamp->BindImage(imageFile);

    stamp->set_IsBackground(false);

    stamp->set_Pages(MakeArray<int32_t>({1}));

    stamp->set_Rotation(90);

    stamp->SetOrigin(fileInfo->GetPageWidth(1) / 2, fileInfo->GetPageHeight(1) / 2);

    stamp->SetImageSize(100, 100);

    auto stamper = MakeObject<PdfFileStamp>();

    stamper->BindPdf(inputFile);

    stamper->AddStamp(stamp);
    stamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## Agregar sello a páginas específicas {#add-stamp-to-specific-pages}

Limite la marca de agua de la imagen a la página 1 con un tamaño de 120 por 60 y origen (400, 40).

1. Cree [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) y [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. Vincule la entrada de PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Vincule la imagen del sello con [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/).
1. Configure las páginas a través de [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) utilizando los valores de ejemplo.
1. Establezca la posición de la estampa con [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Establezca las dimensiones de la marca de agua de la imagen con [Stamp::SetImageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setimagesize/).
1. Aplique el sello configurado con [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Guarde el PDF resultante con [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddStampToSpecificPages(String inputFile, String imageFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindImage(imageFile);
    stamp->set_Pages(MakeArray<int32_t>({1}));
    stamp->SetOrigin(400, 40);
    stamp->SetImageSize(120, 60);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## Agregar sello de texto con estado de texto {#add-text-stamp-with-text-state}

Vincular texto de aprobación con formato y un TextState a una marca y aplicarla en (36, 700) con una rotación de 15 grados.

1. Cree el contenido de texto y el formato con [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/).
1. Configure la apariencia del texto mediante [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/).
1. Cree [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) y [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Vincule el texto de la sello formateado con [Stamp::BindLogo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindlogo/).
1. Establezca el estilo del texto de la marca de agua con [Stamp::BindTextState()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindtextstate/).
1. Establezca la colocación de la marca con [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Establezca rotación mediante [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) usando los valores de ejemplo.
1. Aplique la sello configurado con [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Guarde el PDF resultante con [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Facades/EncodingType.h>
#include <Aspose.PDF.Cpp/Facades/FontStyle.h>
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <drawing/color.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using namespace Aspose::Pdf::Text;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddTextStampWithTextState(String inputFile, String outputFile)
{
    auto text = MakeObject<FormattedText>(u"Approved by signing workflow", System::Drawing::Color::get_Blue(),
                                          System::Drawing::Color::get_LightGray(), FontStyle::HelveticaBold,
                                          EncodingType::Winansi, true, 14);
    auto textState = MakeObject<TextState>();
    textState->set_ForegroundColor(Aspose::Pdf::Color::get_DarkBlue());
    textState->set_FontSize(16);
    textState->set_FontStyle(FontStyles::Bold);

    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindLogo(text);
    stamp->BindTextState(textState);
    stamp->SetOrigin(36, 700);
    stamp->set_Rotation(15.0f);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```
