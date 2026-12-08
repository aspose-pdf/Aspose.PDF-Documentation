---
title: Adicionar carimbos de texto ao PDF em C++
linktitle: Carimbos de Texto
type: docs
weight: 110
url: /pt/cpp/text-stamps-in-the-pdf-file/
description: Adicionar um carimbo de texto a uma página PDF e configurar sua fonte, cor, posição e rotação usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Posicionar, Rotacionar e Estilizar Carimbos de Texto PDF em C++
Abstract: Aprenda como adicionar um TextStamp a uma página PDF com Aspose.PDF for C++. Configure a fonte, cor, posição, modo de fundo e rotação do carimbo antes de salvar.
---

Adicionar um carimbo de texto a uma página PDF e configurar sua fonte, cor, posição e rotação usando Aspose.PDF for C++.

## Adicionar uma marca d'água de texto estilizada

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie um [TextStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/textstamp/) contendo a Marca d'Água de Exemplo.
1. Defina o modo de plano de fundo, a posição e a rotação de 90 graus.
1. Use [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/) para selecionar Arial e configurar o estado do texto da marca d'água.
1. Chame [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) na página 1.
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <Aspose.PDF.Cpp/TextStamp.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextStamp(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto textStamp = MakeObject<TextStamp>(u"Sample Stamp");
    textStamp->set_Background(true);
    textStamp->set_XIndent(100);
    textStamp->set_YIndent(100);
    textStamp->set_Rotate(Rotation::on90);
    textStamp->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    textStamp->get_TextState()->set_FontSize(14.0f);
    textStamp->get_TextState()->set_FontStyle(FontStyles::Bold | FontStyles::Italic);
    textStamp->get_TextState()->set_ForegroundColor(Color::get_DarkGreen());
    document->get_Pages()->idx_get(1)->AddStamp(textStamp);
    document->Save(outputFile);
}
```
