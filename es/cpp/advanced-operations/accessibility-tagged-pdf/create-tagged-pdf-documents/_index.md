---
title: Crear documentos PDF etiquetados en C++
linktitle: Crear Tagged PDF
type: docs
weight: 10
url: /es/cpp/create-tagged-pdf/
description: Crear PDFs etiquetados en C++ con encabezados, figuras, formularios, tablas de contenido, etiquetado automático y validación PDF/UA.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Construir la estructura Tagged PDF y validar PDF/UA en C++
Abstract: Aprende a crear contenido PDF etiquetado con Aspose.PDF for C++, incluyendo encabezados, párrafos, figuras, campos de formulario y tablas de contenido. Los ejemplos también demuestran el etiquetado automático y la validación PDF/UA-1.
---

Utilice Aspose.PDF for C++ para construir un árbol de estructura lógica para el contenido de PDF, establecer los metadatos de idioma y título, y asociar el contenido visible con los elementos de estructura. Esta página cubre la creación de documentos etiquetados, el estilo de texto, imágenes, campos de formulario, tablas de contenido, etiquetado automático y validación.

## Crear un PDF simple etiquetado

Crea un documento con un encabezado y un párrafo en el árbol de estructura lógica.

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y obtén su [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) con [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. Establezca el título del documento y el idioma con [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) y [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. Cree un título y un párrafo con [CreateHeaderElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) y [CreateParagraphElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. Establezca su texto y adjúntalos a [get_RootElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) con [AppendChild()](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/element/).
1. Guarde el documento con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void CreateTaggedPdfDocumentSimple(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    auto rootElement = taggedContent->get_RootElement();

    taggedContent->SetTitle(u"Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");

    auto mainHeader = taggedContent->CreateHeaderElement();
    mainHeader->SetText(u"Main Header");

    auto paragraphElement = taggedContent->CreateParagraphElement();
    paragraphElement->SetText(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aenean nec lectus ac sem faucibus imperdiet. Sed ut erat ac magna ullamcorper hendrerit. Cras pellentesque libero semper, gravida magna sed, luctus leo.");

    rootElement->AppendChild(mainHeader, true);
    rootElement->AppendChild(paragraphElement, true);
    document->Save(outputFile);
}
```

## Crear un PDF etiquetado con comillas en línea

Combina spans y una cita resaltada dentro de un párrafo.

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y obtener su [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) con [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. Establezca el título del documento y el idioma con [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) y [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. Cree un encabezado de nivel uno y un párrafo.
1. Establezca la fuente y los márgenes del párrafo.
1. Cree spans en línea y una cita con [CreateSpanElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) y [CreateQuoteElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. Aplique formato en negrita y cursiva a la cita a través de [StructureTextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/structuretextstate/).
1. Agrega los elementos en línea al párrafo, luego agrega el encabezado y el párrafo a la raíz.
1. Guarde el documento con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/ILSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureTextState.h>
#include <Aspose.PDF.Cpp/Tagged/PositionSettings.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;
using namespace Aspose::Pdf::Text;

void CreateTaggedPdfDocumentAdv(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    auto rootElement = taggedContent->get_RootElement();

    taggedContent->SetTitle(u"Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");

    auto header1 = taggedContent->CreateHeaderElement(1);
    header1->SetText(u"Header Level 1");

    auto paragraphWithQuotes = taggedContent->CreateParagraphElement();
    paragraphWithQuotes->get_StructureTextState()->set_Font(FontRepository::FindFont(u"Arial"));

    auto positionSettings = MakeObject<PositionSettings>();
    positionSettings->set_Margin(MakeObject<MarginInfo>(10, 5, 10, 5));
    paragraphWithQuotes->AdjustPosition(positionSettings);

    auto spanElement1 = taggedContent->CreateSpanElement();
    spanElement1->SetText(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aenean nec lectus ac sem faucibus imperdiet. Sed ut erat ac magna ullamcorper hendrerit. ");

    auto quoteElement = taggedContent->CreateQuoteElement();
    quoteElement->SetText(u"Sed vulputate, quam sed lacinia luctus, ipsum nibh fringilla purus.");
    quoteElement->get_StructureTextState()->set_FontStyle(FontStyles::Bold | FontStyles::Italic);

    auto spanElement2 = taggedContent->CreateSpanElement();
    spanElement2->SetText(u" Sed non consectetur elit.");

    paragraphWithQuotes->AppendChild(spanElement1, true);
    paragraphWithQuotes->AppendChild(quoteElement, true);
    paragraphWithQuotes->AppendChild(spanElement2, true);

    rootElement->AppendChild(header1, true);
    rootElement->AppendChild(paragraphWithQuotes, true);
    document->Save(outputFile);
}
```

## Establecer los idiomas del documento y del elemento

Definir los metadatos del documento e identificar el idioma de cada párrafo multilingüe.

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y obtén su [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) con [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. Establezca el título del documento y el idioma con [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) y [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. Cree un encabezado de nivel uno.
1. Cree párrafos que contengan texto en inglés, alemán, francés y español.
1. Establezca el idioma en cada [StructureElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/structureelement/) y añádalo al nivel raíz.
1. Guarde el documento con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void SetLanguageAndTitle(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    taggedContent->SetTitle(u"Example Tagged Document");
    taggedContent->SetLanguage(u"en-US");

    auto header = taggedContent->CreateHeaderElement(1);
    header->SetText(u"Phrase on different languages");
    taggedContent->get_RootElement()->AppendChild(header, true);

    {
        auto paragraph = taggedContent->CreateParagraphElement();
        paragraph->SetText(u"Hello, World!");
        paragraph->set_Language(u"en-US");
        taggedContent->get_RootElement()->AppendChild(paragraph, true);
    }
    {
        auto paragraph = taggedContent->CreateParagraphElement();
        paragraph->SetText(u"Hallo Welt!");
        paragraph->set_Language(u"de-DE");
        taggedContent->get_RootElement()->AppendChild(paragraph, true);
    }
    {
        auto paragraph = taggedContent->CreateParagraphElement();
        paragraph->SetText(u"Bonjour le monde!");
        paragraph->set_Language(u"fr-FR");
        taggedContent->get_RootElement()->AppendChild(paragraph, true);
    }
    {
        auto paragraph = taggedContent->CreateParagraphElement();
        paragraph->SetText(u"Hola Mundo!");
        paragraph->set_Language(u"es-ES");
        taggedContent->get_RootElement()->AppendChild(paragraph, true);
    }

    document->Save(outputFile);
}
```

## Texto etiquetado de estilo

Aplicar tamaño de fuente, color y estilo de fuente a un párrafo etiquetado.

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y obtén su [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) con [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. Establezca el título del documento y el idioma con [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) y [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. Cree un párrafo y añádelo a la raíz.
1. Establezca su [StructureTextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/structuretextstate/) en texto rojo cursivo de 18 puntos.
1. Establezca el texto del párrafo.
1. Guarde el documento con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureTextState.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>

using namespace Aspose::Pdf::Text;
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void AddStyle(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();

    taggedContent->SetTitle(u"Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");

    auto paragraphElement = taggedContent->CreateParagraphElement();
    taggedContent->get_RootElement()->AppendChild(paragraphElement, true);

    paragraphElement->get_StructureTextState()->set_FontSize(18.0f);
    paragraphElement->get_StructureTextState()->set_ForegroundColor(Color::get_Red());
    paragraphElement->get_StructureTextState()->set_FontStyle(FontStyles::Italic);
    paragraphElement->SetText(u"Red italic text.");

    document->Save(outputFile);
}
```

## Posicionar un párrafo etiquetado

Ajusta los márgenes de los párrafos y los indicadores de diseño a través de PositionSettings.

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y obtén su [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) con [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. Establezca el título del documento y el idioma con [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) y [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. Cree un párrafo, establece su texto y añádelo a la raíz.
1. Cree PositionSettings y configurar márgenes, alineación y banderas de paginación.
1. Aplique los ajustes de posición con AdjustPosition().
1. Guarde el documento con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>
#include <Aspose.PDF.Cpp/Tagged/PositionSettings.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void AdjustPosition(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();

    taggedContent->SetTitle(u"Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");

    auto paragraph = taggedContent->CreateParagraphElement();
    taggedContent->get_RootElement()->AppendChild(paragraph, true);
    paragraph->SetText(u"Text.");

    auto positionSettings = MakeObject<PositionSettings>();
    auto marginInfo = MakeObject<MarginInfo>();
    marginInfo->set_Left(300);
    marginInfo->set_Top(20);
    marginInfo->set_Right(0);
    marginInfo->set_Bottom(0);
    positionSettings->set_Margin(marginInfo);
    positionSettings->set_HorizontalAlignment(HorizontalAlignment::None);
    positionSettings->set_VerticalAlignment(VerticalAlignment::None);
    positionSettings->set_IsFirstParagraphInColumn(false);
    positionSettings->set_IsKeptWithNext(false);
    positionSettings->set_IsInNewPage(false);
    positionSettings->set_IsInLineParagraph(false);
    paragraph->AdjustPosition(positionSettings);

    document->Save(outputFile);
}
```

## Agregar una figura etiquetada

Inserte una imagen con una descripción alternativa, título y etiqueta personalizada.

Proporcione un archivo de imagen existente. Las descripciones de ejemplo son marcadores de posición; reemplácelas con descripciones de su imagen.

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y obtén su [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) con [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. Establezca el título del documento y el idioma con [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) y [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. Cree un [FigureElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/figureelement/) con [CreateFigureElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) y añádelo a la raíz.
1. Establezca el texto alternativo, el título y la etiqueta personalizada.
1. Cargue la imagen de imageFile con SetImage().
1. Configure los márgenes de la imagen y aplique AdjustPosition().
1. Guarde el documento con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/IllustrationElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>
#include <Aspose.PDF.Cpp/Tagged/PositionSettings.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void IllustrateStructureElements(System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();

    taggedContent->SetTitle(u"Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");

    auto figure1 = taggedContent->CreateFigureElement();
    taggedContent->get_RootElement()->AppendChild(figure1, true);
    figure1->set_AlternativeText(u"Figure One");
    figure1->set_Title(u"Image 1");
    figure1->SetTag(u"Fig1");
    figure1->SetImage(imageFile, 300);

    auto positionSettings = MakeObject<PositionSettings>();
    auto marginInfo = MakeObject<MarginInfo>();
    marginInfo->set_Left(50);
    marginInfo->set_Top(20);
    positionSettings->set_Margin(marginInfo);
    figure1->AdjustPosition(positionSettings);

    document->Save(outputFile);
}
```

## Etiquetar un campo de formulario de firma

Asociar un campo de firma con un elemento de formulario en el árbol de estructura.

Este ejemplo crea un campo de firma; no firma el documento.

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y obtén su [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) con [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. Añada una página y crea un [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) dentro de un rectángulo.
1. Establezca su nombre parcial y nombre alternativo.
1. Agregue el campo al formulario del documento.
1. Cree un elemento de estructura de formulario con [CreateFormElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) y establece su texto alternativo.
1. Asocia el campo con el elemento usando Tag() y agrega el elemento a la raíz.
1. Guarde el documento con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/SignatureField.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/IllustrationElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;
using namespace Aspose::Pdf::Forms;

void CreatePdfWithTaggedFormField(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto taggedContent = document->get_TaggedContent();
    auto rootElement = taggedContent->get_RootElement();

    auto signatureField = MakeObject<SignatureField>(page, MakeObject<Rectangle>(50, 50, 100, 100, true));
    signatureField->set_PartialName(u"Signature1");
    signatureField->set_AlternateName(u"signature 1");

    auto formFields = document->get_Form();
    formFields->Add(System::StaticCast<Field>(signatureField));

    auto form = taggedContent->CreateFormElement();
    form->set_AlternativeText(u"form 1");
    form->Tag(signatureField);
    rootElement->AppendChild(form, true);

    document->Save(outputFile);
}
```

## Crear una tabla de contenido etiquetada

Conectar una entrada del índice al encabezado en la estructura del documento.

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y obtén su [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) con [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. Establezca el idioma del documento con [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. Añada una página de tabla de contenidos y asigna TocInfo.
1. Cree un elemento de estructura de tabla de contenidos con [CreateTOCElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) y añadirlo a la raíz.
1. Añada una página de contenido y un encabezado de nivel uno.
1. Cree un elemento de tabla de contenidos con [CreateTOCIElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/),, agregar la entrada del encabezado a la página de tabla de contenidos y referenciar el encabezado con AddRef().
1. Guarde el documento con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/TOCInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/GroupingElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void CreatePdfWithTocPage(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto content = document->get_TaggedContent();
    auto rootElement = content->get_RootElement();
    content->SetLanguage(u"en-US");

    auto tocPage = document->get_Pages()->Add();
    tocPage->set_TocInfo(MakeObject<TocInfo>());

    auto tocElement = content->CreateTOCElement();
    rootElement->AppendChild(tocElement, true);

    document->get_Pages()->Add();

    auto header = content->CreateHeaderElement(1);
    header->SetText(u"1. Header");
    rootElement->AppendChild(header, true);

    auto toci = content->CreateTOCIElement();
    tocElement->AppendChild(toci, true);
    header->AddEntryToTocPage(tocPage, toci);
    toci->AddRef(header);

    document->Save(outputFile);
}
```

## Crear una tabla de contenidos con entradas anidadas

Enlazar un título del índice a un encabezado e incluir los subencabezados como entradas de lista anidadas.

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y obtén su [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) con [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/).
1. Establezca el idioma del documento y cree una página de tabla de contenidos con un título visible.
1. Cree un elemento de tabla de contenido y asocia el título de la página con un encabezado usando LinkTocPageTitleToHeaderElement().
1. Añada el primer encabezado y su elemento de la tabla de contenidos.
1. Cree una lista de entradas de subencabezado con [CreateListElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) y [CreateListLIElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/).
1. Agregue cada subtítulo a la página del índice y enlaza su entrada con AddRef().
1. Añade la lista al primer elemento del índice y agrega un segundo encabezado y elemento del índice.
1. Guarde el documento con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/TOCInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/GroupingElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureTextState.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;
using namespace Aspose::Pdf::Text;

void CreatePdfWithTocPageAdvanced(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto content = document->get_TaggedContent();
    auto rootElement = content->get_RootElement();
    content->SetLanguage(u"en-US");

    auto tocPage = document->get_Pages()->Add();
    tocPage->set_TocInfo(MakeObject<TocInfo>());
    tocPage->get_TocInfo()->set_Title(MakeObject<TextFragment>(u"Table of Contents"));

    auto tocElement = content->CreateTOCElement();
    auto headerForTocPageTitle = content->CreateHeaderElement(1);
    tocElement->LinkTocPageTitleToHeaderElement(tocPage, headerForTocPageTitle);

    rootElement->AppendChild(headerForTocPageTitle, true);
    rootElement->AppendChild(tocElement, true);

    document->get_Pages()->Add();

    auto header = content->CreateHeaderElement(1);
    header->SetText(u"1. Header");
    rootElement->AppendChild(header, true);

    auto toci = content->CreateTOCIElement();
    tocElement->AppendChild(toci, true);
    header->AddEntryToTocPage(tocPage, toci);
    toci->AddRef(header);

    auto listElement = content->CreateListElement();
    for (int i = 1; i < 4; i++) {
        auto li = content->CreateListLIElement();
        listElement->AppendChild(li, true);

        auto subHeader = content->CreateHeaderElement(2);
        subHeader->get_StructureTextState()->set_FontSize(14.0f);
        subHeader->set_Language(u"en-US");
        subHeader->SetText(String::Format(u"1.{0} subheader ", i));
        subHeader->AddEntryToTocPage(tocPage, li);
        li->AddRef(subHeader);

        auto p = content->CreateParagraphElement();
        p->SetText(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit.");
        p->set_Language(u"en-US");

        rootElement->AppendChild(subHeader, true);
        rootElement->AppendChild(p, true);
    }
    toci->AppendChild(listElement, true);

    auto header2 = content->CreateHeaderElement(1);
    header2->SetText(u"2. Header");
    rootElement->AppendChild(header2, true);

    auto toci2 = content->CreateTOCIElement();
    tocElement->AppendChild(toci2, true);
    header2->AddEntryToTocPage(tocPage, toci2);
    toci2->AddRef(header2);

    document->Save(outputFile);
}
```

## Convertir a PDF/UA con etiquetado automático

Habilitar el etiquetado automático al convertir un PDF existente a PDF/UA-1.

El ejemplo usa ConvertErrorAction::Delete, que puede eliminar objetos que no pueden ser convertidos. Revise el registro de conversión y valide la salida; la finalización de la función no establece la conformidad PDF/UA.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/) con logFile, PDF_UA_1 y ConvertErrorAction::Delete.
1. Cree [AutoTaggingSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf/autotaggingsettings/), habilitar el etiquetado automático, y seleccionar el reconocimiento automático de encabezados.
1. Asigne la configuración de etiquetas a las opciones de conversión.
1. Llame a [Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) y guarde el resultado con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/AutoTaggingSettings.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/PdfFormatConversionOptions.h>
#include <Aspose.PDF.Cpp/PdfToMarkdown/MarkdownOptions/HeadingRecognitionStrategy.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void ConvertToPdfUaWithAutomaticTagging(System::String inputFile, System::String outputFile, System::String logFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto options = MakeObject<PdfFormatConversionOptions>(
    logFile, PdfFormat::PDF_UA_1, ConvertErrorAction::Delete);

    auto autoTaggingSettings = MakeObject<AutoTaggingSettings>();
    autoTaggingSettings->set_EnableAutoTagging(true);
    autoTaggingSettings->set_HeadingRecognitionStrategy(HeadingRecognitionStrategy::Auto);
    options->set_AutoTaggingSettings(autoTaggingSettings);

    document->Convert(options);
    document->Save(outputFile);
}
```

## Validar un PDF etiquetado contra PDF/UA-1

Verifique un documento de entrada y escriba el informe de validación en un archivo de registro.

Un resultado falso indica que el documento no pasó la validación. Redactar un informe o completar la función no significa que la entrada sea conforme.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Llame a [Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) con logFile y PdfFormat::PDF_UA_1.
1. Imprima el resultado booleano devuelto.
1. Revise el informe de validación en busca de fallas reportadas.

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void ValidateTaggedPdf(System::String inputFile, System::String logFile)
{
    auto document = MakeObject<Document>(inputFile);
    bool isValid = document->Validate(logFile, PdfFormat::PDF_UA_1);
    std::cout << "Is Valid: " << isValid << std::endl;
}
```
