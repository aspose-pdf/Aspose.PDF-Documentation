---
title: Trabaje con operadores PDF en C++
linktitle: Trabajando con operadores
type: docs
weight: 80
url: /es/cpp/operators/
description: Utilice operadores PDF para agregar imágenes, eliminar instrucciones gráficas seleccionadas y dibujar XForms reutilizables con Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Controlar los flujos de contenido PDF y reutilizar XForms en C++
Abstract: Aprende a manipular los flujos de contenido de página con Aspose.PDF for C++. Los ejemplos colocan una imagen con operadores de estado gráfico y transformación, eliminan operadores seleccionados de pintura de trazado y dibujan una imagen dos veces mediante un XForm reutilizable.
---

PDF operadores son instrucciones en un flujo de contenido que controlan cómo se pintan el texto, las imágenes y los gráficos vectoriales. Aspose.PDF for C++ expone estas instrucciones a través de la colección Contents de la página y clases en el espacio de nombres Aspose::Pdf::Operators.

Utiliza operadores cuando necesites un control directo sobre las instrucciones de dibujo y transformaciones. Los siguientes ejemplos modifican la primera página de un PDF existente. Cada función acepta una ruta de entrada PDF y una ruta de salida PDF.

## Añadir una imagen con operadores PDF

Este ejemplo carga PDFOperators.jpg del mismo directorio que el PDF de entrada y lo agrega a los recursos de la primera página. Luego añade operadores para pintar la imagen.

GSave conserva el estado gráfico actual, ConcatenateMatrix escala y posiciona la imagen, Do pinta el recurso de imagen con nombre, y GRestore restaura el estado anterior. La matriz especifica una colocación de 100 por 100 traducida a (100, 100) en el sistema de coordenadas actual.

1. Abra el PDF de entrada con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Abra PDFOperators.jpg como un flujo de archivo.
1. Obtenga la primera página y agrega la imagen a su colección [Resources.Images](https://reference.aspose.com/pdf/cpp/aspose.pdf/resources/get_images/).
1. Añade [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) para preservar el estado gráfico.
1. Agregue [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/) para establecer la escala y posición de la imagen.
1. Añade [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) con el nombre del recurso de imagen devuelto.
1. Añada [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) para restaurar el estado gráfico.
1. Guarde el PDF de salida con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) y cierra el flujo de imagen.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <system/collections/list.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void AddImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto image = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"PDFOperators.jpg"));
    auto page = document->get_Pages()->idx_get(1);
    auto name = page->get_Resources()->get_Images()->Add(image);
    page->get_Contents()->Add(MakeObject<GSave>());
    page->get_Contents()->Add(MakeObject<ConcatenateMatrix>(100, 0, 0, 100, 100, 100));
    page->get_Contents()->Add(MakeObject<Do>(name));
    page->get_Contents()->Add(MakeObject<GRestore>());
    document->Save(outputFile);
    image->Close();
}
```

## Eliminar los operadores gráficos seleccionados

Este ejemplo recopila los operadores Stroke, ClosePathStroke y Fill del flujo de contenido de la primera página y los elimina después de la enumeración. Recopilar primero los operadores evita modificar la colección mientras se itera sobre ella.

El ejemplo elimina solo estos tipos de operadores del flujo de contenido de la página. No elimina recursos de imagen, no edita XForms de forma recursiva, ni cubre cada operador de trazado de rutas. Revise el resultado con respecto al documento fuente porque permanecen otras instrucciones en el flujo.

1. Abra la entrada PDF con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenga la primera página [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/) de la colección.
1. Cree una lista para contener los objetos [Operator](https://reference.aspose.com/pdf/cpp/aspose.pdf/operator/) a eliminar.
1. Itera a través del flujo de contenido y recopila los operadores [Stroke](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/stroke/), [ClosePathStroke](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/closepathstroke/), y [Fill](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/fill/).
1. Llame a [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/delete/) para eliminar los operadores recopilados de [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/).
1. Guarde el PDF actualizado con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <system/collections/list.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void RemoveGraphics(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto contents = document->get_Pages()->idx_get(1)->get_Contents();
    auto removed = MakeObject<System::Collections::Generic::List<SharedPtr<Operator>>>();
    for (auto& item : contents)
    {
        if (System::ExplicitCast<Stroke>(item)
            || System::ExplicitCast<ClosePathStroke>(item)
            || System::ExplicitCast<Fill>(item))
            removed->Add(item);
    }
    contents->Delete(removed);
    document->Save(outputFile);
}
```

## Dibuja un XForm reutilizable en una página

Un XForm es un XObject de formulario cuyo flujo de contenido puede ser pintado más de una vez. Este ejemplo crea un XForm que contiene sample-cover.jpg y lo dibuja dos veces en la primera página.

El archivo de imagen debe estar en el mismo directorio que el PDF de entrada. Una matriz dentro del formulario escala la imagen a 200 por 200 unidades. Los operadores de página luego trasladan el formulario a (100, 500) y (100, 300), reutilizando el mismo recurso de formulario.

1. Abra el PDF de entrada con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y el flujo de imagen sample-cover.jpg.
1. Obtenga la primera página y su colección [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/).
1. Inserte [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) antes del contenido de la página existente y añada [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) después de él para aislar su estado gráfico.
1. Añada [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) para las nuevas operaciones de dibujo.
1. Cree un [XForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/) con [XForm::CreateNewForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/createnewform/) y regístrelo en la colección [Resources.Forms](https://reference.aspose.com/pdf/cpp/aspose.pdf/resources/get_forms/) de la página.
1. Agregue la imagen a los recursos del formulario con [XImageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/add/).
1. Agregue [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/), [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/), [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/), y [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) al flujo de contenido del formulario.
1. Dibuje el formulario en cada posición con una secuencia separada de [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/), [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/), [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/), y [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/).
1. Restaurar el estado gráfico de la página.
1. Guarde la salida PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) y cerrar el flujo de imágenes.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;


void DrawXForm(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto image = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample-cover.jpg"));
    auto page = document->get_Pages()->idx_get(1);
    auto contents = page->get_Contents();
    contents->Insert(1, MakeObject<GSave>());
    contents->Add(MakeObject<GRestore>());
    contents->Add(MakeObject<GSave>());
    auto form = XForm::CreateNewForm(page, document);
    page->get_Resources()->get_Forms()->Add(form);
    form->get_Contents()->Add(MakeObject<GSave>());
    form->get_Contents()->Add(MakeObject<ConcatenateMatrix>(200, 0, 0, 200, 0, 0));
    auto name = form->get_Resources()->get_Images()->Add(image);
    form->get_Contents()->Add(MakeObject<Do>(name));
    form->get_Contents()->Add(MakeObject<GRestore>());
    for (int y : {500, 300})
    {
        contents->Add(MakeObject<GSave>());
        contents->Add(MakeObject<ConcatenateMatrix>(1, 0, 0, 1, 100, y));
        contents->Add(MakeObject<Do>(form->get_Name()));
        contents->Add(MakeObject<GRestore>());
    }
    contents->Add(MakeObject<GRestore>());
    document->Save(outputFile);
    image->Close();
}
```

