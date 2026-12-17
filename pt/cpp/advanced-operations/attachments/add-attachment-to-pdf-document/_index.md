---
title: "Adicionar um anexo a um PDF em C++"
linktitle: "Adicionar um anexo a um PDF"
type: docs
weight: 10
url: /pt/cpp/add-attachment-to-pdf-document/
description: "Incorpore um documento do Word a um PDF existente com o Aspose.PDF for C++ e use o nome do arquivo como chave da coleção."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Anexar um documento Word a um PDF em C++"
Abstract: "Crie uma especificação de arquivo com um caminho e uma descrição. Adicione-a à coleção de arquivos incorporados e salve o PDF atualizado."
---

Para anexar um arquivo a um PDF, adicione-o à coleção de arquivos incorporados do documento. Informe o caminho do PDF original em `inputFile` e o do novo PDF em `outputFile`.

O exemplo a seguir anexa `sample_word.docx` a um PDF existente. Coloque o documento Word no mesmo diretório que o PDF de entrada.

1. Abra `inputFile` com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Use [Path::GetDirectoryName()](https://reference.aspose.com/pdf/cpp/system.io/path/getdirectoryname/) para encontrar o diretório do PDF de entrada. Anexe `sample_word.docx` com [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/).
1. Crie um objeto [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) com o caminho do documento Word e uma descrição.
1. Recupere a coleção [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) com [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/). Chame [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/) com o nome retornado por [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/) como a chave e a especificação do arquivo como o valor.
1. Salve o PDF atualizado em `outputFile` com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void Add(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto attachment = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_word.docx");
    auto file = MakeObject<FileSpecification>(attachment, u"Sample text file");
    document->get_EmbeddedFiles()->Add(System::IO::Path::GetFileName(attachment), file);
    document->Save(outputFile);
}
```

## Tópicos relacionados a anexos

- [Trabalhar com anexos em PDFs](/pdf/pt/cpp/attachments/)
- [Extrair anexos de um PDF](/pdf/pt/cpp/extract-attachment/)
- [Remover anexos de um PDF](/pdf/pt/cpp/removing-attachment-from-an-existing-pdf/)
- [Criar e gerenciar portfólios PDF](/pdf/pt/cpp/portfolio/)
