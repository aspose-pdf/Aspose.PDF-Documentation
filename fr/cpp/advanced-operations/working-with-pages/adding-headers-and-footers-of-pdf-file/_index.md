---
title: Ajouter des en-têtes et pieds de page PDF en C++
linktitle: Ajouter des en-têtes et pieds de page
type: docs
weight: 20
url: /fr/cpp/add-headers-and-footers-of-pdf-file/
description: Ajouter du texte, des images, du HTML, du LaTeX, des tableaux et des espaces réservés au numéro de page aux en-têtes et pieds page PDF à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Créer des en-têtes et pieds de page PDF à contenu mixte en C++
Abstract: Découvrez comment ajouter du texte, des images, du HTML, du LaTeX et du contenu de tableaux aux en-têtes et pieds de page PDF à l’aide d’Aspose.PDF for C++++. Les exemples illustrent également les espaces réservés au numéro de page.
---

Ajouter du texte, des images, du HTML, du LaTeX, des tableaux et des espaces réservés pour le numéro de page aux en-têtes et pieds de page des PDF à l’aide d’Aspose.PDF for C++++.

## Ajouter des en-têtes et des pieds de page

1. Créez des objets [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/) distincts pour l’entête et le pied de page.
1. Ajoutez un [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) à chaque objet.
1. Définissez les marges avec [MarginInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/margininfo/).
1. Ouvrez l’entrée PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Assignez l’en-tête et le pied de page à chaque [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Sauvegarder le résultat avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddHeaderAndFooterAsText(System::String inputFile, System::String outputFile)
{
    auto header = MakeObject<HeaderFooter>();
    header->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Demo header"));

    auto footer = MakeObject<HeaderFooter>();
    footer->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Demo footer"));

    auto margin = MakeObject<MarginInfo>();
    margin->set_Left(50);
    margin->set_Top(20);
    header->set_Margin(margin);
    footer->set_Margin(margin);

    auto document = MakeObject<Document>(inputFile);

    for (int i = 1; i <= document->get_Pages()->get_Count(); i++) {
        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```

## Ajouter des en-têtes et pieds de page d’image

1. Créez des objets [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) distincts à l’aide de imageFile.
1. Ajoutez chaque image à un [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/).
1. Ouvrez l'entrée PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Définissez les marges et attribuer l’entête et le pied de page à chaque [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Enregistrez le résultat avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;

void AddHeaderAndFooterAsImage(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto headerImage = MakeObject<Image>();
    headerImage->set_File(imageFile);
    auto header = MakeObject<HeaderFooter>();
    header->get_Paragraphs()->Add(headerImage);

    auto footerImage = MakeObject<Image>();
    footerImage->set_File(imageFile);
    auto footer = MakeObject<HeaderFooter>();
    footer->get_Paragraphs()->Add(footerImage);

    auto document = MakeObject<Document>(inputFile);

    for (int i = 1; i <= document->get_Pages()->get_Count(); i++) {
        auto margin = MakeObject<MarginInfo>();
        margin->set_Left(50);
        header->set_Margin(margin);
        footer->set_Margin(margin);
        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```

## Ajouter des en-têtes et des pieds de page HTML

Le README fourni indique que cet exemple a été compilé mais a levé une exception lors de la sauvegarde avec le SDK 26.7.0 à partir de HtmlFragment::ConvertToPages. L'utilisation de l'API est conservée ; veuillez la vérifier avec la version du SDK que vous utilisez.

1. Créez deux objets [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/).
1. Ajoutez le contenu [HtmlFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlfragment/) à chacun et définir les marges.
1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Assigner l’en-tête et le pied de page à chaque [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Enregistrez le résultat avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/Generator/HtmlFragment.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;

// Port of AddHeaderFooterExamples.addHeaderAndFooterAsHtml.
// SDK 26.7.0 throws from HtmlFragment::ConvertToPages when saving this example.
void AddHeaderAndFooterAsHtml(System::String inputFile, System::String outputFile)
{
    auto header = MakeObject<HeaderFooter>();
    header->get_Paragraphs()->Add(MakeObject<HtmlFragment>(u"This is an HTML <strong>Header</strong>"));

    auto footer = MakeObject<HeaderFooter>();
    footer->get_Paragraphs()->Add(MakeObject<HtmlFragment>(u"Powered by <i>Aspose.PDF</i>"));

    auto margin = MakeObject<MarginInfo>();
    margin->set_Left(50);
    margin->set_Top(20);
    header->set_Margin(margin);
    footer->set_Margin(margin);

    auto document = MakeObject<Document>(inputFile);

    for (int i = 1; i <= document->get_Pages()->get_Count(); i++) {
        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```

## Ajouter des en-têtes et pieds de page LaTeX

Le pied de page inclut l’année littérale fournie 2025 et calcule le nombre total de pages. Conservez ou adaptez ce contenu d’exemple pour votre document.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Lisez le nombre de pages.
1. Créez des objets [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/) contenant du contenu [TeXFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/texfragment/) pour chaque page.
1. Assignez l’en-tête et le pied de page à [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Enregistrez le résultat avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).}.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TeXFragment.h>

using namespace System;
using namespace Aspose::Pdf;

void AddHeaderAndFooterAsLatex(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    int pageCount = document->get_Pages()->get_Count();
    for (int i = 1; i <= pageCount; i++) {
        auto header = MakeObject<HeaderFooter>();
        header->get_Paragraphs()->Add(MakeObject<TeXFragment>(u"This is a LaTeX Header. \\today\\", true));

        auto footer = MakeObject<HeaderFooter>();
        footer->get_Paragraphs()->Add(MakeObject<TeXFragment>(String::Format(u"\\copyright\\ 2025 My Company -- Page \\thepage\\ is {0}", pageCount), true));

        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```

## Ajouter les en-têtes et les pieds de page du tableau

Les largeurs de colonne utilisent la valeur fixe de l’échantillon 594 et les marges d’en-tête ou de pied de page. Ajustez-les en fonction des dimensions de page différentes.

1. Configurez les objets d’entête et de pied de page [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) à l’aide d’Arial à partir de [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/).
1. Créez des objets [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/) et ajouter un [Table](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) à chacun.
1. Remplir les tableaux avec le texte d’en-tête et de pied de page et définir les marges.
1. Ouvrez l’entrée PDF comme un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Assigner l’en-tête et le pied de page à chaque [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Enregistrez le résultat avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddHeaderAndFooterAsTable(System::String inputFile, System::String outputFile)
{
    auto textStateHeader = MakeObject<TextState>();
    textStateHeader->set_Font(FontRepository::FindFont(u"Arial"));
    textStateHeader->set_FontSize(12);
    textStateHeader->set_HorizontalAlignment(HorizontalAlignment::Center);

    auto textStateFooter = MakeObject<TextState>();
    textStateFooter->set_Font(FontRepository::FindFont(u"Arial"));
    textStateFooter->set_FontSize(12);
    textStateFooter->set_HorizontalAlignment(HorizontalAlignment::Left);

    auto header = MakeObject<HeaderFooter>();
    auto footer = MakeObject<HeaderFooter>();

    auto tableHeader = MakeObject<Table>();
    tableHeader->set_ColumnWidths(String::Format(u"{0}", 594 - header->get_Margin()->get_Left() - header->get_Margin()->get_Right()));
    tableHeader->get_Rows()->Add()->get_Cells()->Add(u"This is a Table Header", textStateHeader);

    auto table = MakeObject<Table>();
    table->set_ColumnWidths(String::Format(u"{0}", 594 - footer->get_Margin()->get_Left() - footer->get_Margin()->get_Right()));
    table->get_Rows()->Add()->get_Cells()->Add(u"Powered by Aspose.PDF", textStateFooter);

    header->get_Paragraphs()->Add(tableHeader);
    footer->get_Paragraphs()->Add(table);
    footer->get_Margin()->set_Left(150);

    auto document = MakeObject<Document>(inputFile);

    for (int i = 1; i <= document->get_Pages()->get_Count(); i++) {
        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```

## Utiliser des espaces réservés pour le numéro de page

1. Créez des objets [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/).
1. Ajoutez le contenu [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) en utilisant $p pour le numéro de page et $P pour le nombre total de pages.
1. Définissez les marges.
1. Ouvrez l’entrée PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Assigner l’en-tête et le pied de page à chaque [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Enregistrez le résultat avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void UsingHeaderAndFooterForPageNumbering(System::String inputFile, System::String outputFile)
{
    auto header = MakeObject<HeaderFooter>();
    header->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Page $p from $P"));

    auto footer = MakeObject<HeaderFooter>();
    footer->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Page $p / $P"));

    auto margin = MakeObject<MarginInfo>();
    margin->set_Left(50);
    margin->set_Top(20);
    header->set_Margin(margin);
    footer->set_Margin(margin);

    auto document = MakeObject<Document>(inputFile);

    for (int i = 1; i <= document->get_Pages()->get_Count(); i++) {
        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```
