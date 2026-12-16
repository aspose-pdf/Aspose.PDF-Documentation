---
title: Trabalhar com operadores PDF no C++
linktitle: Trabalhando com Operadores
type: docs
weight: 80
url: /pt/cpp/operators/
description: Utilize os operadores PDF para adicionar imagens, remover instruções gráficas selecionadas e desenhar XForms reutilizáveis com Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Controlar fluxos de conteúdo PDF e reutilizar XForms em C++
Abstract: Aprenda como manipular fluxos de conteúdo de página com Aspose.PDF for C++. Os exemplos posicionam uma imagem com operadores de estado gráfico e transformação, removem operadores de pintura de caminho selecionados e desenham uma imagem duas vezes por meio de uma XForm reutilizável.
---

Os operadores PDF são instruções em um fluxo de conteúdo que controlam como texto, imagens e gráficos vetoriais são pintados. O Aspose.PDF for C++ expõe essas instruções por meio da coleção Contents da página e das classes no namespace Aspose::Pdf::Operators.

Use operadores quando você precisar de controle direto sobre instruções de desenho e transformações. Os exemplos a seguir modificam a primeira página de um PDF existente. Cada função aceita um caminho de entrada PDF e um caminho de saída PDF.

## Adicionar uma imagem com operadores PDF

Este exemplo carrega o PDFOperators.jpg do mesmo diretório do PDF de entrada e o adiciona aos recursos da primeira página. Em seguida, anexa operadores para pintar a imagem.

GSave preserva o estado gráfico atual, ConcatenateMatrix escala e posiciona a imagem, Do pinta o recurso de imagem nomeado e GRestore restaura o estado anterior. A matriz especifica um posicionamento de 100 por 100, transladado para (100, 100) no sistema de coordenadas atual.

1. Abra o PDF de entrada com o [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Abra o PDFOperators.jpg como um fluxo de arquivo.
1. Obtenha a primeira página e adicione a imagem à sua coleção [Resources.Images](https://reference.aspose.com/pdf/cpp/aspose.pdf/resources/get_images/).
1. Acrescente [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) para preservar o estado dos gráficos.
1. Adicione [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/) para definir a escala e a posição da imagem.
1. Acrescente [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) com o nome do recurso de imagem retornado.
1. Adicione [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) para restaurar o estado dos gráficos.
1. Salve o PDF de saída com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) e feche o fluxo da imagem.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <system/collections/list.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void AddImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto image = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"PDFOperators.jpg"));
    auto page = document->get_Pages()->idx_get(1);
    auto name = page->get_Resources()->get_Images()->Add(image);
    page->get_Contents()->Add(MakeObject<GSave>());
    page->get_Contents()->Add(MakeObject<ConcatenateMatrix>(100, 0, 0, 100, 100, 100));
    page->get_Contents()->Add(MakeObject<Do>(name));
    page->get_Contents()->Add(MakeObject<GRestore>());
    document->Save(outputFile);
    image->Close();
}
```

## Remover os operadores gráficos selecionados

Este exemplo coleta os operadores Stroke, ClosePathStroke e Fill do fluxo de conteúdo da primeira página e os remove após a enumeração. Coletar os operadores primeiro evita a modificação da coleção durante a iteração sobre ela.

O exemplo remove apenas esses tipos de operadores do fluxo de conteúdo da página. Ele não remove recursos de imagem, não edita recursivamente XForms e não cobre todos os operadores de pintura de caminho. Revise o resultado em comparação com o documento original, pois outras instruções presentes no fluxo permanecem.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenha a coleção [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/) da primeira página.
1. Crie uma lista para armazenar os objetos [Operator](https://reference.aspose.com/pdf/cpp/aspose.pdf/operator/) a serem removidos.
1. Itere pelo fluxo de conteúdo e colete os operadores [Stroke](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/stroke/),, [ClosePathStroke](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/closepathstroke/), e [Fill](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/fill/).
1. Chame [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/delete/) para remover os operadores coletados de [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/)..
1. Salve o PDF atualizado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)..

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <system/collections/list.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void RemoveGraphics(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto contents = document->get_Pages()->idx_get(1)->get_Contents();
    auto removed = MakeObject<System::Collections::Generic::List<SharedPtr<Operator>>>();
    for (auto& item : contents)
    {
        if (System::ExplicitCast<Stroke>(item)
            || System::ExplicitCast<ClosePathStroke>(item)
            || System::ExplicitCast<Fill>(item))
            removed->Add(item);
    }
    contents->Delete(removed);
    document->Save(outputFile);
}
```

## Desenhar uma XForm reutilizável em uma página

Uma XForm é um Objeto de Formulário X cujo fluxo de conteúdo pode ser desenhado mais de uma vez. Este exemplo cria uma XForm contendo sample-cover.jpg e a desenha duas vezes na primeira página.

O arquivo de imagem deve estar no mesmo diretório do PDF de entrada. Uma matriz dentro do formulário dimensiona a imagem para 200 por 200 unidades. Os operadores da página, em seguida, traduzem o formulário para (100, 500) e (100, 300), reutilizando o mesmo recurso de formulário.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) e o fluxo de imagem sample-cover.jpg.
1. Obtenha a primeira página e sua coleção [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/).
1. Insira [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) antes do conteúdo existente da página e anexe [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) após ele para isolar seu estado gráfico.
1. Anexe [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) para as novas operações de desenho.
1. Crie um [XForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/) com [XForm::CreateNewForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/createnewform/) e registre-o na coleção [Resources.Forms](https://reference.aspose.com/pdf/cpp/aspose.pdf/resources/get_forms/) da página.
1. Adicione a imagem aos recursos do formulário com [XImageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/add/).
1. Adicione [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/), [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/), [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/), e [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) ao fluxo de conteúdo do formulário.
1. Desenhe o formulário em cada posição com uma sequência [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/), [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/), [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/), e [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) separada.
1. Restaure o estado gráfico da página.
1. Salve o PDF de saída com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) e feche o fluxo de imagem.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;


void DrawXForm(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto image = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample-cover.jpg"));
    auto page = document->get_Pages()->idx_get(1);
    auto contents = page->get_Contents();
    contents->Insert(1, MakeObject<GSave>());
    contents->Add(MakeObject<GRestore>());
    contents->Add(MakeObject<GSave>());
    auto form = XForm::CreateNewForm(page, document);
    page->get_Resources()->get_Forms()->Add(form);
    form->get_Contents()->Add(MakeObject<GSave>());
    form->get_Contents()->Add(MakeObject<ConcatenateMatrix>(200, 0, 0, 200, 0, 0));
    auto name = form->get_Resources()->get_Images()->Add(image);
    form->get_Contents()->Add(MakeObject<Do>(name));
    form->get_Contents()->Add(MakeObject<GRestore>());
    for (int y : {500, 300})
    {
        contents->Add(MakeObject<GSave>());
        contents->Add(MakeObject<ConcatenateMatrix>(1, 0, 0, 1, 100, y));
        contents->Add(MakeObject<Do>(form->get_Name()));
        contents->Add(MakeObject<GRestore>());
    }
    contents->Add(MakeObject<GRestore>());
    document->Save(outputFile);
    image->Close();
}
```
