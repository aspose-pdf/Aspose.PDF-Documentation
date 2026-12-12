---
title: Supprimer les tableaux des documents PDF existants en C++
linktitle: Suppression des tableaux
type: docs
weight: 50
url: /fr/cpp/remove-tables-from-existing-pdf/
description: Supprimer le premier tableau détecté ou tous les tableaux détectés à partir d’une page PDF sélectionnée en C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Supprimer les tableaux PDF détectés à l’aide de TableAbsorber en C++
Abstract: Rechercher les tableaux sur une page PDF sélectionnée et supprimer un tableau détecté ou tous les tableaux détectés. Les deux exemples traitent la première page.
---

## Supprimer le premier tableau d’une page

Après avoir détecté les tableaux sur la page 1, le code supprime le premier et enregistre le PDF modifié.

1. Ouvrez le PDF d'entrée comme un [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et sélectionnez la page 1.
2. Appelez [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) pour trouver les tableaux sur cette page.
3. Appelez [`TableAbsorber::Remove()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/remove/) avec le premier tableau détecté et enregistrez le PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <system/collections/list.h>
#include <stdexcept>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveOneTable(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    if (absorber->get_TableList()->get_Count() == 0)
        throw std::runtime_error("No tables found");
    absorber->Remove(absorber->get_TableList()->idx_get(0));
    document->Save(outputFile);
}
```

## Supprimer tous les tableaux détectés d'une page

Pour vider la page 1 des tableaux détectés, le code supprime chacun d'eux et enregistre le PDF mis à jour.

1. Ouvrez l’PDF d’entrée en tant que [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et sélectionner la page 1.
2. Appelez [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) pour trouver les tableaux sur cette page.
3. Copiez les objets [`AbsorbedTable`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedtable/) détectés dans un vecteur avant de les supprimer.
4. Appelez [`TableAbsorber::Remove()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/remove/) pour chaque tableau copié et enregistrer l’PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <system/collections/list.h>
#include <vector>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveAllTables(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    std::vector<SharedPtr<AbsorbedTable>> tables;
    for (auto table : absorber->get_TableList())
        tables.push_back(table);
    for (auto table : tables)
        absorber->Remove(table);
    document->Save(outputFile);
}
```

## Sujets connexes sur les tableaux

- [Utilisation des tableaux](/pdf/fr/cpp/working-with-tables/)
- [Ajout de tables](/pdf/fr/cpp/add-table-in-existing-pdf-document/)
- [Extraction de tables](/pdf/fr/cpp/extract-table-from-existing-pdf-document/)
- [Intégration de tables avec des sources de données](/pdf/fr/cpp/integrate-table/)
- [Manipulation de tables](/pdf/fr/cpp/manipulate-tables-in-existing-pdf/)
