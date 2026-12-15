---
title: "Настройка отправки данных формы PDF на C++"
linktitle: "Отправка данных формы"
type: docs
weight: 60
url: /ru/cpp/posting-form/
description: "Добавьте кнопку отправки или настройте явное действие SubmitFormAction в PDF с помощью Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Настройте PDF кнопки отправки и цели отправки в C++"
Abstract: "Узнайте, как добавить элементы управления отправки форм с помощью Aspose.PDF for C++. Один пример использует FormEditor, а другой — прикрепляет SubmitFormAction к полю кнопки."
---

Добавьте кнопку отправки или настройте явное действие SubmitFormAction в PDF с помощью Aspose.PDF for C++.

## Добавление кнопки отправки с FormEditor

URL-адрес localhost является образцовым адресом для отправки. Создание PDF не приводит к отправке формы; отправка происходит только при активации в поддерживающем PDF приложении и наличии доступной конечной точки.

1. Создайте [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) с указанием путей ввода и вывода.
1. Вызовите [AddSubmitBtn()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) с именем кнопки, страницей 1, надписью, целевым URL-адресом и прямоугольником.
1. Сохраните отредактированный PDF.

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

## Привязка действия отправки к кнопке

В примере используется http://localhost:3000/submit в качестве локального тестового конечного пункта. Следует адаптировать его под целевое приложение; данный фрагмент не запускает сервер и не выполняет отправку.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [SubmitFormAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/submitformaction/) и задайте его URL с помощью [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/).
1. Установите флаги ExportFormat и SubmitCoordinates.
1. Создайте [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) на странице 1, задайте его имя и подпись, а также назначить OnActivated.
1. Добавьте кнопку в [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) на странице 1.
1. Сохраните PDF с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
