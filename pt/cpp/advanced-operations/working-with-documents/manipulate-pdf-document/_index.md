---
title: Manipular documentos PDF em C++
linktitle: Manipular documentos PDF
type: docs
weight: 30
url: /pt/cpp/manipulate-pdf-document/
description: Validar documentos PDF/A, criar e formatar uma tabela de conteúdos, adicionar um alerta de expiração e aplanar um PDF com Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Validar PDF/A, Construir o Conteúdo e Aplanar PDFs em C++
Abstract: Aprenda como validar documentos PDF/A e criar ou formatar uma tabela de conteúdos com Aspose.PDF for C++. Exemplos adicionais incluem adicionar um alerta de data de expiração e aplanar conteúdo PDF.
---

Validar documentos PDF/A, criar e formatar uma tabela de conteúdos, adicionar um alerta de expiração e planificar um PDF com Aspose.PDF for C++.

## Validar PDF/A-1a

O caminho de saída é um relatório de validação, não um PDF convertido. A validação não converte o documento.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Chame [Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/validate/) com o caminho da saída do relatório e PdfFormat::PDF_A_1A.
1. Use o resultado Booleano para imprimir o status da validação.

```cpp
#include <system/string.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>

using namespace System;
using namespace Aspose::Pdf;

void ValidatePdfaStandardA1a(String inputFile, String outputFile) {
    auto document = System::MakeObject<Document>(inputFile);
    if (document->Validate(outputFile, PdfFormat::PDF_A_1A)) {
        Console::WriteLine(u"Document is valid according to PDF/A-1a standard.");
    }
    else {
        Console::WriteLine(u"Document is not valid according to PDF/A-1a standard.");
    }
}
```

## Validar PDF/A-1b

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Chame [Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/validate/) com o caminho da saída do relatório e PdfFormat::PDF_A_1B.
1. Use o resultado Booleano para imprimir o status da validação.

```cpp
#include <system/string.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>

using namespace System;
using namespace Aspose::Pdf;

void ValidatePdfaStandardA1b(String inputFile, String outputFile) {
    auto document = System::MakeObject<Document>(inputFile);
    if (document->Validate(outputFile, PdfFormat::PDF_A_1B)) {
        Console::WriteLine(u"Document is valid according to PDF/A-1b standard.");
    }
    else {
        Console::WriteLine(u"Document is not valid according to PDF/A-1b standard.");
    }
}
```

## Adicionar uma tabela de conteúdos

