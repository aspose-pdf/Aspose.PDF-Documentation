---
title: Criar um PDF com imagens, texto e uma tabela em C++
linktitle: Criação de um PDF complexo
type: docs
weight: 30
url: /pt/cpp/complex-pdf-example/
description: Construir um PDF contendo uma imagem, um cabeçalho estilizado, um parágrafo e uma tabela de duas colunas usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Combinar imagens, texto estilizado e tabelas em um PDF em C++
Abstract: Criar um PDF com uma imagem, um título centralizado, um texto descritivo e uma tabela horária formatada usando Aspose.PDF for C++. O exemplo define as bordas da tabela, o preenchimento das células, as cores do cabeçalho e dez linhas de horários de partida de exemplo.
---

A função ComplexExample combina uma imagem, um cabeçalho, um texto descritivo e uma tabela de duas colunas em um novo PDF. O cabeçalho e os horários de partida do ferro-velho são exemplos.

Configure o SDK do Aspose.PDF para C++ e disponibilize as fontes Arial, Times New Roman e Helvetica. Forneça um caminho de imagem para imageFile e um caminho gravável para o PDF em outputFile.

## Construir o conteúdo do documento

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e adicione uma página com [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Adicione imageFile com [Page::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addimage/) utilizando o [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) (20, 730, 120, 830).
1. Crie um cabeçalho [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) com fonte Arial, tamanho 24, alinhamento centralizado e posição de origem em (130, 720).
1. Adicione o cabeçalho à coleção de parágrafos da página [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/).
1. Crie a descrição [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) com a fonte Times New Roman, tamanho 14, e alinhamento à esquerda, em seguida, adicione-a à página.
1. Crie uma [Tabela](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) com duas colunas, cada uma com 200 unidades de largura.
1. Configure as bordas da tabela e das células com [BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/),, preenchimento com [MarginInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/margininfo/), e a fonte padrão das células através de [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/).
1. Adicione uma linha de cabeçalho usando [Rows::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/rows/add/), com as células 'Cidade de Partida' e 'Ilha de Partida', fundo cinza e texto branco Smoke.
1. Adicione dez linhas de dados através de [Rows](https://reference.aspose.com/pdf/cpp/aspose.pdf/rows/) e [Cells](https://reference.aspose.com/pdf/cpp/aspose.pdf/cells/),, iniciando às 06:00 e avançando 30 minutos após cada célula.
1. Adicione a tabela à coleção [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) da página.
1. Salve o PDF com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/Position.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ComplexExample(String imageFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->AddImage(imageFile, MakeObject<Rectangle>(20, 730, 120, 830));
    auto header = MakeObject<TextFragment>(u"New ferry routes in Fall 2029");
    header->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    header->get_TextState()->set_FontSize(24);
    header->set_HorizontalAlignment(HorizontalAlignment::Center);
    header->set_Position(MakeObject<Position>(130, 720));
    page->get_Paragraphs()->Add(header);
    auto description = MakeObject<TextFragment>(u"Visitors must buy tickets online and tickets are limited to 5,000 per day. "
        u"Ferry service is operating at half capacity and on a reduced schedule. Expect lineups.");
    description->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    description->get_TextState()->set_FontSize(14);
    description->set_HorizontalAlignment(HorizontalAlignment::Left);
    page->get_Paragraphs()->Add(description);
    auto table = MakeObject<Table>();
    table->set_ColumnWidths(u"200 200");
    table->set_Border(MakeObject<BorderInfo>(BorderSide::Box, 1.0f, Color::get_DarkSlateGray()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::Box, 0.5f, Color::get_Black()));
    table->set_DefaultCellPadding(MakeObject<MarginInfo>(4.5, 4.5, 4.5, 4.5));
    table->get_Margin()->set_Bottom(10);
    table->get_DefaultCellTextState()->set_Font(FontRepository::FindFont(u"Helvetica"));
    auto row = table->get_Rows()->Add();
    for (const auto& title : {u"Departs City", u"Departs Island"}) {
        auto cell = row->get_Cells()->Add(title);
        cell->set_BackgroundColor(Color::get_Gray());
        cell->get_DefaultCellTextState()->set_ForegroundColor(Color::get_WhiteSmoke());
    }
    int minutes = 6 * 60;
    for (int index = 0; index < 10; ++index) {
        row = table->get_Rows()->Add();
        for (int column = 0; column < 2; ++column, minutes += 30) {
            row->get_Cells()->Add(String::Format(u"{0:D2}:{1:D2}", minutes / 60, minutes % 60));
        }
    }
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

Após executar ComplexExample(imageFile, outputFile), inspecione o PDF salvo para verificar o posicionamento da imagem, a formatação do texto e o layout da tabela.
