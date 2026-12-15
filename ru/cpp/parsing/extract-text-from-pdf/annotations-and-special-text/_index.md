---
title: "Извлечение аннотаций и специального текста на C++"
linktitle: "Аннотации и специальный текст"
type: docs
weight: 40
url: /ru/cpp/annotation-and-special-text/
description: "Чтение выделенного текста, текста штампов и флагов надстрочного или подстрочного индекса из PDF-файлов с помощью Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Чтение PDF выделений, текста штампов и текстовых флагов на C++"
Abstract: "Узнайте, как считывать выделенный текст и текст штампов с помощью Aspose.PDF for C++. Дополнительные примеры демонстрируют извлечение текста со страницы и проверку текстовых фрагментов на наличие флагов надстрочного и подстрочного индекса."
---

Чтение выделенного текста, текста штампов и флагов надстрочного или подстрочного индекса из PDF-файлов с помощью Aspose.PDF for C++.

## Извлечение выделенного текста

Прочитать текст, помеченный выделениями-аннотациями на странице 1.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Переберите аннотации на первой странице.
1. Выберите аннотации-выделения и приведите их к типу [HighlightAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/highlightannotation/).
1. Вызовите [GetMarkedText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/highlightannotation/) и выведите результат.

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/HighlightAnnotation.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void ExtractHighlightedText(String inputFile) {
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Highlight) {
            auto highlightAnnotation = System::ExplicitCast<Aspose::Pdf::Annotations::HighlightAnnotation>(annotation);
            System::Console::WriteLine(highlightAnnotation->GetMarkedText());
        }
    }
}
```

## Извлечение текста внешнего вида штампа

Прочитать текст из обычного внешнего вида аннотаций-штампов на странице 1.

Для этого требуется соответствующий обычный внешний вид, содержащий извлекаемый текст; OCR для штампов, содержащих только изображения, не выполняется.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Переберите аннотации на первой странице и выберите штампы.
1. Создайте [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/).
1. Получите обычную запись внешнего вида N и выполните приведение к типу XForm.
1. Обойдите внешний вид с помощью абсорбера и выведите его текст.

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AppearanceDictionary.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/StampAnnotation.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/XForm.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

void ExtractStampText(String inputFile) {
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Stamp) {
            auto textAbsorber = MakeObject<TextAbsorber>();
            auto ap = annotation->get_Appearance()->idx_get(u"N");
            textAbsorber->Visit(System::ExplicitCast<XForm>(ap));
            System::Console::WriteLine(textAbsorber->get_Text());
        }
    }
}
```

## Извлечение текста страницы, включая специальный текст

Извлечь фрагменты текста с выбранной страницы и сохранить объединённый текст.

Несмотря на название функции ExtractSuperSubText, данный пример извлекает весь текст страницы; он не фильтрует надстрочные и подстрочные символы.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/).
1. Выберите pageNumber и вызовите Accept() с абсорбером.
1. Запишите извлеченный текст в выходной файл.

```cpp
#include <system/console.h>
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>


using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

void ExtractSuperSubText(String inputFile, String outputFile, int pageNumber) {
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->idx_get(pageNumber)->Accept(absorber);
    System::IO::File::WriteAllText(outputFile, absorber->get_Text());
}
```

## Проверка флагов верхнего и нижнего индекса

Сформировать отчет о тексте и флагах форматирования для каждого фрагмента на выбранной странице.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Обработайте pageNumber с помощью [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/).
1. Переберите извлеченные фрагменты.
1. Прочитайте текст каждого фрагмента и флаги верхнего и нижнего индекса из его текстового состояния.
1. Запишите сведения в выходной файл.

```cpp
#include <system/console.h>
#include <system/io/file.h>
#include <system/text/string_builder.h>
#include <system/environment.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

void ExtractSuperSubDetails(String inputFile, String outputFile, int pageNumber) {
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->idx_get(pageNumber)->Accept(absorber);
    auto details = MakeObject<System::Text::StringBuilder>();
    for (auto& fragment : absorber->get_TextFragments()) {
        details->Append(u"Text: '")->Append(fragment->get_Text())
            ->Append(u"' | Superscript: ")->Append(fragment->get_TextState()->get_Superscript())
            ->Append(u" | Subscript: ")->Append(fragment->get_TextState()->get_Subscript())
            ->Append(System::Environment::get_NewLine());
    }
    System::IO::File::WriteAllText(outputFile, details->ToString());
}
```
