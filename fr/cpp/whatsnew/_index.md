---
title: Quoi de neuf
linktitle: Quoi de neuf
type: docs
weight: 10
url: /fr/cpp/whatsnew/
description: Examinons les principaux points de la version Aspose.PDF for C++, notamment les nouveaux formats de conversion, la gestion des images, les formulaires et les améliorations d'exécution.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.8
TechArticle: false
AlternativeHeadline: Principaux points de la version Aspose.PDF for C++
Abstract: Découvrez les mises à jour choisies pour les versions C++ de la 21.4 à la 26.10, incluant la conversion Markdown et RTF, l'accessibilité, la sécurité des documents, les annotations et la comparaison de PDF. Les notes de version contiennent l'historique complet des modifications.
---

Cette page met en avant certaines nouvelles fonctionnalités introduites dans Aspose.PDF for C++. Les versions comprises entre 25.3 et 26.10 ont été examinées afin d’identifier les nouvelles fonctions ; les versions ne contenant que des correctifs, des améliorations de performances ou des mises à jour de la base de code sont exclues de ces synthèses. Pour consulter l’historique complet des modifications, voir les notes de publication de [Aspose.PDF for C++, ](https://releases.aspose.com/pdf/cpp/release-notes/)..

## Quoi de neuf dans Aspose.PDF 26.10

Préserver les symboles spéciaux littéraux pendant la génération de PDF

Contrôlez le traitement des espaces réservés avec `Page::ProcessSpecialSymbols`. Désactivez-le pour conserver des séquences telles que `$p` et `$P` comme du texte littéral.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <system/string.h>

namespace LiteralSpecialSymbolsExamples
{
    using namespace System;
    using namespace Aspose::Pdf;
    using namespace Aspose::Pdf::Text;

    void PreserveLiteralSpecialSymbols(String outputFile)
    {
        auto document = MakeObject<Document>();
        auto page = document->get_Pages()->Add();

        // Disable placeholder processing before adding generated content.
        page->set_ProcessSpecialSymbols(false);
        page->get_Paragraphs()->Add(MakeObject<TextFragment>(
            u"Literal placeholders: $p and $P"));
        page->get_Paragraphs()->Add(MakeObject<TextFragment>(
            u"Page $p of $P"));

        // Both sequences remain literal text in the saved PDF.
        document->Save(outputFile);
    }
}
```

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <system/string.h>

namespace LiteralSpecialSymbolsExamples
{
    using namespace System;
    using namespace Aspose::Pdf;
    using namespace Aspose::Pdf::Text;

    void ProcessSpecialSymbolPlaceholders(String outputFile)
    {
        auto document = MakeObject<Document>();
        for (int i = 1; i <= 2; ++i)
        {
            auto page = document->get_Pages()->Add();
            // Processing is enabled by default; set it explicitly for comparison.
            page->set_ProcessSpecialSymbols(true);
            page->get_Paragraphs()->Add(MakeObject<TextFragment>(
                u"Page $p of $P"));
        }

        // Expected text: "Page 1 of 2" and "Page 2 of 2".
        document->Save(outputFile);
    }
}
```

## Quoi de neuf dans Aspose.PDF 26.9

Préserver le formatage de soulignement et de suppression dans la conversion de PDF vers PPTX

Reconnaître le formatage de soulignement et de barré avec `PptxSaveOptions::RecognizeUnderlineAndStrikeout`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PptxSaveOptions.h>
#include <system/string.h>

namespace PdfToPptxTextDecorationExamples
{
    using namespace System;
    using namespace Aspose::Pdf;

    void ConvertPdfToPptxRecognizeTextDecoration(String inputFile, String outputFile)
    {
        // Use a PDF containing underlined and struck-out text as input.
        auto document = MakeObject<Document>(inputFile);
        auto options = MakeObject<PptxSaveOptions>();

        // Export slide content as editable elements rather than page images.
        options->set_SlidesAsImages(false);
        // Recognize underline and strikeout lines as text formatting.
        options->set_RecognizeUnderlineAndStrikeout(true);

        document->Save(outputFile, options);
    }
}
```

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PptxSaveOptions.h>
#include <system/string.h>

namespace PdfToPptxTextDecorationExamples
{
    using namespace System;
    using namespace Aspose::Pdf;

    void ConvertPdfToPptxWithoutTextDecorationRecognition(String inputFile, String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto options = MakeObject<PptxSaveOptions>();
        options->set_SlidesAsImages(false);

        // Disable interpretation of underline and strikeout lines as text styles.
        // This does not request removal of those lines from the exported slide.
        options->set_RecognizeUnderlineAndStrikeout(false);

        // Use the same input and a different .pptx output to compare both settings.
        document->Save(outputFile, options);
    }
}
```

Résoudre les noms des fichiers intégrés

Résoudre les noms de fichiers intégrés avec `FileSpecification::GetFileName()`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/console.h>
#include <system/string.h>

namespace ResolveEmbeddedFileNamesExamples
{
    using namespace System;
    using namespace Aspose::Pdf;

    void ListResolvedEmbeddedFileNames(String inputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto embeddedFiles = document->get_EmbeddedFiles();
        if (embeddedFiles->get_Count() == 0)
        {
            Console::WriteLine(u"The PDF contains no document-level embedded files.");
            return;
        }

        for (const auto& file : embeddedFiles)
        {
            // Resolve UnicodeName, Name, or the embedded-file collection key.
            // With no fallback and empty names disabled, a name is generated
            // when no usable name is available.
            String resolvedName = file->GetFileName(String::Empty, false);
            Console::WriteLine(u"Resolved embedded file name: {0}", resolvedName);
        }
    }
}
```

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/console.h>
#include <system/string.h>

namespace ResolveEmbeddedFileNamesExamples
{
    using namespace System;
    using namespace Aspose::Pdf;

    void ResolveEmbeddedFileNamesWithOptions(String inputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto embeddedFiles = document->get_EmbeddedFiles();
        if (embeddedFiles->get_Count() == 0)
        {
            Console::WriteLine(u"The PDF contains no document-level embedded files.");
            return;
        }

        int index = 0;
        for (const auto& file : embeddedFiles)
        {
            ++index;
            // A fallback is used only when no stored name can be resolved.
            String fallback = String::Format(u"attachment-{0}.bin", index);
            String resolvedName = file->GetFileName(fallback, false);
            Console::WriteLine(u"Name with fallback: {0}", resolvedName);

            // Allow an empty result when a name source explicitly contains
            // an empty string and no non-empty name is available.
            String emptyAllowedName = file->GetFileName(String::Empty, true);
            if (String::IsNullOrEmpty(emptyAllowedName))
            {
                Console::WriteLine(u"The resolved name is empty when empty names are allowed.");
            }
            else
            {
                Console::WriteLine(u"Name with empty names allowed: {0}", emptyAllowedName);
            }
        }
    }
}
```

## Ce qui est nouveau dans Aspose.PDF 26.8

Prise en charge de l’orientation EXIF JPEG

Respecter l’orientation EXIF lors du chargement des images JPEG.

## Ce qui est nouveau dans Aspose.PDF 26.7

Résultats de comparaison PDF côte à côte

Récupérer les résultats de comparaison de documents et de pages à partir de `SideBySidePdfComparer::Compare()`, y compris la détection de modifications et les différences détaillées.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySideComparisonOptions.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySidePdfComparer.h>
#include <Aspose.PDF.Cpp/Comparison/Diff/DiffOperation.h>
#include <system/collections/list.h>
#include <system/console.h>

namespace SideBySideComparisonResultsExamples
{
    using namespace System;
    using namespace Aspose::Pdf;
    using namespace Aspose::Pdf::Comparison;

    void CompareDocumentsAndReadResults(String firstInputFile, String secondInputFile, String outputFile)
    {
        auto first = MakeObject<Document>(firstInputFile);
        auto second = MakeObject<Document>(secondInputFile);
        auto options = MakeObject<SideBySideComparisonOptions>();
        options->set_AdditionalChangeMarks(true);
        auto result = SideBySidePdfComparer::Compare(first, second, outputFile, options);
        Console::WriteLine(u"Documents have changes: {0}", result->get_HasChanges());

        // The outer list is indexed by compared page pair, starting at zero.
        auto pageDifferences = result->get_FullChanges();
        for (int index = 0; index < pageDifferences->get_Count(); ++index)
        {
            Console::WriteLine(u"Compared page pair: {0}", index + 1);
            auto differences = pageDifferences->idx_get(index);
            if (differences == nullptr)
            {
                continue;
            }
            for (const auto& difference : differences)
            {
                Console::WriteLine(difference->ToString());
            }
        }

        // Per-document lists expose the changes associated with each side.
        auto firstChanges = result->get_FirstDocChanges();
        auto secondChanges = result->get_SecondDocChanges();
        Console::WriteLine(u"First document page-result entries: {0}", firstChanges->get_Count());
        Console::WriteLine(u"Second document page-result entries: {0}", secondChanges->get_Count());
    }
}
```

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySideComparisonOptions.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySidePdfComparer.h>
#include <Aspose.PDF.Cpp/Comparison/Diff/DiffOperation.h>
#include <system/collections/list.h>
#include <system/console.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/exceptions.h>

namespace SideBySideComparisonResultsExamples
{
    using namespace System;
    using namespace Aspose::Pdf;
    using namespace Aspose::Pdf::Comparison;

    void ComparePagesAndReadResults(String firstInputFile, int firstPageNumber, String secondInputFile, int secondPageNumber, String outputFile)
    {
        auto first = MakeObject<Document>(firstInputFile);
        auto second = MakeObject<Document>(secondInputFile);
        auto options = MakeObject<SideBySideComparisonOptions>();
        options->set_AdditionalChangeMarks(true);
        // PageCollection indexes are one-based.
        if (firstPageNumber < 1 || firstPageNumber > first->get_Pages()->get_Count()
            || secondPageNumber < 1 || secondPageNumber > second->get_Pages()->get_Count())
        {
            throw ArgumentOutOfRangeException(u"pageNumber");
        }

        auto result = SideBySidePdfComparer::Compare(
            first->get_Pages()->idx_get(firstPageNumber),
            second->get_Pages()->idx_get(secondPageNumber), outputFile, options);
        Console::WriteLine(u"Pages have changes: {0}", result->get_HasChanges());
        Console::WriteLine(u"First page changes: {0}", result->get_FirstPageChanges()->get_Count());
        Console::WriteLine(u"Second page changes: {0}", result->get_SecondPageChanges()->get_Count());

        for (const auto& difference : result->get_FullChanges())
        {
            Console::WriteLine(u"Operation: {0}; text: {1}",
                static_cast<int>(difference->get_Operation()), difference->get_Text());
        }
    }
}
```

## Ce qu'il y a de neuf dans Aspose.PDF 26.3

Méthodes de mise à jour de la collection de pages

Utilisez les nouvelles méthodes `PageCollection::BeginUpdate()` et `EndUpdate()`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <system/string.h>

namespace PageCollectionUpdateMethodsExamples
{
    using namespace System;
    using namespace Aspose::Pdf;
    using namespace Aspose::Pdf::Text;

    void BatchAddPages(String outputFile)
    {
        auto document = MakeObject<Document>();
        auto pages = document->get_Pages();

        // Suspend page-cache recalculation during the group of additions.
        pages->BeginUpdate();
        try
        {
            // Four pages also keep this example within evaluation-mode limits.
            for (int i = 1; i <= 4; ++i)
            {
                auto page = pages->Add();
                page->get_Paragraphs()->Add(MakeObject<TextFragment>(
                    String::Format(u"Batch-created page {0}", i)));
            }
        }
        catch (...)
        {
            pages->EndUpdate();
            throw;
        }

        // Restore normal cache recalculation before saving.
        pages->EndUpdate();
        document->Save(outputFile);
    }
}
```

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/exceptions.h>
#include <system/string.h>

namespace PageCollectionUpdateMethodsExamples
{
    using namespace System;
    using namespace Aspose::Pdf;

    void BatchDeleteEvenPages(String inputFile, String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto pages = document->get_Pages();
        int originalCount = pages->get_Count();
        if (originalCount < 2)
        {
            throw ArgumentException(u"The input PDF must contain at least two pages.");
        }

        pages->BeginUpdate();
        try
        {
            // Page numbers are one-based. Delete backwards to preserve the
            // original indexes of the pages that have not yet been processed.
            int lastEvenPage = originalCount - originalCount % 2;
            for (int pageNumber = lastEvenPage; pageNumber >= 2; pageNumber -= 2)
            {
                pages->Delete(pageNumber);
            }
        }
        catch (...)
        {
            pages->EndUpdate();
            throw;
        }

        pages->EndUpdate();
        // Use a separate output path to preserve the original PDF.
        document->Save(outputFile);
    }
}
```

## Quoi de neuf dans Aspose.PDF 26.2

Conversion RTF en PDF

Convertir des documents RTF directement en PDF à l’aide de `RtfLoadOptions`.

Le Aspose.PDF pour le package NuGet C++ 26.10.0 lacks a header required by these examples, so both are disabled in the sample project.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/RTF/RtfConverter.h>
#include <system/string.h>

namespace RtfToPdfConversionExamples
{
    using namespace System;
    using namespace Aspose::Pdf;

    void ConvertRtfFileToPdf(String inputFile, String outputFile)
    {
        // Specify RTF loading explicitly; no intermediate format is required.
        auto options = MakeObject<RtfLoadOptions>();
        auto document = MakeObject<Document>(inputFile, options);

        // Use a .pdf output path different from the source .rtf path.
        document->Save(outputFile);
    }
}
```

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/RTF/RtfConverter.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace RtfToPdfConversionExamples
{
    using namespace System;
    using namespace Aspose::Pdf;

    void ConvertRtfStreamToPdf(String inputFile, String outputFile)
    {
        auto input = System::IO::File::OpenRead(inputFile);
        try
        {
            // The stream overload also accepts RtfLoadOptions directly.
            auto options = MakeObject<RtfLoadOptions>();
            auto document = MakeObject<Document>(input, options);
            document->Save(outputFile);
        }
        catch (...)
        {
            input->Close();
            throw;
        }

        // Keep the source stream open until conversion and saving finish.
        input->Close();
    }
}
```

Suppression complète des objets de texte invisibles

Détecter et supprimer le texte invisible avec `TextFragmentAbsorber`, y compris le texte masqué par son indicateur d’invisibilité, son mode de rendu ou sa couleur de premier plan entièrement transparente.

Utilisez `remove_hidden_text_in.pdf` à partir du dépôt d’exemples pour tester les deux exemples. Les exemples inspectent chaque page. L’assistant partagé détecte le rendu invisible, le drapeau d’invisibilité et le texte entièrement transparent à remplissage uniquement ; il préserve le texte doté d’une bordure dessinée visible.

Bibliothèque partagée : `invisible-text-object-deletion/invisible-text-check.h`. Enregistrez ce fichier à côté des exemples qui l’utilisent.

```cpp
#pragma once

#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/Text/TextRenderingMode.h>

namespace InvisibleTextObjectDeletionExamples
{
    inline bool IsInvisibleText(const System::SharedPtr<Aspose::Pdf::Text::TextFragment>& fragment)
    {
        using Aspose::Pdf::Text::TextRenderingMode;
        auto state = fragment->get_TextState();
        if (state->get_Invisible() || state->get_RenderingMode() == TextRenderingMode::Invisible)
        {
            return true;
        }

        // A transparent fill does not hide a visible stroked outline.
        auto mode = state->get_RenderingMode();
        auto foreground = state->get_ForegroundColor();
        return mode == TextRenderingMode::FillText
            && foreground != nullptr && foreground->get_A() == 0;
    }
}
```

```cpp
#include "invisible-text-check.h"
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <system/console.h>

namespace InvisibleTextObjectDeletionExamples
{
    using namespace System;
    using namespace Aspose::Pdf;
    using namespace Aspose::Pdf::Text;

    void DetectInvisibleText(String inputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        int total = 0;
        for (int pageNumber = 1; pageNumber <= document->get_Pages()->get_Count(); ++pageNumber)
        {
            auto absorber = MakeObject<TextFragmentAbsorber>();
            document->get_Pages()->idx_get(pageNumber)->Accept(absorber);
            int count = 0;
            for (const auto& fragment : absorber->get_TextFragments())
            {
                if (IsInvisibleText(fragment))
                {
                    ++count;
                }
            }
            // Report counts without exposing potentially sensitive text.
            Console::WriteLine(u"Page {0}: {1} invisible text fragments", pageNumber, count);
            total += count;
        }
        Console::WriteLine(u"Total invisible text fragments: {0}", total);
    }
}
```

```cpp
#include "invisible-text-check.h"
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <system/console.h>
#include <vector>

namespace InvisibleTextObjectDeletionExamples
{
    using namespace System;
    using namespace Aspose::Pdf;
    using namespace Aspose::Pdf::Text;

    void RemoveInvisibleTextObjects(String inputFile, String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        int removed = 0;
        for (int pageNumber = 1; pageNumber <= document->get_Pages()->get_Count(); ++pageNumber)
        {
            auto absorber = MakeObject<TextFragmentAbsorber>();
            document->get_Pages()->idx_get(pageNumber)->Accept(absorber);
            auto fragments = absorber->get_TextFragments();

            // Collect first so removal does not invalidate enumeration.
            std::vector<SharedPtr<TextFragment>> invisibleFragments;
            for (const auto& fragment : fragments)
            {
                if (IsInvisibleText(fragment))
                {
                    invisibleFragments.push_back(fragment);
                }
            }

            for (const auto& fragment : invisibleFragments)
            {
                // Remove the fragment from both the collection and the document.
                fragments->Remove(fragment);
                ++removed;
            }
        }

        // Save a new PDF; use an output path different from the input path.
        document->Save(outputFile);
        Console::WriteLine(u"Removed invisible text fragments: {0}", removed);
    }
}
```

## Quoi de neuf dans Aspose.PDF 26.1

API de chargement et de conversion RTF

Les API `RtfLoadOptions` et `RtfConverter` ont été ajoutées avant l’annonce de la fonctionnalité de conversion RTF dans la version 26.2.

Dans Aspose.PDF for C++ 26.10.0, `RtfConverter::ToPdf` est interne et non exporté. Le projet d’exemple désactive également l’exemple `RtfLoadOptions` car le package NuGet ne comporte pas d’en-tête requis.

```cpp
//#include <Aspose.PDF.Cpp/Document.h>
//#include <Aspose.PDF.Cpp/RTF/RtfConverter.h>
//#include <system/io/file.h>
//#include <system/io/file_stream.h>
//#include <system/string.h>
//
//namespace RtfLoadingAndConversionExamples
//{
//    using namespace System;
//    using namespace Aspose::Pdf;
//
//    void ConvertRtfStreamToPdf(String inputFile, String outputFile)
//    {
//        auto input = System::IO::File::OpenRead(inputFile);
//        auto options = MakeObject<RtfLoadOptions>();
//        auto document = MakeObject<Document>();
//
//        try
//        {
//            // Populate the destination document from the RTF input stream.
//            RtfConverter::ToPdf(document, input, options);
//            document->Save(outputFile);
//        }
//        catch (...)
//        {
//            input->Close();
//            throw;
//        }
//
//        input->Close();
//    }
//}
```

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/RTF/RtfConverter.h>
#include <system/string.h>

namespace RtfLoadingAndConversionExamples
{
    using namespace System;
    using namespace Aspose::Pdf;

    void LoadRtfAndSaveAsPdf(String inputFile, String outputFile)
    {
        // Pass an RTF file as input and a different .pdf path as output.
        auto options = MakeObject<RtfLoadOptions>();
        auto document = MakeObject<Document>(inputFile, options);

        document->Save(outputFile);
    }
}
```

## Quoi de neuf dans Aspose.PDF 25.12

Détecter le contenu non signé dans les PDF signés

Inspecter la couverture de la signature et récupérer les pages non signées, les widgets de formulaire, les XForms et les annotations avec `UnsignedContentAbsorber`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/Security/UnsignedContentAbsorber.h>
#include <system/console.h>
#include <system/string.h>
#include <system/collections/list.h>
#include <system/collections/dictionary.h>

namespace DetectUnsignedContentExamples
{
    using namespace System;
    using namespace Aspose::Pdf;
    using namespace Aspose::Pdf::Facades;
    using namespace Aspose::Pdf::Security;

    void InspectSignatureCoverage(String inputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto signatures = MakeObject<PdfFileSignature>(document);
        if (!signatures->ContainsSignature())
        {
            Console::WriteLine(u"The PDF contains no digital signatures.");
            return;
        }

        auto absorber = MakeObject<UnsignedContentAbsorber>(signatures);
        auto result = absorber->TryGetContent();
        if (result == nullptr)
        {
            Console::WriteLine(u"No analysis result was returned.");
            return;
        }

        Console::WriteLine(u"Analysis succeeded: {0}", result->get_Success());
        Console::WriteLine(u"Message: {0}", result->get_Message());
        Console::WriteLine(u"Signature coverage: {0}", static_cast<int>(result->get_Coverage()));
        if (!result->get_Success())
        {
            // A failed analysis must not be treated as an absence of unsigned content.
            return;
        }
        // Coverage describes signed-content coverage; this example does not
        // perform certificate-chain or revocation validation.
        auto content = result->get_UnsignedContent();
        if (content == nullptr)
        {
            Console::WriteLine(u"No unsigned-content collection was returned.");
            return;
        }

        auto pages = content->get_Pages();
        auto forms = content->get_Forms();
        auto xforms = content->get_XForms();
        auto annotations = content->get_Annotations();
        Console::WriteLine(u"Unsigned/modified pages: {0}", pages ? pages->get_Count() : 0);
        Console::WriteLine(u"Unsigned/modified form widgets: {0}", forms ? forms->get_Count() : 0);
        Console::WriteLine(u"Unsigned/modified XForms: {0}", xforms ? xforms->get_Count() : 0);
        Console::WriteLine(u"Unsigned/modified annotations: {0}", annotations ? annotations->get_Count() : 0);
    }
}
```

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/Security/UnsignedContentAbsorber.h>
#include <system/console.h>
#include <system/string.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
#include <system/collections/list.h>
#include <system/collections/dictionary.h>

namespace DetectUnsignedContentExamples
{
    using namespace System;
    using namespace Aspose::Pdf;
    using namespace Aspose::Pdf::Facades;
    using namespace Aspose::Pdf::Security;

    void RetrieveUnsignedContent(String inputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto signatures = MakeObject<PdfFileSignature>(document);
        if (!signatures->ContainsSignature())
        {
            Console::WriteLine(u"The PDF contains no digital signatures.");
            return;
        }

        auto absorber = MakeObject<UnsignedContentAbsorber>(signatures);
        auto result = absorber->TryGetContent();
        if (result == nullptr)
        {
            Console::WriteLine(u"No analysis result was returned.");
            return;
        }

        Console::WriteLine(u"Analysis succeeded: {0}", result->get_Success());
        Console::WriteLine(u"Message: {0}", result->get_Message());
        Console::WriteLine(u"Signature coverage: {0}", static_cast<int>(result->get_Coverage()));
        if (!result->get_Success())
        {
            // A failed analysis must not be treated as an absence of unsigned content.
            return;
        }
        auto content = result->get_UnsignedContent();
        if (content == nullptr)
        {
            Console::WriteLine(u"No unsigned-content collection was returned.");
            return;
        }

        auto pages = content->get_Pages();
        if (pages != nullptr)
        {
            for (const auto& page : pages)
            {
                Console::WriteLine(u"Unsigned/modified page: {0}", page->get_Number());
            }
        }

        auto widgets = content->get_Forms();
        if (widgets != nullptr)
        {
            for (const auto& widget : widgets)
            {
                Console::WriteLine(u"Unsigned/modified widget rectangle: {0}",
                    widget->get_Rect()->ToString());
            }
        }

        // XForms can be reported when the containing page itself is not in Pages.
        auto xforms = content->get_XForms();
        if (xforms != nullptr)
        {
            for (const auto& entry : xforms)
            {
                auto xform = entry.get_Value();
                Console::WriteLine(u"Unsigned/modified XForm object: {0}, name: {1}",
                    entry.get_Key(), xform->get_Name());
            }
        }

        auto annotations = content->get_Annotations();
        if (annotations != nullptr)
        {
            for (const auto& entry : annotations)
            {
                auto annotation = entry.get_Value();
                Console::WriteLine(u"Unsigned/modified annotation object: {0}, rectangle: {1}",
                    entry.get_Key(), annotation->get_Rect()->ToString());
            }
        }

        // Inspect only: do not save or alter the signed input document.
    }
}
```

## Quoi de neuf dans Aspose.PDF 25.11

Nettoyage de données masqué

Supprimez les données cachées ou sensibles d’un document avec `HiddenDataSanitizer` et des options de nettoyage configurables.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Security/HiddenDataSanitization/HiddenDataSanitizer.h>
#include <Aspose.PDF.Cpp/Security/HiddenDataSanitization/HiddenDataSanitizationOptions.h>
#include <system/string.h>

namespace HiddenDataSanitizationExamples
{
    using namespace System;
    using namespace Aspose::Pdf;
    using namespace Aspose::Pdf::Security::HiddenDataSanitization;

    void SanitizeHiddenDataAllOptions(String inputFile, String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);

        // The preset removes annotations, scripts/actions, metadata, attachments,
        // search indexes and private information, and flattens forms and layers.
        auto options = HiddenDataSanitizationOptions::All();
        // All() does not enable page rasterization.
        options->set_ConvertPagesToImages(false);

        auto sanitizer = MakeObject<HiddenDataSanitizer>(options);
        sanitizer->Sanitize(document);

        // Use a different output path to retain the original document.
        document->Save(outputFile);
    }
}
```

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Security/HiddenDataSanitization/HiddenDataSanitizer.h>
#include <Aspose.PDF.Cpp/Security/HiddenDataSanitization/HiddenDataSanitizationOptions.h>
#include <system/string.h>

namespace HiddenDataSanitizationExamples
{
    using namespace System;
    using namespace Aspose::Pdf;
    using namespace Aspose::Pdf::Security::HiddenDataSanitization;

    void SanitizeHiddenDataAndRasterize(String inputFile, String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);

        auto options = HiddenDataSanitizationOptions::All();
        // Clean up first, then replace page contents with rendered images.
        // Text becomes image content and is no longer searchable or selectable.
        options->set_ConvertPagesToImages(true);
        options->set_ImageDpi(200);

        auto sanitizer = MakeObject<HiddenDataSanitizer>(options);
        sanitizer->Sanitize(document);

        // Use a different output path to retain the original document.
        document->Save(outputFile);
    }
}
```

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Security/HiddenDataSanitization/HiddenDataSanitizer.h>
#include <Aspose.PDF.Cpp/Security/HiddenDataSanitization/HiddenDataSanitizationOptions.h>
#include <system/string.h>

namespace HiddenDataSanitizationExamples
{
    using namespace System;
    using namespace Aspose::Pdf;
    using namespace Aspose::Pdf::Security::HiddenDataSanitization;

    void SanitizeHiddenDataSelectedOptions(String inputFile, String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);

        auto options = MakeObject<HiddenDataSanitizationOptions>();
        options->set_RemoveMetadata(true);
        options->set_RemoveAttachments(true);
        options->set_RemoveJavaScriptsAndActions(true);
        options->set_RemoveSearchIndexAndPrivateInfo(true);

        // Keep annotations, editable forms, and separate layers in this example.
        options->set_RemoveAnnotations(false);
        options->set_FlattenForms(false);
        options->set_FlattenLayers(false);
        options->set_ConvertPagesToImages(false);

        auto sanitizer = MakeObject<HiddenDataSanitizer>(options);
        sanitizer->Sanitize(document);

        // Use a different output path to retain the original document.
        document->Save(outputFile);
    }
}
```

