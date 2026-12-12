---
title: Travailler avec les opérateurs PDF en C++
linktitle: Travail avec les opérateurs
type: docs
weight: 80
url: /fr/cpp/operators/
description: Utiliser les opérateurs PDF pour ajouter des images, supprimer des instructions graphiques sélectionnées et dessiner des XForms réutilisables avec Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Contrôler les flux de contenu PDF et réutiliser des XForms en C++
Abstract: Découvrez comment manipuler les flux de contenu des pages à l’aide d’Aspose.PDF for C++++. Les exemples placent une image avec des opérateurs d’état graphique et de transformation, suppriment des opérateurs de remplissage de chemin sélectionnés, et dessinent deux fois une image via une XForm réutilisable.
---

Les opérateurs PDF sont des instructions situées dans un flux de contenu qui contrôlent la manière dont le texte, les images et les graphismes vectoriels sont rendus. Aspose.PDF for C++ expose ces instructions via la collection Contents de la page et les classes figurant dans l’espace de noms Aspose::Pdf::Operators.

Utilisez des opérateurs lorsque vous avez besoin d’un contrôle direct sur les instructions de dessin et les transformations. Les exemples suivants modifient la première page d’un PDF existant. Chaque fonction accepte un chemin d’accès d’entrée PDF et un chemin d’accès de sortie PDF.

## Ajouter une image avec les opérateurs PDF

Cet exemple charge PDFOperators.jpg depuis le même répertoire que le PDF d’entrée et l’ajoute aux ressources de la première page. Il ajoute ensuite des opérateurs pour peindre l’image.

GSave préserve l’état graphique actuel, ConcatenateMatrix met à l’échelle et positionne l’image, Do peint la ressource d’image nommée, et GRestore restaure l’état précédent. La matrice spécifie un placement de 100×100 décalé vers (100, 100) dans le système de coordonnées courant.

1. Ouvrez le PDF d’entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Ouvrez PDFOperators.jpg comme un flux de fichiers.
1. Obtenez la première page et ajouter l’image à sa collection [Resources.Images](https://reference.aspose.com/pdf/cpp/aspose.pdf/resources/get_images/).
1. Ajouter [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) pour préserver l’état des graphismes.
1. Ajoutez [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/) pour définir l’échelle et la position de l’image.
1. Ajouter [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) avec le nom de ressource d’image renvoyé.
1. Ajoutez [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) pour restaurer l’état des graphismes.
1. Enregistrez le fichier PDF de sortie avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) et fermer le flux d’image.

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

## Supprimer les opérateurs graphiques sélectionnés

Cet exemple collecte les opérateurs Stroke, ClosePathStroke et Fill à partir du flux de contenu de la première page, puis les supprime après énumération. La collecte préalable des opérateurs permet d’éviter de modifier la collection pendant l’itération sur celle-ci.

Cet exemple ne supprime que ces types d’opérateurs du flux de contenu de la page. Il ne supprime pas les ressources d’images, ne modifie pas récursivement les XForms, et ne couvre pas tous les opérateurs de dessin de chemin. Examinez le résultat par rapport au document source, car les autres instructions présentes dans le flux sont conservées.

1. Ouvrez le PDF d’entrée à l’aide de [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenez la collection [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/) de la première page.
1. Créez une liste pour stocker les objets [Operator](https://reference.aspose.com/pdf/cpp/aspose.pdf/operator/) à supprimer.
1. Parcourez le flux de contenu et recueillir les opérateurs [Stroke](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/stroke/),, [ClosePathStroke](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/closepathstroke/), et [Fill](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/fill/).
1. Appelez [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/delete/) pour supprimer les opérateurs recueillis à partir de [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/).
1. Enregistrez le PDF mis à jour à l’aide de [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Dessiner une XForm réutilisable sur une page

Une XForm est un XObject de type forme dont le flux de contenu peut être peint plusieurs fois. Cet exemple crée une XForm contenant sample-cover.jpg et la dessine deux fois sur la première page.

Le fichier image doit se trouver dans le même répertoire que le PDF d’entrée. Une matrice à l’intérieur de la forme met l’image à l’échelle de 200 sur 200 unités. Les opérateurs de page traduisent ensuite la forme vers les coordonnées (100, 500) et (100, 300), réutilisant ainsi la même ressource de forme.

1. Ouvrez l'PDF d'entrée avec [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et le flux d'images sample-cover.jpg.
1. Obtenez la première page et sa collection [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/).
1. Insérez [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) avant le contenu existant de la page et ajouter [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) après celui-ci afin d'isoler son état graphique.
1. Ajouter [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) pour les opérations de dessin nouvelles.
1. Créez un [XForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/) avec [XForm::CreateNewForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/createnewform/) et l'enregistrer dans la collection [Resources.Forms](https://reference.aspose.com/pdf/cpp/aspose.pdf/resources/get_forms/) de la page.
1. Ajoutez l'image aux ressources de forme avec [XImageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/add/).
1. Ajoutez [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/), [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/), [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/), et [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) au flux de contenu du formulaire.
1. Dessinez le formulaire à chaque position à l’aide d’une séquence [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/), [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/), [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/), et [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) distincte.
1. Restaurez l’état graphique de la page.
1. Enregistrez le PDF de sortie avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) et fermez le flux d’image.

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
