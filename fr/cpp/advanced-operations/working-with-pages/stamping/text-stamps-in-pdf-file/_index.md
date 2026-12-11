---
title: Ajouter des tampons de texte à PDF en C++
linktitle: Tampons de texte
type: docs
weight: 110
url: /fr/cpp/text-stamps-in-the-pdf-file/
description: Ajouter un tampon de texte à une page PDF et configurer sa police, sa couleur, sa position et sa rotation à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Positionner, faire pivoter et styliser des tampons de texte PDF en C++
Abstract: Découvrez comment ajouter un TextStamp à une page PDF avec Aspose.PDF for C++. Configurez la police, la couleur, la position, le mode d’arrière-plan et la rotation du tampon avant l’enregistrement.
---

Ajouter un tampon de texte à une page PDF et configurer sa police, sa couleur, sa position et sa rotation à l’aide d’Aspose.PDF for C++++.

## Ajouter une timbre de texte stylisé

1. Ouvrez le PDF d'entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [TextStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/textstamp/) contenant l'exemple de timbre.
1. Définissez le mode d'arrière-plan, la position et la rotation de 90 degrés.
1. Utilisez [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/) pour sélectionner Arial et configurer l'état du texte du timbre.
1. Appelez [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) sur la page 1.
1. Sauvegarder le résultat avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
