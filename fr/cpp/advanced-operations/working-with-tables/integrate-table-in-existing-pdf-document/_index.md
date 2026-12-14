---
title: Créer des tables PDF à partir de fichiers CSV en C++
linktitle: Intégration des tables avec des sources de données
type: docs
weight: 30
url: /fr/cpp/integrate-table/
description: Lire des colonnes CSV sélectionnées et écrire une table dans un PDF en C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Importer des données CSV dans une table PDF en C++
Abstract: Lire des enregistrements séparés par des virgules et mapper leurs en-têtes aux colonnes de table sélectionnées. Écrire l’en-tête et jusqu’à 20 lignes de données dans un nouvel PDF.
---

## Créer une table PDF à partir de données CSV

L'import CSV mappe quatre champs (ville, pays, population et ISO3) vers une table PDF avec une entête colorée et jusqu'à 20 lignes de données.

1. Lisez les lignes CSV en tant que lignes et localiser les quatre noms d'entête requis.
2. Créez une [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) dotée d'une bordure extérieure et d'une bordure inférieure pour chaque cellule.
3. Copiez l'entête et jusqu'à 20 lignes de données dans l'ordre de colonnes sélectionné. Utiliser des chaînes vides pour les valeurs manquantes et colorer les cellules d'entête.
4. Ajoutez la table à une page d'un nouveau [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et enregistrer le PDF.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <system/io/file.h>
#include <system/array.h>
#include <vector>
#include <algorithm>
#include <stdexcept>
#include <initializer_list>

using namespace System;
using namespace Aspose::Pdf;

void CreatePdfFromCsv(String inputFile, String outputFile)
{
    std::vector<std::vector<String>> rows;
    for (const auto &line : System::IO::File::ReadAllLines(inputFile))
    {
        std::vector<String> row;
        String value;
        bool quoted = false;
        for (int i = 0; i < line.get_Length(); ++i)
        {
            auto ch = line[i];
            if (ch == u'"')
            {
                if (quoted && i + 1 < line.get_Length() && line[i + 1] == u'"')
                {
                    value += u'"';
                    ++i;
                }
                else
                    quoted = !quoted;
            }
            else if (ch == u',' && !quoted)
            {
                row.push_back(value);
                value = String::Empty;
            }
            else
                value += ch;
        }
        row.push_back(value);
        rows.push_back(row);
    }
    if (rows.empty())
        throw std::runtime_error("CSV file is empty");
    std::vector<size_t> columns;
    for (const auto &name : {u"city", u"country", u"population", u"iso3"})
    {
        auto it = std::find(rows[0].begin(), rows[0].end(), String(name));
        if (it == rows[0].end())
            throw std::runtime_error("Required CSV column is missing");
        columns.push_back(it - rows[0].begin());
    }
    auto document = MakeObject<Document>();
    auto table = MakeObject<Table>();
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1.0f, Color::get_LightGray()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::Bottom, 1.0f, Color::get_LightGray()));
    for (size_t i = 0; i < std::min<size_t>(21, rows.size()); ++i)
    {
        auto row = table->get_Rows()->Add();
        if (i == 0)
            row->set_IsRowBroken(false);
        for (auto column : columns)
        {
            auto cell = row->get_Cells()->Add(column < rows[i].size() ? rows[i][column] : String::Empty);
            if (i == 0)
                cell->set_BackgroundColor(Color::get_LightGray());
        }
    }
    document->get_Pages()->Add()->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

## Sujets connexes relatives aux tables

- [Travailler avec des tableaux](/pdf/fr/cpp/working-with-tables/)
- [Ajouter des tableaux](/pdf/fr/cpp/add-table-in-existing-pdf-document/)
- [Extraire des tableaux](/pdf/fr/cpp/extract-table-from-existing-pdf-document/)
- [Manipuler des tableaux](/pdf/fr/cpp/manipulate-tables-in-existing-pdf/)
- [Supprimer des tableaux](/pdf/fr/cpp/remove-tables-from-existing-pdf/)
