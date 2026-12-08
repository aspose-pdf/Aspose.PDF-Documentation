---
title: Anotações de marcação em C++
linktitle: Anotações de marcação
type: docs
weight: 30
url: /pt/cpp/markup-annotations/
description: Adicionar, inspecionar e excluir notas adesivas, marcadores de acento circunflexo e marcações de substituição agrupadas em arquivos PDF usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Adicionar notas de revisão e marcação de substituição a PDFs em C++
Abstract: Utilize Aspose.PDF for C++ para adicionar, inspecionar e excluir notas adesivas, marcadores de acento circunflexo e marcações de substituição agrupadas. Os exemplos demonstram como associar uma marcação de tachado a um acento circunflexo por meio de propriedades de resposta, sem alterar o texto da página subjacente.
---

Use post-its e marcadores de crase para revisar um PDF. Uma anotação substituta combina uma crase com um tachado agrupado; ela registra a marcação de revisão sem substituir o texto original da página.

Os trechos mantêm os namespaces de exemplo e incluem arquivos. Eles assumem que o Aspose.PDF para o SDK C++ está configurado. As funções que abrem um PDF existente geralmente utilizam sua primeira página; forneça um PDF contendo o texto esperado, anotações ou recursos de mídia. As coordenadas são obtidas dos fixtures fornecidos e devem ser ajustadas para outros documentos.

## Adicionar anotações de acento circunflexo

Crie uma anotação de acento na página 1, configure seu título, assunto, sinalizadores, cor e pop-up, e salve o PDF atualizado.

