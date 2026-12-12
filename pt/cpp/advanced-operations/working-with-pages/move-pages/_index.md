---
title: Mover páginas PDF em C++
linktitle: Mover Páginas
type: docs
weight: 80
url: /pt/cpp/move-pages/
description: Mover páginas para um novo PDF ou mover uma página para o final de seu documento original usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Transferir Páginas PDF e Reordenar um Documento em C++
Abstract: Aprenda como mover uma ou várias páginas para um novo PDF com Aspose.PDF for C++. Outro exemplo move a segunda página para o final de seu documento original.
---

Mover páginas para um novo PDF ou mover uma página para o final de seu documento original usando Aspose.PDF for C++.

## Mover uma página para um novo documento

Forneça caminhos distintos para sourceOutputFile e outputFile. A entrada deve conter a página 2.

1. Abra o PDF de entrada e crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). de destino.
1. Chame [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) para copiar a página 2 para o destino.
1. Chame [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) para remover a página 2 da origem.
1. Salve a origem modificada e o destino em caminhos separados com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MovePageFromOneDocumentToAnother(System::String inputFile, System::String sourceOutputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto anotherDocument = MakeObject<Document>();

    anotherDocument->get_Pages()->CopyPage(document->get_Pages()->idx_get(2));
    document->get_Pages()->Delete(2);
    document->Save(sourceOutputFile);
    anotherDocument->Save(outputFile);
}
```

## Mover várias páginas para um novo documento

Usar um PDF com pelo menos duas páginas e caminhos de saída distintos.

1. Abra o PDF de entrada e criar um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). de destino.
1. Copie as páginas 1 e 2 para o destino usando [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Salve o destino com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Passe o array de páginas selecionadas para [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) na fonte.
1. Salve a fonte modificada em sourceOutputFile com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MoveBunchPagesFromOneDocumentToAnother(System::String inputFile, System::String sourceOutputFile, System::String outputFile)
{
    auto srcDocument = MakeObject<Document>(inputFile);
    auto dstDocument = MakeObject<Document>();

    auto pages = MakeArray<int32_t>({1, 2});
    for (int pageIndex : pages) {
        dstDocument->get_Pages()->CopyPage(srcDocument->get_Pages()->idx_get(pageIndex));
    }
    dstDocument->Save(outputFile);
    srcDocument->get_Pages()->Delete(pages);
    srcDocument->Save(sourceOutputFile);
}
```

## Mover a página 2 para o final

Este exemplo move a página 2 para o final; ele não aceita uma posição de destino arbitrária.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Adicione uma cópia da página 2 usando [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Remova a página 2 original com [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/).
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MovePageInNewLocationInSameDocument(System::String inputFile, System::String outputFile)
{
    auto srcDocument = MakeObject<Document>(inputFile);

    srcDocument->get_Pages()->CopyPage(srcDocument->get_Pages()->idx_get(2));
    srcDocument->get_Pages()->Delete(2);
    srcDocument->Save(outputFile);
}
```
