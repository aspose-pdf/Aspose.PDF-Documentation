---
title: "Atualizar links PDF em C++"
linktitle: "Atualizar Links"
type: docs
weight: 20
url: /pt/cpp/update-links/
description: "Alterar cores dos links PDF, recolorir o texto nas regiões de link e atualizar os URIs de destino web usando Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Modificar a aparência do link PDF e os destinos de URI em C++"
Abstract: "Atualizar a cor da anotação de link, a aparência do texto e os destinos web na primeira página com Aspose.PDF for C++. A amostra de cor do texto expande os retângulos de link e busca nas regiões resultantes por fragmentos de texto."
---

Estes exemplos modificam os links existentes na página 1. Utilize um PDF contendo anotações de link; a atualização do URI aplica-se apenas aos links com GoToURIAction.

Configure o SDK Aspose.PDF for C++ e crie o diretório de saída antes de executar os exemplos que salvam um arquivo. Os trechos preservam as inclusões de origem, parâmetros de função, coordenadas e configurações de ação, omitindo apenas o cabeçalho do executador do projeto.

## Alterar a cor da anotação de link

Defina cada anotação de link na página 1 como vermelha. Apesar do nome do arquivo, o exemplo altera apenas a cor (Color); ele não altera a largura da borda nem as configurações de traço.

1. Abra a entrada PDF com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Filtre as anotações da página 1 pelo [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Conversão de objetos correspondentes para [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/).
1. Defina a anotação [Color](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/set_color/) como vermelha.
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LinkAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void LinkAnnotationUpdateBorder(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (const auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Link && System::ExplicitCast<LinkAnnotation>(annotation)) {
            auto linkAnnotation = System::ExplicitCast<LinkAnnotation>(annotation);
            linkAnnotation->set_Color(Color::get_Red());
        }
    }

    document->Save(outputFile);
}
```

## Alterar a cor do texto em regiões de link

Para cada link da página 1, expandir seu retângulo em 2 unidades em todos os lados e definir os fragmentos de texto correspondentes como vermelhos. O código modifica o próprio retângulo da anotação e pode incluir texto adjacente.

1. Abra a entrada PDF com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenha o retângulo de cada anotação Link através do [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/).
1. Expande suas coordenadas por meio das propriedades [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/).
1. Cria um [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) e o restringe com [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/).
1. Acesse a página 1 e defina como vermelho o primeiro plano do [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) de cada fragmento.
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

void LinkAnnotationUpdateTextColor(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (const auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Link) {
            auto absorber = MakeObject<TextFragmentAbsorber>();
            auto rect = annotation->get_Rect();
            rect->set_LLX(rect->get_LLX() - 2);
            rect->set_LLY(rect->get_LLY() - 2);
            rect->set_URX(rect->get_URX() + 2);
            rect->set_URY(rect->get_URY() + 2);
            absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(rect));
            absorber->Visit(document->get_Pages()->idx_get(1));
            for (const auto& textFragment : absorber->get_TextFragments()) {
                textFragment->get_TextState()->set_ForegroundColor(Color::get_Red());
            }
        }
    }

    document->Save(outputFile);
}
```

## Atualiza os destinos dos links da web

Alterar os alvos existentes da ação GoToURIAction na página 1 para https://www.aspose.com.. Outros tipos de ações de link são ignorados.

1. Abra a entrada PDF com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Filtre objetos [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/) na página 1.
1. Verifique cada ação quanto ao [GoToURIAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotouriaction/).
1. Defina [URI](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotouriaction/set_uri/) como a URL de substituição.
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LinkAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToURIAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void LinkAnnotationUpdateWebDestination(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (const auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Link && System::ExplicitCast<LinkAnnotation>(annotation)) {
            auto linkAnnotation = System::ExplicitCast<LinkAnnotation>(annotation);
            if (System::ExplicitCast<GoToURIAction>(linkAnnotation->get_Action())) {
                auto action = System::ExplicitCast<GoToURIAction>(linkAnnotation->get_Action());
                action->set_URI(u"https://www.aspose.com");
            }
        }
    }
    document->Save(outputFile);
}
```
