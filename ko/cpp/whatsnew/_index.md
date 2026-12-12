---
title: "새 기능"
linktitle: "새 기능"
type: docs
weight: 10
url: /ko/cpp/whatsnew/
description: "Aspose.PDF for C++ 릴리스 하이라이트를 검토하세요. 이하 신규 변환 포맷, 이미지 처리, 양식, 런타임 개선 사항이 포함됩니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.8
TechArticle: false
AlternativeHeadline: "Aspose.PDF for C++ 릴리스 하이라이트"
Abstract: "21.4부터 26.10까지의 C++ 릴리스 업데이트 중 일부를 탐색해 보세요. 여기에는 Markdown 및 RTF 변환, 접근성, 문서 보안, 주석, 그리고 PDF 비교 내용이 포함됩니다. 전체 변경 이력은 릴리스 노트에서 확인할 수 있습니다."
---

이 페이지에서는 Aspose.PDF for C++에서 도입된 선택된 신규 기능을 강조합니다. 25.3부터 26.10까지의 릴리스는 신기능을 중심으로 검토되었으며, 버그 수정, 성능 개선 또는 코드베이스 업데이트만 포함된 릴리스는 본 하이라이트에서 제외되었습니다. 전체 변경 이력은 [Aspose.PDF C++ 릴리스 노트](https://releases.aspose.com/pdf/cpp/release-notes/)를 참조하십시오.

## Aspose.PDF 26.10의 새로운 기능

PDF 생성 중 리터럴 특수 기호 보존

`Page::ProcessSpecialSymbols`로 자리 표시자 처리 제어. 비활성화하면 `$p` 및 `$P`와 같은 시퀀스를 리터럴 텍스트로 유지합니다.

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

## Aspose.PDF 26.9의 새로운 기능

PDF에서 PPTX로 변환 시 밑줄 및 취소선 서식 보존

`PptxSaveOptions::RecognizeUnderlineAndStrikeout`로 밑줄 및 취소선 서식 인식.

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

포함된 파일 이름 해상도

`FileSpecification::GetFileName()`로 포함된 파일 이름 해상도.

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

## Aspose.PDF 26.8의 새로운 기능

JPEG EXIF 방향 지원

JPEG 이미지 로드 시 EXIF 방향을 준수합니다.

## Aspose.PDF 26.7의 새로운 기능

PDF 옆-by-옆 비교 결과

`SideBySidePdfComparer::Compare()`에서 문서 및 페이지 비교 결과(변경 감지 및 세부 차이 포함)를 가져옵니다.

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

## Aspose.PDF 26.3의 새로운 기능

페이지 컬렉션 업데이트 방법

새 `PageCollection::BeginUpdate()` 및 `EndUpdate()` 메서드 사용.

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

## Aspose.PDF 26.2의 새로운 기능

RTF를 PDF로 변환

`RtfLoadOptions`를 사용하여 RTF 문서를 직접 PDF로 변환합니다.

Aspose.PDF for C++ 26.10.0 NuGet 패키지는 이러한 예제에서 필요한 헤더가 누락되어 있어, 샘플 프로젝트에서 둘 다 비활성화되었습니다.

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

불가시 텍스트 개체의 완전한 삭제

`TextFragmentAbsorber`를 사용하여 불가시 텍스트를 감지하고 삭제합니다. 여기에는 불가시 플래그, 렌더링 모드 또는 완전히 투명한 전경색으로 숨겨진 텍스트가 포함됩니다.

샘플 저장소의 `remove_hidden_text_in.pdf`를 사용하여 두 예제를 시도해 보세요. 예제는 각 페이지를 모두 검사합니다. 공유 헬퍼는 렌더링되지 않는 불가시 텍스트, 불가시 플래그, 그리고 완전히 투명한 채우기 전용 텍스트를 감지하며, 가시적인 윤곽선으로 강조된 텍스트는 보존합니다.

공용 도우미: `invisible-text-object-deletion/invisible-text-check.h`. 이 파일을 이를 포함하는 예제 옆에 저장하세요.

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

## Aspose.PDF 26.1의 새로운 기능

RTF 로딩 및 변환 API

`RtfLoadOptions` 및 `RtfConverter` API는 26.2에서 RTF 변환 기능 발표 전에 추가되었습니다.

Aspose.PDF for C++ 26.10.0에서 `RtfConverter::ToPdf`는 내부且 비공개 상태입니다. 또한 샘플 프로젝트는 NuGet 패키지에 필요한 헤더가 부족하므로 `RtfLoadOptions` 예제를 비활성화했습니다.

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

## Aspose.PDF 25.12의 새로운 기능

서명된 PDF에서 서명되지 않은 콘텐츠 감지

서명 범위를 검사하고 서명되지 않은 페이지, 양식 위젯, XForm, 주석을 검색합니다. `UnsignedContentAbsorber`.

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

## Aspose.PDF 25.11의 새로운 기능

숨겨진 데이터 정제

`HiddenDataSanitizer`와 구성 가능한 정제 옵션을 사용하여 문서에서 숨겨진 또는 민감한 데이터를 제거합니다.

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

영역과 교차하는 그래픽 복제

지정된 오프셋을 사용하여 교차하는 그래픽 복제( `PageExtensions::DuplicateIntersectingGraphics()` 사용 ).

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

## Aspose.PDF 25.10의 새로운 기능

간소화된 macOS 배포

macOS에서 외부 fontconfig 및 freetype 종속성이 더 이상 필요하지 않습니다. 포함된 동적 라이브러리는 Apple 개발자 ID로 서명되었습니다.

## Aspose.PDF 25.9의 새로운 기능

LowCode PDF 처리 API

`Aspose::Pdf::LowCode` 네임스페이스는 변환, 추출, 폼, 최적화, 보안, 서명, 테이블 및 문서 조립을 위한 API를 제공합니다. `Aspose::Pdf::Plugins` 네임스페이스는 제거되었습니다.

LowCode API를 노출하는 SDK로 프로젝트를 구성한 후 처리 전에 라이선스를 적용하세요. 입력 및 출력 경로를 별도로 설정하고, 먼저 출력 디렉터리를 생성하세요. 서명 예제는 적어도 1쪽 이상을 포함하는 PDF와 해당 개인 키를 포함하는 PFX/P12 인증서가 필요합니다.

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

## Aspose.PDF 25.8의 새로운 기능

텍스트 조각을 표 셀에 추가

`TextFragment` 객체에서 `Cells::Add()`를 사용하여 표 셀을 직접 생성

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

콘텐츠 크기 조정 중 MediaBox 변경 제어

`PdfFileEditor::ContentsResizeParameters::ChangeMediaBox`를 사용하여 페이지 MediaBox 변경 제어.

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

태깅된 목차 링크

태깅된 제목 텍스트 설정 및 목차 항목, 목록 항목, 페이지 제목을 구조 요소에 연결.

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

## Aspose.PDF 25.7에서的新機能


사각형에 대체 텍스트 조정

대체 사각형 설정 및 `TextReplaceOptions`로 글꼴 크기 조정 선택.

이 예제는 1페이지의 첫 번째 텍스트 조각을 바꾸고, 그 글꼴 크기를 사각형에 맞춥니다.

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

페이지를 비트맵으로 렌더링하기

`ImageDevice::GetBitmap()`를 사용하여 페이지 비트맵을 검색합니다.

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

주석 외형 제어

추가적인 주석 API는 기본 글꼴 설정과 `CreateExtGStateWithOpacity()`를 노출합니다.

## Aspose.PDF 25.6의 새로운 기능

자유 텍스트 주석의 리치 텍스트 서식

`FreeTextAnnotation::SetTextStyle()`를 사용하여 글꼴 설정과 볼드, 이탤릭, 밑줄 스타일을 적용합니다.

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

라이선스 정보 읽기

`License::LicenseInfo`를 통해 라이선스 세부 정보 및 만료 일자를 확인하세요.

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

## Aspose.PDF 25.5의 새로운 기능

서명 검증 및 인증서 추출

인증서 유효성 검사 옵션을 사용하여 서명을 검증하고 서명 필드에서 인증서 객체를 추출합니다.

이 저장소 예제는 `PdfFileSignature` 페이크이드(Facade)를 사용하여 서명을 유효성 검사하고 인증서 객체를 검색합니다.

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

XFA 폼 상태 점검

XFA의 존재 여부 및 렌더링 요구 사항을 `Form::HasXfa` 및 `NeedsRendering`로 확인합니다.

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

태그가 지정된 목록 요소 생성

`ITaggedContent`를 통해 목록 항목, 레이블 및 본문을 생성합니다.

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

XPS 글꼴 내보내기 옵션

`XpsSaveOptions`를 사용하여 기본 글꼴 및 내장 TrueType 글꼴 사용 설정 구성하기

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

## Aspose.PDF 25.4의 새로운 기능

자동 태깅 설정

`AutoTaggingSettings`를 사용하여 PDF 형식 변환 시 자동 태깅 및 제목 인식 구성하기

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

공유 핸들러 인터페이스

`ICustomSecurityHandler` 및 `EncryptionParameters`를 통해 사용자 정의 암호화 및 복호화 구현하기

공유 핸들러는 XOR 및 역변환 가능한 암호 인코딩을 통해 API 라이프사이클을 데모로 보여주며, 실제 보안 기능을 제공하지 않으며 프로덕션 환경의 보호용으로는 적합하지 않습니다.

공용 도우미: `custom-security-handler/demo-security-handler.h`. 이 파일을 이를 포함하는 예제 옆에 저장하세요.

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

마크다운 제목 스타일 선택

`MarkdownSaveOptions::HeadingStyle`를 사용하여 내보낼 제목 스타일을 선택하세요.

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

명시적 텍스트 상태 설정 검사

새로운 `TextState::Is...Set` 속성을 사용하여 구성된 텍스트 속성 검사.

Aspose.PDF for C++ 26.10.0에서 `TextState::Is...Set` 접근자는 보호됩니다. 샘플 프로젝트는 빌드에서 해당 코드 조각을 제외합니다.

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

적용된 라이선스 지우기

`License::ClearLicense()`를 사용하여 현재 라이선스를 지웁니다.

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

태깅된 콘텐츠 저장 메서드

`ITaggedContent::PreSave()` 및 `Save()` 메서드가 추가되었습니다.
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

## Aspose.PDF 25.3의 새로운 기능

소스의 25.3 섹션은 25.2부터 사용 가능한 마크다운 내보내기를 발표합니다. 예제에서는 `MarkdownSaveOptions`를 사용해 리소스를 `images` 디렉터리에 기록하고 HTML 이미지 태그를 생성합니다.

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

베이츠 번호 매기기 및 쪽수 매기기

`BatesNArtifact`, `PaginationArtifact`, `PageCollectionExtensions`를 사용해 베이츠 번호를 추가, 업데이트 및 삭제합니다.

두 예제 모두 두 페이지를 추가하고 모든 페이지에 번호를 적용합니다. 공유 도우미 파일을 예제 옆에 `bates-artifact.h`로 저장합니다.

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

태그 위치 Structure Elements

`AdjustPosition()` 및 `Tagged::PositionSettings`를 사용해 태그 지정된 요소의 위치를 조정합니다.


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

## Aspose.PDF 24.11의 새로운 기능

DJVU 입력이 [DjvuLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/djvuloadoptions/)를 통해 사용 가능해졌습니다.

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

## Aspose.PDF 24.10의 새로운 기능

CDR 입력이 [CdrLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/cdrloadoptions/)를 통해 사용 가능해졌습니다.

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

## Aspose.PDF 24.8의 새로운 기능

[Page::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addimage/)를 사용해 SVG를 배치하는 기능이 추가되었습니다.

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

## Aspose.PDF 24.4의 새 기능

SVG 로딩이 수정되었습니다. [SVG 변환 예제](/pdf/ko/cpp/convert-images-format-to-pdf/#convert-svg-to-pdf)를 참조하세요.

## Aspose.PDF 24.3의 새 기능

PDF에서 TIFF로의 변환이 도입되었습니다. 예제는 300 DPI 및 LZW 압축을 사용하는 [TiffDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffdevice/)를 사용하며 공백 페이지를 유지합니다.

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

## Aspose.PDF 24.2의 새로운 기능

JPX 디코딩 성능과 손상된 문서 구조 복구 기능이 개선되었습니다.

## Aspose.PDF 23.7의 새로운 기능

EPUB 내보내기 및 PCL 로딩 기능이 추가되었습니다. EPUB은 [SaveFormat::Epub](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/)를, PCL은 [PclLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pclloadoptions/)를 사용합니다.

## Aspose.PDF 23.1의 새로운 기능

DICOM 이미지 지원이 추가되었습니다.[DICOM 예제](/pdf/ko/cpp/convert-images-format-to-pdf/#convert-dicom-to-pdf)를 참조하세요.

## Aspose.PDF 22.11의 새로운 기능

최초의 공개 macOS 버전이 출시되었습니다.

## Aspose.PDF 22.5의 새로운 기능

XFA 양식 지원이 도입되었습니다. 자세한 내용은 [XFA 폼](/pdf/ko/cpp/xfa-forms/)를 참조하십시오.

## Aspose.PDF 22.4의 새로운 기능

코드베이스에 Aspose.PDF for .NET 및 Aspose.Imaging 22.4가 통합되었으며, 썸네일, 영역 생성자 및 흑백 이미지 업데이트가 적용되었습니다.

## Aspose.PDF 22.3의 새로운 기능

추가 오버로드가 ArrayView 매개변수를 수락합니다.

## Aspose.PDF 22.1의 새로운 기능

업데이트에는 CoreFX 기반의 System::Xml 구현, double-conversion 3.1.7, 및 서명된 DLL이 포함되었습니다.

## Aspose.PDF 21.10의 새로운 기능

SVG를 PDF로 변환 기능이 추가되었습니다. 참조: [기본 및 고급 SVG 변환](/pdf/ko/cpp/convert-images-format-to-pdf/#convert-svg-to-pdf).

## Aspose.PDF 21.4의 새로운 기능

[SaveFormat::Html](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/)를 통해 HTML 내보내기 기능이 추가되었습니다.
