---
title: Extraire des tableaux à partir du PDF en C++
linktitle: Extraction de tableaux
type: docs
weight: 20
url: /fr/cpp/extract-table-from-existing-pdf-document/
description: Lire les lignes de tableau, les cellules et les segments de texte à partir d’un PDF existant en C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Lire le contenu de tableaux PDF à l’aide de TableAbsorber en C++
Abstract: Parcourir chaque page PDF pour détecter les tableaux à l’aide de TableAbsorber. Lire les segments de texte de chaque cellule détectée et afficher les lignes dans la console.
---

## Extraire les tableaux de chaque page

La numérisation de chaque page d’un PDF existant permet d’extraire le texte des tables détectées, que le code affiche dans la console une ligne par ligne.

1. Ouvrez le PDF d’entrée en tant que [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et itérez sur ses pages.
2. Créez un nouveau [`TableAbsorber`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/) pour chaque page et appelez [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/)..
3. Parcourez les lignes du [`AbsorbedTable`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedtable/) et les objets [`AbsorbedCell`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedcell/). Affichez les segments de texte de chaque cellule et terminez chaque ligne par un saut de ligne.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedCell.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedRow.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/TextSegmentCollection.h>
#include <system/collections/list.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void Extract(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto page : document->get_Pages())
    {
        auto absorber = MakeObject<TableAbsorber>();
        absorber->Visit(page);
        for (auto table : absorber->get_TableList())
        {
            std::cout << "Table ----" << std::endl;
            for (auto row : table->get_RowList())
            {
                for (auto cell : row->get_CellList())
                {
                    std::cout << " | ";
                    for (auto fragment : cell->get_TextFragments())
                        for (auto segment : fragment->get_Segments())
                            std::cout << segment->get_Text();
                }
                std::cout << std::endl;
            }
        }
    }
}
```

## Sujets liés aux tableaux

- [Travailler avec des tableaux](/pdf/fr/cpp/working-with-tables/)
- [Ajout de tableaux](/pdf/fr/cpp/add-table-in-existing-pdf-document/)
- [Intégration des tableaux avec des sources de données](/pdf/fr/cpp/integrate-table/)
- [Manipulation des tableaux](/pdf/fr/cpp/manipulate-tables-in-existing-pdf/)
- [Suppression des tableaux](/pdf/fr/cpp/remove-tables-from-existing-pdf/)