Graphiques en double intersectant une région

Dupliquer des graphiques se chevauchant avec un décalage spécifié à l’aide de `PageExtensions::DuplicateIntersectingGraphics()`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/PageExtensions.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

namespace DuplicateIntersectingGraphicsExamples
{
    using namespace System;
    using namespace Aspose::Pdf;
    using namespace Aspose::Pdf::Operators;

    void CreateAndDuplicateIntersectingShapes(String outputFile)
    {
        auto document = MakeObject<Document>();
        auto page = document->get_Pages()->Add();
        page->SetPageSize(600, 800);
        auto contents = page->get_Contents();

        contents->Add(MakeObject<GSave>());
        // Rectangle from (80, 120) to (160, 160): partly intersects the region.
        contents->Add(MakeObject<Re>(80, 120, 80, 40));
        contents->Add(MakeObject<Stroke>());
        // A separate rectangle outside the region is not selected.
        contents->Add(MakeObject<Re>(400, 600, 80, 40));
        contents->Add(MakeObject<Stroke>());
        contents->Add(MakeObject<GRestore>());

        auto region = MakeObject<Rectangle>(100, 100, 200, 200);
        PageExtensions::DuplicateIntersectingGraphics(page, region, 200, 100);

        // Expected: both originals plus a copy of the first rectangle at
        // (280, 220)-(360, 260). The copy is not clipped to the selection region.
        document->Save(outputFile);
    }
}
```

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/PageExtensions.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <system/exceptions.h>

namespace DuplicateIntersectingGraphicsExamples
{
    using namespace System;
    using namespace Aspose::Pdf;

    void DuplicateGraphicsInRegion(String inputFile, String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        if (document->get_Pages()->get_Count() == 0)
        {
            throw ArgumentException(u"The input PDF contains no pages.");
        }

        auto page = document->get_Pages()->idx_get(1);
        // Choose a region containing vector graphics in the input PDF.
        auto region = MakeObject<Rectangle>(100, 100, 250, 250);

        // Copy whole intersecting vector elements with an offset of 200, 100.
        // Adjust the region and offsets to keep copies within the visible page.
        PageExtensions::DuplicateIntersectingGraphics(page, region, 200, 100);

        document->Save(outputFile);
    }
}
```

