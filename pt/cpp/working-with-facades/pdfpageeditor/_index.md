---
title: Editar propriedades da página PDF em C++
linktitle: Classe PdfPageEditor
type: docs
weight: 120
url: /pt/cpp/pdfpageeditor-class/
description: Alterar tamanhos de página, rotação, alinhamento, transições, posição e zoom, e inspecionar caixas de página usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Alterar a Geometria e a Apresentação da Página PDF em C++
Abstract: Usar PdfPageEditor para configurar o tamanho da página, rotação, zoom e configurações de apresentação. Os exemplos também lêem as caixas de página e geram um relatório de propriedades da página.
---

Use [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) para alterar tamanhos de página, rotação, alinhamento, transições, posição e zoom, e inspecionar caixas de página.

ProcessPages limita as edições selecionadas a páginas específicas. A amostra de rotação por página requer pelo menos três páginas. As transições de apresentação dependem do visualizador que exibe a saída.

Os trechos são funções de exemplo independentes, com suas inclusões de SDK e namespaces de exemplo. Configure o SDK do Aspose.PDF for C++, forneça os recursos de entrada referenciados pelo exemplo e escolha caminhos de saída graváveis. Os exemplos mantêm os nomes dos campos de origem, índices de página, coordenadas e opções.

## Fluxos de trabalho do PdfPageEditor

