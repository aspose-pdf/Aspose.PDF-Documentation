---
title: Adicionar cabeçalhos e rodapés PDF em C++
linktitle: Adicionar Cabeçalhos e Rodapés
type: docs
weight: 20
url: /pt/cpp/add-headers-and-footers-of-pdf-file/
description: Adicionar texto, imagens, HTML, LaTeX, tabelas e espaços reservados para números de página aos cabeçalhos e rodapés PDF usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Criar Cabeçalhos e Rodapés PDF com Conteúdo Misto em C++
Abstract: Aprenda como adicionar conteúdo de texto, imagem, HTML, LaTeX e tabelas aos cabeçalhos e rodapés PDF com Aspose.PDF for C++. Os exemplos também demonstram espaços reservados para números de página.
---

Adicione texto, imagens, HTML, LaTeX, tabelas e espaços reservados para número de página em cabeçalhos e rodapés de PDF usando Aspose.PDF for C++.

## Adicionar cabeçalhos e rodapés de texto

1. Crie objetos [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/) separados para o cabeçalho e o rodapé.
1. Adicione um [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) a cada objeto.
1. Defina margens com [MarginInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/margininfo/).
1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Atribuir o cabeçalho e o rodapé a cada [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddHeaderAndFooterAsText(System::String inputFile, System::String outputFile)
{
    auto header = MakeObject<HeaderFooter>();
    header->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Demo header"));

    auto footer = MakeObject<HeaderFooter>();
    footer->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Demo footer"));

    auto margin = MakeObject<MarginInfo>();
    margin->set_Left(50);
    margin->set_Top(20);
    header->set_Margin(margin);
    footer->set_Margin(margin);

    auto document = MakeObject<Document>(inputFile);

    for (int i = 1; i <= document->get_Pages()->get_Count(); i++) {
        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```

## Adicionar cabeçalhos e rodapés de imagem

1. Crie objetos [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) separados usando imageFile.
1. Adicione cada imagem a uma [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/).
1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Defina as margens e atribua o cabeçalho e o rodapé a cada [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;

void AddHeaderAndFooterAsImage(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto headerImage = MakeObject<Image>();
    headerImage->set_File(imageFile);
    auto header = MakeObject<HeaderFooter>();
    header->get_Paragraphs()->Add(headerImage);

    auto footerImage = MakeObject<Image>();
    footerImage->set_File(imageFile);
    auto footer = MakeObject<HeaderFooter>();
    footer->get_Paragraphs()->Add(footerImage);

    auto document = MakeObject<Document>(inputFile);

    for (int i = 1; i <= document->get_Pages()->get_Count(); i++) {
        auto margin = MakeObject<MarginInfo>();
        margin->set_Left(50);
        header->set_Margin(margin);
        footer->set_Margin(margin);
        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```

## Adicionar cabeçalhos e rodapés em HTML

O README fornecido relata que este exemplo foi compilado, mas lançou uma exceção durante a salvamento com a SDK 26.7.0 em HtmlFragment::ConvertToPages. O uso da API é preservado; verifique-o com a versão da SDK que você utiliza.

1. Crie dois objetos [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/).
1. Adicione conteúdo [HtmlFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlfragment/) a cada um e defina as margens.
1. Abra a entrada PDF como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Atribua o cabeçalho e o rodapé a cada [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/Generator/HtmlFragment.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;

// Port of AddHeaderFooterExamples.addHeaderAndFooterAsHtml.
// SDK 26.7.0 throws from HtmlFragment::ConvertToPages when saving this example.
void AddHeaderAndFooterAsHtml(System::String inputFile, System::String outputFile)
{
    auto header = MakeObject<HeaderFooter>();
    header->get_Paragraphs()->Add(MakeObject<HtmlFragment>(u"This is an HTML <strong>Header</strong>"));

    auto footer = MakeObject<HeaderFooter>();
    footer->get_Paragraphs()->Add(MakeObject<HtmlFragment>(u"Powered by <i>Aspose.PDF</i>"));

    auto margin = MakeObject<MarginInfo>();
    margin->set_Left(50);
    margin->set_Top(20);
    header->set_Margin(margin);
    footer->set_Margin(margin);

    auto document = MakeObject<Document>(inputFile);

    for (int i = 1; i <= document->get_Pages()->get_Count(); i++) {
        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```

## Adicionar cabeçalhos e rodapés em LaTeX

O rodapé inclui o ano literal fornecido 2025 e interpola a contagem total de páginas. Preservar ou adaptar este conteúdo de exemplo para o seu documento.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Leia a contagem de páginas.
1. Crie objetos [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/) contendo conteúdo [TeXFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/texfragment/) para cada página.
1. Atribua o cabeçalho e o rodapé ao [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TeXFragment.h>

using namespace System;
using namespace Aspose::Pdf;

void AddHeaderAndFooterAsLatex(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    int pageCount = document->get_Pages()->get_Count();
    for (int i = 1; i <= pageCount; i++) {
        auto header = MakeObject<HeaderFooter>();
        header->get_Paragraphs()->Add(MakeObject<TeXFragment>(u"This is a LaTeX Header. \\today\\", true));

        auto footer = MakeObject<HeaderFooter>();
        footer->get_Paragraphs()->Add(MakeObject<TeXFragment>(String::Format(u"\\copyright\\ 2025 My Company -- Page \\thepage\\ is {0}", pageCount), true));

        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```

## Adicionar cabeçalhos e rodapés de tabela

As larguras das colunas utilizam o valor fixo 594 da amostra e as margens do cabeçalho ou rodapé. Ajuste-as para tamanhos de página diferentes.

1. Configure header and footer [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) objetos usando Arial de [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/).
1. Crie objetos [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/) e adicione um [Table](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) a cada um.
1. Preencha as tabelas com o texto do cabeçalho e rodapé e defina as margens.
1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Atribua o cabeçalho e o rodapé a cada [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddHeaderAndFooterAsTable(System::String inputFile, System::String outputFile)
{
    auto textStateHeader = MakeObject<TextState>();
    textStateHeader->set_Font(FontRepository::FindFont(u"Arial"));
    textStateHeader->set_FontSize(12);
    textStateHeader->set_HorizontalAlignment(HorizontalAlignment::Center);

    auto textStateFooter = MakeObject<TextState>();
    textStateFooter->set_Font(FontRepository::FindFont(u"Arial"));
    textStateFooter->set_FontSize(12);
    textStateFooter->set_HorizontalAlignment(HorizontalAlignment::Left);

    auto header = MakeObject<HeaderFooter>();
    auto footer = MakeObject<HeaderFooter>();

    auto tableHeader = MakeObject<Table>();
    tableHeader->set_ColumnWidths(String::Format(u"{0}", 594 - header->get_Margin()->get_Left() - header->get_Margin()->get_Right()));
    tableHeader->get_Rows()->Add()->get_Cells()->Add(u"This is a Table Header", textStateHeader);

    auto table = MakeObject<Table>();
    table->set_ColumnWidths(String::Format(u"{0}", 594 - footer->get_Margin()->get_Left() - footer->get_Margin()->get_Right()));
    table->get_Rows()->Add()->get_Cells()->Add(u"Powered by Aspose.PDF", textStateFooter);

    header->get_Paragraphs()->Add(tableHeader);
    footer->get_Paragraphs()->Add(table);
    footer->get_Margin()->set_Left(150);

    auto document = MakeObject<Document>(inputFile);

    for (int i = 1; i <= document->get_Pages()->get_Count(); i++) {
        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```

## Usar marcadores de página

1. Crie objetos [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/).
1. Adicione o conteúdo de [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) usando $p para o número da página e $P para a contagem total de páginas.
1. Defina as margens.
1. Abra a entrada PDF como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Atribuir o cabeçalho e o rodapé a cada [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void UsingHeaderAndFooterForPageNumbering(System::String inputFile, System::String outputFile)
{
    auto header = MakeObject<HeaderFooter>();
    header->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Page $p from $P"));

    auto footer = MakeObject<HeaderFooter>();
    footer->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Page $p / $P"));

    auto margin = MakeObject<MarginInfo>();
    margin->set_Left(50);
    margin->set_Top(20);
    header->set_Margin(margin);
    footer->set_Margin(margin);

    auto document = MakeObject<Document>(inputFile);

    for (int i = 1; i <= document->get_Pages()->get_Count(); i++) {
        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```
