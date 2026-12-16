---
title: "Remover anexos de um PDF em C++"
linktitle: "Remover anexos de um PDF"
type: docs
weight: 30
url: /pt/cpp/removing-attachment-from-an-existing-pdf/
description: "Remova um arquivo incorporado pela sua chave de coleção ou exclua todos os arquivos incorporados de um PDF com Aspose.PDF for C++."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Excluir um ou todos os arquivos incorporados de um PDF em C++"
Abstract: "Use DeleteByKey para remover uma entrada da coleção de arquivos incorporados. Para esvaziar a coleção, chame Delete sem argumentos e salve o PDF resultante."
---

Passe o caminho original do PDF como `inputFile` e um caminho diferente como `outputFile` para manter o PDF original.

## Remover um anexo pela chave

Use a chave fornecida quando o arquivo foi adicionado. Ela pode diferir do nome do arquivo retornado por [FileSpecification::get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/).

1. Abra `inputFile` com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Chame [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) para acessar a coleção [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) do documento.
1. Passe `rfc822.txt` para [DeleteByKey()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/deletebykey/) para remover a entrada com essa chave.
1. Salve o PDF atualizado em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>

void RemoveSingle(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_EmbeddedFiles()->DeleteByKey(u"rfc822.txt");
    document->Save(outputFile);
}
```

## Remover todos os arquivos incorporados

1. Abra `inputFile` com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Chame [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) para acessar a coleção [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) do documento.
1. Chame [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/delete/) sem argumentos para remover todas as entradas da coleção.
1. Salve o PDF atualizado em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>

void RemoveAll(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_EmbeddedFiles()->Delete();
    document->Save(outputFile);
}
```

## Tópicos relacionados a anexos

- [Trabalhar com anexos em PDFs](/pdf/pt/cpp/attachments/)
- [Adicionar um anexo a um PDF](/pdf/pt/cpp/add-attachment-to-pdf-document/)
- [Extrair anexos de um PDF](/pdf/pt/cpp/extract-attachment/)
- [Criar e gerenciar portfólios PDF](/pdf/pt/cpp/portfolio/)
