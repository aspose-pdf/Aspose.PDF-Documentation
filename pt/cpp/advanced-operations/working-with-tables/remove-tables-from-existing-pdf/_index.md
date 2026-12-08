---
title: Remover tabelas de documentos existentes PDF em C++
linktitle: Remoção de tabelas
type: docs
weight: 50
url: /pt/cpp/remove-tables-from-existing-pdf/
description: Remover a primeira tabela detectada ou todas as tabelas detectadas de uma página selecionada do PDF em C++
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Excluir tabelas PDF detectadas com TableAbsorber em C++
Abstract: Localizar tabelas em uma página selecionada do PDF e remover uma ou todas as tabelas detectadas. Ambos os exemplos processam a primeira página.
---

## Remover a primeira tabela de uma página

Após detectar tabelas na página 1, o código remove a primeira delas e salva o PDF modificado.

1. Abra o PDF de entrada como um [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e selecione a página 1.
2. Chame [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) para localizar as tabelas nessa página.
3. Chame [`TableAbsorber::Remove()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/remove/) com a primeira tabela detectada e salve o PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <system/collections/list.h>
#include <stdexcept>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveOneTable(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    if (absorber->get_TableList()->get_Count() == 0)
        throw std::runtime_error("No tables found");
    absorber->Remove(absorber->get_TableList()->idx_get(0));
    document->Save(outputFile);
}
```

## Remover todas as tabelas detectadas de uma página

Para limpar a página 1 das tabelas detectadas, o código remove cada uma delas e salva o PDF atualizado.

1. Abra o PDF de entrada como um [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e selecione a página 1.
2. Chame [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) para localizar as tabelas nessa página.
3. Copie os objetos de [`AbsorbedTable`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedtable/) detectados em um vetor antes de removê-los.
4. Chame [`TableAbsorber::Remove()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/remove/) para cada tabela copiada e salve o PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <system/collections/list.h>
#include <vector>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveAllTables(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    std::vector<SharedPtr<AbsorbedTable>> tables;
    for (auto table : absorber->get_TableList())
        tables.push_back(table);
    for (auto table : tables)
        absorber->Remove(table);
    document->Save(outputFile);
}
```

## Tópicos relacionados a tabelas

- [Trabalhando com Tabelas](/pdf/pt/cpp/working-with-tables/)
- [Adicionando Tabelas](/pdf/pt/cpp/add-table-in-existing-pdf-document/)
- [Extraindo Tabelas](/pdf/pt/cpp/extract-table-from-existing-pdf-document/)
- [Integrando Tabelas com Fontes de Dados](/pdf/pt/cpp/integrate-table/)
- [Manipulando Tabelas](/pdf/pt/cpp/manipulate-tables-in-existing-pdf/)