## Quoi de neuf dans Aspose.PDF 25.10

Déploiement simplifié sur macOS

Les dépendances externes fontconfig et freetype ne sont plus nécessaires sur macOS. Les bibliothèques dynamiques incluses sont signées par un identifiant de développeur Apple.

## Ce qu'il y a de nouveau dans Aspose.PDF 25.9

API de traitement LowCode PDF

L'espace de noms `Aspose::Pdf::LowCode` fournit des API pour la conversion, l'extraction, les formulaires, l'optimisation, la sécurité, les signatures, les tableaux et l'assemblage de documents. L'espace de noms `Aspose::Pdf::Plugins` a été supprimé.

Configurez le projet avec un SDK exposant les API LowCode et appliquez une licence avant le traitement. Utilisez des chemins d’entrée et de sortie distincts et créez d’abord les répertoires de sortie. L’exemple de signature nécessite un PDF comportant au moins une page et un certificat PFX/P12 contenant sa clé privée.

```cpp
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/TableGenerator.h>
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/TableOptions.h>
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/Builder/TableRowBuilder.h>
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/Builder/TableCellBuilder.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>
#include <Aspose.PDF.Cpp/Generator/BaseParagraph.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <system/array.h>
namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void AddTableToPdf(String inputFile, String outputFile)
    {
        auto processor = MakeObject<TableGenerator>();
        auto options = MakeObject<TableOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));

        auto table = options->AddTable();
        auto header = table->AddRow();
        header->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Document") }));
        header->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Status") }));

        auto row = table->AddRow();
        row->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Annual report") }));
        row->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Approved") }));
        processor->Process(options);
    }
}
```

