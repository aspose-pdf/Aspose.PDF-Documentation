---
title: Extraire le texte de fichiers PDF à plusieurs colonnes en C++
linktitle: Extraction de texte à partir de PDF à plusieurs colonnes
type: docs
weight: 30
url: /fr/cpp/text-extraction-from-multi-column-pdf/
description: Explorez la réduction de la taille de police et les paramètres d'échelle d'extraction pour le texte dans les mises en page à colonnes multiples PDF avec Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ajustez l'extraction de texte pour les mises en page à colonnes multiples PDF en C++
Abstract: Explorez la réduction de la taille de police et la mise en forme Pure avec un facteur d'échelle pour l'extraction de texte PDF dans Aspose.PDF for C++. Les exemples montrent les deux approches, mais l'ordre d'extraction doit être revu pour chaque document d'entrée.
---

## Extraire le texte après réduction des tailles de police

Ajuster les tailles des fragments de texte en mémoire avant d’extraire le texte à partir d’un document rechargé.

Cette technique modifie le document intermédiaire. Révisez l’ordre d’extraction pour votre entrée ; l’exemple ne garantit pas un ordre correct des colonnes.

1. Ouvrez l’PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) et traiter toutes les pages.
1. Multiplier la taille de police de chaque fragment par reduceRatio.
1. Enregistrez le document modifié dans un flux mémoire à l’aide de [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Recharger le document à partir du flux et le traiter avec [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/).
1. Écrivez le texte extrait dans le fichier de sortie.

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


void ExtractTextReduceFont(String inputFile, String outputFile, float reduceRatio)
{
    auto document = MakeObject<Document>(inputFile);
    auto fragmentAbsorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->Accept(fragmentAbsorber);
    for (auto& fragment : fragmentAbsorber->get_TextFragments()) {
        fragment->get_TextState()
            ->set_FontSize((fragment->get_TextState()->get_FontSize() * reduceRatio));
    }

    auto stream = MakeObject<System::IO::MemoryStream>();
    document->Save(stream);
    auto document2 = MakeObject<Document>(stream);
    auto textAbsorber = MakeObject<TextAbsorber>();
    document2->get_Pages()->Accept(textAbsorber);
    System::IO::File::WriteAllText(outputFile, textAbsorber->get_Text());
}
```

## Extraire le texte avec un facteur d’échelle

Configurer le formatage en texte pur et un facteur d’échelle sans modifier explicitement les fragments de texte.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/) et un [TextExtractionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/) avec un formatage en texte pur.
1. Définissez ScaleFactor à reduceRatio et assigner les options d'extraction.
1. Traiter toutes les pages.
1. Écrivez le texte extrait dans le fichier de sortie.

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextExtractionOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


void ExtractTextScaleFactor(String inputFile, String outputFile, float reduceRatio)
{
    auto document = MakeObject<Document>(inputFile);
    auto textAbsorber = MakeObject<TextAbsorber>();
    auto extractionOptions = MakeObject<TextExtractionOptions>(TextExtractionOptions::TextFormattingMode::Pure);
    extractionOptions->set_ScaleFactor(reduceRatio);
    textAbsorber->set_ExtractionOptions(extractionOptions);
    document->get_Pages()->Accept(textAbsorber);
    System::IO::File::WriteAllText(outputFile, textAbsorber->get_Text());
}
```
