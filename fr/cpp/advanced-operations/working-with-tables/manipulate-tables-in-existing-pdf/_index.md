---
title: Mettre à jour les tables dans les documents PDF existants en C++
linktitle: Manipulation des tables
type: docs
weight: 40
url: /fr/cpp/manipulate-tables-in-existing-pdf/
description: Modifier le texte d'une cellule ou remplacer une table détectée sur la première page d'un PDF en C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Modifier le texte des tables PDF et remplacer les tables en C++
Abstract: Utiliser TableAbsorber pour identifier les tables sur une page PDF. Mettre à jour un fragment de cellule ou remplacer la table détectée par une nouvelle table construite.
---

## Remplacer le texte dans une cellule de table

Pour mettre à jour une seule cellule, le code modifie le deuxième fragment de texte dans la cellule supérieure gauche de la première table détectée sur la page 1 et enregistre le PDF.

1. Ouvrez le PDF d’entrée en tant que [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et sélectionnez la page 1.
2. Appelez [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) pour trouver les tables sur cette page.
3. Sélectionnez la première table, sa première ligne et sa première [`AbsorbedCell`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedcell/)..
4. Définissez le texte de la deuxième [`TextFragment`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) à `New Value`. L’exemple nécessite au moins deux fragments de texte dans cette cellule.
5. Enregistrez le [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dans le PDF de sortie.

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
#include <system/collections/list.h>
#include <stdexcept>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceCells(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    if (absorber->get_TableList()->get_Count() == 0)
        throw std::runtime_error("No tables found");
    auto rows = absorber->get_TableList()->idx_get(0)->get_RowList();
    if (rows->get_Count() == 0)
        throw std::runtime_error("The target table has no rows");
    auto cells = rows->idx_get(0)->get_CellList();
    if (cells->get_Count() == 0)
        throw std::runtime_error("The target row has no cells");
    auto fragments = cells->idx_get(0)->get_TextFragments();
    if (fragments->get_Count() == 0)
        throw std::runtime_error("The target cell has no text fragments");
    fragments->idx_get(1)->set_Text(u"New Value");
    document->Save(outputFile);
}
```

## Remplacer un tableau existant

Un nouveau tableau à deux lignes et trois colonnes remplace le premier tableau détecté sur la page 1.

1. Ouvrez le PDF d’entrée en tant que [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et sélectionner la page 1.
2. Appelez [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) pour localiser les tableaux présents sur cette page.
3. Créez un nouveau [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) comprenant deux lignes, trois colonnes et des bordures de cellule par défaut.
4. Appelez [`TableAbsorber::Replace()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/replace/) pour remplacer le premier tableau détecté, puis enregistrer le PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <system/collections/list.h>
#include <stdexcept>
#include <initializer_list>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTable(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    if (absorber->get_TableList()->get_Count() == 0)
        throw std::runtime_error("No tables found");
    auto table = MakeObject<Table>();
    table->set_ColumnWidths(u"100 100 100");
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 1.0f));
    auto row = table->get_Rows()->Add();
    for (const auto &text : {u"Col 1", u"Col 2", u"Col 3"})
        row->get_Cells()->Add(text);
    row = table->get_Rows()->Add();
    for (const auto &text : {u"Col 12", u"Col 22", u"Col 32"})
        row->get_Cells()->Add(text);
    absorber->Replace(page, absorber->get_TableList()->idx_get(0), table);
    document->Save(outputFile);
}
```

## Sujets de table connexes

- [Travail avec des tables](/pdf/fr/cpp/working-with-tables/)
- [Ajout de tables](/pdf/fr/cpp/add-table-in-existing-pdf-document/)
- [Extraction de tables](/pdf/fr/cpp/extract-table-from-existing-pdf-document/)
- [Intégration des tables avec des sources de données](/pdf/fr/cpp/integrate-table/)
- [Suppression de tables](/pdf/fr/cpp/remove-tables-from-existing-pdf/)
