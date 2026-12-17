---
title: "Criar e gerenciar portfólios PDF em C++"
linktitle: "Criar e gerenciar portfólios PDF"
type: docs
weight: 20
url: /pt/cpp/portfolio/
description: "Crie um portfólio PDF a partir de arquivos Excel, Word e PNG ou remova todos os arquivos de um portfólio existente em C++."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Agrupar arquivos em um portfólio PDF com C++"
Abstract: "Crie uma coleção e adicione uma especificação de arquivo com uma descrição para cada arquivo de origem. Aprenda como remover todos os arquivos de um portfólio existente e salvar o resultado."
---

Um portfólio PDF agrupa arquivos relacionados em um único PDF, preservando seus formatos originais. Use [Aspose.PDF for C++](https://reference.aspose.com/pdf/cpp/) para criar um portfólio ou remover seu conteúdo.

## Criar um portfólio PDF

Coloque `sample_excel.xlsx`, `sample_word.docx` e `sample_image.png` em `inputDir` antes de executar este exemplo.

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vazio.
1. Crie um objeto [Collection](https://reference.aspose.com/pdf/cpp/aspose.pdf/collection/) e associe-o ao documento com [set_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/set_collection/).
1. Para cada nome de arquivo, use [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) para construir o caminho em `inputDir` e crie um objeto [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) a partir desse caminho.
1. Defina a descrição correspondente com [set_Description()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/set_description/).
1. Recupere o portfólio com [get_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_collection/) e chame [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/) para adicionar a especificação do arquivo.
1. Após adicionar os três arquivos, salve o portfólio em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Collection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void CreatePortfolio(String inputDir, String outputFile)
{
    auto document = MakeObject<Document>();
    document->set_Collection(MakeObject<Collection>());
    const char16_t* names[] = {u"sample_excel.xlsx", u"sample_word.docx", u"sample_image.png"};
    const char16_t* descriptions[] = {u"Excel File", u"Word File", u"Image File"};
    for (int index = 0; index < 3; ++index) {
        auto file = MakeObject<FileSpecification>(System::IO::Path::Combine(inputDir, names[index]));
        file->set_Description(descriptions[index]);
        document->get_Collection()->Add(file);
    }
    document->Save(outputFile);
}
```

## Remover todos os arquivos de um portfólio PDF

Use o portfólio criado no exemplo anterior ou passe outro portfólio PDF como `inputFile`.

1. Abra o portfólio com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Chame [get_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_collection/) para obter o objeto [Collection](https://reference.aspose.com/pdf/cpp/aspose.pdf/collection/) do portfólio.
1. Chame [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/delete/) sem argumentos para remover todos os arquivos do portfólio.
1. Salve o PDF atualizado em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Collection.h>

void RemovePortfolioFiles(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_Collection()->Delete();
    document->Save(outputFile);
}
```

## Tópicos relacionados a anexos

- [Trabalhar com anexos em PDFs](/pdf/pt/cpp/attachments/)
- [Adicionar um anexo a um PDF](/pdf/pt/cpp/add-attachment-to-pdf-document/)
- [Extrair anexos de um PDF](/pdf/pt/cpp/extract-attachment/)
- [Remover anexos de um PDF](/pdf/pt/cpp/removing-attachment-from-an-existing-pdf/)
