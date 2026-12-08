---
title: "Добавление действий отправки формы PDF в C++"
linktitle: "Отправка форм"
type: docs
weight: 60
url: /ru/cpp/posting-form/
description: "Добавить кнопку отправки или настроить явный SubmitFormAction в PDF с использованием Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Настроить кнопки отправки PDF и цели отправки в C\\u002B\\u002B"
Abstract: "Узнайте, как добавить элементы управления отправкой формы с помощью Aspose.PDF for C++. Один пример использует FormEditor, в то время как другой присоединяет SubmitFormAction к полю кнопки."
---

Добавить кнопку отправки или настроить явный SubmitFormAction в PDF с использованием Aspose.PDF for C++.

## Добавление кнопки отправки с FormEditor

URL-адрес localhost является примером цели отправки. Создание PDF не отправляет форму; отправка зависит от активации в поддерживающем просмотрщике PDF и наличия конечной точки.

1. Создайте [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) с путями ввода и вывода.
1. Вызовите [AddSubmitBtn()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) с именем кнопки, страницей 1, подписью, целевым URL и прямоугольником.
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

Пример сохраняет http://localhost:3000/submit как локальную примерную конечную точку. Адаптируйте её под принимающее приложение; фрагмент не запускает сервер и не выполняет отправку.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [SubmitFormAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/submitformaction/) и установите его URL через [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/).
1. Установите флаги ExportFormat и SubmitCoordinates.
1. Создайте [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) на странице 1, задайте его имя и подпись, и назначьте OnActivated.
1. Добавьте кнопку к [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) на странице 1.
1. Сохраните PDF с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
