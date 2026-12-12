---
title: Extraire les graphiques vectoriels depuis PDF en C++
linktitle: Extraire les données vectorielles depuis PDF
type: docs
weight: 80
url: /fr/cpp/extract-vector-data-from-pdf/
description: Inspecter les propriétés des graphiques vectoriels et exporter les graphiques de page ou d’élément au format SVG à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Inspecter les éléments vectoriels de PDF et exporter au format SVG en C++
Abstract: Découvrez comment inspecter les limites, les positions et le nombre d’opérateurs des éléments graphiques à l’aide de GraphicsAbsorber dans Aspose.PDF for C++. Les exemples exportent les graphiques de page ou des éléments sélectionnés au format SVG et montrent comment combiner le contenu sérialisé de ces éléments.
---

Inspecter les propriétés des graphiques vectoriels et exporter les graphiques de page ou d’élément au format SVG à l’aide d’Aspose.PDF for C++++.

## Inspecter les éléments graphiques

Écrire les limites, les positions et le nombre d'opérateurs pour les graphismes détectés sur la page 1.

1. Ouvrez le PDF d'entrée comme un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) et visitez la page 1.
1. Parcourez sa collection [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/).
1. Lisez le Rectangle, la position et le nombre d'opérateurs.
1. Écrivez le rapport dans le fichier de sortie.

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>
#include <system/text/string_builder.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;
using namespace System;

void ExtractGraphicsElements(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<GraphicsAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    auto text = MakeObject<System::Text::StringBuilder>();
    int index = 1;
    for (auto& element : absorber->get_Elements()) {
        text->Append(u"Element ")->Append(index)
            ->Append(u": Rectangle = ")
            ->Append(element->get_Rectangle())
            ->Append(u", Position = ")
            ->Append(element->get_Position())
            ->Append(u", Operators = ")
            ->Append(element->get_Operators()->get_Count())
            ->Append(u"\n");
        index++;
    }
    System::IO::File::WriteAllText(outputFile, text->ToString());
}
```

## Enregistrer les graphismes vectoriels de la page au format SVG.

Tenter d’exporter les graphismes vectoriels de la page 1.

Cet exemple n’inspecte pas la valeur de retour de la méthode. Vérifiez que l’export a réussi avant d’utiliser la sortie.

1. Ouvrez le PDF en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Sélectionnez la première [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Appelez [TrySaveVectorGraphics()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) en lui passant le chemin de sortie.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void SaveVectorGraphicsToSvg(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    page->TrySaveVectorGraphics(outputFile);
}
```

## Enregistrer les éléments graphiques en tant que fichiers SVG séparés

Exporter chaque élément graphique absorbé vers un fichier dans un répertoire de sous-chemins.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Visiter la page 1 avec [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/).
1. Créez le répertoire de sortie des sous-répertoires.
1. Parcourez la collection [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/).
1. Appelez [SaveToSvg()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/) avec un nom de fichier unique subpath_N.svg.

```cpp
#include <system/io/directory.h>
#include <system/io/path.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;
using namespace System;

void ExtractSubpathsToSvgs(System::String inputFile, System::String outputDir)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<GraphicsAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));
    auto subpathsDir = System::IO::Path::Combine(outputDir, u"subpaths");
    System::IO::Directory::CreateDirectory_(subpathsDir);

    int index = 1;
    for (auto& element : absorber->get_Elements()) {
        element->SaveToSvg(System::IO::Path::Combine(subpathsDir, u"subpath_" + System::ObjectExt::ToString(index) + u".svg"));
        index++;
    }
}
```

## Combiner les éléments graphiques en un seul SVG.

Créer un document SVG à partir du contenu sérialisé des éléments absorbés.

L'assistant vérifie la présence des balises SVG manquantes, mais il s'agit d'un assistant d'extraction basé sur des chaînes de caractères. Il ne fusionne pas les attributs du conteneur, ni ne résout les conflits d'espaces de noms et d'ID.

1. Ouvrez le PDF d'entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Visitez la page 1 avec [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/).
1. Créez un élément racine SVG dans un StringBuilder.
1. Sérialiser chaque [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/) à l’aide de [SaveToSvg()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/).
1. Utilisez extractSvgContent() pour supprimer son enveloppe SVG externe.
1. Ajouter le contenu interne, fermer la racine SVG et écrire le fichier de sortie.

```cpp
#include <system/io/file.h>
#include <system/text/string_builder.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;
using namespace System;

String extractSvgContent(String svgData);

void ExtractListOfElementsToSingleImage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<GraphicsAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    auto svg = MakeObject<System::Text::StringBuilder>();

    svg->Append(u"<svg xmlns=\"http://www.w3.org/2000/svg\">\n");
    for (auto& element : absorber->get_Elements()) {
        auto svgData = element->SaveToSvg();
        auto svgContent = extractSvgContent(svgData);
        svg->Append(svgContent)->Append(u"\n");
    }
    svg->Append(u"</svg>\n");
    System::IO::File::WriteAllText(outputFile, svg->ToString());
}

String extractSvgContent(String svgData) {
    if (svgData == String::Empty) {
        throw std::invalid_argument("SVG content must not be empty");
    }

    auto openingTagStart = svgData->IndexOf(u"<svg");
    if (openingTagStart < 0) {
        throw std::invalid_argument("SVG opening tag was not found");
    }

    auto openingTagEnd = svgData->IndexOf('>', openingTagStart);
    if (openingTagEnd < 0) {
        throw std::invalid_argument("SVG opening tag is not closed");
    }

    if (svgData->Substring(openingTagStart, openingTagEnd - openingTagStart).TrimEnd()->EndsWith(u"/")) {
        return String::Empty;
    }

    auto closingTagStart = svgData->LastIndexOf(u"</svg>");
    if (closingTagStart < openingTagEnd) {
        throw std::invalid_argument("SVG closing tag was not found");
    }

    return svgData->Substring(openingTagEnd + 1, closingTagStart - openingTagEnd - 1);
}
```

## Enregistrer un élément vectoriel sélectionné

Exporter un élément sélectionné par son index dans une collection, éventuellement à partir d’un emplacement XForm.

La fonction peut ne produire aucune sortie lorsque les éléments demandés sont absents. Ces index de collection sont indépendants des index de page, qui commencent à 1.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Visiter la page 1 avec [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/).
1. Vérifiez que la collection graphique contient plus d’un élément.
1. Sélectionnez l’élément à l’index 1.
1. S’il s’agit d’une exportation [XFormPlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/xformplacement/), exportez son élément imbriqué à l’index 2 le cas échéant.
1. Sinon, exportez l’[GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/) sélectionné à l’aide de [SaveToSvg()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/XFormPlacement.h>

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;
using namespace System;

void ExtractSingleVectorElement(System::String inputFile, System::String outputFile) {
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page = document->get_Pages()->idx_get(1);

    graphicsAbsorber->Visit(page);
    if (graphicsAbsorber->get_Elements()->get_Count() > 1) {
        auto xformPlacement = graphicsAbsorber->get_Elements()->idx_get(1);
        if (xformPlacement->Is(XFormPlacement::Type())) {
            auto placement = System::ExplicitCast<XFormPlacement>(xformPlacement);
            if (placement->get_Elements()->get_Count() > 2) {
                placement->get_Elements()->idx_get(2)->SaveToSvg(outputFile);
            }
        }
        else {
            xformPlacement->SaveToSvg(outputFile);
        }
    }
}
```