```cpp
#include <Aspose.PDF.Cpp/LowCode/DocConverter/DocConverter.h>
#include <Aspose.PDF.Cpp/LowCode/DocConverter/PdfToDocOptions.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void ConvertPdfToDocx(String inputFile, String outputFile)
    {
        auto processor = MakeObject<DocConverter>();
        auto options = MakeObject<PdfToDocOptions>();
        options->set_SaveFormat(SaveFormat::DocX);
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

```cpp
#include <Aspose.PDF.Cpp/LowCode/Security/Security.h>
#include <Aspose.PDF.Cpp/LowCode/Security/EncryptionOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <Aspose.PDF.Cpp/LowCode/ResultContainer.h>
#include <Aspose.PDF.Cpp/LowCode/IOperationResult.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileResult.h>
#include <system/string.h>
#include <system/console.h>
#include <system/collections/list.h>
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void EncryptPdf(String inputFile, String outputFile, String ownerPassword, String userPassword)
    {
        auto processor = MakeObject<Aspose::Pdf::LowCode::Security>();
        auto options = MakeObject<EncryptionOptions>(ownerPassword, userPassword,
            Aspose::Pdf::Facades::DocumentPrivilege::get_ForbidAll(),
            Aspose::Pdf::CryptoAlgorithm::AESx256);
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        auto result = processor->Process(options)->get_ResultCollection()->idx_get(0);
        Console::WriteLine(u"Encrypted PDF saved to: " + result->ToFile());
    }
}
```

```cpp
#include <Aspose.PDF.Cpp/LowCode/TextExtractor/TextExtractor.h>
#include <Aspose.PDF.Cpp/LowCode/TextExtractor/TextExtractorOptions.h>
#include <Aspose.PDF.Cpp/LowCode/ResultContainer.h>
#include <Aspose.PDF.Cpp/LowCode/IOperationResult.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>
#include <system/console.h>
#include <system/collections/list.h>
namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void ExtractPdfText(String inputFile)
    {
        auto processor = MakeObject<TextExtractor>();
        auto options = MakeObject<TextExtractorOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));

        // Text extraction returns text through the result collection.
        auto results = processor->Process(options);
        for (const auto& result : results->get_ResultCollection())
        {
            Console::WriteLine(result->ToString());
        }
    }
}
```

```cpp
#include <Aspose.PDF.Cpp/LowCode/FormFlattener/FormFlattener.h>
#include <Aspose.PDF.Cpp/LowCode/FormFlattener/FormFlattenAllFieldsOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void FlattenFormFields(String inputFile, String outputFile)
    {
        auto processor = MakeObject<FormFlattener>();
        // Use a PDF containing filled form fields as input.
        auto options = MakeObject<FormFlattenAllFieldsOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

```cpp
#include <Aspose.PDF.Cpp/LowCode/Merger/Merger.h>
#include <Aspose.PDF.Cpp/LowCode/Merger/MergeOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void MergePdfDocuments(String firstInputFile, String secondInputFile, String outputFile)
    {
        auto processor = MakeObject<Merger>();
        auto options = MakeObject<MergeOptions>();
        // Input order determines the page order in the merged document.
        options->AddInput(MakeObject<FileDataSource>(firstInputFile));
        options->AddInput(MakeObject<FileDataSource>(secondInputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

```cpp
#include <Aspose.PDF.Cpp/LowCode/Optimizer/Optimizer.h>
#include <Aspose.PDF.Cpp/LowCode/Optimizer/OptimizeOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void OptimizePdf(String inputFile, String outputFile)
    {
        auto processor = MakeObject<Optimizer>();
        // OptimizeOptions requests document linearization.
        auto options = MakeObject<OptimizeOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

```cpp
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <Aspose.PDF.Cpp/LowCode/Signature/Signature.h>
#include <Aspose.PDF.Cpp/LowCode/Signature/SignOptions.h>
#include <Aspose.PDF.Cpp/LowCode/IDataSource.h>
#include <system/string.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void SignPdf(String inputFile, String outputFile, String certificateFile, String certificatePassword)
    {
        auto processor = MakeObject<Signature>();
        // Supply a PFX/P12 certificate containing the private key.
        auto options = MakeObject<SignOptions>(certificateFile, certificatePassword);
        options->set_PageNumber(1);
        options->set_Visible(true);
        options->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(50, 50, 250, 120));
        options->set_Reason(u"Document approval");
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

## Ce qui change dans Aspose.PDF 25.8

Ajouter des fragments de texte aux cellules de tableau

Créer des cellules de tableau directement à partir d’objets `TextFragment` à l’aide de `Cells::Add()`.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

namespace TextFragmentsInTableCellsExamples
{
    using namespace System;
    using namespace Aspose::Pdf;
    using namespace Aspose::Pdf::Text;

    void AddStyledTextFragmentsToCells(String outputFile)
    {
        auto document = MakeObject<Document>();
        auto page = document->get_Pages()->Add();
        auto table = MakeObject<Table>();
        table->set_ColumnWidths(u"180 180");
        table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 0.5f));
        table->set_DefaultCellPadding(MakeObject<MarginInfo>(8, 8, 8, 8));

        auto row = table->get_Rows()->Add();
        auto label = MakeObject<TextFragment>(u"Approved amount");
        label->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
        label->get_TextState()->set_FontSize(12);
        label->get_TextState()->set_FontStyle(FontStyles::Bold);
        row->get_Cells()->Add(label);

        auto amount = MakeObject<TextFragment>(u"1,250.00 USD");
        amount->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
        amount->get_TextState()->set_FontSize(14);
        amount->get_TextState()->set_ForegroundColor(Color::get_Green());

        // The returned Cell can be configured after adding its text fragment.
        auto amountCell = row->get_Cells()->Add(amount);
        amountCell->set_IsOverrideByFragment(true);
        amountCell->set_BackgroundColor(Color::get_LightGray());

        page->get_Paragraphs()->Add(table);
        document->Save(outputFile);
    }
}
```

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

namespace TextFragmentsInTableCellsExamples
{
    using namespace System;
    using namespace Aspose::Pdf;
    using namespace Aspose::Pdf::Text;

    void AddTextFragmentsToCells(String outputFile)
    {
        auto document = MakeObject<Document>();
        auto page = document->get_Pages()->Add();
        auto table = MakeObject<Table>();
        table->set_ColumnWidths(u"180 180");
        table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 0.5f));

        auto header = table->get_Rows()->Add();
        header->get_Cells()->Add(MakeObject<TextFragment>(u"Document"));
        header->get_Cells()->Add(MakeObject<TextFragment>(u"Status"));

        auto row = table->get_Rows()->Add();
        auto documentName = MakeObject<TextFragment>(u"Annual report");
        auto status = MakeObject<TextFragment>(u"Ready for review");

        // Create each cell directly from a TextFragment.
        row->get_Cells()->Add(documentName);
        row->get_Cells()->Add(status);

        page->get_Paragraphs()->Add(table);
        document->Save(outputFile);
    }
}
```

Contrôler les modifications de MediaBox pendant le redimensionnement du contenu

Contrôlez les modifications de la page MediaBox avec `PdfFileEditor::ContentsResizeParameters::ChangeMediaBox`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>
#include <stdexcept>

namespace ControlMediaBoxDuringContentResizingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::Facades;

    void ResizeContentsFitMediaBox(String inputFile, String outputFile)
    {
        auto editor = MakeObject<PdfFileEditor>();

        // Use the same resize dimensions as the preserve-MediaBox example.
        auto parameters = PdfFileEditor::ContentsResizeParameters::PageResize(500, 700);

        // Allow resizing to fit the page's MediaBox to its CropBox.
        parameters->set_ChangeMediaBox(true);

        if (!editor->ResizeContents(inputFile, outputFile, MakeArray<int32_t>({1}), parameters))
        {
            throw std::runtime_error("Failed to resize PDF page contents.");
        }
    }
}
```

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>
#include <stdexcept>

namespace ControlMediaBoxDuringContentResizingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::Facades;

    void ResizeContentsPreserveMediaBox(String inputFile, String outputFile)
    {
        auto editor = MakeObject<PdfFileEditor>();

        // Resize the first page to 500 x 700 PDF units.
        auto parameters = PdfFileEditor::ContentsResizeParameters::PageResize(500, 700);

        // Preserve the original MediaBox while resizing the page contents.
        // False is the default; set it explicitly to demonstrate the option.
        parameters->set_ChangeMediaBox(false);

        if (!editor->ResizeContents(inputFile, outputFile, MakeArray<int32_t>({1}), parameters))
        {
            throw std::runtime_error("Failed to resize PDF page contents.");
        }
    }
}
```

Liens du Table des matières balisés

Définir le texte de l’en-tête balisé et relier les entrées de la table des matières, les éléments de liste et les titres de page aux éléments de structure.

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

## Quoi de neuf dans Aspose.PDF 25.7


Ajuster le texte de remplacement à un rectangle

Définir un rectangle de remplacement et choisir l’ajustement de la taille de police avec `TextReplaceOptions`.

Ces exemples remplacent le premier fragment de texte de la page 1 et ajustent sa taille de police au rectangle.

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextAndFitTextIntoRectangle(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);
    String text = fragment->get_Text();
    fragment->get_ReplaceOptions()->set_Rectangle(fragment->get_Rectangle());
    fragment->get_ReplaceOptions()->set_FontSizeAdjustmentAction(
        TextReplaceOptions::FontSizeAdjustment::ShrinkToFit);
    fragment->get_ReplaceOptions()->set_ReplaceAdjustmentAction(
        TextReplaceOptions::ReplaceAdjustment::AdjustSpaceWidth);
    fragment->set_Text(text + String(u" ") + text);

    document->Save(outputFile);
}
```

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextAndResizeAndExpandFont(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);
    String text = fragment->get_Text();
    fragment->get_ReplaceOptions()->set_Rectangle(
        MakeObject<Aspose::Pdf::Rectangle>(100, 300, 512, 692, true));
    fragment->get_ReplaceOptions()->set_ReplaceAdjustmentAction(
        TextReplaceOptions::ReplaceAdjustment::AdjustSpaceWidth);
    fragment->get_ReplaceOptions()->set_FontSizeAdjustmentAction(
        TextReplaceOptions::FontSizeAdjustment::ScaleToFill);
    fragment->set_Text(text + String(u" ") + text);

    document->Save(outputFile);
}
```

Rendre une page sous forme d’image bitmap

Récupérer une image de page bitmap avec `ImageDevice::GetBitmap()`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/ImageDevice.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <drawing/bitmap.h>
#include <system/exceptions.h>

namespace RenderPageToBitmapExamples
{
    using namespace System;
    using namespace Aspose::Pdf;
    using namespace Aspose::Pdf::Devices;

    SharedPtr<System::Drawing::Bitmap> GetPageBitmap(String inputFile, int pageNumber)
    {
        auto document = MakeObject<Document>(inputFile);
        auto pages = document->get_Pages();
        // PDF page numbers are one-based.
        if (pageNumber < 1 || pageNumber > pages->get_Count())
        {
            throw ArgumentOutOfRangeException(u"pageNumber");
        }

        // ImageDevice is abstract; use a concrete device to retrieve the bitmap.
        SharedPtr<ImageDevice> device = MakeObject<PngDevice>(MakeObject<Resolution>(150));
        auto bitmap = device->GetBitmap(pages->idx_get(pageNumber));

        // Return the rendered bitmap for further image processing in memory.
        return bitmap;
    }
}
```

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <system/console.h>
#include <system/exceptions.h>

namespace RenderPageToBitmapExamples
{
    using namespace System;
    using namespace Aspose::Pdf;
    using namespace Aspose::Pdf::Devices;

    void SavePageBitmapAsPng(String inputFile, String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        if (document->get_Pages()->get_Count() == 0)
        {
            throw ArgumentException(u"The input PDF contains no pages.");
        }

        auto device = MakeObject<PngDevice>(MakeObject<Resolution>(300));
        // GetBitmap renders the page into a Bitmap without an intermediate file.
        auto bitmap = device->GetBitmap(document->get_Pages()->idx_get(1));
        Console::WriteLine(u"Bitmap dimensions: {0} x {1} pixels",
            bitmap->get_Width(), bitmap->get_Height());

        // Save the bitmap explicitly as PNG; pass a .png output filename.
        bitmap->Save(outputFile, System::Drawing::Imaging::ImageFormat::get_Png());
    }
}
```

Contrôles d'apparence des annotations

Les API d’annotation supplémentaires exposent les paramètres de police par défaut et `CreateExtGStateWithOpacity()`.

## Quoi de neuf dans Aspose.PDF 25.6

Mise en forme du texte enrichi pour les annotations libres

Appliquer les paramètres de police et les styles gras, italique ou souligné avec `FreeTextAnnotation::SetTextStyle()`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/FreeTextAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/RichTextFontStyles.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DefaultAppearance.h>
#include <drawing/color.h>

namespace FreeTextAnnotationRichTextStylingExamples
{
    using namespace System;
    using namespace Aspose::Pdf;
    using namespace Aspose::Pdf::Annotations;

    void StyleEntireFreeTextAnnotation(String outputFile)
    {
        auto document = MakeObject<Document>();
        auto page = document->get_Pages()->Add();
        auto appearance = MakeObject<DefaultAppearance>(u"Arial", 12,
            System::Drawing::Color::get_Black());
        auto annotation = MakeObject<FreeTextAnnotation>(page,
            MakeObject<Rectangle>(50, 600, 500, 700), appearance);
        annotation->set_Contents(u"Review complete: the document is ready for publication.");
        page->get_Annotations()->Add(annotation);

        // Apply rich-text formatting, font, size, and color to all annotation text.
        annotation->SetTextStyle(RichTextFontStyles::Bold | RichTextFontStyles::Italic,
            u"Arial", 18, System::Drawing::Color::get_Blue());

        document->Save(outputFile);
    }
}
```

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/FreeTextAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/RichTextFontStyles.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DefaultAppearance.h>
#include <drawing/color.h>

namespace FreeTextAnnotationRichTextStylingExamples
{
    using namespace System;
    using namespace Aspose::Pdf;
    using namespace Aspose::Pdf::Annotations;

    void StyleFreeTextAnnotationRanges(String outputFile)
    {
        auto document = MakeObject<Document>();
        auto page = document->get_Pages()->Add();
        auto appearance = MakeObject<DefaultAppearance>(u"Arial", 16,
            System::Drawing::Color::get_Black());
        auto annotation = MakeObject<FreeTextAnnotation>(page,
            MakeObject<Rectangle>(50, 600, 500, 700), appearance);
        annotation->set_Contents(u"Bold italic underline.");
        page->get_Annotations()->Add(annotation);

        // Ranges are zero-based; the end index is exclusive.
        annotation->SetTextStyle(0, 4, RichTextFontStyles::Bold);
        annotation->SetTextStyle(5, 11, RichTextFontStyles::Italic);
        annotation->SetTextStyle(12, 21,
            RichTextFontStyles::Bold | RichTextFontStyles::Underline);

        // Replace the last word's combined style with underline alone.
        annotation->SetTextStyle(12, 21,
            RichTextFontStyles::ClearExisting | RichTextFontStyles::Underline);

        document->Save(outputFile);
    }
}
```

Lire les informations de licence

Accédez aux détails de la licence et aux dates d’expiration via `License::LicenseInfo`.

```cpp
#include <Aspose.PDF.Cpp/PdfLicense.h>
#include <Aspose.PDF.Cpp/LicenseInfo.h>
#include <system/collections/list.h>
#include <system/console.h>

namespace ReadLicenseInformationExamples
{
    using namespace System;
    using namespace Aspose::Pdf;

    void ReadLicenseDetails(String licenseFile)
    {
        auto license = MakeObject<License>();
        license->SetLicense(licenseFile);

        auto info = license->get_LicenseInfo();
        if (info == nullptr)
        {
            Console::WriteLine(u"License information is unavailable.");
            return;
        }

        Console::WriteLine(u"Licensed to: {0}", info->get_LicensedTo());
        Console::WriteLine(u"License type: {0}", info->get_LicenseType());
        Console::WriteLine(u"Edition type: {0}", info->get_EditionType());
        Console::WriteLine(u"License note: {0}", info->get_LicenseNote());

        auto products = info->get_Products();
        if (products != nullptr)
        {
            for (const auto& product : products)
            {
                Console::WriteLine(u"Licensed product: {0}", product);
            }
        }
    }
}
```

```cpp
#include <Aspose.PDF.Cpp/PdfLicense.h>
#include <Aspose.PDF.Cpp/LicenseInfo.h>
#include <system/console.h>
#include <system/date_time.h>

namespace ReadLicenseInformationExamples
{
    using namespace System;
    using namespace Aspose::Pdf;

