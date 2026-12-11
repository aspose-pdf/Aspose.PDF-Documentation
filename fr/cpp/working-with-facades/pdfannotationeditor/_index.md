---
title: Gérer les annotations PDF en C++
linktitle: Classe PdfAnnotationEditor
type: docs
weight: 40
url: /fr/cpp/pdfannotationeditor-class/
description: Supprimer, extraire, aplatisser, modifier et transférer des annotations, ainsi que échanger des données d’annotation via XFDF à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Modifier et échanger des données d’annotation PDF en C++
Abstract: Utiliser PdfAnnotationEditor pour filtrer, modifier et supprimer des annotations ou les transférer vers un autre PDF. Les exemples incluent des allers-retours XFDF, l’extraction de texte, le remplacement d’auteurs et les paramètres d’aplatissement.
---

Utilisez [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/) pour supprimer, extraire, aplatir, modifier et transférer des annotations et échanger des données d’annotation via XFDF.

Les exemples d’importation d’annotations créent des pages cibles vides avant d’importer les annotations ; ils ne copient pas le contenu original de la page. L’exemple de réduction active ApplyRedactions.

Les extraits sont des fonctions d’exemple indépendantes, accompagnées de leurs inclus SDK et de leurs espaces de noms d’exemple. Configurez Aspose.PDF for C++ , fournissez les ressources d’entrée référencées par l’exemple, et choisissez des chemins de sortie inscriptibles. Les exemples conservent les noms de champs sources, les index de page, les coordonnées et les options.

## Flux de travail PdfAnnotationEditor

