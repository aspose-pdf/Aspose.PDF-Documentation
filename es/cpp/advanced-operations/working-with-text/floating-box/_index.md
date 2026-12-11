---
title: Utilice FloatingBox para el diseño PDF en C++
linktitle: Usando FloatingBox
type: docs
weight: 30
url: /es/cpp/floating-box/
description: Crea contenedores FloatingBox con bordes, columnas, colores de fondo, desplazamientos y alineación en PDF documentos usando C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Construye contenedores de texto flotante y diseños de columnas en C++
Abstract: Coloque texto dentro de contenedores FloatingBox con Aspose.PDF for C++. Configure los bordes, anchos de columna y espaciado, colores de fondo, posicionamiento absoluto y alineación horizontal y vertical.
---

Un FloatingBox agrupa párrafos dentro de un contenedor configurable. Úsalo para bloques de texto con bordes, diseños de columnas, fondos y contenido de página posicionado. Cada ejemplo a continuación crea un nuevo documento PDF.

## Antes de comenzar

Configura un proyecto C++ con Aspose.PDF for C++ y aplica tu licencia si está disponible. Los fragmentos son funciones independientes adaptadas de los ejemplos proporcionados: el encabezado del proyecto de ejemplo y la calificación de espacios de nombres se han eliminado, mientras que las operaciones PDF se conservan. Incluye los encabezados mostrados con cada función y llámala desde tu aplicación. Las funciones auxiliares, donde sea necesario, se incluyen en el mismo bloque.

Pase la ruta de destino PDF como `outputFile`. La mayoría de las funciones crean su propio texto y no usan `inputFile`; las excepciones que leen texto, imágenes o fuentes se describen a continuación. Asegúrese de que las fuentes nombradas en cada ejemplo estén disponibles.

Las principales API utilizadas aquí son [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/), [ColumnInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/columninfo/), [BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/), [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).

## Uso básico de FloatingBox

### Crear un contenedor de texto con borde

Crea un FloatingBox de 400 por 30 puntos con un borde verde oscuro, desactiva la repetición y añade un fragmento de texto antes de agregar el cuadro a los párrafos de la página.

1. Cree una página y un [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) de 400 por 30 puntos con un borde verde oscuro.
1. Desactivar la repetición de cajas, agregar un fragmento de texto a la caja y agregar la caja a los párrafos de la página.
1. Guarde el PDF en `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateAndAddFloatingBox(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto box = MakeObject<FloatingBox>(400, 30);
    box->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1.5f, Color::get_DarkGreen()));
    box->set_IsNeedRepeating(false);
    String phrase = String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce quam odio, "
                           u"sollicitudin ac mauris vel, suscipit pellentesque nisi.");
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(phrase));

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

## Compatibilidad multi-columna

### Fluir texto en tres columnas

Calcule los anchos de columna a partir del ancho de página, los márgenes y los espacios de 10 puntos. Configure tres columnas en un FloatingBox repetitivo y agregue diez copias del párrafo suministrado.

1. Cree una página y calcule los anchos de columna a partir del ancho de la página, los márgenes y los espacios de 10 puntos.
1. Configure un repetidor [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) con tres columnas y los anchos y espacios calculados.
1. Añada diez copias del párrafo a la caja y añade la caja a la página.
1. Guarde el PDF en `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/ColumnInfo.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void MultiColumnLayout(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_PageInfo()->set_Margin(MakeObject<MarginInfo>(36, 18, 36, 18));

    int columnCount = 3;
    int spacing = 10;
    double width = page->get_PageInfo()->get_Width() - page->get_PageInfo()->get_Margin()->get_Left() -
                   page->get_PageInfo()->get_Margin()->get_Right() - (columnCount - 1) * spacing;
    double columnWidth = width / 3;

    auto box = MakeObject<FloatingBox>();
    box->set_IsNeedRepeating(true);
    box->get_ColumnInfo()->set_ColumnWidths(String::Format(u"{0}", columnWidth) + String(u" ") +
                                            String::Format(u"{0}", columnWidth) + String(u" ") +
                                            columnWidth);
    box->get_ColumnInfo()->set_ColumnSpacing(String::Format(u"{0}", spacing));
    box->get_ColumnInfo()->set_ColumnCount(3);

    String phrase = String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce quam odio, "
                           u"sollicitudin ac mauris vel, suscipit pellentesque nisi.");
    for (int i = 0; i < 10; i++)
    {
        box->get_Paragraphs()->Add(MakeObject<TextFragment>(phrase));
    }

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

### Comienza cada párrafo en una columna

Utiliza la misma configuración de tres columnas y establece IsFirstParagraphInColumn en cada fragmento añadido para forzar el inicio de una columna.

