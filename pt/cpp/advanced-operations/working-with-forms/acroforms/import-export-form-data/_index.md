---
title: Importar e exportar dados de formulário PDF em C++
linktitle: Importar e Exportar Dados de Formulário
type: docs
weight: 40
url: /pt/cpp/import-export-form-data/
description: Exportar e importar dados de formulário PDF nos formatos FDF, XFDF e XML usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Trocar dados AcroForm por meio de FDF, XFDF e XML em C++
Abstract: Aprenda a transferir dados de campos entre PDFs e arquivos de dados externos com Aspose.PDF for C++. Os exemplos exportam três formatos e importam arquivos de dados correspondentes antes de salvar o PDF atualizado.
---

## Exportar dados de formulário para FDF

1. Crie uma faceta [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) para o PDF de entrada.
1. Crie um fluxo de saída gravável.
1. Chame [ExportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) em [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) com o stream.
1. Feche o fluxo e a fachada.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>

using namespace System;

void ExportDataToFdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::Create(outputFile);
    form->ExportFdf(stream);
    stream->Close();
    form->Close();
}
```

## Exportar dados de formulário para XFDF

1. Crie uma fachada [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) para o PDF de entrada.
1. Crie um fluxo de saída gravável.
1. Chame [ExportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) em [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) com o fluxo.
1. Feche o fluxo e a fachada.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExportDataToXfdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::Create(outputFile);
    form->ExportXfdf(stream);
    stream->Close();
    form->Close();
}
```

## Exportar dados de formulário para XML

1. Crie uma [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) para a entrada PDF.
1. Crie um fluxo de saída gravável.
1. Chame [ExportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) em [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) com o fluxo.
1. Feche o fluxo e a fachada.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExportDataToXml(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::Create(outputFile);
    form->ExportXml(stream);
    stream->Close();
    form->Close();
}
```

## Importar dados de formulário a partir de FDF

O arquivo de dados é resolvido em relação ao outputFile, não ao inputFile.

1. Crie uma fachada [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) para o PDF de entrada.
1. Abra o arquivo StudentInfoFormElectronic.fdf no diretório de saída PDF.
1. Chame [ImportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) em [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) com o fluxo.
1. Salve o PDF modificado em outputFile.
1. Feche o fluxo de entrada e a fachada.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ImportDataFromFdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::OpenRead(System::IO::Path::Combine(
        System::IO::Path::GetDirectoryName(outputFile), u"StudentInfoFormElectronic.fdf"));
    form->ImportFdf(stream);
    form->Save(outputFile);
    stream->Close();
    form->Close();
}
```

## Importar dados de formulário de XFDF

O arquivo de dados é resolvido em relação ao outputFile, não ao inputFile.

1. Crie uma fachada [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) para o PDF de entrada.
1. Abra o arquivo Open StudentInfoFormElectronic.xfdf a partir do diretório de saída PDF.
1. Chame [ImportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) em [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) com o fluxo.
1. Salve o PDF modificado em outputFile.
1. Feche o fluxo de entrada e a fachada.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ImportDataFromXfdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::OpenRead(System::IO::Path::Combine(
        System::IO::Path::GetDirectoryName(outputFile), u"StudentInfoFormElectronic.xfdf"));
    form->ImportXfdf(stream);
    form->Save(outputFile);
    stream->Close();
    form->Close();
}
```

## Importar dados de formulário de XML

O exemplo de XML fecha o fluxo e a fachada após o sucesso e quando uma System::Exception é capturada, em seguida, relança a exceção.

1. Crie uma facada [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) para o PDF de entrada.
1. Abra StudentInfoFormElectronic.xml do diretório de saída PDF.
1. Chame [ImportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) em [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) com o fluxo.
1. Salve o PDF modificado em outputFile.
1. Feche o fluxo de entrada e a fachada.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ImportDataFromXml(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::OpenRead(System::IO::Path::Combine(
        System::IO::Path::GetDirectoryName(outputFile), u"StudentInfoFormElectronic.xml"));

    const auto cleanup = [&]() {
        stream->Close();
        form->Close();
    };

    try {
        form->ImportXml(stream);
        form->Save(outputFile);
    }
    catch (const System::Exception&) {
        cleanup();
        throw;
    }

    cleanup();
}
```
