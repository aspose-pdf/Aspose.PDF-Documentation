---
title: Mesclar documentos PDF em C++
linktitle: Mesclar documentos PDF
type: docs
weight: 40
url: /pt/cpp/merge-pdf-documents/
description: Combinar arquivos PDF em sequência, mesclar intervalos selecionados, inserir ou alternar páginas e adicionar separadores de seção e marcadores com Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Combinar Arquivos PDF, Intervalos de Páginas e Seções com Marcadores em C++
Abstract: Saiba como combinar documentos PDF e intervalos de páginas selecionados com Aspose.PDF for C++. Os exemplos inserem documentos, alternam páginas e adicionam separadores de seção e marcadores.
---

Combine arquivos PDF em sequência, funda faixas selecionadas, insira ou alterne páginas e adicione separadores de seção e marcadores com Aspose.PDF for C++.

## Mesclar dois PDFs

1. Abra ambos os arquivos de entrada como objetos [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Anexe as páginas do segundo documento ao primeiro com [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/string.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MergeTwoDocuments(String inputFile1, String inputFile2, String outputFile) {
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    document1->get_Pages()->Add(document2->get_Pages());
    document1->Save(outputFile);
}
```

## Mesclar vários PDFs

O helper limita os intervalos de páginas às páginas disponíveis. Inclua o cabeçalho padrão de vector ao integrar funções que utilizam std::vector.

1. Verifique que a lista de arquivos de entrada não está vazia.
1. Crie uma saída [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Abra cada arquivo de entrada na ordem fornecida.
1. Copie todas as páginas usando appendPageRange() e [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/string.h>
#include <system/exceptions.h>
#include <system/math.h>
#include <system/console.h>
#include <system/collections/list.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;


static void appendPageRange(SharedPtr<Document> sourceDocument, SharedPtr<Document> destinationDocument, int startPage, int endPage) {
    int totalPages = sourceDocument->get_Pages()->get_Count();
    if (totalPages == 0) {
        return;
    }

    int start = Math::Max(1, startPage);
    int end = Math::Min(endPage, totalPages);
    if (start > end) {
        return;
    }

    for (int pageNumber = start; pageNumber <= end; pageNumber++) {
        auto page = sourceDocument->get_Pages()->idx_get(pageNumber);
        destinationDocument->get_Pages()->CopyPage(page);
    }
}

void MergeMultipleDocuments(const std::vector<System::String>& inputFiles, String outputFile) {
    if (inputFiles.empty()) {
        throw ArgumentException(u"At least one input document is required.");
    }

    auto outputDocument = MakeObject<Document>();
    for (String inputFile : inputFiles) {
        auto sourceDocument = MakeObject<Document>(inputFile);
        appendPageRange(sourceDocument, outputDocument, 1, sourceDocument->get_Pages()->get_Count());
    }
    outputDocument->Save(outputFile);
}
```

## Mesclar intervalos de página selecionados

O auxiliar recorta cada intervalo no número de páginas da página de origem e pula intervalos vazios.

1. Abra ambos os PDFs de entrada e crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). de saída.
1. Copie as páginas 1–2 da primeira entrada usando [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Copie as páginas 2–3 da segunda entrada.
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/string.h>
#include <system/math.h>
#include <system/console.h>
#include <system/collections/list.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

static void appendPageRange(SharedPtr<Aspose::Pdf::Document> sourceDocument, SharedPtr<Aspose::Pdf::Document> destinationDocument, int startPage, int endPage)
{
    int totalPages = sourceDocument->get_Pages()->get_Count();
    if (totalPages == 0) {
        return;
    }
    int start = Math::Max(1, startPage);
    int end = Math::Min(endPage, totalPages);
    if (start > end) {
        return;
    }
    for (int pageNumber = start; pageNumber <= end; pageNumber++) {
        auto page = sourceDocument->get_Pages()->idx_get(pageNumber);
        destinationDocument->get_Pages()->CopyPage(page);
    }
}

void MergeSelectedPageRanges(String inputFile1, String inputFile2, String outputFile) {
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto outputDocument = MakeObject<Document>();
    appendPageRange(document1, outputDocument, 1, 2);
    appendPageRange(document2, outputDocument, 2, 3);
    outputDocument->Save(outputFile);
}
```

## Inserir um documento em uma posição de página

Zero inserções no início; a contagem base de páginas insere no final.

1. Abra a base e os PDFs inseridos como objetos [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Limitar insertAfterPage ao intervalo de zero até a contagem base de páginas.
1. Copie páginas base antes do ponto de inserção usando [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Copie todas as páginas do PDF inserido, depois as páginas base restantes.
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/string.h>
#include <system/math.h>
#include <system/console.h>
#include <system/collections/list.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

static void appendPageRange(SharedPtr<Aspose::Pdf::Document> sourceDocument, SharedPtr<Aspose::Pdf::Document> destinationDocument, int startPage, int endPage)
{
    int totalPages = sourceDocument->get_Pages()->get_Count();
    if (totalPages == 0) {
        return;
    }
    int start = Math::Max(1, startPage);
    int end = Math::Min(endPage, totalPages);
    if (start > end) {
        return;
    }
    for (int pageNumber = start; pageNumber <= end; pageNumber++) {
        auto page = sourceDocument->get_Pages()->idx_get(pageNumber);
        destinationDocument->get_Pages()->CopyPage(page);
    }
}

void MergeInsertDocumentAtPosition(String inputFile1, String inputFile2, int insertAfterPage, String outputFile) {
    auto baseDocument = MakeObject<Document>(inputFile1);
    auto insertDocument = MakeObject<Document>(inputFile2);
    auto outputDocument = MakeObject<Document>();
    int baseTotalPages = baseDocument->get_Pages()->get_Count();
    int insertIndex = Math::Max(0, Math::Min(insertAfterPage, baseTotalPages));

    appendPageRange(baseDocument, outputDocument, 1, insertIndex);
    appendPageRange(insertDocument, outputDocument, 1, insertDocument->get_Pages()->get_Count());
    appendPageRange(baseDocument, outputDocument, insertIndex + 1, baseTotalPages);

    outputDocument->Save(outputFile);
}
```

## Mesclar páginas alternadas

1. Abra ambos os PDFs de entrada e crie uma saída [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Itere até a contagem maior de páginas.
1. Copie uma página disponível do primeiro input, depois a página correspondente do segundo com [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/string.h>
#include <system/math.h>
#include <system/console.h>
#include <system/collections/list.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MergeAlternatingPages(String inputFile1, String inputFile2, String outputFile) {
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto outputDocument = MakeObject<Document>();
    int document1Pages = document1->get_Pages()->get_Count();
    int document2Pages = document2->get_Pages()->get_Count();
    int maxPages = Math::Max(document1Pages, document2Pages);

    for (int pageNumber = 1; pageNumber <= maxPages; pageNumber++) {
        if (pageNumber <= document1Pages) {
            outputDocument->get_Pages()->CopyPage(document1->get_Pages()->idx_get(pageNumber));
        }
        if (pageNumber <= document2Pages) {
            outputDocument->get_Pages()->CopyPage(document2->get_Pages()->idx_get(pageNumber));
        }
    }

    outputDocument->Save(outputFile);
}
```

## Adicionar separadores de seção e marcadores

Este exemplo cria novos marcadores de seção; não copia explicitamente as árvores de esquema dos documentos de origem.

1. Verifique a lista de entrada e crie uma saída [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Adicione uma página separadora com um [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) para cada entrada.
1. Crie um marcador [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) apontando para o separador usando [GoToAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotoaction/).
1. Copie as páginas de entrada com [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Adicione um marcador filho apontando para a primeira página de conteúdo quando a fonte tiver páginas.
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/string.h>
#include <system/exceptions.h>
#include <system/math.h>
#include <system/console.h>
#include <system/collections/list.h>
#include <system/io/path.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToAction.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Annotations;

static void appendPageRange(SharedPtr<Aspose::Pdf::Document> sourceDocument, SharedPtr<Aspose::Pdf::Document> destinationDocument, int startPage, int endPage)
{
    int totalPages = sourceDocument->get_Pages()->get_Count();
    if (totalPages == 0) {
        return;
    }
    int start = Math::Max(1, startPage);
    int end = Math::Min(endPage, totalPages);
    if (start > end) {
        return;
    }
    for (int pageNumber = start; pageNumber <= end; pageNumber++) {
        auto page = sourceDocument->get_Pages()->idx_get(pageNumber);
        destinationDocument->get_Pages()->CopyPage(page);
    }
}

void MergeWithSectionSeparatorsAndBookmarks(const std::vector<System::String>& inputFiles, String outputFile) {
    if (inputFiles.empty()) {
        throw ArgumentException(u"At least one input document is required.");
    }
    auto outputDocument = MakeObject<Document>();
    int sectionIndex = 1;
    for (auto& inputFile : inputFiles) {
        auto sourceDocument = MakeObject<Document>(inputFile);
        int sourcePageCount = sourceDocument->get_Pages()->get_Count();
        auto separatorPage = outputDocument->get_Pages()->Add();
        auto inputFileName = System::IO::Path::GetFileNameWithoutExtension(inputFile);
        separatorPage->get_Paragraphs()->Add(MakeObject<TextFragment>(
            String::Format(u"Section {0}: {1}", sectionIndex, inputFileName)));

        auto sectionBookmark = MakeObject<OutlineItemCollection>(outputDocument->get_Outlines());
        sectionBookmark->set_Title(String::Format(u"Section {0}", sectionIndex));
        sectionBookmark->set_Action(MakeObject<GoToAction>(separatorPage));
        outputDocument->get_Outlines()->Add(sectionBookmark);

        int firstContentPageNumber = outputDocument->get_Pages()->get_Count() + 1;
        appendPageRange(sourceDocument, outputDocument, 1, sourcePageCount);

        if (sourcePageCount > 0 && firstContentPageNumber <= outputDocument->get_Pages()->get_Count()) {
            auto contentBookmark = MakeObject<OutlineItemCollection>(outputDocument->get_Outlines());
            contentBookmark->set_Title(String::Format(u"Section {0} Content", sectionIndex));
            contentBookmark->set_Action(MakeObject<GoToAction>(outputDocument->get_Pages()->idx_get(firstContentPageNumber)));
            sectionBookmark->Add(contentBookmark);
        }
        sectionIndex++;
    }

    outputDocument->Save(outputFile);
}
```
