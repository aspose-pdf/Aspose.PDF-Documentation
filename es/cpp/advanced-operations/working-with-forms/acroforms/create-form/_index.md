---
title: Crear campos de formulario PDF en C++
linktitle: Crear AcroForm
type: docs
weight: 10
url: /es/cpp/create-form/
description: Crear campos de texto, casilla de verificación, opción, código de barras y firma no firmada en documentos PDF usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Crear campos rellenables de PDF y configurar su apariencia en C++
Abstract: Aprende cómo construir campos AcroForm con Aspose.PDF for C++. Los ejemplos añaden cuadros de texto, casillas de verificación, listas, botones de opción, un código de barras y un campo de firma sin firmar.
---

## Agregar un cuadro de texto

El origen construye el campo usando la página añadida pero llama a Form::Add(field, 1). Revise la asociación de página prevista al adaptar este ejemplo.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Agregar una página y crear un [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/) usando un [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/).
1. Establezca PartialName, Value, y [DefaultAppearance](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/defaultappearance/).
1. Configure un [Border](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/border/) con línea discontinua y colores de borde y fondo.
1. Agregue el campo a través de [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) usando el número de página 1.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/TextBoxField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DefaultAppearance.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/BorderStyle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Dash.h>
#include <Aspose.PDF.Cpp/Color.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Characteristics.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Forms;

void AddTextBoxField(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->Add();

    auto rectangle = MakeObject<Aspose::Pdf::Rectangle>(10, 200, 110, 220, true);
    auto textBoxField = MakeObject<TextBoxField>(page, rectangle);
    textBoxField->set_PartialName(String(u"textbox1"));
    textBoxField->set_Value(String(u"Text Box"));
    textBoxField->set_DefaultAppearance(
        MakeObject<DefaultAppearance>(String(u"Arial"), 10, Color::get_DarkBlue()->ToRgb()));

    auto border = MakeObject<Border>(textBoxField);
    border->set_Width(1);
    border->set_Style(BorderStyle::Dashed);
    border->set_Dash(MakeObject<Dash>(3, 3));
    textBoxField->set_Border(border);

    textBoxField->get_Characteristics()->set_Border(Color::get_Red()->ToRgb());
    textBoxField->get_Characteristics()->set_Background(Color::get_Yellow()->ToRgb());

    document->get_Form()->Add(textBoxField, 1);
    document->Save(outputFile);
}
```

## Añadir un campo de texto con varios widgets

El parámetro inputFile no se utiliza. Haga que Arial, Helvetica y Calibri estén disponibles para los ajustes de apariencia suministrados.

1. Cree un nuevo [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y agrega una página.
1. Cree tres rectángulos y tres objetos [DefaultAppearance](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/defaultappearance/).
1. Construye un [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/) a partir de los rectángulos y establece su nombre y valor.
1. Asigne una apariencia predeterminada diferente a cada widget.
1. Establezca el borde compartido y los colores, luego agregue el campo a [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) en la página 1.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/TextBoxField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DefaultAppearance.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/BorderStyle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Dash.h>
#include <Aspose.PDF.Cpp/Color.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Characteristics.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Text;

void AddTextBoxFieldNt(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->Add();

    auto rects =
        MakeArray<SharedPtr<Rectangle>>({ MakeObject<Aspose::Pdf::Rectangle>(10, 200, 110, 220, true),
                                         MakeObject<Aspose::Pdf::Rectangle>(10, 230, 110, 250, true),
                                         MakeObject<Aspose::Pdf::Rectangle>(10, 260, 110, 280, true) });

    auto defaultAppearances = MakeArray<SharedPtr<DefaultAppearance>>(
        { MakeObject<DefaultAppearance>(String(u"Arial"), 10, Color::get_DarkBlue()->ToRgb()),
         MakeObject<DefaultAppearance>(String(u"Helvetica"), 12, Color::get_DarkGreen()->ToRgb()),
         MakeObject<DefaultAppearance>(FontRepository::FindFont(String(u"Calibri")), 14,
                                       Color::get_DarkMagenta()->ToRgb()) });

    auto textBoxField = MakeObject<TextBoxField>(page, rects);
    textBoxField->set_PartialName(String(u"textbox1"));
    textBoxField->set_Value(String(u"Some text"));

    int index = 0;
    for (auto& widget : textBoxField)
    {
        widget->set_DefaultAppearance(defaultAppearances[index]);
        index++;
    }

    auto border = MakeObject<Border>(textBoxField);
    border->set_Width(1);
    border->set_Style(BorderStyle::Dashed);
    border->set_Dash(MakeObject<Dash>(3, 3));
    textBoxField->set_Border(border);

    textBoxField->get_Characteristics()->set_Border(Color::get_Red()->ToRgb());
    textBoxField->get_Characteristics()->set_Background(Color::get_Yellow()->ToRgb());

    document->get_Form()->Add(textBoxField, 1);
    document->Save(outputFile);

}
```

## Agregar una casilla de verificación

Esto crea un nuevo PDF y no usa inputFile.

