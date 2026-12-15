---
title: Comparar documentos PDF en C++
linktitle: Comparar PDF
type: docs
weight: 130
url: /es/cpp/compare-pdf-documents/
description: Comparar páginas PDF y documentos completos en C++ con salida PDF lado a lado, informes gráficos y imágenes de diferencia PNG.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Encontrar PDF diferencias de página y documento en C++
Abstract: Aprenda cómo comparar páginas seleccionadas o documentos completos de PDF con Aspose.PDF for C++. Use comparaciones lado a lado, informes gráficos de PDF y imágenes PNG para revisar las diferencias.
---

Aspose.PDF for C++ proporciona APIs para comparar páginas seleccionadas de PDF o documentos completos. Use [SideBySidePdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/) para pares de páginas marcadas y [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) para diferencias basadas en imágenes e informes gráficos de PDF.

Los siguientes ejemplos aceptan rutas de archivos de entrada y salida. Configure su proyecto para incluir y enlazar Aspose.PDF for C++ y cree directorios de salida antes de ejecutar las funciones.

## Compare páginas y exporte imágenes de diferencias

Exporta las diferencias gráficas entre la primera página de cada PDF de entrada como una imagen PNG. El ejemplo también guarda una imagen de destino reconstruida.

1. Abra ambos PDFs de entrada como objetos [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) y selecciona la página 1 de cada documento.
1. Llame a [GetDifference()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) para obtener un objeto [ImagesDifference](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/).
1. Genera una imagen de diferencia con DifferenceToImage(), usando rojo para los cambios y blanco para el fondo.
1. Guarde la imagen de diferencia como PNG.
1. Obtén la imagen de destino con GetDestinationImage() y guárdala como PNG.
1. Libera el resultado de la comparación con Dispose().

```cpp

#include <iostream>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Comparison/GraphicalComparison/GraphicalPdfComparer.h>
#include <Aspose.PDF.Cpp/Comparison/GraphicalComparison/ImagesDifference.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparePdfWithGetDifferenceMethod(System::String inputFile1, System::String inputFile2,
    System::String diffOutputFile, System::String destinationOutputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto comparer = MakeObject<GraphicalPdfComparer>();
    auto imagesDifference = comparer->GetDifference(document1->get_Pages()->idx_get(1),
        document2->get_Pages()->idx_get(1));

    auto differenceImage = imagesDifference->DifferenceToImage(Color::get_Red(), Color::get_White());
    differenceImage->Save(diffOutputFile, System::Drawing::Imaging::ImageFormat::get_Png());
    auto destinationImage = imagesDifference->GetDestinationImage();
    destinationImage->Save(destinationOutputFile, System::Drawing::Imaging::ImageFormat::get_Png());
    imagesDifference->Dispose();

    std::cout << "Difference images saved to " << diffOutputFile << " and " << destinationOutputFile << std::endl;
}
```

## Comparar páginas específicas lado a lado

Comparar la primera página de cada PDF y guardar las páginas marcadas en un PDF de salida. Ambos documentos de entrada deben contener al menos una página.

Los índices de la colección de páginas comienzan en 1. Cambie los índices seleccionados para comparar otro par de páginas. Abra la salida en vista de dos páginas para inspeccionar el par lado a lado.

1. Abra ambos PDFs de entrada como objetos [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [SideBySideComparisonOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/).
1. Habilitar marcas de cambio adicionales y establecer [ComparisonMode](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/) a IgnoreSpaces.
1. Seleccione la página 1 de cada documento.
1. Pase las páginas seleccionadas, la ruta de salida y las opciones a [SideBySidePdfComparer::Compare()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/compare/).

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySideComparisonOptions.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySidePdfComparer.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparingSpecificPages(System::String inputFile1, System::String inputFile2, System::String outputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto options = MakeObject<SideBySideComparisonOptions>();
    options->set_AdditionalChangeMarks(true);
    options->set_ComparisonMode(ComparisonMode::IgnoreSpaces);

    SideBySidePdfComparer::Compare(document1->get_Pages()->idx_get(1),
        document2->get_Pages()->idx_get(1), outputFile, options);

    std::cout << "Specific pages comparison saved to " << outputFile << std::endl;
}
```

## Compare documentos completos PDF gráficamente

Genere un informe PDF que resalte las diferencias gráficas entre dos documentos. Configure la sensibilidad de la comparación, el color de resaltado y la resolución de renderizado antes de crear el informe.

1. Abra ambos PDFs de entrada como objetos [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/).
1. Establezca el umbral de comparación en 3,0 por ciento y el color de resaltado en azul.
1. Establezca una resolución de 300 ppp con [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/).
1. Llame a [CompareDocumentsToPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) con ambos documentos y la ruta del archivo de salida.

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Comparison/GraphicalComparison/GraphicalPdfComparer.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparePdfWithCompareDocumentsToPdfMethod(System::String inputFile1, System::String inputFile2,
    System::String outputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto comparer = MakeObject<GraphicalPdfComparer>();
    comparer->set_Threshold(3.0);
    comparer->set_Color(Color::get_Blue());
    comparer->set_Resolution(MakeObject<Devices::Resolution>(300));
    comparer->CompareDocumentsToPdf(document1, document2, outputFile);

    std::cout << "Graphical comparison saved to " << outputFile << std::endl;
}
```

## Compare documentos completos lado a lado

Compara dos archivos PDF página por página y guarda los resultados marcados en un único PDF. La salida alterna páginas del primer y segundo documento.

1. Abra ambos PDFs de entrada como objetos [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [SideBySideComparisonOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/).
1. Habilita marcas de cambio adicionales y establece [ComparisonMode](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/) a IgnoreSpaces.
1. Pase ambos documentos, la ruta de salida y las opciones a [SideBySidePdfComparer::Compare()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/compare/).
1. Abra el PDF resultante en vista de dos páginas para revisar las páginas correspondientes lado a lado.

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySideComparisonOptions.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySidePdfComparer.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparingEntireDocuments(System::String inputFile1, System::String inputFile2, System::String outputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto options = MakeObject<SideBySideComparisonOptions>();
    options->set_AdditionalChangeMarks(true);
    options->set_ComparisonMode(ComparisonMode::IgnoreSpaces);

    SideBySidePdfComparer::Compare(document1, document2, outputFile, options);

    std::cout << "Entire document comparison saved to " << outputFile << std::endl;
}
```
