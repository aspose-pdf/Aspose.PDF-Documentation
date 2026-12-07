---
title: Agregar descripciones emergentes al texto PDF en C++
linktitle: PDF Descripción emergente
type: docs
weight: 20
url: /es/cpp/pdf-tooltip/
description: Agregar descripciones emergentes al texto PDF buscado y mostrar un campo de texto oculto al pasar el cursor usando campos y acciones de formulario en C++
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Crear descripciones emergentes de texto PDF y campos al pasar el cursor en C++
Abstract: Utiliza los resultados de búsqueda de texto para colocar campos de formulario interactivos sobre el texto PDF. Los ejemplos establecen descripciones emergentes de botones y añaden acciones de mostrar y ocultar a un campo de texto de solo lectura.
---

Crea descripciones emergentes de texto PDF con campos de formulario posicionados sobre el texto coincidente. Estos ejemplos generan un PDF de una página, lo guardan y lo vuelven a abrir para obtener los límites del texto, y luego añaden los campos interactivos. El comportamiento de las descripciones emergentes y del paso del ratón depende de que el visor PDF admita campos de formulario y acciones.

## Antes de comenzar

Configura un proyecto C++ con Aspose.PDF for C++ y aplica tu licencia si está disponible. Los fragmentos son funciones independientes adaptadas de los ejemplos suministrados: el encabezado del proyecto de ejemplo y la calificación de espacio de nombres se han eliminado, mientras que las operaciones PDF se conservan. Incluye los encabezados mostrados con cada función y llámala desde tu aplicación. Las funciones auxiliares, donde sea necesario, se incluyen en el mismo bloque.

Pasa la ruta de destino PDF como `outputFile`. La mayoría de las funciones crean su propio texto y no usan `inputFile`; las excepciones que leen texto, imágenes o fuentes se describen a continuación. Asegúrate de que las fuentes nombradas en cada ejemplo estén disponibles.

Las principales API usadas aquí son [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/), [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/), [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/), [HideAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/hideaction/).

## Información sobre herramientas de texto

### Agregar descripciones emergentes al texto buscado

Buscar el texto generado en todas las páginas y crear objetos ButtonField sobre los rectángulos coincidentes. Establecer AlternateName al texto corto o largo del tooltip y agregar los campos a la página 1, que es la única página creada por este ejemplo.

1. Cree y guardar un PDF de una página que contenga las frases a buscar.
1. Vuelva a abrir el PDF y use [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) para encontrar ambas frases en todo el documento.
1. Cree un [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) sobre cada coincidencia, establezca su `AlternateName` al texto de información emergente, y añada los campos a la página 1.
1. Guarde el PDF en `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Forms;

void AddToolTipToSearchedText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add()->get_Paragraphs()->Add(
        MakeObject<TextFragment>(String(u"Move the mouse cursor here to display a tooltip")));
    document->get_Pages()->idx_get(1)->get_Paragraphs()->Add(
        MakeObject<TextFragment>(String(u"Move the mouse cursor here to display a very long tooltip")));
    document->Save(outputFile);
    document->Dispose();

    document = MakeObject<Document>(outputFile);
    auto absorber =
        MakeObject<TextFragmentAbsorber>(String(u"Move the mouse cursor here to display a tooltip"));
    document->get_Pages()->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        auto field = MakeObject<ButtonField>(fragment->get_Page(), fragment->get_Rectangle());
        field->set_AlternateName(String(u"Tooltip for text."));
        document->get_Form()->Add(field, 1);
    }

    absorber = MakeObject<TextFragmentAbsorber>(
        String(u"Move the mouse cursor here to display a very long tooltip"));
    document->get_Pages()->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        auto field = MakeObject<ButtonField>(fragment->get_Page(), fragment->get_Rectangle());
        field->set_AlternateName(String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit,") +
                                 String(u" sed do eiusmod tempor incididunt ut labore et dolore magna") +
                                 String(u" aliqua. Ut enim ad minim veniam, quis nostrud exercitation") +
                                 String(u" ullamco laboris nisi ut aliquip ex ea commodo consequat.") +
                                 String(u" Duis aute irure dolor in reprehenderit in voluptate velit") +
                                 String(u" esse cillum dolore eu fugiat nulla pariatur. Excepteur sint") +
                                 String(u" occaecat cupidatat non proident, sunt in culpa qui officia") +
                                 String(u" deserunt mollit anim id est laborum."));
        document->get_Form()->Add(field, 1);
    }

    document->Save(outputFile);
    document->Dispose();
}
```