- [Alterar tamanho da página do PDF](#change-pdf-page-size)}
- [Editar páginas do PDF](#edit-pdf-pages)
- [Obter propriedades de página do PDF](#get-pdf-page-properties)
- [Definir rotações individuais para páginas](#set-individual-page-rotations)
- [Girar páginas selecionadas](#rotate-selected-pages)
- [Definir propriedades da página do PDF](#set-pdf-page-properties)

## Alterar tamanho da página PDF {#change-pdf-page-size}

Selecione a página 1 e altere seu tamanho para Carta.

1. Crie [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/).
1. Vincule a entrada PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Defina páginas de processo através de [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) usando os valores de exemplo.
1. Defina o tamanho da página usando [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) com os valores de exemplo.
1. Salve o PDF resultante com [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfPageEditor.h>
#include <Aspose.PDF.Cpp/PageSize.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_PageEditor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using Aspose::Pdf::Facades::PdfPageEditor;

	void ChangePdfPageSize(String inputFile, String outputFile)
	{
		auto editor = MakeObject<PdfPageEditor>();
		editor->BindPdf(inputFile);

		editor->set_ProcessPages(MakeArray<int>({ 1 }));
		editor->set_PageSize(PageSize::get_PageLetter());

		editor->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_PageEditor
```

## Editar páginas do PDF {#edit-pdf-pages}

Configurar a página 1 com tamanho Ledger, alinhamento à direita, rotação de 90 graus, zoom 1 e configurações de tempo de apresentação.

1. Crie [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/).
1. Vincule a entrada PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Defina páginas do processo por meio de [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) usando os valores de exemplo.
1. Defina o alinhamento horizontal por meio de [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) usando os valores de exemplo.
1. Defina o tipo de transição usando [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) com os valores de exemplo.
1. Defina a duração da transição por meio de [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) utilizando os valores de exemplo.
1. Defina duração de exibição através de [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) usando os valores de exemplo.
1. Defina o tamanho da página por meio de [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) usando os valores de exemplo.
1. Defina rotação através de [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) usando os valores de exemplo.
1. Defina zoom por meio de [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) usando os valores de exemplo.
1. Leia a rotação da página com [PdfPageEditor::GetPageRotation()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/getpagerotation/).
1. Leia a contagem de páginas com [PdfPageEditor::GetPages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/getpages/).
1. Salve o PDF resultante com [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)::`Save()`.
1. Imprima os resultados ou mensagens de diagnóstico mostrados no exemplo.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfPageEditor.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/PageSize.h>
#include <iostream>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_PageEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfPageEditor;

void EditPdfPages(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfPageEditor>();
    editor->BindPdf(inputFile);

    editor->set_ProcessPages(MakeArray<int>({1}));
    editor->set_HorizontalAlignment(HorizontalAlignment::Right);
    editor->set_TransitionType(2);
    editor->set_TransitionDuration(5);
    editor->set_DisplayDuration(5);
    editor->set_PageSize(PageSize::get_PageLedger());
    editor->set_Rotation(90);
    editor->set_Zoom(1.0f);
    std::cout << editor->GetPageRotation(1) << std::endl;
    std::cout << editor->GetPages() << std::endl;

    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_PageEditor
```

## Obter propriedades da página do PDF {#get-pdf-page-properties}

Gravar rotação da página 1, número total de páginas e as caixas de corte, arte, margem de corte, recorte e mídia em um relatório de texto.

1. Crie [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/).
1. Vincule a entrada PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Leia a rotação da página com [PdfPageEditor::GetPageRotation()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/getpagerotation/).
1. Leia a contagem de páginas com [PdfPageEditor::GetPages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/getpages/).
1. Leia caixas de página com [PdfPageEditor::GetPageBoxSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/getpageboxsize/).
1. Grave os valores coletados no arquivo de texto de saída.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfPageEditor.h>
#include <drawing/rectangle.h>
#include <iostream>
#include <string>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_PageEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfPageEditor;

void GetPdfPageProperties(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfPageEditor>();
    editor->BindPdf(inputFile);
    String report =
        String::Format(u"Page 1 Rotation: {0}\nTotal Pages: {1}\n", editor->GetPageRotation(1), editor->GetPages());
    for (const auto &box : {u"trim", u"art", u"bleed", u"crop", u"media"})
        report += String(box) + u": " + editor->GetPageBoxSize(1, box).ToString() + u"\n";
    std::cout << report << std::endl;
    System::IO::File::WriteAllText(outputFile, report);
}
} // namespace Facades::Examples::PDF_PageEditor
```

## Definir rotações individuais de página {#set-individual-page-rotations}

Atribua rotações de 90, 180 e 270 graus às páginas 1, 2 e 3.

1. Crie [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/).
1. Vincule a entrada de PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Defina rotações de página por meio de [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) usando os valores de exemplo.
1. Salve o PDF resultante com [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfPageEditor.h>
#include <system/collections/dictionary.h>
#include <system/string.h>

namespace Facades::Examples::PDF_PageEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfPageEditor;

void RotatePages1(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfPageEditor>();
    editor->BindPdf(inputFile);

    auto rotations = MakeObject<System::Collections::Generic::Dictionary<int, int>>();
    rotations->Add(1, 90);
    rotations->Add(2, 180);
    rotations->Add(3, 270);
    editor->set_PageRotations(rotations);

    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_PageEditor
```

## Girar as páginas selecionadas {#rotate-selected-pages}

Gire as páginas 1 e 3 em 90 graus.

1. Crie [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/).
1. Vincule a entrada do PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Defina as páginas de processo através de [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) usando os valores de exemplo.
1. Defina rotação através de [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) usando os valores de exemplo.
1. Salve o PDF resultante com [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfPageEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_PageEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfPageEditor;

void RotatePages2(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfPageEditor>();
    editor->BindPdf(inputFile);

    editor->set_ProcessPages(MakeArray<int>({1, 3}));
    editor->set_Rotation(90);

    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_PageEditor
```

## Definir propriedades da página de PDF {#set-pdf-page-properties}

Mova o conteúdo da página em (100, 100) e defina o zoom para 2.

1. Crie [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/).
1. Vincule a entrada de PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Mova conteúdo da página com [PdfPageEditor::MovePosition()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/moveposition/).
1. Defina zoom por meio de [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/) usando os valores de exemplo.
1. Salve o PDF resultante com [PdfPageEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfpageeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfPageEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_PageEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfPageEditor;

void SetPdfPageProperties(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfPageEditor>();
    editor->BindPdf(inputFile);

    editor->MovePosition(100, 100);
    editor->set_Zoom(2.0f);

    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_PageEditor
```