1. Abra o input PDF com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenha o primeiro [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) e crie um [CaretAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/caretannotation/) com as coordenadas fornecidas.
1. Configure as propriedades de anotação mostradas no exemplo.
1. Adicione-o por meio de [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/CaretAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PopupAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Markup {

    void CaretAnnotationsAdd(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto page = document->get_Pages()->idx_get(1);

        auto caretAnnotation = MakeObject<CaretAnnotation>(
            page,
            MakeObject<Rectangle>(299.988, 713.664, 308.708, 720.769, true));
        caretAnnotation->set_Title(u"Aspose User");
        caretAnnotation->set_Subject(u"Inserted text 1");
        caretAnnotation->set_Flags(AnnotationFlags::Print);
        caretAnnotation->set_Color(Color::get_Blue());
        caretAnnotation->set_Popup(MakeObject<PopupAnnotation>(
            page,
            MakeObject<Rectangle>(310, 713, 410, 730, true)));
        page->get_Annotations()->Add(caretAnnotation);

        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Markup
```

## Obter anotações do cursor

Encontre anotações de acento circunflexo na primeira página e imprima seus retângulos delimitadores.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterar pela primeira página da coleção [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Filtre as anotações usando [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Leia os retângulos correspondentes [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) e os imprima.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Markup {

void CaretAnnotationsGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    for (auto& annot : page->get_Annotations()) {
        if (annot->get_AnnotationType() == AnnotationType::Caret) {
            std::cout << annot->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Markup
```

## Excluir anotações de acento circunflexo

Coletar anotações de cuidado na primeira página e, em seguida, excluir os objetos coletados. A coleção não é modificada durante a enumeração.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterar pela primeira página [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) da coleção e filtrar por [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Colete as anotações correspondentes antes de modificar a coleção.
1. Exclua cada anotação coletada com [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Markup {

    void CaretAnnotationsDelete(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto page = document->get_Pages()->idx_get(1);

        std::vector<SharedPtr<Annotation>> caretAnnotations;
        for (auto& annot : page->get_Annotations()) {
            if (annot->get_AnnotationType() == AnnotationType::Caret) {
                caretAnnotations.push_back(annot);
            }
        }
        for (auto& annot : caretAnnotations) {
            page->get_Annotations()->Delete(annot);
        }
        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Markup
```

## Adicionar marcação de substituição agrupada

Crie um acento circunflexo azul e um traço de supressão, em seguida, vincule o traço de supressão ao acento circunflexo como uma resposta agrupada. Isso registra uma sugestão de substituição sem alterar o texto da página.

1. Abra o [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). da entrada PDF.
1. Crie uma [CaretAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/caretannotation/) com um popup.
1. Crie uma [StrikeOutAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/strikeoutannotation/) e defina seus pontos de quad.
1. Defina [InReplyTo](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/markupannotation/set_inreplyto/) para o cursor e use o tipo de resposta em grupo.
1. Adicione os objetos de anotação com [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/CaretAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PopupAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/ReplyType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/StrikeOutAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Markup {

    void ReplaceAnnotationsAdd(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto page = document->get_Pages()->idx_get(1);

        auto caretAnnotation = MakeObject<CaretAnnotation>(
            page,
            MakeObject<Rectangle>(361.246, 727.908, 370.081, 735.107, true));
        caretAnnotation->set_Flags(AnnotationFlags::Print);
        caretAnnotation->set_Subject(u"Inserted text 2");
        caretAnnotation->set_Title(u"Aspose User");
        caretAnnotation->set_Color(Color::get_Blue());
        caretAnnotation->set_Popup(MakeObject<PopupAnnotation>(
            page,
            MakeObject<Rectangle>(310, 713, 410, 730, true)));

        auto strikeoutAnnotation = MakeObject<StrikeOutAnnotation>(
            page,
            MakeObject<Rectangle>(318.407, 727.826, 368.916, 740.098, true));
        strikeoutAnnotation->set_Color(Color::get_Blue());
        strikeoutAnnotation->set_QuadPoints(MakeArray<SharedPtr<Point>>({
                MakeObject<Point>(321.66, 739.416),
                MakeObject<Point>(365.664, 739.416),
                MakeObject<Point>(321.66, 728.508),
                MakeObject<Point>(365.664, 728.508)
            }));
        strikeoutAnnotation->set_Subject(u"Cross-out");
        strikeoutAnnotation->set_InReplyTo(caretAnnotation);
        strikeoutAnnotation->set_ReplyType(ReplyType::Group);

        page->get_Annotations()->Add(caretAnnotation);
        page->get_Annotations()->Add(strikeoutAnnotation);

        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Markup
```

## Obter marcação de substituição agrupada

Inspecte as anotações de tachado na primeira página e imprima o retângulo apenas quando a anotação tiver um alvo InReplyTo e o tipo de resposta for Group.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Filtre anotações por [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) e converter riscos para [StrikeOutAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/strikeoutannotation/).
1. Verifique as propriedades da resposta em [MarkupAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/markupannotation/) e imprima os retângulos correspondentes.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/ReplyType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/StrikeOutAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Markup {

void ReplaceAnnotationsGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    for (auto& annot : page->get_Annotations()) {
        if (annot->get_AnnotationType() == AnnotationType::StrikeOut) {
            auto sa = ExplicitCast<StrikeOutAnnotation>(annot);
            if (sa->get_InReplyTo() != nullptr && sa->get_ReplyType() == ReplyType::Group) {
                std::cout << "Replace annotation rect: " << sa->get_Rect()->ToString() << std::endl;
            }
        }
    }
}

} // namespace WorkingWithAnnotations::Markup
```

## Excluir anotações de tachado

Coletar e excluir todas as anotações de riscos na primeira página. Essa função não restringe a exclusão à marcação agrupada de substituição e não remove explicitamente o circunflexo.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterar através da primeira página [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) coleção e filtrar por [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Colete as anotações correspondentes antes de modificar a coleção.
1. Exclua cada anotação coletada com [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/StrikeOutAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Markup {

    void ReplaceAnnotationsDelete(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto page = document->get_Pages()->idx_get(1);

        std::vector<SharedPtr<StrikeOutAnnotation>> replaceAnnotations;
        for (auto& annot : page->get_Annotations()) {
            if (annot->get_AnnotationType() == AnnotationType::StrikeOut) {
                replaceAnnotations.push_back(ExplicitCast<StrikeOutAnnotation>(annot));
            }
        }
        for (auto& annot : replaceAnnotations) {
            page->get_Annotations()->Delete(annot);
        }
        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Markup
```

## Adicionar anotações de texto

Crie uma anotação de texto na página 1, configure seu título, assunto, conteúdo, sinalizadores, cor, ícone, estado de abertura, pop-up e salve o PDF atualizado. O texto da nota é preservado literalmente do exemplo fornecido.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenha o primeiro [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) e crie um [TextAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/textannotation/) com as coordenadas fornecidas.
1. Configure as propriedades de anotação mostradas no exemplo.
1. Adicione-o por meio de [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PopupAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/TextAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/TextIcon.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Markup {

void TextAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto textAnnotation = MakeObject<TextAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(299.988, 613.664, 428.708, 680.769, true));
    textAnnotation->set_Title(u"Aspose User");
    textAnnotation->set_Subject(u"Sticky Note");
    textAnnotation->set_Contents(u"This is a text annotation added by Aspose.PDF for Java");
    textAnnotation->set_Flags(AnnotationFlags::Print);
    textAnnotation->set_Color(Color::get_Blue());
    textAnnotation->set_Icon(TextIcon::Help);

    auto popup = MakeObject<PopupAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(428.708, 613.664, 528.708, 713.664, true));
    popup->set_Open(true);
    textAnnotation->set_Popup(popup);

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(textAnnotation, false);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Markup
```

## Obter anotações de texto

Encontre anotações de texto na primeira página e imprima seus retângulos delimitadores.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Itere pela coleção da primeira página [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Filtre as anotações usando [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Leia os retângulos correspondentes [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) e imprima-os.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Markup {

    void TextAnnotationGet(System::String inputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
            if (annotation->get_AnnotationType() == AnnotationType::Text) {
                std::cout << annotation->get_Rect()->ToString() << std::endl;
            }
        }
    }

} // namespace WorkingWithAnnotations::Markup
```

## Excluir anotações de texto

Coletar anotações de texto na primeira página e, em seguida, excluir os objetos coletados. A coleção não é modificada durante a enumeração.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterar pela primeira página [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) da coleção e filtrar por [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Colete as anotações correspondentes antes de modificar a coleção.
1. Exclua cada anotação coletada com [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Markup {

void TextAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Text) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Markup
```
