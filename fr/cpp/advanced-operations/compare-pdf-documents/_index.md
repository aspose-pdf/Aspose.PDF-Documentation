---
title: Comparer des documents PDF en C++
linktitle: Comparer PDF
type: docs
weight: 130
url: /fr/cpp/compare-pdf-documents/
description: Comparer des pages PDF et des documents entiers en C++ avec une sortie PDF côte à côte, des rapports graphiques et des images de différence PNG.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Trouver les différences de page et de document PDF en C++
Abstract: Découvrez comment comparer des pages sélectionnées ou des documents PDF entiers à l’aide d’Aspose.PDF for C++++. Utilisez des comparaisons côte à côte, des rapports PDF graphiques et des images PNG pour examiner les différences.
---

Aspose.PDF for C++ fournit des API permettant de comparer des pages PDF sélectionnées ou des documents entiers. Utilisez [SideBySidePdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/) pour les paires de pages marquées et [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) pour les différences basées sur les images et les rapports graphiques PDF.

Les exemples suivants acceptent des chemins de fichiers d'entrée et de sortie. Configurez votre projet pour inclure et lier Aspose.PDF en C++ et créez les répertoires de sortie avant d'exécuter les fonctions.

## Comparer les pages et exporter les images de différences

Exporter les différences graphiques entre la première page de chaque PDF d'entrée sous forme d'une image PNG. L'exemple enregistre également une image de destination reconstructrice.

1. Ouvrez les deux PDF d'entrée en tant qu'objets [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) et sélectionner la page 1 de chaque document.
1. Appelez [GetDifference()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) pour obtenir un objet [ImagesDifference](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/).
1. Générez une image de différence avec DifferenceToImage(), en utilisant le rouge pour les modifications et le blanc pour l'arrière-plan.
1. Enregistrez l'image de différence au format PNG.
1. Récupérez l'image de destination avec GetDestinationImage() et l'enregistrer au format PNG.
1. Libérer le résultat de la comparaison avec Dispose().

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

## Comparaison côte à côte de pages spécifiques

Comparer la première page de chaque PDF et enregistrer les pages marquées dans un PDF de sortie. Les deux documents d'entrée doivent contenir au moins une page.

Les index de collection de pages commencent à 1. Modifiez les index sélectionnés pour comparer une autre paire de pages. Ouvrez la sortie en vue double page afin d’inspecter la paire côte à côte.

1. Ouvrez les deux fichiers PDF d’entrée comme objets [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [SideBySideComparisonOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/).
1. Activez les marques de modification supplémentaires et définissez [ComparisonMode](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/) sur IgnoreSpaces.
1. Sélectionnez la page 1 de chaque document.
1. Transmettez les pages sélectionnées, le chemin de sortie et les options à [SideBySidePdfComparer::Compare()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/compare/).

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

## Comparer graphiquement les documents PDF complets

Générer un rapport PDF qui met en évidence les différences graphiques entre deux documents. Configurer la sensibilité de la comparaison, la couleur de surbrillance et la résolution d'affichage avant de créer le rapport.

1. Ouvrez les deux fichiers PDF d'entrée en tant qu'objets [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/).
1. Définissez le seuil de comparaison à 3,0 % et la couleur de surbrillance en bleu.
1. Définissez une résolution de 300 dpi avec [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/).
1. Appelez [CompareDocumentsToPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) avec les deux documents et le chemin du fichier de sortie.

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

## Comparer les documents entiers côte à côte

Comparez deux fichiers PDF page par page et enregistrez les résultats marqués dans un seul PDF. La sortie alterne les pages du premier et du second document.

1. Ouvrez les deux PDF d'entrée comme objets [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez [SideBySideComparisonOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/).
1. Activez les marques de modification supplémentaires et définissez [ComparisonMode](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/) sur IgnoreSpaces.
1. Passez les deux documents, le chemin de sortie et les options à [SideBySidePdfComparer::Compare()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/compare/).
1. Ouvrez le PDF résultant en vue à deux pages afin de vérifier les pages correspondantes côte à côte.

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