    void ReadLicenseExpiryDates(String licenseFile)
    {
        auto license = MakeObject<License>();
        license->SetLicense(licenseFile);

        auto info = license->get_LicenseInfo();
        if (info == nullptr)
        {
            Console::WriteLine(u"License information is unavailable.");
            return;
        }

        auto licenseExpiry = info->get_LicenseExpiry();
        auto subscriptionExpiry = info->get_SubscriptionExpiry();

        Console::WriteLine(u"License expiry: {0}", licenseExpiry.ToString(u"yyyy-MM-dd"));
        Console::WriteLine(u"Subscription expiry: {0}", subscriptionExpiry.ToString(u"yyyy-MM-dd"));

        // Subscription expiry is the release-date cutoff for eligible library
        // updates. It is separate from the license expiry date.
    }
}
```

## Quoi de neuf dans Aspose.PDF 25.5

Vérification de la signature et extraction du certificat

Vérifier les signatures avec des options de validation de certificat et extraire un objet de certificat à partir d’un champ de signature.

Ces exemples de dépôt utilisent la facade `PdfFileSignature` pour valider les signatures et récupérer les objets de certificats.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/Facades/SignatureName.h>
#include <security/cryptography/x509_certificates/x509_certificate_2.h>
#include <system/console.h>

namespace SignatureVerificationAndCertificateExtractionExamples
{
    using namespace System;
    using namespace Aspose::Pdf;
    using namespace Aspose::Pdf::Facades;
    using namespace System::Security::Cryptography::X509Certificates;

    void ExtractSignatureCertificateObject(String inputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto signatures = MakeObject<PdfFileSignature>(document);
        auto names = signatures->GetSignatureNames(true);
        if (names->get_Count() == 0)
        {
            Console::WriteLine(u"The PDF contains no signed signature fields.");
            return;
        }

        for (const auto& name : names)
        {
            // The typed output selects the certificate-object overload,
            // rather than the overload that returns a certificate stream.
            SharedPtr<X509Certificate2> certificate;
            Console::WriteLine(u"Signature: {0}", name->ToString());
            if (!signatures->TryExtractCertificate(name, certificate) || certificate == nullptr)
            {
                Console::WriteLine(u"A certificate could not be extracted from this signature.");
                continue;
            }

            // Extraction alone does not verify the signature or establish trust.
            Console::WriteLine(u"Subject: {0}", certificate->get_Subject());
            Console::WriteLine(u"Issuer: {0}", certificate->get_Issuer());
            Console::WriteLine(u"Serial number: {0}", certificate->get_SerialNumber());
            Console::WriteLine(u"Thumbprint: {0}", certificate->get_Thumbprint());
        }
    }
}
```

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/Facades/SignatureName.h>
#include <Aspose.PDF.Cpp/Security/CertificateValidation/ValidationMethod.h>
#include <Aspose.PDF.Cpp/Security/CertificateValidation/ValidationMode.h>
#include <Aspose.PDF.Cpp/Security/CertificateValidation/ValidationOptions.h>
#include <Aspose.PDF.Cpp/Security/CertificateValidation/ValidationResult.h>
#include <system/console.h>

namespace SignatureVerificationAndCertificateExtractionExamples
{
    using namespace System;
    using namespace Aspose::Pdf;
    using namespace Aspose::Pdf::Facades;
    using namespace Aspose::Pdf::Security;

    void VerifySignaturesWithValidationOptions(String inputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto signatures = MakeObject<PdfFileSignature>(document);
        auto names = signatures->GetSignatureNames(true);
        if (names->get_Count() == 0)
        {
            Console::WriteLine(u"The PDF contains no signed signature fields.");
            return;
        }

        auto options = MakeObject<ValidationOptions>();
        options->set_ValidationMode(ValidationMode::Strict);
        options->set_ValidationMethod(ValidationMethod::Auto);
        options->set_CheckCertificateChain(true);
        // Certificate revocation checks can access OCSP or CRL servers.
        options->set_RequestTimeout(20000);

        for (const auto& name : names)
        {
            SharedPtr<ValidationResult> validationResult;
            bool verified = signatures->VerifySignature(name, options, validationResult);
            Console::WriteLine(u"Signature: {0}", name->ToString());
            Console::WriteLine(u"Verified: {0}", verified);
            if (validationResult != nullptr)
            {
                Console::WriteLine(u"Certificate validation status: {0}",
                    static_cast<int>(validationResult->get_Status()));
            }
            else
            {
                Console::WriteLine(u"No certificate validation result was returned.");
            }
        }
    }
}
```

Inspection de l’état du formulaire XFA

Vérifiez les exigences de présence et de rendu de XFA avec `Form::HasXfa` et `NeedsRendering`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/FormType.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

void ConvertXfaFormWithIgnoreNeedsRendering(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto form = document->get_Form();

    if (form != nullptr)
    {
        if (form->get_HasXfa() && form->get_NeedsRendering())
        {
            form->set_IgnoreNeedsRendering(true);
        }
        form->set_Type(FormType::Standard);
    }

    document->Save(outputFile);
}
```

Créer des éléments de liste balisés

Créer des éléments de liste, des libellés et des corps via `ITaggedContent`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/GroupingElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/ILSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>
#include <Aspose.PDF.Cpp/Tagged/PositionSettings.h>

namespace TaggedListElementsExamples
{
    using namespace System;
    using namespace Aspose::Pdf;
    using namespace Aspose::Pdf::Tagged;

    void CreateTaggedNestedList(String outputFile)
    {
        auto document = MakeObject<Document>();
        auto content = document->get_TaggedContent();
        content->SetTitle(u"Tagged Nested List");
        content->SetLanguage(u"en-US");

        auto list = content->CreateListElement();
        content->get_RootElement()->AppendChild(list, true);

        auto item = content->CreateListLIElement();
        auto label = content->CreateListLblElement();
        auto body = content->CreateListLBodyElement();
        auto labelText = content->CreateSpanElement();
        labelText->SetText(u"1. ");
        label->AppendChild(labelText, true);

        auto bodyText = content->CreateSpanElement();
        bodyText->SetText(u"Review the document:");
        auto inlinePosition = MakeObject<PositionSettings>();
        inlinePosition->set_IsInLineParagraph(true);
        bodyText->AdjustPosition(inlinePosition);
        body->AppendChild(bodyText, true);
        item->AppendChild(label, true);
        item->AppendChild(body, true);
        list->AppendChild(item, true);

        // A nested L belongs inside the parent item's LBody.
        auto nestedList = content->CreateListElement();
        body->AppendChild(nestedList, true);

        const String checks[] = { u"Check the title.", u"Check the reading order." };
        for (int i = 0; i < 2; ++i)
        {
            auto nestedItem = content->CreateListLIElement();
            auto nestedLabel = content->CreateListLblElement();
            auto nestedBody = content->CreateListLBodyElement();
            auto nestedLabelText = content->CreateSpanElement();
            nestedLabelText->SetText(String::Format(u"1.{0}. ", i + 1));
            auto position = MakeObject<PositionSettings>();
            position->set_IsInLineParagraph(false);
            position->set_Margin(MakeObject<MarginInfo>(30, 0, 0, 0));
            nestedLabelText->AdjustPosition(position);

            auto nestedBodyText = content->CreateSpanElement();
            nestedBodyText->SetText(checks[i]);
            nestedBodyText->AdjustPosition(inlinePosition);
            nestedLabel->AppendChild(nestedLabelText, true);
            nestedBody->AppendChild(nestedBodyText, true);
            nestedItem->AppendChild(nestedLabel, true);
            nestedItem->AppendChild(nestedBody, true);
            nestedList->AppendChild(nestedItem, true);
        }

        document->Save(outputFile);
    }
}
```

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/GroupingElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/ILSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>
#include <Aspose.PDF.Cpp/Tagged/PositionSettings.h>

namespace TaggedListElementsExamples
{
    using namespace System;
    using namespace Aspose::Pdf;
    using namespace Aspose::Pdf::Tagged;

    void CreateTaggedNumberedList(String outputFile)
    {
        auto document = MakeObject<Document>();
        auto content = document->get_TaggedContent();
        content->SetTitle(u"Tagged Numbered List");
        content->SetLanguage(u"en-US");

        auto list = content->CreateListElement();
        content->get_RootElement()->AppendChild(list, true);

        const String descriptions[] = {
            u"Prepare the input documents.",
            u"Process the documents.",
            u"Save the results."
        };

        for (int i = 0; i < 3; ++i)
        {
            auto item = content->CreateListLIElement();
            auto label = content->CreateListLblElement();
            auto body = content->CreateListLBodyElement();

            auto labelText = content->CreateSpanElement();
            labelText->SetText(String::Format(u"{0}. ", i + 1));
            auto labelPosition = MakeObject<PositionSettings>();
            labelPosition->set_IsInLineParagraph(false);
            labelText->AdjustPosition(labelPosition);

            auto bodyText = content->CreateSpanElement();
            bodyText->SetText(descriptions[i]);
            auto bodyPosition = MakeObject<PositionSettings>();
            bodyPosition->set_IsInLineParagraph(true);
            bodyText->AdjustPosition(bodyPosition);

            // L -> LI -> Lbl + LBody; each label and body contains text.
            label->AppendChild(labelText, true);
            body->AppendChild(bodyText, true);
            item->AppendChild(label, true);
            item->AppendChild(body, true);
            list->AppendChild(item, true);
        }

        document->Save(outputFile);
    }
}
```

XPS Options d’export de police

Configurez la police par défaut et l'utilisation des polices TrueType intégrées avec `XpsSaveOptions`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/XpsSaveOptions.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXps(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto options = MakeObject<XpsSaveOptions>();
	options->set_UseEmbeddedTrueTypeFonts(true);
	document->Save(outputFile, options);
}
}
```

## Ce qui change dans Aspose.PDF 25.4

Paramètres de balisage automatique

Configurez le balisage automatique et la reconnaissance des titres lors de la conversion au format PDF à l’aide de `AutoTaggingSettings`.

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

Interface du gestionnaire de sécurité personnalisé

Mettre en œuvre un chiffrement et un déchiffrement personnalisés via `ICustomSecurityHandler` et `EncryptionParameters`.

Le gestionnaire partagé illustre le cycle de vie de l’API avec un XOR et un encodage de mot de passe réversible ; il n’offre aucune sécurité réelle et n’est pas adapté à la protection en production.

Assistant partagé : `custom-security-handler/demo-security-handler.h`. Enregistrez ce fichier à côté des exemples qui l’incluent.

```cpp
#pragma once