1. Cree una página y configura un [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) repetitivo con tres columnas separadas por espacios de 10 puntos.
1. Habilite [IsFirstParagraphInColumn](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/) en cada fragmento antes de añadirlo a la caja.
1. Añada el cuadro a los párrafos de la página.
1. Guarde el PDF en `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/ColumnInfo.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void MultiColumnLayout2(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_PageInfo()->set_Margin(MakeObject<MarginInfo>(36, 18, 36, 18));

    int columnCount = 3;
    int spacing = 10;
    double width = page->get_PageInfo()->get_Width() - page->get_PageInfo()->get_Margin()->get_Left() -
                   page->get_PageInfo()->get_Margin()->get_Right() - (columnCount - 1) * spacing;
    double columnWidth = width / 3;

    auto box = MakeObject<FloatingBox>();
    box->set_IsNeedRepeating(true);
    box->get_ColumnInfo()->set_ColumnWidths(String::Format(u"{0}", columnWidth) + String(u" ") +
                                            String::Format(u"{0}", columnWidth) + String(u" ") +
                                            columnWidth);
    box->get_ColumnInfo()->set_ColumnSpacing(String::Format(u"{0}", spacing));
    box->get_ColumnInfo()->set_ColumnCount(3);

    String phrase = String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce quam odio, "
                           u"sollicitudin ac mauris vel, suscipit pellentesque nisi.");
    for (int i = 0; i < 10; i++)
    {
        auto text = MakeObject<TextFragment>(phrase);
        text->set_IsFirstParagraphInColumn(true);
        box->get_Paragraphs()->Add(text);
    }

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

## Antecedentes y posicionamiento

### Establecer un color de fondo

Crea una caja de 400 por 30 puntos con un fondo verde claro y la repetición desactivada.

1. Cree una página y un [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) de 400 por 30 puntos con un fondo verde claro.
1. Desactivar la repetición, agregar texto al cuadro y agregar el cuadro a los párrafos de la página.
1. Guarde el PDF en `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void BackgroundSupport(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto box = MakeObject<FloatingBox>(400, 30);
    box->set_BackgroundColor(Color::get_LightGreen());
    box->set_IsNeedRepeating(false);
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example")));

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

### Posicionar una caja con desplazamientos

Establezca Top a 45 y Left a 15, elija posicionamiento Absoluto y añada el cuadro con borde entre dos fragmentos de texto normales.

1. Cree un [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) con borde y agrega un fragmento de texto a él.
1. Establezca `Top` a 45, `Left` a 15, y el modo de posicionamiento a `Absolute`.
1. Inserte el cuadro entre dos fragmentos de texto en los párrafos de la página.
1. Guarde el PDF a `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/ParagraphPositioningMode.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void OffsetSupport(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto box = MakeObject<FloatingBox>(400, 30);
    box->set_Top(45);
    box->set_Left(15);
    box->set_PositioningMode(ParagraphPositioningMode::Absolute);
    box->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1.5f, Color::get_DarkGreen()));
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example 1")));

    page->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example 2")));
    page->get_Paragraphs()->Add(box);
    page->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example 3")));

    document->Save(outputFile);
}
```

### Alinear contenedores flotantes

Crea tres cajas con borde de 100 por 100 puntos alineadas a la derecha. Compara la alineación vertical inferior, central y superior.

1. Cree un [page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) y tres cajas con borde de 100 por 100 puntos con texto.
1. Alinea las cajas a la derecha y establece las alineaciones verticales en inferior, centro y superior, respectivamente.
1. Añada las tres cajas a los párrafos de la página.
1. Guarde el PDF a `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AlignTextToFloat(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto floatBox = MakeObject<FloatingBox>(100, 100);
    floatBox->set_VerticalAlignment(VerticalAlignment::Bottom);
    floatBox->set_HorizontalAlignment(HorizontalAlignment::Right);
    floatBox->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"FloatingBox_bottom")));
    floatBox->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Blue()));
    page->get_Paragraphs()->Add(floatBox);

    auto floatBox2 = MakeObject<FloatingBox>(100, 100);
    floatBox2->set_VerticalAlignment(VerticalAlignment::Center);
    floatBox2->set_HorizontalAlignment(HorizontalAlignment::Right);
    floatBox2->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"FloatingBox_center")));
    floatBox2->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Blue()));
    page->get_Paragraphs()->Add(floatBox2);

    auto floatBox3 = MakeObject<FloatingBox>(100, 100);
    floatBox3->set_VerticalAlignment(VerticalAlignment::Top);
    floatBox3->set_HorizontalAlignment(HorizontalAlignment::Right);
    floatBox3->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"FloatingBox_top")));
    floatBox3->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Blue()));
    page->get_Paragraphs()->Add(floatBox3);

    document->Save(outputFile);
}
```

## Temas de texto relacionados

- [Trabajando con texto](/pdf/es/cpp/working-with-text/)
- [Agregar texto a PDF en C++](/pdf/es/cpp/add-text-to-pdf-file/)
- [Agregar información sobre herramientas al texto PDF en C++](/pdf/es/cpp/pdf-tooltip/)
- [Reemplazar texto en PDF con C++](/pdf/es/cpp/replace-text-in-pdf/)
- [Rotar texto PDF en C++](/pdf/es/cpp/rotate-text-inside-pdf/)
- [Buscar y extraer PDF texto en C++](/pdf/es/cpp/search-and-get-text-from-pdf/)
- [Formato PDF Texto en C++](/pdf/es/cpp/text-formatting-inside-pdf/)

Para tipos y miembros adicionales, consulte el [Aspose.PDF for C++ API reference](https://reference.aspose.com/pdf/cpp/).