O exemplo utiliza dois títulos fornecidos em vez de detectar cabeçalhos a partir do PDF de entrada.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Insira uma nova página na posição 1.
1. Crie [TocInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/tocinfo/) e defina seu título usando um [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).
1. Crie entradas para [Heading](https://reference.aspose.com/pdf/cpp/aspose.pdf/heading/) de até duas páginas originais.
1. Defina cada página de destino e a coordenada superior, e adicione cada entrada à página de índice.
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/string.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Generator/TocInfo.h>
#include <Aspose.PDF.Cpp/Generator/Heading.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


void AddTableOfContents(String inputFile, String outputFile) {
    auto document = MakeObject<Document>(inputFile);
    auto tocPage = document->get_Pages()->Insert(1);
    auto tocInfo = MakeObject<TocInfo>();
    auto title = MakeObject<TextFragment>(u"Table Of Contents");
    title->get_TextState()->set_FontSize(20);
    title->get_TextState()->set_FontStyle(FontStyles::Bold);
    tocInfo->set_Title(title);
    tocPage->set_TocInfo(tocInfo);

    const int length = 2;
    String titles[length] = { u"First page", u"Second page" };
    for (int index = 0; index < length && index + 2 <= document->get_Pages()->get_Count(); index++)
    {
        auto heading = MakeObject<Heading>(1);
        auto segment = MakeObject<TextSegment>(titles[index]);
        heading->set_TocPage(tocPage);
        heading->get_Segments()->Add(segment);
        auto destinationPage = document->get_Pages()->idx_get(index + 2);
        heading->set_DestinationPage(destinationPage);
        heading->set_Top(destinationPage->get_Rect()->get_Height());
        tocPage->get_Paragraphs()->Add(heading);
    }
    document->Save(outputFile);
}
```

## Formatar níveis da tabela de conteúdos

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Adicione uma página de índice e atribua [TocInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/tocinfo/).
1. Configure quatro níveis de formatos com margens, líderes e estilos de texto.
1. Acrescente uma página de conteúdo com objetos [Heading](https://reference.aspose.com/pdf/cpp/aspose.pdf/heading/) para os níveis 1 a 4.
1. Habilitar sequência automática e inclusão no índice.
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/console.h>
#include <system/string.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Heading.h>
#include <Aspose.PDF.Cpp/Generator/LevelFormat.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TocInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TabStop.h>
#include <Aspose.PDF.Cpp/Text/TabStops.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SetTocLevels(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto tocPage = document->get_Pages()->Add();
    auto tocInfo = MakeObject<TocInfo>();
    tocInfo->set_LineDash(TabLeaderType::Solid);
    auto title = MakeObject<TextFragment>(u"Table Of Contents");
    title->get_TextState()->set_FontSize(30);
    tocInfo->set_Title(title);
    tocPage->set_TocInfo(tocInfo);

    tocInfo->set_FormatArrayLength(4);
    tocInfo->get_FormatArray()[0]->get_Margin()->set_Left(0);
    tocInfo->get_FormatArray()[0]->get_Margin()->set_Right(30);
    tocInfo->get_FormatArray()[0]->set_LineDash(TabLeaderType::Dot);
    tocInfo->get_FormatArray()[0]->get_TextState()->set_FontStyle(FontStyles::Bold | FontStyles::Italic);
    tocInfo->get_FormatArray()[1]->get_Margin()->set_Left(10);
    tocInfo->get_FormatArray()[1]->get_Margin()->set_Right(30);
    tocInfo->get_FormatArray()[1]->set_LineDash(TabLeaderType::None);
    tocInfo->get_FormatArray()[1]->get_TextState()->set_FontSize(10);
    tocInfo->get_FormatArray()[2]->get_Margin()->set_Left(20);
    tocInfo->get_FormatArray()[2]->get_Margin()->set_Right(30);
    tocInfo->get_FormatArray()[2]->get_TextState()->set_FontStyle(FontStyles::Bold);
    tocInfo->get_FormatArray()[3]->set_LineDash(TabLeaderType::Solid);
    tocInfo->get_FormatArray()[3]->get_Margin()->set_Left(30);
    tocInfo->get_FormatArray()[3]->get_Margin()->set_Right(30);
    tocInfo->get_FormatArray()[3]->get_TextState()->set_FontStyle(FontStyles::Bold);

    auto page = document->get_Pages()->Add();
    for (int level = 1; level < 5; level++) {
        auto heading = MakeObject<Heading>(level);
        heading->set_IsAutoSequence(true);
        heading->set_TocPage(tocPage);
        heading->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
        heading->get_Segments()->Add(MakeObject<TextSegment>(String::Format(u"Sample Heading {0}", level)));
        heading->set_IsInList(true);
        page->get_Paragraphs()->Add(heading);
    }

    document->Save(outputFile);
}
```

## Ocultar números de página no índice

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Anexe uma página de índice e configurar [TocInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/tocinfo/).
1. Defina IsShowPageNumbers como false.
1. Configure os formatos de nível e adicione uma amostra [Heading](https://reference.aspose.com/pdf/cpp/aspose.pdf/heading/) a uma nova página de conteúdo.
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/console.h>
#include <system/string.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Heading.h>
#include <Aspose.PDF.Cpp/Generator/LevelFormat.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TocInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void HidePageNumbersInToc(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto tocPage = document->get_Pages()->Add();
    auto tocInfo = MakeObject<TocInfo>();
    auto title = MakeObject<TextFragment>(u"Table Of Contents");
    title->get_TextState()->set_FontSize(20);
    title->get_TextState()->set_FontStyle(FontStyles::Bold);
    tocInfo->set_Title(title);
    tocInfo->set_IsShowPageNumbers(false);
    tocPage->set_TocInfo(tocInfo);

    tocInfo->set_FormatArrayLength(4);
    tocInfo->get_FormatArray()[0]->get_Margin()->set_Right(0);
    tocInfo->get_FormatArray()[0]->get_TextState()->set_FontStyle(FontStyles::Bold | FontStyles::Italic);
    tocInfo->get_FormatArray()[1]->get_Margin()->set_Left(30);
    tocInfo->get_FormatArray()[1]->get_TextState()->set_Underline(true);
    tocInfo->get_FormatArray()[1]->get_TextState()->set_FontSize(10);
    tocInfo->get_FormatArray()[2]->get_TextState()->set_FontStyle(FontStyles::Bold);
    tocInfo->get_FormatArray()[3]->get_TextState()->set_FontStyle(FontStyles::Bold);

    auto page = document->get_Pages()->Add();
    auto heading = MakeObject<Heading>(1);
    heading->set_TocPage(tocPage);

    heading->set_IsAutoSequence(true);
    heading->set_IsInList(true);
    heading->get_Segments()->Add(MakeObject<TextSegment>(u"this is heading of level 1"));
    page->get_Paragraphs()->Add(heading);

    document->Save(outputFile);
}
```

## Adicionar um prefixo aos números de página da tabela de conteúdos

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Insira uma página de índice na posição 1 e atribuir [TocInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/tocinfo/).
1. Defina PageNumbersPrefix como P.
1. Crie entradas para [Heading](https://reference.aspose.com/pdf/cpp/aspose.pdf/heading/) em todas as páginas restantes e atribuir seus destinos.
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/console.h>
#include <system/string.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Heading.h>
#include <Aspose.PDF.Cpp/Generator/LevelFormat.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TocInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CustomizePageNumbersInToc(String inputFile, String outputFile) {
    auto document = MakeObject<Document>(inputFile);
    auto tocPage = document->get_Pages()->Insert(1);
    auto tocInfo = MakeObject<TocInfo>();
    auto title = MakeObject<TextFragment>(u"Table Of Contents");
    title->get_TextState()->set_FontSize(20);
    title->get_TextState()->set_FontStyle(FontStyles::Bold);
    tocInfo->set_Title(title);
    tocInfo->set_PageNumbersPrefix(u"P");
    tocPage->set_TocInfo(tocInfo);

    for (int index = 2; index <= document->get_Pages()->get_Count(); index++) {
        auto page = document->get_Pages()->idx_get(index);
        auto heading = MakeObject<Heading>(1);
        heading->set_TocPage(tocPage);
        heading->set_DestinationPage(page);
        heading->set_Top(page->get_Rect()->get_Height());
        heading->get_Segments()->Add(MakeObject<TextSegment>(String::Format(u"Page {0}", index - 1)));
        tocPage->get_Paragraphs()->Add(heading);
    }

    document->Save(outputFile);
}
```

## Adicionar um alerta de data de expiração

Isso exibe um alerta em visualizadores que suportam e ativam PDF JavaScript. Ele não impede o acesso ao arquivo e substitui qualquer ação de abertura existente.

1. Validar a data do calendário fornecida.
1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Construa JavaScript usando a data de validade com o mês em base zero.
1. Atribuir uma [JavascriptAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/javascriptaction/) ao OpenAction.
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/date_time.h>
#include <system/string.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/JavascriptAction.h>

using namespace System;
using namespace Aspose::Pdf;

void SetPdfExpiryDate(String inputFile, String outputFile, int year, int month, int day)
{
    // DateTime validates the calendar date; JavaScript months are zero-based.
    const DateTime expiry(year, month, day);
    auto document = MakeObject<Document>(inputFile);
    auto code = String::Format(
        u"var expiry = new Date({0}, {1}, {2});\n"
        u"if (new Date().getTime() >= expiry.getTime())\n"
        u"    app.alert('The file is expired. You need a new one.');",
        expiry.get_Year(), expiry.get_Month() - 1, expiry.get_Day());
    // This is a viewer alert, not access control or encryption.
    document->set_OpenAction(MakeObject<Annotations::JavascriptAction>(code));
    document->Save(outputFile);
}
```

## Achatar um PDF

O achatamento transforma o conteúdo interativo em conteúdo de página. Mantenha o PDF original se precisar conservar campos editáveis ou anotações.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Chame [Flatten()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/flatten/) no documento.
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/console.h>
#include <system/string.h>

#include <Aspose.PDF.Cpp/Document.h>

using namespace System;
using namespace Aspose::Pdf;

void FlattenFillablePdf(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->Flatten();
    document->Save(outputFile);
}
```
