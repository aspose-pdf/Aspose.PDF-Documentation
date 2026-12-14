---
title: Agregar acciones de envío de formularios PDF en C++
linktitle: Publicar formularios
type: docs
weight: 60
url: /es/cpp/posting-form/
description: Agregar un botón de envío o configurar una SubmitFormAction explícita en un PDF usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Configurar botones de envío PDF y destinos de envío en C++
Abstract: Aprenda cómo agregar controles de envío de formularios con Aspose.PDF for C++. Un ejemplo usa FormEditor, mientras que otro adjunta un SubmitFormAction a un campo de botón.
---

Agregar un botón de envío o configurar una SubmitFormAction explícita en un PDF usando Aspose.PDF for C++.

## Añadir un botón de envío con FormEditor

La URL localhost es un objetivo de envío de muestra. Crear el PDF no envía el formulario; el envío depende de la activación en un visor compatible con PDF y de un endpoint disponible.

1. Cree [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) con las rutas de entrada y salida.
1. Llame a [AddSubmitBtn()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) con el nombre del botón, página 1, leyenda, URL de destino y rectángulo.
1. Guarde el PDF editado.

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>

using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::FormEditor;
void AddSubmitButton(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>(inputFile, outputFile);
    editor->AddSubmitBtn(String(u"submitbutton"), 1, String(u"Submit"),
        String(u"http://localhost/testing/show"), 100, 450, 150, 475);
    editor->Save();
}
```

## Adjunta una acción de envío a un botón

El ejemplo conserva http://localhost:3000/submit como un punto final de muestra local. Adáptelo a la aplicación receptora; el fragmento no inicia un servidor ni realiza una presentación.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un [SubmitFormAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/submitformaction/) y establezca su URL mediante [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/).
1. Establezca los indicadores ExportFormat y SubmitCoordinates.
1. Cree un [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) en la página 1, establezca su nombre y leyenda, y asigne OnActivated.
1. Agregue el botón a [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) en la página 1.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/RadioButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/SubmitFormAction.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>

#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Forms;


void AddSubmitAction(String inputFile, String outputFile)
{

    auto document = MakeObject<Document>(inputFile);
    auto submitAction = MakeObject<SubmitFormAction>();
    submitAction->set_Url(MakeObject<FileSpecification>(String(u"http://localhost:3000/submit")));
    submitAction->set_Flags(SubmitFormAction::ExportFormat | SubmitFormAction::SubmitCoordinates);

    auto submitButton = MakeObject<ButtonField>(
        document->get_Pages()->idx_get(1),
        MakeObject<Aspose::Pdf::Rectangle>(10, 10, 100, 40));
    submitButton->set_PartialName(String(u"SubmitButton"));
    submitButton->set_Value(String(u"Submit"));
    submitButton->set_OnActivated(submitAction);

    document->get_Form()->Add(submitButton, 1);
    document->Save(outputFile);
}
```
