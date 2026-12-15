---
title: Licenciamento e avaliação
linktitle: Licenciamento e limitações
type: docs
weight: 50
url: /pt/cpp/licensing/
description: Avaliar Aspose.PDF for C++, compreender as restrições de avaliação e aplicar uma licença a partir de um arquivo ou fluxo.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Aplicar uma licença ao Aspose.PDF for C++
Abstract: Avaliar a biblioteca com as restrições de avaliação documentadas ou aplicar uma licença antes de processar documentos. Os exemplos mostram como carregar uma licença a partir de um caminho de arquivo explícito ou de um fluxo legível.
---

Aspose.PDF for C++ pode ser avaliado antes da compra. A documentação de avaliação descreve a saída com marca d'água e o limite de quatro itens processados por coleção.

Solicite uma [licença temporária](https://purchase.aspose.com/temporary-license/) quando precisar avaliar sem essas restrições. Consulte [preços e opções de aquisição](https://purchase.aspose.com/pricing/pdf/cpp/) para licenciamento comercial.

## Aplicar uma licença a partir de um arquivo

1. Crie um [License](https://reference.aspose.com/pdf/cpp/aspose.pdf/license/) objeto.
1. Chame [SetLicense()](https://reference.aspose.com/pdf/cpp/aspose.pdf/license/setlicense/) com o caminho da licença antes de processar os PDFs.

```cpp
#include <Aspose.PDF.Cpp/License.h>
#include <system/string.h>

void ApplyLicense(System::String licenseFile)
{
    auto license = System::MakeObject<Aspose::Pdf::License>();
    license->SetLicense(licenseFile);
}
```

## Aplicar uma licença a partir de um fluxo (stream)

Abra o arquivo de licença como um fluxo legível e passe-o para SetLicense().

```cpp
#include <Aspose.PDF.Cpp/License.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

void ApplyLicenseFromStream(System::String licenseFile)
{
    auto stream = System::IO::File::OpenRead(licenseFile);
    auto license = System::MakeObject<Aspose::Pdf::License>();
    license->SetLicense(stream);
    stream->Close();
}
```

Use um caminho explícito para evitar depender da busca pelo diretório de trabalho. Use a mesma inicialização para uma licença comprada ou temporária.
