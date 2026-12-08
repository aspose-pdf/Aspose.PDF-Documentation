---
title: Créer un fichier PDF « Hello World » en C++
linktitle: Exemple « Hello World »
type: docs
weight: 20
url: /fr/cpp/hello-world-example/
description: Découvrez comment créer un PDF en C++ avec Aspose.PDF, ajouter du texte « Hello, world! » style à des coordonnées exactes, puis enregistrer le document.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exemple pas à pas de texte PDF en C++
Abstract: Créer une page PDF et ajouter un TextFragment stylisé à des coordonnées explicites avec Aspose.PDF for C++. L’exemple applique la police Times New Roman, une taille de 12 points, du texte jaune et un fond bleu avant d’enregistrer le document.
---

Ce tutoriel montre comment créer un document PDF en C++ avec Aspose.PDF for C++. L’exemple complet crée une page, ajoute le texte « Hello, world! » aux coordonnées (100, 600), applique la police Times New Roman avec une taille de police de 12 points, puis enregistre le résultat en tant que fichier PDF.

Utilisez cet exemple comme point de départ pour générer des fichiers PDF dans des applications de bureau, en ligne de commande et serveur. Il illustre également le processus de base pour positionner le texte et modifier les propriétés de police et d’arrière-plan.

## Conditions préalables

- Configurez Aspose.PDF pour les en-têtes et bibliothèques du SDK C++ dans votre projet C++.
- Rendez Times New Roman disponible dans l’environnement où l’application s’exécute.
- Préparez un chemin de fichier inscriptible pour le fichier PDF de sortie.

Pour les instructions de configuration du projet, consultez [Aspose.PDF pour l’installation du C++](/pdf/fr/cpp/installation/).

## Créer la PDF

La fonction `SimpleExample` exécute les étapes suivantes :

1. Créez une [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Ajoutez une nouvelle page avec [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Créez une [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) contenant le texte « Hello, world! ».
1. Définissez l’emplacement du fragment à (100, 600) avec [Position](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/position/).
1. Définissez la taille de la police à 12 et rechercher Times New Roman avec [FontRepository::FindFont()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/findfont/) dans [TextFragmentState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/).
1. Définissez un fond bleu et un premier plan jaune à partir de [Color](https://reference.aspose.com/pdf/cpp/aspose.pdf/color/).
1. Créez un [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/) pour la page et ajouter le texte avec [AppendText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/appendtext/).
1. Enregistrez le document dans `outputFile` avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

## Exemple de code C++

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SimpleExample(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto text = MakeObject<TextFragment>(u"Hello, world!");
    text->set_Position(MakeObject<Position>(100, 600));
    text->get_TextState()->set_FontSize(12);
    text->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    text->get_TextState()->set_BackgroundColor(Color::get_Blue());
    text->get_TextState()->set_ForegroundColor(Color::get_Yellow());
    MakeObject<TextBuilder>(page)->AppendText(text);
    document->Save(outputFile);
}
```

## Exécuter et vérifier

Transmettez un chemin de sortie inscriptible à `SimpleExample(outputFile)`, exécutez l’application, puis ouvrez le PDF généré. Vérifiez que « Hello, world! » apparaît à l’emplacement demandé et que les couleurs du texte et du fond correspondent aux valeurs configurées.

## Étapes suivantes

- [Créez un PDF contenant une image, du texte et un tableau](/pdf/fr/cpp/complex-pdf-example/) en combinant plusieurs types de contenu dans un seul document.
- [Créez des documents PDF en C++](/pdf/fr/cpp/working-with-documents/) afin d’explorer des options supplémentaires de création de documents.