1. Cree un nuevo [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y añade una página.
1. Construye un [CheckboxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/checkboxfield/) usando el rectángulo suministrado.
1. Establezca su color de fondo y estilo de caja circular.
1. Añada el campo a [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) en la página 1.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Characteristics.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/BoxStyle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/CheckboxField.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Text;

void AddCheckboxFieldToPdf(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->Add();

    auto checkbox =
        MakeObject<CheckboxField>(page, MakeObject<Aspose::Pdf::Rectangle>(50, 420, 100, 456, true));
    checkbox->get_Characteristics()->set_Background(Color::get_Aqua()->ToRgb());
    checkbox->set_Style(BoxStyle::Circle);

    document->get_Form()->Add(checkbox, 1);
    document->Save(outputFile);
}
```

## Agregar un cuadro combinado

El parámetro inputFile no se utiliza.

1. Cree un nuevo [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y agrega una página.
1. Cree un [ComboBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/comboboxfield/) en el rectángulo proporcionado.
1. Agregue opciones de rojo, amarillo, verde y azul.
1. Establezca Selected a 3 y añada el campo a [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) en la página 1.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ComboBoxField.h>
#include <Aspose.PDF.Cpp/Document.h>

#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

void AddComboBox(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->Add();

    auto combo =
        MakeObject<ComboBoxField>(page, MakeObject<Aspose::Pdf::Rectangle>(100, 440, 150, 456, true));
    combo->AddOption(String(u"Red"));
    combo->AddOption(String(u"Yellow"));
    combo->AddOption(String(u"Green"));
    combo->AddOption(String(u"Blue"));
    combo->set_Selected(3);

    document->get_Form()->Add(combo, 1);
    document->Save(outputFile);
}
```

## Agregar un cuadro de lista

El parámetro inputFile no se utiliza.

1. Cree un nuevo [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y agrega una página.
1. Cree un [ListBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/listboxfield/) y nómbralo list.
1. Añada opciones Rojo, Verde y Azul.
1. Añada el campo a [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) en la página 1.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ListBoxField.h>
#include <Aspose.PDF.Cpp/Document.h>

#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

void AddListBoxFieldToPdf(String inputFile, String outputFile)
{
        auto document = MakeObject<Document>(inputFile);
        auto page = document->get_Pages()->Add();

        auto listBox =
            MakeObject<ListBoxField>(page, MakeObject<Aspose::Pdf::Rectangle>(50, 650, 100, 700, true));
        listBox->set_PartialName(String(u"list"));
        listBox->AddOption(String(u"Red"));
        listBox->AddOption(String(u"Green"));
        listBox->AddOption(String(u"Blue"));

        document->get_Form()->Add(listBox, 1);
        document->Save(outputFile);
}
```

## Agregar opciones de botón de radio

El parámetro inputFile no se utiliza.

1. Cree un nuevo [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y agregar una página.
1. Cree un [RadioButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/radiobuttonfield/) para la página.
1. Añada dos opciones con rectángulos separados.
1. Agregue el campo a [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) en la página 1.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/RadioButtonField.h>
#include <Aspose.PDF.Cpp/Document.h>

#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;


void AddRadioButton(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto radio = MakeObject<RadioButtonField>(page);
    radio->AddOption(String(u"Option 1"), MakeObject<Aspose::Pdf::Rectangle>(100, 440, 120, 480, true));
    radio->AddOption(String(u"Option 2"), MakeObject<Aspose::Pdf::Rectangle>(140, 440, 160, 480, true));

    document->get_Form()->Add(radio, 1);
    document->Save(outputFile);
}
```

## Agregar un campo de código de barras

El parámetro inputFile no se utiliza.

1. Cree un nuevo [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y agrega una página.
1. Cree un [BarcodeField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/barcodefield/) y nómbralo Barcode1.
1. Llame [AddBarcode()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/barcodefield/) con el valor de muestra 1234567890.
1. Agregue el campo a [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) en la página 1.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/BarcodeField.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

void AddBarcodeField(String inputFile, String outputFile)
{
    {
        auto document = MakeObject<Document>(inputFile);
        auto page = document->get_Pages()->Add();

        auto barcode =
            MakeObject<BarcodeField>(page, MakeObject<Aspose::Pdf::Rectangle>(100, 400, 200, 440, true));
        barcode->set_PartialName(String(u"Barcode1"));
        barcode->AddBarcode(String(u"1234567890"));
        document->get_Form()->Add(barcode, 1);
        document->Save(outputFile);
    }
}
```

## Agregar un campo de firma sin firmar

Esto agrega un campo sin firmar; no aplica una firma criptográfica. Al igual que en el ejemplo del cuadro de texto, el constructor utiliza la página añadida mientras que Form::Add especifica la página 1.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Agregar una página y crear un [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) usando su rectángulo.
1. Establezca PartialName a Signature1.
1. Agregue el campo a través de [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) usando el número de página 1.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/SignatureField.h>
#include <Aspose.PDF.Cpp/Document.h>

#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

void AddSignatureField(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->Add();

    auto signatureField =
        MakeObject<SignatureField>(page, MakeObject<Aspose::Pdf::Rectangle>(100, 200, 200, 250, true));
    signatureField->set_PartialName(String(u"Signature1"));
    document->get_Form()->Add(signatureField, 1);
    document->Save(outputFile);
}
```
