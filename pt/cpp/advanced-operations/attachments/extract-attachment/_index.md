---
title: "Extrair anexos de um PDF em C++"
linktitle: "Extrair anexos de um PDF"
type: docs
weight: 50
url: /pt/cpp/extract-attachment/
description: "Aprenda a extrair arquivos incorporados pelo nome, consultar metadados e salvar o arquivo associado a uma anotação de anexo em um PDF com C++."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Salvar anexos de um PDF e ler os metadados dos arquivos em C++"
Abstract: "Procure um arquivo específico na coleção de arquivos incorporados ou salve todos os arquivos em um diretório. Outro exemplo mostra como extrair o primeiro arquivo anexado à página 1."
---

Use a coleção [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) para obter os anexos do documento. Se o arquivo estiver anexado a uma página, consulte as anotações dessa página.

Informe o caminho do PDF em `inputFile`. Para `outputFile`, escolha um local com permissão de gravação. Para `outputDir`, indique um diretório existente. Se dois arquivos tiverem o mesmo nome, o segundo poderá sobrescrever o primeiro.

## Extrair um anexo pelo nome

Este exemplo salva o primeiro anexo chamado `rfc822.txt` em `outputFile`.

1. Abra `inputFile` com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Itere sobre as especificações de arquivo retornadas por [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/).
1. Compare [FileSpecification::get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/) com `rfc822.txt` para cada entrada.
1. Na primeira correspondência, crie `outputFile` com [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/). Use [CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/) para copiar o conteúdo do fluxo retornado por [get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/) para esse arquivo.
1. Chame [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) no fluxo de saída e retorne. Se nenhum nome corresponder, lance `std::runtime_error`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <stdexcept>

using namespace System;
using namespace Aspose::Pdf;

void ExtractSingle(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& file : document->get_EmbeddedFiles()) {
        if (file->get_Name() == u"rfc822.txt") {
            auto output = System::IO::File::Create(outputFile);
            file->get_Contents()->CopyTo(output);
            output->Close();
            return;
        }
    }
    throw std::runtime_error("Attachment 'rfc822.txt' not found in PDF");
}
```

## Extrair todos os anexos e exibir os metadados

O exemplo a seguir salva cada arquivo incorporado em `outputDir` e imprime seus metadados no console.

1. Abra `inputFile` com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Chame [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) e processe cada [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) na coleção.
1. Leia o nome com [get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/). Se estiver vazio, tente [get_UnicodeName()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_unicodename/). Se ambos estiverem vazios, gere um nome como `attachment_1.bin`.
1. Imprima o nome selecionado junto com a descrição de [get_Description()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_description/) e o tipo MIME de [get_MIMEType()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_mimetype/).
1. Se [get_Params()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_params/) retornar um objeto [FileParams](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/), imprima a data de criação, a data de modificação e o tamanho com [get_CreationDate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_creationdate/), [get_ModDate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_moddate/), e [get_Size()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_size/).
1. Use [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/) para obter o nome do arquivo sem o caminho do diretório. Se o nome estiver em branco ou for `.` ou `..`, gere outro nome. Em seguida, use [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) para montar o caminho em `outputDir`.
1. Crie o arquivo de saída com [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/). Use [CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/) para copiar o conteúdo do fluxo retornado por [get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/) para o arquivo. Em seguida, chame [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) no fluxo de saída.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/FileParams.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;

void ExtractAll(String inputFile, String outputDir)
{
    auto document = MakeObject<Document>(inputFile);
    int index = 1;
    for (auto& file : document->get_EmbeddedFiles()) {
        auto name = file->get_Name();
        if (String::IsNullOrWhiteSpace(name)) name = file->get_UnicodeName();
        if (String::IsNullOrWhiteSpace(name)) name = String::Format(u"attachment_{0}.bin", index);
        std::cout
            << "Name: " << name << std::endl
            << "Description: " << file->get_Description() << std::endl
            << "Mime Type: " << file->get_MIMEType() << std::endl;
        if (auto params = file->get_Params()) {
            std::cout << "Creation Date: " << params->get_CreationDate()
                << "\nModification Date: " << params->get_ModDate()
                << "\nSize: " << params->get_Size() << std::endl;
        }
        // Keep embedded paths within the selected output directory.
        name = System::IO::Path::GetFileName(name);
        if (name == u"." || name == u".." || String::IsNullOrWhiteSpace(name))
            name = String::Format(u"attachment_{0}.bin", index);
        auto output = System::IO::File::Create(System::IO::Path::Combine(outputDir, name));
        file->get_Contents()->CopyTo(output);
        output->Close();
        ++index;
    }
}
```

## Extrair um arquivo de uma anotação de anexo

Um objeto [FileAttachmentAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/) associa um arquivo a um local em uma página do PDF. Para recuperar o arquivo, consulte as anotações dessa página.

Este exemplo verifica apenas a página 1. Para páginas com tipos mistos de anotação, verifique o tipo de anotação antes de chamar `ExplicitCast`.

1. Abra `inputFile` com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Acesse as páginas com [get_Pages()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_pages/) e selecione a página 1 com [PageCollection::idx_get(1)](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/idx_get/).
1. Chame [Page::get_Annotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) e percorra a coleção [AnnotationCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/).
1. Use `ExplicitCast` para converter a anotação para o tipo [FileAttachmentAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/). Se o resultado for nulo, passe para a próxima anotação.
1. Chame [get_File()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/get_file/) para recuperar o objeto [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/). Extraia o nome base de [get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/) com [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/).
1. Prefixe o nome com `extracted-` e use [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) para construir o caminho em `outputDir`.
1. Crie o arquivo de saída com [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/). Use [CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/) para copiar o conteúdo do fluxo retornado por [get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/) para o arquivo. Em seguida, chame [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) no fluxo de saída.
1. Encerre a função após salvar o primeiro arquivo. Se o laço terminar sem salvar nenhum arquivo, exiba uma mensagem.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/FileAttachmentAnnotation.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void ExtractAnnotation(String inputFile, String outputDir)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        auto attachment = ExplicitCast<FileAttachmentAnnotation>(annotation);
        if (!attachment) continue;
        auto file = attachment->get_File();
        auto name = u"extracted-" + System::IO::Path::GetFileName(file->get_Name());
        auto output = System::IO::File::Create(System::IO::Path::Combine(outputDir, name));
        file->get_Contents()->CopyTo(output);
        output->Close();
        return;
    }
    std::cout << "File attachment annotation not found." << std::endl;
}
```

## Tópicos relacionados a anexos

- [Trabalhar com anexos em PDFs](/pdf/pt/cpp/attachments/)
- [Adicionar um anexo a um PDF](/pdf/pt/cpp/add-attachment-to-pdf-document/)
- [Remover anexos de um PDF](/pdf/pt/cpp/removing-attachment-from-an-existing-pdf/)
- [Criar e gerenciar portfólios PDF](/pdf/pt/cpp/portfolio/)
