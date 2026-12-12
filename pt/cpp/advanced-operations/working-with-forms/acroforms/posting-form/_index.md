---
title: Adicionar ações de envio de formulário PDF em C++
linktitle: Envio de formulários
type: docs
weight: 60
url: /pt/cpp/posting-form/
description: Adicionar um botão de envio ou configurar uma SubmitFormAction explícita em um PDF usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Configurar botões de envio e alvos de envio de formulário PDF em C++
Abstract: Aprenda como adicionar controles de envio de formulário com Aspose.PDF for C++. Um exemplo usa FormEditor, enquanto outro anexa uma SubmitFormAction a um campo de botão.
---

Adicionar um botão de envio ou configurar uma SubmitFormAction explícita em um PDF usando Aspose.PDF for C++.

## Adicionar um botão de envio com FormEditor

A URL localhost é um alvo de submissão de exemplo. A criação do PDF não envia o formulário; o envio depende da ativação em um visualizador PDF compatível e de um endpoint disponível.

1. Crie [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) com os caminhos de entrada e saída.
1. Chame [AddSubmitBtn()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) com o nome do botão, página 1, legenda, URL de destino e retângulo.
1. Salve o PDF editado.

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>

using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::FormEditor;
void AddSubmitButton(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>(inputFile, outputFile);
    editor->AddSubmitBtn(String(u"submitbutton"), 1, String(u"Submit"),
        String(u"http://localhost/testing/show"), 100, 450, 150, 475);
    editor->Save();
}
```

## Anexar uma ação de envio a um botão

O exemplo mantém http://localhost:3000/submit como um endpoint local de amostra. Adapte-o à aplicação receptora; o trecho não inicia um servidor nem realiza uma submissão.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie um [SubmitFormAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/submitformaction/) e defina sua URL por meio de [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/).
1. Defina as opções ExportFormat e SubmitCoordinates.
1. Crie um [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) na página 1, defina seu nome e legenda e atribua a eventos OnActivated.
1. Adicione o botão ao [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) na página 1.
1. Salve o PDF com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/RadioButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/SubmitFormAction.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>

#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Forms;


void AddSubmitAction(String inputFile, String outputFile)
{

    auto document = MakeObject<Document>(inputFile);
    auto submitAction = MakeObject<SubmitFormAction>();
    submitAction->set_Url(MakeObject<FileSpecification>(String(u"http://localhost:3000/submit")));
    submitAction->set_Flags(SubmitFormAction::ExportFormat | SubmitFormAction::SubmitCoordinates);

    auto submitButton = MakeObject<ButtonField>(
        document->get_Pages()->idx_get(1),
        MakeObject<Aspose::Pdf::Rectangle>(10, 10, 100, 40));
    submitButton->set_PartialName(String(u"SubmitButton"));
    submitButton->set_Value(String(u"Submit"));
    submitButton->set_OnActivated(submitAction);

    document->get_Form()->Add(submitButton, 1);
    document->Save(outputFile);
}
```