- [Supprimer toutes les annotations par type](#delete-all-annotations-by-type)
- [Supprimer toutes les annotations](#delete-all-annotations)
- [Supprimer l’annotation par nom](#delete-annotation-by-name)
- [Extraire les annotations](#extract-annotations)
- [Aplatir les annotations](#flatten-annotations)
- [Importation des annotations](#import-annotations)
- [Importer/exporter toutes les annotations XFDF](#import-export-all-annotations-xfdf)
- [Importation et exportation des annotations sélectionnées XFDF](#import-export-selected-annotations-xfdf)
- [Modifier l’auteur des annotations](#modify-annotations-author)
- [Modifier les annotations](#modify-annotations)}

## Supprimer toutes les annotations par type {#delete-all-annotations-by-type}

Supprimer les annotations Text et FreeText à partir du PDF lié.

1. Créez [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Supprimez les annotations sélectionnées avec [PdfAnnotationEditor::DeleteAnnotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/deleteannotations/).
1. Enregistrez le PDF résultat avec [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfAnnotationEditor;

void DeleteAllAnnotationsByType(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(inputFile);

    editor->DeleteAnnotations(u"Text");
    editor->DeleteAnnotations(u"FreeText");

    editor->Save(outputFile);
}
}
```

## Supprimer toutes les annotations {#delete-all-annotations}

Supprimer toutes les annotations du PDF lié.

1. Créez [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Supprimez les annotations sélectionnées avec [PdfAnnotationEditor::DeleteAnnotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/deleteannotations/).
1. Enregistrez le PDF résultant avec [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void DeleteAllAnnotations(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(inputFile);
    editor->DeleteAnnotations();
    editor->Save(outputFile);
}
}
```

## Supprimer l'annotation par nom {#delete-annotation-by-name}

Supprimer l'annotation nommée sample-note-1.

1. Créez [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Supprimez l’annotation nommée [PdfAnnotationEditor::DeleteAnnotation()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/deleteannotation/).
1. Enregistrez le PDF résultant avec [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfAnnotationEditor;

void DeleteAnnotationByName(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(inputFile);
    editor->DeleteAnnotation(u"sample-note-1");
    editor->Save(outputFile);
}
}
```

## Extraire les annotations {#extract-annotations}

Extraire les contenus des annotations de texte et de texte libre sur toutes les pages et les écrire dans un fichier texte.

1. Créez [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Extrayez les types d’annotations sélectionnés et la plage de pages avec [PdfAnnotationEditor::ExtractAnnotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/extractannotations/).
1. Écrivez les valeurs collectées dans le fichier texte de sortie.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/array.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfAnnotationEditor;

void ExtractAnnotations(String inputFile, String outputFile)
{
    auto types = MakeArray<Annotations::AnnotationType>(
        {Annotations::AnnotationType::FreeText, Annotations::AnnotationType::Text});

    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(inputFile);
    String contents;
    for (auto annotation : editor->ExtractAnnotations(1, editor->get_Document()->get_Pages()->get_Count(), types))
        contents += annotation->get_Contents() + u"\n";
    System::IO::File::WriteAllText(outputFile, contents);
}
}
```

## Aplatir les annotations {#flatten-annotations}

Aplatir les annotations avec l’application de rédaction activée, les événements désactivés, les boutons masqués et les apparence mises à jour.

1. Configure [Form::FlattenSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/flattensettings/) pour la rédaction, les événements, les boutons et la gestion de l’apparence.
1. Créez [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Appliquez les paramètres d’aplatissement avec [PdfAnnotationEditor::FlatteningAnnotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/flatteningannotations/).
1. Enregistrez le PDF résultant avec [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfAnnotationEditor;

void FlattenAnnotations(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(inputFile);

    auto settings = MakeObject<Forms::Form::FlattenSettings>();
    settings->set_ApplyRedactions(true);
    settings->set_CallEvents(false);
    settings->set_HideButtons(true);
    settings->set_UpdateAppearances(true);
    editor->FlatteningAnnotations(settings);

    editor->Save(outputFile);
}
}
```

## Importer des annotations {#import-annotations}

Créer une destination vide avec le même nombre de pages que la source et importer ses annotations.

1. Créez [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/).
1. Créez ou ouvrez [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et préparez ses pages comme indiqué.
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Importez des annotations dans le PDF cible avec [PdfAnnotationEditor::ImportAnnotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/importannotations/).
1. Enregistrez le PDF résultant avec [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfAnnotationEditor;

void ImportAnnotations(String inputFile, String outputFile)
{
    auto source = MakeObject<Document>(inputFile);
    auto target = MakeObject<Document>();
    for (int i = 0; i < source->get_Pages()->get_Count(); ++i)
        target->get_Pages()->Add();
    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(target);
    editor->ImportAnnotations(MakeArray<String>({inputFile}));
    editor->Save(outputFile);
}
}
```

## Importer exporter toutes les annotations XFDF {#import-export-all-annotations-xfdf}

Exporter les annotations vers outputFile.xfdf, puis importer ce fichier dans un document vide comportant le même nombre de pages.

1. Créez [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/).
1. Créez ou ouvrez le [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et préparez ses pages comme indiqué.
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Exportez toutes les annotations avec [PdfAnnotationEditor::ExportAnnotationsToXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/exportannotationstoxfdf/).
1. Importez les annotations XFDF avec [PdfAnnotationEditor::ImportAnnotationsFromXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/importannotationsfromxfdf/).
1. Enregistrez le PDF résultant avec [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfAnnotationEditor;

void ImportExportAllAnnotationsXfdf(String inputFile, String outputFile)
{
    String xfdfFile = outputFile + u".xfdf";
    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(inputFile);
    int count = editor->get_Document()->get_Pages()->get_Count();
    auto stream = System::IO::File::Create(xfdfFile);
    editor->ExportAnnotationsToXfdf(stream);
    stream->Close();
    auto target = MakeObject<Document>();
    for (int page = 0; page < count; ++page)
    {
        target->get_Pages()->Add();
    }
    auto importer = MakeObject<PdfAnnotationEditor>();
    importer->BindPdf(target);
    importer->ImportAnnotationsFromXfdf(xfdfFile);
    importer->Save(outputFile);
}
}
```

## Importer exporter les annotations sélectionnées XFDF {#import-export-selected-annotations-xfdf}

Exporter uniquement les annotations Texte et FreeText sur la plage de pages source, puis importer le XFDF dans des pages cibles vides.

1. Créez [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/).
1. Créez ou ouvrez [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et préparez ses pages comme indiqué.
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Exportez les types d’annotations sélectionnés avec [PdfAnnotationEditor::ExportAnnotationsXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/exportannotationsxfdf/).
1. Importez les annotations XFDF avec [PdfAnnotationEditor::ImportAnnotationsFromXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/importannotationsfromxfdf/).
1. Enregistrez le PDF résultant avec [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/array.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfAnnotationEditor;

void ImportExportSelectedAnnotationsXfdf(String inputFile, String outputFile)
{
    String xfdfFile = outputFile + u".xfdf";
    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(inputFile);
    int count = editor->get_Document()->get_Pages()->get_Count();
    auto stream = System::IO::File::Create(xfdfFile);
    auto types = MakeArray<Annotations::AnnotationType>(
        {Annotations::AnnotationType::FreeText, Annotations::AnnotationType::Text});
    editor->ExportAnnotationsXfdf(stream, 1, count, types);
    stream->Close();
    auto target = MakeObject<Document>();
    for (int page = 0; page < count; ++page)
    {
        target->get_Pages()->Add();
    }
    auto importer = MakeObject<PdfAnnotationEditor>();
    importer->BindPdf(target);
    importer->ImportAnnotationsFromXfdf(xfdfFile);
    importer->Save(outputFile);
}
}
```

## Modifier l’auteur des annotations {#modify-annotations-author}

Remplacer l'auteur Aspose User par l'utilisateur Aspose.PDF dans la plage de pages du document.

1. Créez [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Remplacez les auteurs d’annotations correspondants par [PdfAnnotationEditor::ModifyAnnotationsAuthor()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/modifyannotationsauthor/).
1. Enregistrez le PDF résultant avec [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfAnnotationEditor;

void ModifyAnnotationsAuthor(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(inputFile);

    editor->ModifyAnnotationsAuthor(1, editor->get_Document()->get_Pages()->get_Count(), u"Aspose User",
                                    u"Aspose.PDF user");

    editor->Save(outputFile);
}
}
```

## Modifier les annotations {#modify-annotations}

Utilisez un modèle TextAnnotation pour mettre à jour le titre, le sujet et le contenu de l’annotation sur la page 1.

1. Créez [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Appliquez le modèle d'annotation avec [PdfAnnotationEditor::ModifyAnnotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/modifyannotations/).
1. Enregistrez le PDF résultat avec [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/TextAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfAnnotationEditor;

void ModifyAnnotations(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(inputFile);

    auto annotation = MakeObject<Annotations::TextAnnotation>(editor->get_Document()->get_Pages()->idx_get(1),
                                                              MakeObject<Rectangle>(200, 400, 400, 600));
    annotation->set_Title(u"Updated title");
    annotation->set_Subject(u"Updated subject");
    annotation->set_Contents(u"Updated sample contents for the annotation");
    editor->ModifyAnnotations(1, 1, annotation);

    editor->Save(outputFile);
}
}
```
