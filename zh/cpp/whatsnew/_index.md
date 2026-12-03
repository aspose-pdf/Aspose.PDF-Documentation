---
title: 新功能
linktitle: 新功能
type: docs
weight: 10
url: /zh/cpp/whatsnew/
description: 审阅所选 Aspose.PDF for C++ 发行亮点，包括新的转换格式、图像处理、表单以及运行时改进。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.8
TechArticle: false
AlternativeHeadline: Aspose.PDF for C++ 发布亮点
Abstract: 探索从 21.4 到 26.10 的精选 C++ 发行更新，包括 Markdown 和 RTF 转换、可访问性、文档安全、注释以及 PDF 比较。发行说明提供完整的变更历史。
---

此页面重点介绍了 Aspose.PDF for C++ 的精选新功能。已审查 25.3 至 26.10 版的新增功能；仅包含修复、性能改进或代码库更新的发行版已在此摘要中省略。有关完整的变更历史，请参阅 [Aspose.PDF for C++ 发行说明 ](https://releases.aspose.com/pdf/cpp/release-notes/).

## Aspose.PDF 26.10 中有什么新内容

在 PDF 生成过程中保留字面特殊符号

使用 `Page::ProcessSpecialSymbols` 控制占位符处理。禁用它以保留诸如 `$p` 和 `$P` 之类的序列为字面文本。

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

## Aspose.PDF 26.9 有哪些新功能

在 PDF 转 PPTX 转换中保留下划线和删除线格式

使用 `PptxSaveOptions::RecognizeUnderlineAndStrikeout` 识别下划线和删除线格式。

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

解析嵌入文件的名称

使用 `FileSpecification::GetFileName()` 解析嵌入的文件名。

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

## 在 Aspose.PDF 26.8 中有什么新内容

JPEG EXIF 方向支持

在加载 JPEG 图像时尊重 EXIF 方向。

## 在 Aspose.PDF 26.7 中有什么新内容

并排 PDF 比较结果

从 `SideBySidePdfComparer::Compare()` 检索文档和页面比较结果，包括变更检测和详细差异。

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

## Aspose.PDF 26.3 有哪些新功能

页面集合更新方法

使用新的 `PageCollection::BeginUpdate()` 和 `EndUpdate()` 方法。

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

## Aspose.PDF 26.2 有哪些新功能

RTF 转 PDF 转换

使用 `RtfLoadOptions` 将 RTF 文档直接转换为 PDF。

针对 C++ 26.10.0 NuGet 包的 Aspose.PDF for C++ 缺少这些示例所需的头文件，因此在示例项目中这两者均被禁用。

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

完整删除不可见的文本对象

使用 `TextFragmentAbsorber` 检测并移除不可见文本，包括因不可见标志、渲染模式或完全透明的前景颜色而隐藏的文本。

使用示例仓库中的 `remove_hidden_text_in.pdf` 来尝试两个示例。示例会检查每一页。共享的帮助程序会检测不可见渲染、不可见标志以及仅填充且完全透明的文本；它会保留带有可见描边轮廓的文本。

共享助手：`invisible-text-object-deletion/invisible-text-check.h`。请将此文件保存到包含它的示例旁边。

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

## Aspose.PDF 26.1 中有什么新内容

RTF 加载和转换 API

在 26.2 版本中，RTF 转换功能宣布之前，已添加了 `RtfLoadOptions` 和 `RtfConverter` API。

在 Aspose.PDF for C++ 26.10.0，`RtfConverter::ToPdf` 是内部的且未导出。示例项目还禁用了 `RtfLoadOptions` 示例，因为 NuGet 包缺少必需的头文件。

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

## Aspose.PDF 25.12 中有什么新内容？

检测已签名 PDF 中的未签名内容

检查签名覆盖范围并使用 `UnsignedContentAbsorber` 检索未签名的页面、表单小部件、XForms 和注释。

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

## Aspose.PDF 25.11 有哪些新功能？

隐藏数据清理

使用 `HiddenDataSanitizer` 并通过可配置的清理选项删除隐藏或敏感的文档数据。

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

复制与区域相交的图形

使用 `PageExtensions::DuplicateIntersectingGraphics()` 以指定的偏移量复制相交的图形。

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

## Aspose.PDF 25.10 有哪些新内容

简化的 macOS 部署

在 macOS 上不再需要外部的 fontconfig 和 freetype 依赖。包含的动态库已使用 Apple 开发者 ID 进行签名。

## 在 Aspose.PDF 25.9 中有哪些新功能

低代码 PDF 处理 API

The `Aspose::Pdf::LowCode` 命名空间提供用于转换、提取、表单、优化、安全、签名、表格和文档组装的 API。The `Aspose::Pdf::Plugins` 命名空间已被移除。

在处理之前，使用公开 LowCode API 的 SDK 配置项目并应用许可证。使用单独的输入和输出路径，并首先创建输出目录。签名示例需要一个至少包含一页的 PDF，以及一个包含其私钥的 PFX/P12 证书。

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

## 在 Aspose.PDF 25.8 中有什么新内容

向表格单元格添加文本片段

使用 `Cells::Add()` 直接从 `TextFragment` 对象创建表格单元格。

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

在内容重设大小时控制 MediaBox 的更改

使用 `PdfFileEditor::ContentsResizeParameters::ChangeMediaBox` 控制页面 MediaBox 的更改。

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

已标记的目录链接

设置带标签的标题文本，并将目录条目、列表项和页面标题连接到结构元素。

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

## Aspose.PDF 25.7 中有什么新功能


将替换文本调整为矩形

设置替换矩形，并使用 `TextReplaceOptions` 进行字体大小调整。

这些示例在第 1 页替换第一个文本片段，并将其字体大小调整至匹配矩形。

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

将页面渲染为位图

使用 `ImageDevice::GetBitmap()` 检索页面位图。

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

注释外观控制

附加注释 API 暴露默认字体设置和 `CreateExtGStateWithOpacity()`。

## Aspose.PDF 25.6 有哪些新功能

自由文本批注的富文本样式

使用 `FreeTextAnnotation::SetTextStyle()` 应用字体设置以及粗体、斜体或下划线样式。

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

读取许可证信息

通过 `License::LicenseInfo` 访问许可证详情和到期日期。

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

## 在 Aspose.PDF 25.5 中有什么新功能？

签名验证和证书提取

使用证书验证选项验证签名，并从签名字段中提取证书对象。

这些仓库示例使用 `PdfFileSignature` 外观来验证签名并检索证书对象。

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

检查 XFA 表单状态

使用 `Form::HasXfa` 和 `NeedsRendering` 检查 XFA 的存在性和渲染要求。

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

创建已标记的列表元素

通过 `ITaggedContent` 创建列表项、标签和正文。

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

XPS 导出字体选项

使用 `XpsSaveOptions` 配置默认字体和嵌入的 TrueType 字体的使用。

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

## Aspose.PDF 25.4 有哪些新功能

自动标记设置

使用 `AutoTaggingSettings` 在 PDF 格式转换期间配置自动标记和标题识别。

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

自定义安全处理程序接口

通过 `ICustomSecurityHandler` 和 `EncryptionParameters` 实现自定义加密和解密。

共享处理程序演示了使用 XOR 和可逆密码编码的 API 生命周期；它并未提供有意义的安全性，且不适用于生产环境的保护。

共享帮助程序：`custom-security-handler/demo-security-handler.h`。将此文件保存于包含它的示例旁边。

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

Markdown 标题样式选择

使用 `MarkdownSaveOptions::HeadingStyle` 选择导出的标题样式。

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

检查显式文本状态设置

使用新的 `TextState::Is...Set` 属性来检查已配置的文本属性。

在 C++ 26.10.0 中，`TextState::Is...Set` 访问器在 Aspose.PDF for C++ 中受保护。示例项目在其构建中排除了这些代码片段。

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

清除已应用的许可证

使用 `License::ClearLicense()` 清除当前许可证。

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

标记内容保存方法

已添加 `ITaggedContent::PreSave()` 和 `Save()` 方法。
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

## Aspose.PDF 25.3 中有哪些新功能

源的 25.3 节宣布了 Markdown 导出，自 25.2 起可用。示例使用 `MarkdownSaveOptions` 将资源写入 `images` 目录，并生成 HTML 图像标签。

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

贝茨编号和分页

使用 `BatesNArtifact`、`PaginationArtifact` 和 `PageCollectionExtensions` 添加、更新和删除 Bates 编号。

两个示例都追加了两页并对所有页面进行编号。将共享的帮助程序保存为 `bates-artifact.h`，放在示例旁边。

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

定位 Tagged Structure Elements（结构化元素）

使用 `AdjustPosition()` 和 `Tagged::PositionSettings` 调整标记元素的放置位置。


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

## 在 Aspose.PDF 24.11 中有什么新内容

DJVU 输入通过 [DjvuLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/djvuloadoptions/) 可用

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

## Aspose.PDF 24.10 中有哪些新功能

通过 [CdrLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/cdrloadoptions/) 可获得 CDR 输入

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

## 在 Aspose.PDF 24.8 中有哪些新功能

已通过 [Page::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addimage/) 添加了 SVG 放置。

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

## Aspose.PDF 24.4 的新功能是什么

已修正 SVG 加载。请参阅 [SVG 转换示例 ](/pdf/zh/cpp/convert-images-format-to-pdf/#convert-svg-to-pdf)。

## 在 Aspose.PDF 24.3 中有什么新内容

已引入 PDF 转 TIFF 转换。示例使用 [TiffDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffdevice/)，分辨率为 300 DPI，采用 LZW 压缩，并保留空白页。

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

## 在 Aspose.PDF 24.2 中有什么新内容

JPX 解码性能和对畸形文档结构的恢复已得到改进。

## 在 Aspose.PDF 23.7 中有什么新内容

已添加 EPUB 导出和 PCL 加载。EPUB 使用 [SaveFormat::Epub](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/);，PCL 使用 [PclLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pclloadoptions/).。

## Aspose.PDF 23.1 有哪些新功能

已添加 DICOM 图像支持。请参阅 [将图像转换为 PDF](/pdf/zh/cpp/convert-images-format-to-pdf/#convert-dicom-to-pdf)。

## 在 Aspose.PDF 22.11 中有什么新内容？

第一个公开的 macOS 版本已发布。

## Aspose.PDF 22.5 的新功能是什么

已引入 XFA 表单支持。请参阅 [XFA 表单](/pdf/zh/cpp/xfa-forms/)。

## Aspose.PDF 22.4 有哪些新功能？

该代码库已为 .NET 和 Aspose.Imaging 22.4 集成了 Aspose.PDF for .NET，并进行了缩略图、区域构造器和单色图像的更新。

## 在 Aspose.PDF 22.3 有哪些新功能

额外的重载接受 ArrayView 参数。

## Aspose.PDF 22.1 有哪些新内容

更新包括基于 CoreFX 的 System::Xml 实现、double-conversion 3.1.7 和已签名的 DLL。

## 在 Aspose.PDF 21.10 中有哪些新功能？

SVG-to-PDF 转换已可用。请参阅 [基础和高级 SVG 转换 ](/pdf/zh/cpp/convert-images-format-to-pdf/#convert-svg-to-pdf)。

## Aspose.PDF 21.4 有哪些新功能

HTML 导出已通过 [SaveFormat::Html](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/) 可用
