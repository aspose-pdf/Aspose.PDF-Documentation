---
title: Comparar documentos PDF em C++
linktitle: Comparar PDF
type: docs
weight: 130
url: /pt/cpp/compare-pdf-documents/
description: Comparar páginas PDF e documentos inteiros em C++ com saída PDF lado a lado, relatórios gráficos e imagens de diferenças em PNG.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Encontrar diferenças de página e documento PDF em C++
Abstract: Aprenda a comparar páginas selecionadas ou documentos PDF inteiros com Aspose.PDF for C++. Utilize comparações lado a lado, relatórios PDF gráficos e imagens PNG para revisar as diferenças.
---

Aspose.PDF for C++ fornece APIs para comparar páginas PDF selecionadas ou documentos inteiros. Utilize [SideBySidePdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/) para pares de páginas marcadas e [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) para diferenças baseadas em imagens e relatórios PDF gráficos.

Os exemplos a seguir aceitam caminhos de arquivos de entrada e saída. Configure seu projeto para incluir e vincular Aspose.PDF for C++ e crie diretórios de saída antes de executar as funções.

## Comparar páginas e exportar imagens de diferença

Exportar as diferenças gráficas entre a primeira página de cada PDF de entrada como uma imagem PNG. O exemplo também salva uma imagem de destino reconstruída.

1. Abra ambos os PDFs de entrada como objetos [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie um [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) e selecionar a página 1 de cada documento.
1. Chame [GetDifference()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) para obter um objeto [ImagesDifference](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/).
1. Gere uma imagem de diferença com DifferenceToImage(), usando vermelho para as alterações e branco para o fundo.
1. Salve a imagem de diferença como PNG.
1. Recupere a imagem de destino com GetDestinationImage() e salvá-la como PNG.
1. Liberar o resultado da comparação com Dispose().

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

Comparar a primeira página de cada PDF e salvar as páginas marcadas em um PDF de saída. Ambos os documentos de entrada devem conter pelo menos uma página.

Os índices de coleção de páginas começam em 1. Altere os índices selecionados para comparar outro par de páginas. Abra a saída na visualização em duas páginas para inspecionar o par lado a lado.

1. Abra ambos os PDFs de entrada como objetos [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie [SideBySideComparisonOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/).
1. Habilitar marcações adicionais de alteração e definir [ComparisonMode](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/) como IgnoreSpaces.
1. Selecione a página 1 de cada documento.
1. Passe as páginas selecionadas, o caminho de saída e as opções para [SideBySidePdfComparer::Compare()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/compare/).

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

## Comparar documentos completos do PDF graficamente

Gerar um relatório do PDF que destaca as diferenças gráficas entre dois documentos. Configure a sensibilidade da comparação, a cor de destaque e a resolução de renderização antes de criar o relatório.

1. Abra ambos os PDFs de entrada como objetos [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie um [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/).
1. Defina o limiar de comparação para 3,0 por cento e a cor de destaque para azul.
1. Defina uma resolução de 300 dpi com [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/).
1. Chame [CompareDocumentsToPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) com ambos os documentos e o caminho do arquivo de saída.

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

## Comparar documentos inteiros lado a lado

Compare dois arquivos PDF página por página e salve os resultados marcados em um único PDF. A saída alterna páginas do primeiro e do segundo documento.

1. Abra ambos os PDFs de entrada como objetos [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie [SideBySideComparisonOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/).
1. Habilite marcas de alteração adicionais e defina [ComparisonMode](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/) como IgnoreSpaces.
1. Passe ambos os documentos, o caminho de saída e as opções para [SideBySidePdfComparer::Compare()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/compare/).
1. Abra o PDF resultante na visualização de duas páginas para revisar as páginas correspondentes lado a lado.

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
