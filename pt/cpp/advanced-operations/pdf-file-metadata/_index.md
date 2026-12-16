---
title: Trabalhe com metadados de arquivo PDF em C++
linktitle: PDF Metadados de arquivo
type: docs
weight: 200
url: /pt/cpp/pdf-file-metadata/
description: Leia e atualize as informações do documento PDF, registre prefixos de namespace XMP e defina valores XMP usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Obtenha e Defina as Propriedades de Documento PDF e Metadados XMP em C++
Abstract: Aprenda a ler e atualizar autor, título, palavras‑chave, datas e outros campos de informações PDF com Aspose.PDF for C++. Os exemplos também registram um prefixo de namespace XMP e adicionam valores de timestamp e string através de XmpValue.
---

Esta página cobre os quatro exemplos fornecidos para ler informações de arquivo, registrar um prefixo de namespace XMP, atualizar propriedades padrão e adicionar valores XMP.

Use [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/) para campos como autor, título, assunto, palavras-chave e datas. Use [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) para propriedades XMP e envolva valores C++ com [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/).

Configure seu projeto para incluir e vincular Aspose.PDF for C++, forneça um PDF de entrada e crie diretórios de saída antes de chamar os exemplos. Os trechos de código omitem a inclusão específica do projeto pdf-file-metadata.h. A função de leitura exibe informações sem salvar um arquivo; cada função de escrita aceita seu próprio caminho de saída.

## Obter informações do arquivo PDF

Ler informações padrão do documento e imprimir os valores sem modificar o PDF.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Acesse seu [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/) por meio de get_Info().
1. Leia Author, CreationDate, Keywords, ModDate, Subject e Title.
1. Imprima os valores no console.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocumentInfo.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: GetPdfFileInformation(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto docInfo = document->get_Info();

    std::cout << "Author: " << docInfo->get_Author() << std::endl;
    std::cout << "Creation Date: " << docInfo->get_CreationDate().ToString() << std::endl;
    std::cout << "Keywords: " << docInfo->get_Keywords() << std::endl;
    std::cout << "Modify Date: " << docInfo->get_ModDate().ToString() << std::endl;
    std::cout << "Subject: " << docInfo->get_Subject() << std::endl;
    std::cout << "Title: " << docInfo->get_Title() << std::endl;
}
```

## Definir metadados XMP com um prefixo de namespace

Registrar o prefixo xmp para o namespace Adobe XMP e adicionar um carimbo de data e hora de modificação.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Acesse [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) e chamar [RegisterNamespaceUri()](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) com o prefixo xmp e a URI do namespace.
1. Obtenha a [DateTimeOffset](https://reference.aspose.com/pdf/cpp/system/datetimeoffset/) atual e formate-a com o formato de ida e volta (round-trip).
1. Envolva a timestamp formatada em [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/) e chame [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) para xmp:ModifyDate.
1. Salve o PDF atualizado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <iostream>
#include <system/date_time_offset.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Metadata.h>
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: SetPrefixMetadata(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Metadata()->RegisterNamespaceUri(u"xmp", u"http://ns.adobe.com/xap/1.0/");
    document->get_Metadata()->Add(u"xmp:ModifyDate", MakeObject<XmpValue>(DateTimeOffset::get_Now().ToString(u"o")));
    document->Save(outputFile);

    std::cout << "Prefix metadata saved to " << outputFile << std::endl;
}
```

## Definir as informações do arquivo PDF

Atualize os campos de informações do documento e salve um PDF de saída separado.

O exemplo atribui o horário atual tanto a CreationDate quanto a ModDate, substituindo qualquer data de criação existente. Adapte essas atribuições caso você precise preservar a data original.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e acesse seus [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/).
1. Obtenha a hora atual com [DateTime::get_Now()](https://reference.aspose.com/pdf/cpp/system/datetime/).
1. Defina Autor, DataDeCriação, Palavras-chave, DataDeModificação, Assunto e Título.
1. Defina Produtor e Criador.
1. Salve o PDF com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) e imprima o caminho de saída.

```cpp
#include <iostream>
#include <system/date_time.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocumentInfo.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: SetFileInformation(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto docInfo = document->get_Info();
    auto now = DateTime::get_Now();

    docInfo->set_Author(u"Aspose");
    docInfo->set_CreationDate(now);
    docInfo->set_Keywords(u"Aspose.Pdf, DOM, API");
    docInfo->set_ModDate(now);
    docInfo->set_Subject(u"PDF Information");
    docInfo->set_Title(u"Setting PDF Document Information");
    docInfo->set_Producer(u"Custom producer");
    docInfo->set_Creator(u"Custom creator");
    document->Save(outputFile);

    std::cout << "File information saved to " << outputFile << std::endl;
}
```

## Definir valores de propriedade XMP

Adicione a data de criação da amostra, o apelido e a propriedade personalizada aos metadados da PDF.

O exemplo mantém o nome xmp:CustomProperty fornecido. Trate-o como dados de aplicativo de exemplo, e não como uma propriedade XMP padrão.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Acesse [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) por meio de get_Metadata().
1. Envie a cadeia de caracteres atual de arredondamento de [DateTimeOffset](https://reference.aspose.com/pdf/cpp/system/datetimeoffset/) com [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/) e adicione xmp:CreateDate.
1. Adicione xmp:Nickname e xmp:CustomProperty usando cadeias de caracteres [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/).
1. Salve o PDF atualizado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) e imprima o caminho de saída.

```cpp
#include <iostream>
#include <system/date_time_offset.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Metadata.h>
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: SetXmpMetadata(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Metadata()->Add(u"xmp:CreateDate", MakeObject<XmpValue>(DateTimeOffset::get_Now().ToString(u"o")));
    document->get_Metadata()->Add(u"xmp:Nickname", MakeObject<XmpValue>(u"Nickname"));
    document->get_Metadata()->Add(u"xmp:CustomProperty", MakeObject<XmpValue>(u"Custom Value"));
    document->Save(outputFile);

    std::cout << "XMP metadata saved to " << outputFile << std::endl;
}
```