#include <Aspose.PDF.Cpp/Security/Impl/Handlers/ICustomSecurityHandler.h>
#include <Aspose.PDF.Cpp/Security/Impl/Handlers/EncryptionParameters.h>
#include <system/array.h>
#include <system/exceptions.h>
#include <system/text/encoding.h>
#include <cstdint>

namespace CustomSecurityHandlerExamples
{
    // Demonstrates the API lifecycle only. XOR and exposed key material provide
    // no meaningful security. Replace this scheme for production use.
    class DemoSecurityHandler final : public Aspose::Pdf::Security::ICustomSecurityHandler
    {
    public:
        System::String get_Filter() override { return u"ExampleSecurityHandler"; }
        System::String get_SubFilter() override { return u"ExampleXor"; }
        int32_t get_Version() override { return 1; }
        int32_t get_Revision() override { return 2; }
        int32_t get_KeyLength() override { return 8; }

        void Initialize(const System::SharedPtr<Aspose::Pdf::Security::EncryptionParameters>& parameters) override
        {
            // On opening, these parameters contain the persisted encryption dictionary.
            // UserKey and OwnerKey can be null during initial encryption setup.
            parameters_ = parameters;
        }

        System::ArrayPtr<uint8_t> GetUserKey(const System::String& password) override
        {
            return EncodePassword(password);
        }

        System::ArrayPtr<uint8_t> GetOwnerKey(const System::String& userPassword,
            const System::String& ownerPassword) override
        {
            return EncodePassword(ownerPassword);
        }

        bool IsUserPassword(const System::String& password) override
        {
            return parameters_ && Equal(EncodePassword(password), parameters_->get_UserKey());
        }

        bool IsOwnerPassword(const System::String& password) override
        {
            return parameters_ && Equal(EncodePassword(password), parameters_->get_OwnerKey());
        }

        System::ArrayPtr<uint8_t> CalculateEncryptionKey(const System::String& password) override
        {
            if (!IsUserPassword(password) && !IsOwnerPassword(password))
            {
                throw System::ArgumentException(u"The supplied password does not match this document.");
            }

            // Use persisted data so either accepted password yields the same demo key.
            auto key = System::MakeArray<uint8_t>(1);
            uint8_t value = 0x5a;
            for (auto byte : parameters_->get_UserKey())
            {
                value ^= byte;
            }
            key[0] = value;
            return key;
        }

        System::ArrayPtr<uint8_t> Encrypt(const System::ArrayPtr<uint8_t>& data,
            int32_t objectNumber, int32_t generation, const System::ArrayPtr<uint8_t>& key) override
        {
            auto result = System::MakeArray<uint8_t>(data->get_Length());
            for (int32_t i = 0; i < data->get_Length(); ++i)
            {
                result[i] = data[i] ^ key[0] ^ static_cast<uint8_t>(objectNumber)
                    ^ static_cast<uint8_t>(generation);
            }
            return result;
        }

        System::ArrayPtr<uint8_t> Decrypt(const System::ArrayPtr<uint8_t>& data,
            int32_t objectNumber, int32_t generation, const System::ArrayPtr<uint8_t>& key) override
        {
            // The demonstration transform is symmetric.
            return Encrypt(data, objectNumber, generation, key);
        }

        System::ArrayPtr<uint8_t> EncryptPermissions(int32_t permissions) override
        {
            auto result = System::MakeArray<uint8_t>(16);
            auto bits = static_cast<uint32_t>(permissions);
            for (int32_t i = 0; i < 4; ++i)
            {
                result[i] = static_cast<uint8_t>(bits >> (8 * i)) ^ 0x5a;
            }
            return result;
        }

    private:
        System::SharedPtr<Aspose::Pdf::Security::EncryptionParameters> parameters_;

        static System::ArrayPtr<uint8_t> EncodePassword(const System::String& password)
        {
            // Deliberately reversible encoding, not secure password storage.
            return System::Text::Encoding::get_UTF8()->GetBytes(System::String(u"demo:") + password);
        }

        static bool Equal(const System::ArrayPtr<uint8_t>& left, const System::ArrayPtr<uint8_t>& right)
        {
            if (!left || !right || left->get_Length() != right->get_Length())
            {
                return false;
            }
            for (int32_t i = 0; i < left->get_Length(); ++i)
            {
                if (left[i] != right[i])
                {
                    return false;
                }
            }
            return true;
        }
    };
}
```

```cpp
#include "demo-security-handler.h"
#include <Aspose.PDF.Cpp/Document.h>

namespace CustomSecurityHandlerExamples
{
    void DecryptWithCustomSecurityHandler(System::String inputFile, System::String outputFile)
    {
        // Use the output of EncryptWithCustomSecurityHandler as input.
        // A fresh handler receives the saved dictionary through Initialize().
        auto handler = System::MakeObject<DemoSecurityHandler>();
        auto document = System::MakeObject<Aspose::Pdf::Document>(
            inputFile, u"owner_password", handler);

        document->Decrypt();
        document->Save(outputFile);
    }
}
```

```cpp
#include "demo-security-handler.h"
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Permissions.h>

namespace CustomSecurityHandlerExamples
{
    void EncryptWithCustomSecurityHandler(System::String inputFile, System::String outputFile)
    {
        auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
        auto handler = System::MakeObject<DemoSecurityHandler>();

        document->Encrypt(u"user_password", u"owner_password",
            Aspose::Pdf::Permissions::ExtractContent, handler);
        document->Save(outputFile);
    }
}
```

Sélection du style de titre Markdown

Choisir le style de titre exporté avec `MarkdownSaveOptions::HeadingStyle`.

```cpp
#include <Aspose.PDF.Cpp/PdfToMarkdown/MarkdownOptions/HeadingStyle.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PdfToMarkdown/MarkdownOptions/MarkdownSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToMarkdownAtxHeadings(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<MarkdownSaveOptions>();
		options->set_HeadingStyle(HeadingStyle::Atx);
		options->set_ResourcesDirectoryName(u"images");
		options->set_UseImageHtmlTag(true);
		document->Save(outputFile, options);
	}
}
```

```cpp
#include <Aspose.PDF.Cpp/PdfToMarkdown/MarkdownOptions/HeadingStyle.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PdfToMarkdown/MarkdownOptions/MarkdownSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToMarkdownSetextHeadings(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<MarkdownSaveOptions>();
		options->set_HeadingStyle(HeadingStyle::Setext);
		options->set_ResourcesDirectoryName(u"images");
		options->set_UseImageHtmlTag(true);
		document->Save(outputFile, options);
	}
}
```

Vérifier les paramètres d’état de texte explicite

Utilisez les nouvelles propriétés `TextState::Is...Set` pour inspecter les attributs de texte configurés.

Les accesseurs `TextState::Is...Set` sont protégés dans Aspose.PDF for C++ 26.10.0. Le projet d’exemple exclut ces extraits de sa compilation.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <system/console.h>

namespace ExplicitTextStateSettingsExamples
{
    using namespace System;
    using namespace Aspose::Pdf;
    using namespace Aspose::Pdf::Text;

    void ApplyUnsetTextStateDefaults()
    {
        auto textState = MakeObject<TextState>();
        textState->set_FontSize(16);
        textState->set_Underline(false);
        textState->set_WordSpacing(0);

        // Apply defaults only when the corresponding attribute is unset.
        if (!textState->get_IsFontSizeSet())
        {
            textState->set_FontSize(12);
        }
        if (!textState->get_IsForegroundColorSet())
        {
            textState->set_ForegroundColor(Color::get_Black());
        }
        if (!textState->get_IsUnderlineSet())
        {
            textState->set_Underline(true);
        }
        if (!textState->get_IsWordSpacingSet())
        {
            textState->set_WordSpacing(2);
        }

        // Preserve the explicitly configured size, false, and zero values.
        Console::WriteLine(u"Font size: {0}", textState->get_FontSize());
        Console::WriteLine(u"Underline: {0}", textState->get_Underline());
        Console::WriteLine(u"Word spacing: {0}", textState->get_WordSpacing());
        Console::WriteLine(u"Foreground color set: {0}", textState->get_IsForegroundColorSet());
    }
}
```

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <system/console.h>

namespace ExplicitTextStateSettingsExamples
{
    using namespace System;
    using namespace Aspose::Pdf;
    using namespace Aspose::Pdf::Text;

    void InspectExplicitTextStateSettings()
    {
        auto textState = MakeObject<TextState>();

        Console::WriteLine(u"Before configuration:");
        Console::WriteLine(u"Font set: {0}", textState->get_IsFontSet());
        Console::WriteLine(u"Font size set: {0}", textState->get_IsFontSizeSet());
        Console::WriteLine(u"Foreground color set: {0}", textState->get_IsForegroundColorSet());

        textState->set_Font(FontRepository::FindFont(u"Arial"));
        textState->set_FontSize(14);
        textState->set_FontStyle(FontStyles::Bold);
        textState->set_ForegroundColor(Color::get_Blue());
        textState->set_CharacterSpacing(1.5f);
        textState->set_Underline(false);

        Console::WriteLine(u"After configuration:");
        Console::WriteLine(u"Font set: {0}", textState->get_IsFontSet());
        Console::WriteLine(u"Font size set: {0}", textState->get_IsFontSizeSet());
        Console::WriteLine(u"Font style set: {0}", textState->get_IsFontStyleSet());
        Console::WriteLine(u"Foreground color set: {0}", textState->get_IsForegroundColorSet());
        Console::WriteLine(u"Character spacing set: {0}", textState->get_IsCharacterSpacingSet());

        // An explicit false value still counts as a configured attribute.
        Console::WriteLine(u"Underline set: {0}", textState->get_IsUnderlineSet());
        Console::WriteLine(u"Underline value: {0}", textState->get_Underline());

        // These attributes were not configured above.
        Console::WriteLine(u"Background color set: {0}", textState->get_IsBackgroundColorSet());
        Console::WriteLine(u"Word spacing set: {0}", textState->get_IsWordSpacingSet());
    }
}
```

Effacer une licence appliquée

Effacer la licence actuelle avec `License::ClearLicense()`.

```cpp
#include <system/string.h>
#include <Aspose.PDF.Cpp/PdfLicense.h>

