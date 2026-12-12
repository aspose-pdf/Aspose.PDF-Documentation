---
title: Obter, atualizar e expandir marcadores PDF em C++
linktitle: Obter, atualizar e expandir um marcador
type: docs
weight: 20
url: /pt/cpp/get-update-and-expand-bookmark/
description: Leia os títulos, estilos e números de página dos marcadores, atualize um marcador filho e expanda os esquemas de nível superior usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Inspecione os alvos de esquema PDF e atualize a exibição de marcadores em C++
Abstract: Leia as propriedades dos marcadores e os números de página de destino com Aspose.PDF for C++. Os exemplos também atualizam o primeiro marcador filho e configuram o documento para exibir esquemas de nível superior expandidos.
---

Use estes exemplos para inspecionar as propriedades dos esquemas ou alterar marcadores existentes. O exemplo de atualização requer uma primeira entrada de nível superior com pelo menos um filho.

Configure o SDK do Aspose.PDF for C++ e crie o diretório de saída antes de executar os exemplos que salvam um arquivo. Os trechos mantêm os includes de origem, parâmetros de função, coordenadas e configurações de ação, com o cabeçalho do runner do projeto omitido.

## Ler os marcadores de nível superior

Imprimir o título, o indicador de itálico, o indicador de negrito e a cor de cada marcador de nível superior.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterar sobre os índices [OutlineCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/) baseados em um.
1. Leia e imprimir as propriedades de título e estilo do [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetBookmarks(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 1; i <= document->get_Outlines()->get_Count(); i++) {
        auto outlineItem = document->get_Outlines()->idx_get(i);
        std::cout << outlineItem->get_Title() << std::endl;
        std::cout << outlineItem->get_Italic() << std::endl;
        std::cout << outlineItem->get_Bold() << std::endl;
        std::cout << outlineItem->get_Color().ToString() << std::endl;
    }
}
```

## Ler marcadores de filhos

Imprimir as propriedades dos marcadores de nível superior e as mesmas propriedades para seus filhos imediatos. O exemplo não recursa para níveis mais profundos.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterar sobre os [Outlines](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_outlines/). do documento.
1. Leia cada [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) e imprimir seu título e estilo.
1. Enumere os filhos imediatos do item e imprimir suas propriedades.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/Bookmarks.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetChildBookmarks(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 1; i <= document->get_Outlines()->get_Count(); i++) {
        auto outlineItem = document->get_Outlines()->idx_get(i);
        std::cout << outlineItem->get_Title() << std::endl;
        std::cout << outlineItem->get_Italic() << std::endl;
        std::cout << outlineItem->get_Bold() << std::endl;
        std::cout << outlineItem->get_Color().ToString() << std::endl;
        int count = outlineItem->get_Count();
        if (count > 0) {
            std::cout << "Child Bookmarks" << std::endl;
            for (int j = 1; j <= outlineItem->get_Count(); j++) {
                auto childOutlineItem = outlineItem->idx_get(j);
                std::cout << childOutlineItem->get_Title() << std::endl;
                std::cout << childOutlineItem->get_Italic() << std::endl;
                std::cout << childOutlineItem->get_Bold() << std::endl;
                std::cout << childOutlineItem->get_Color().ToString() << std::endl;
            }
        }
    }
}
```

## Ler números de página do marcador

Usar PdfBookmarkEditor para extrair marcadores e imprimir o título, a página de destino e a ação. A indentação é construída a partir do Nível de cada marcador.

1. Crie um [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/) e vincular o PDF de entrada.
1. Chame [ExtractBookmarks()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/extractbookmarks/).
1. Leia cada nível de [Bookmark](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/bookmark/), título, número de página e ação, e imprimi-los.
1. Feche o [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Facades/Bookmark.h>
#include <Aspose.PDF.Cpp/Facades/Bookmarks.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfBookmarkEditor.h>
#include <Aspose.PDF.Cpp/Page.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetBookmarkPageNumber(System::String inputFile)
{
    auto bookmarkEditor = MakeObject<PdfBookmarkEditor>();

    bookmarkEditor->BindPdf(inputFile);
    for (const auto& bookmark : bookmarkEditor->ExtractBookmarks()) {
        String levelSeparator = u"";
        for (int i = 0; i < bookmark->get_Level(); i++) {
            levelSeparator += u"----";
        }

        std::cout << levelSeparator << " Title: " << bookmark->get_Title() << std::endl;
        std::cout << levelSeparator << " Page Number: " << bookmark->get_PageNumber() << std::endl;
        std::cout << levelSeparator << " Page Action: " << bookmark->get_Action() << std::endl;
    }

    bookmarkEditor->Close();
}
```

## Atualizar um marcador filho

Selecionar o primeiro filho do primeiro marcador de nível superior, renomeá-lo como 'Updated Outline' e ativar o texto em negrito e itálico. A entrada deve conter essa hierarquia.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenha o primeiro [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) da árvore de contorno do documento.
1. Selecione seu primeiro filho usando [idx_get()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/idx_get/).
1. Defina o título do filho, o indicador de itálico e o indicador de negrito.
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void UpdateBookmarks(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto outline = document->get_Outlines()->idx_get(1);
    auto childOutline = outline->idx_get(1);
    childOutline->set_Title(u"Updated Outline");
    childOutline->set_Italic(true);
    childOutline->set_Bold(true);

    document->Save(outputFile);
}
```

## Expandir os marcadores de nível superior

Definir o modo de página do documento como UseOutlines e marcar cada marcador de nível superior como aberto. O exemplo não define recursivamente o valor Open em todos os descendentes.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Defina [Document::set_PageMode()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/set_pagemode/) como UseOutlines.
1. Iterar sobre os [OutlineCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/). de nível superior.
1. Defina [OutlineItemCollection::set_Open()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/set_open/) como true para cada item.
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/DOM/PageMode.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExpandedBookmarks(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->set_PageMode(PageMode::UseOutlines);
    for (int i = 1; i <= document->get_Outlines()->get_Count(); i++) {
        auto item = document->get_Outlines()->idx_get(i);
        item->set_Open(true);
    }
    document->Save(outputFile);
}
```