### Mostrar un bloque de texto oculto al pasar el cursor

Busque la frase generada y use su primera coincidencia como el rectángulo desencadenante. Añada un TextBoxField oculto y de solo lectura en la página 1 en (100, 700, 220, 740), luego adjunte objetos HideAction a los eventos OnEnter y OnExit del botón para mostrar y ocultar el campo.

1. Cree y guarde un PDF de una página que contenga la frase desencadenante.
1. Reabra el PDF, busque la frase con [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/), y use la primera coincidencia como el rectángulo desencadenante.
1. Añada un [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/) oculto y de solo lectura a la página 1 y coloque un [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) sobre la coincidencia.
1. Adjunte [HideAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/hideaction/) objetos a los `OnEnter` y `OnExit` eventos del botón para mostrar y ocultar el cuadro de texto.
1. Guarde el PDF en `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Characteristics.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DefaultAppearance.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/TextBoxField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/HideAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <drawing/color.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Annotations;
using Aspose::Pdf::Color;

void CreateHiddenTextBlock(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add()->get_Paragraphs()->Add(
        MakeObject<TextFragment>(String(u"Move the mouse cursor here to display floating text")));
    document->Save(outputFile);

    document->Dispose();

    document = MakeObject<Document>(outputFile);
    auto absorber =
        MakeObject<TextFragmentAbsorber>(String(u"Move the mouse cursor here to display floating text"));
    document->get_Pages()->Accept(absorber);
    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);

    auto floatingField = MakeObject<TextBoxField>(
        fragment->get_Page(), MakeObject<Aspose::Pdf::Rectangle>(100.0, 700.0, 220.0, 740.0, false));
    floatingField->set_Value(String(u"This is the \"floating text field\"."));
    floatingField->set_ReadOnly(true);
    floatingField->set_Flags(floatingField->get_Flags() | AnnotationFlags::Hidden);
    floatingField->set_PartialName(String(u"FloatingField_1"));
    floatingField->set_DefaultAppearance(
        MakeObject<DefaultAppearance>(String(u"Helv"), 10, System::Drawing::Color::get_Blue()));
    floatingField->get_Characteristics()->set_Background(System::Drawing::Color::get_Cyan());
    floatingField->get_Characteristics()->set_Border(System::Drawing::Color::get_Blue());
    floatingField->set_Border(MakeObject<Border>(floatingField));
    floatingField->get_Border()->set_Width(1);
    floatingField->set_Multiline(true);

    document->get_Form()->Add(floatingField, 1);

    auto buttonField = MakeObject<ButtonField>(fragment->get_Page(), fragment->get_Rectangle());
    buttonField->get_Actions()->set_OnEnter(MakeObject<HideAction>(floatingField, false));
    buttonField->get_Actions()->set_OnExit(MakeObject<HideAction>(floatingField));

    document->get_Form()->Add(buttonField, 1);
    document->Save(outputFile);
    document->Dispose();
}
```

## Temas de texto relacionados

- [Trabajando con texto](/pdf/es/cpp/working-with-text/)
- [Agregar texto a PDF en C++](/pdf/es/cpp/add-text-to-pdf-file/)
- [Usar FloatingBox para PDF diseño en C++](/pdf/es/cpp/floating-box/)
- [Reemplazar texto en PDF con C++](/pdf/es/cpp/replace-text-in-pdf/)
- [Rotar PDF texto en C++](/pdf/es/cpp/rotate-text-inside-pdf/)
- [Buscar y extraer PDF texto en C++](/pdf/es/cpp/search-and-get-text-from-pdf/)
- [Formatear PDF texto en C++](/pdf/es/cpp/text-formatting-inside-pdf/)

Para tipos y miembros adicionales, consulte el [Aspose.PDF for C++ API reference](https://reference.aspose.com/pdf/cpp/).