namespace LicensingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ClearAppliedLicense(String licenseFile)
	{
		auto license = MakeObject<License>();
		license->SetLicense(licenseFile);

		// Clear the applied license before performing further PDF operations.
		license->ClearLicense();
	}
}
```

Méthodes d’enregistrement du contenu tagué

Les méthodes `ITaggedContent::PreSave()` et `Save()` ont été ajoutées.
```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

namespace TaggedContentSaveMethodsExamples
{
    using namespace System;
    using namespace Aspose::Pdf;

    void PreSaveTaggedContent(String outputFile)
    {
        auto document = MakeObject<Document>();
        auto taggedContent = document->get_TaggedContent();
        taggedContent->SetTitle(u"Prepare Tagged Content for Saving");
        taggedContent->SetLanguage(u"en-US");

        auto paragraph = taggedContent->CreateParagraphElement();
        paragraph->SetText(u"This paragraph is part of the document's logical structure.");
        taggedContent->get_RootElement()->AppendChild(paragraph, true);

        // Prepare the structure tree and tagged elements for saving.
        taggedContent->PreSave();

        document->Save(outputFile);
    }
}
```

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/BLSElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

namespace TaggedContentSaveMethodsExamples
{
    using namespace System;
    using namespace Aspose::Pdf;

    void SaveTaggedContent(String outputFile)
    {
        auto document = MakeObject<Document>();
        auto taggedContent = document->get_TaggedContent();
        taggedContent->SetTitle(u"Save Tagged Content");
        taggedContent->SetLanguage(u"en-US");

        auto paragraph = taggedContent->CreateParagraphElement();
        paragraph->SetText(u"This tagged paragraph will be saved to the associated PDF document.");
        taggedContent->get_RootElement()->AppendChild(paragraph, true);

        taggedContent->PreSave();

        // Save the tagged content state to the associated document.
        taggedContent->Save();

        // Write the PDF document to a file.
        document->Save(outputFile);
    }
}
```

## Quoi de neuf dans Aspose.PDF 25.3

La section 25.3 de la source annonce l’export Markdown, disponible depuis la version 25.2. L’exemple utilise `MarkdownSaveOptions` pour écrire les ressources dans le répertoire `images` et émettre des balises d’image HTML.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PdfToMarkdown/MarkdownOptions/MarkdownSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToMarkdown(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<MarkdownSaveOptions>();
		options->set_ResourcesDirectoryName(u"images");
		options->set_UseImageHtmlTag(true);
		document->Save(outputFile, options);
	}
}
```

Numérotation de Bates et pagination

Ajouter, mettre à jour et supprimer la numérotation Bates à l’aide de `BatesNArtifact`, `PaginationArtifact` et `PageCollectionExtensions`.

Les deux exemples ajoutent deux pages et appliquent une numérotation à toutes les pages. Enregistrez l’assistant partagé sous `bates-artifact.h` à côté de l’exemple.

```cpp
#include <Aspose.PDF.Cpp/Artifacts/BatesNArtifact.h>
#include <Aspose.PDF.Cpp/Artifacts/Pagination/Subset.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>

inline System::SharedPtr<Aspose::Pdf::BatesNArtifact> CreateBatesArtifact()
{
    using namespace Aspose::Pdf;
    auto artifact = System::MakeObject<BatesNArtifact>();
    artifact->set_StartPage(1);
    artifact->set_EndPage(0);
    artifact->set_Subset(Subset::All);
    artifact->set_NumberOfDigits(6);
    artifact->set_StartNumber(1);
    artifact->set_Prefix(u"");
    artifact->set_Suffix(u"");
    artifact->set_ArtifactVerticalAlignment(VerticalAlignment::Bottom);
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Right);
    artifact->set_RightMargin(72);
    artifact->set_LeftMargin(72);
    artifact->set_TopMargin(36);
    artifact->set_BottomMargin(36);
    return artifact;
}
```

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include "bates-artifact.h"
#include <Aspose.PDF.Cpp/Artifacts/Pagination/PageCollectionExtensions.h>

void AddBatesNArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 0; i < 2; ++i) {
        document->get_Pages()->Add();
    }
    auto artifact = CreateBatesArtifact();
    PageCollectionExtensions::AddBatesNumbering(document->get_Pages(), artifact);
    document->Save(outputFile);
}
```

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include "bates-artifact.h"
#include <Aspose.PDF.Cpp/Artifacts/Pagination/PageCollectionExtensions.h>
#include <Aspose.PDF.Cpp/Artifacts/PaginationArtifact.h>
#include <system/collections/list.h>

void AddBatesNArtifactPagination(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 0; i < 2; ++i) {
        document->get_Pages()->Add();
    }
    auto artifact = CreateBatesArtifact();
    auto artifacts = MakeObject<System::Collections::Generic::List<SharedPtr<PaginationArtifact>>>();
    artifacts->Add(artifact);
    PageCollectionExtensions::AddPagination(document->get_Pages(), artifacts);
    document->Save(outputFile);
}
```

Balise de position Structure Elements

Ajustez la position des éléments balisés à l’aide de `AdjustPosition()` et `Tagged::PositionSettings`.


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

## Ce qui change dans Aspose.PDF 24.11

L'entrée DJVU est devenue disponible via [DjvuLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/djvuloadoptions/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DjvuLoadOptions.h>

void ImportDjvu(System::String input, System::String output)
{
    auto settings = System::MakeObject<Aspose::Pdf::DjvuLoadOptions>();
    auto pdf = System::MakeObject<Aspose::Pdf::Document>(input, settings);
    pdf->Save(output);
}
```

## Quoi de neuf dans Aspose.PDF 24.10

L'entrée CDR est devenue disponible via [CdrLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/cdrloadoptions/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/CdrLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertCdrToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<CdrLoadOptions>();
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## Quoi de neuf dans Aspose.PDF 24.8

Le placement SVG via [Page::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addimage/) a été ajouté.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

void PlaceSvg(System::String image, System::String output)
{
    auto pdf = System::MakeObject<Aspose::Pdf::Document>();
    auto sheet = pdf->get_Pages()->Add();
    sheet->AddImage(image, System::MakeObject<Aspose::Pdf::Rectangle>(100, 100, 400, 400));
    pdf->Save(output);
}
```

## Ce qui change dans Aspose.PDF 24.4

Le chargement SVG a été corrigé. Voir [Exemples de conversion SVG](/pdf/fr/cpp/convert-images-format-to-pdf/#convert-svg-to-pdf).

## Ce qu'il y a de nouveau dans Aspose.PDF 24.3

La conversion PDF vers TIFF a été introduite. L’exemple utilise [TiffDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffdevice/) à 300 DPI avec compression LZW et conserve les pages vierges.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/TiffDevice.h>
#include <Aspose.PDF.Cpp/Devices/TiffSettings.h>
#include <Aspose.PDF.Cpp/Devices/CompressionType.h>
#include <Aspose.PDF.Cpp/Devices/ColorDepth.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Devices;

void ConvertPdfToTiff(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto settings = MakeObject<TiffSettings>();
	settings->set_Compression(CompressionType::LZW);
	settings->set_Depth(ColorDepth::Default);
	settings->set_SkipBlankPages(false);
	auto device = MakeObject<TiffDevice>(MakeObject<Resolution>(300), settings);
	auto output = MakeObject<System::IO::FileStream>(outputFile, System::IO::FileMode::Create);
	device->Process(document, 1, document->get_Pages()->get_Count(), output);
	output->Close();
}
}
```

## Quoi de neuf dans Aspose.PDF 24.2

Les performances de décodage JPX et la récupération des structures de documents corrompus ont été améliorées.

## Quoi de neuf dans Aspose.PDF 23.7

L'export EPUB et le chargement PCL ont été ajoutés. EPUB utilise [SaveFormat::Epub](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/); PCL utilise [PclLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pclloadoptions/).

## Quoi de neuf dans Aspose.PDF 23.1

La prise en charge des images DICOM a été ajoutée. Voir l’[exemple DICOM](/pdf/fr/cpp/convert-images-format-to-pdf/#convert-dicom-to-pdf).

## Quoi de neuf dans Aspose.PDF 22.11

La première édition publique de macOS a été publiée.

## Quoi de neuf dans Aspose.PDF 22.5

La prise en charge des formulaires XFA a été introduite. Voir [XFA Forms](/pdf/fr/cpp/xfa-forms/).

## Quoi de neuf dans Aspose.PDF 22.4

La base de code intègre Aspose.PDF pour .NET et Aspose.Imaging 22.4, avec des mises à jour concernant la vignette, le constructeur de région et l’image monochrome.

## Ce qu'il y a de nouveau dans Aspose.PDF 22.3

Des surcharges supplémentaires acceptent des paramètres ArrayView.

## Quoi de neuf dans Aspose.PDF 22.1

Les mises à jour comprenaient une implémentation System::Xml basée sur CoreFX, double-conversion 3.1.7 et des DLL signées.

## Quoi de neuf dans Aspose.PDF 21.10

La conversion SVG vers PDF est désormais disponible. Voir [conversion SVG de base et avancée](/pdf/fr/cpp/convert-images-format-to-pdf/#convert-svg-to-pdf).

## Quoi de neuf dans Aspose.PDF 21.4

L'export HTML est devenu disponible via [SaveFormat::Html](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/).
