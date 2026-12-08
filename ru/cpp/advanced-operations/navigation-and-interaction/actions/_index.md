---
title: "Работа с действиями PDF в C++"
linktitle: "Действия"
type: docs
weight: 20
url: /ru/cpp/actions/
description: "Добавить действия документа и страницы, кнопки навигации, кнопки печати и скрытия, а также действия отправки формы, используя Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Настроить действия PDF и интерактивные кнопки в C++"
Abstract: "Создать действия документа и страницы PDF с помощью Aspose.PDF for C++. Примеры также добавляют элементы управления навигацией и кнопки для печати, скрытия флажков и отправки данных формы."
---

Действия PDF сохраняются в выходном файле и выполняются при срабатывании в поддерживаемом просмотрщике. Примеры JavaScript и отправки ссылаются на локальный сервис по адресу http://localhost:3000.. Добавление или удаление действий страницы требует как минимум три входные страницы.

Настроить SDK Aspose.PDF for C++ и создать выходной каталог перед запуском примеров, сохраняющих файл. Фрагменты кода сохраняют исходные включения, параметры функций, координаты и настройки действий, при этом заголовок запуска проекта опущен.

## Добавление действий JavaScript в документ

Установить JavaScript‑действия для открытия, сохранения и печати PDF. Несмотря на название функции, этот пример создает объекты JavascriptAction, а не объекты LaunchAction. URL‑адреса направлены на локальный сервис по адресу http://localhost:3000..

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [JavascriptAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/javascriptaction/) для каждого скрипта launchURL.
1. Установите документ [OpenAction](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/set_openaction/).
1. Установите BeforeSaving и BeforePrinting через [DocumentActionCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/documentactioncollection/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DocumentActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/JavascriptAction.h>
#include <Aspose.PDF.Cpp/PageActionCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void AddLaunchActions(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->set_OpenAction(MakeObject<JavascriptAction>(u"app.launchURL('http://localhost:3000/open');"));
    document->get_Actions()->set_BeforeSaving(
    MakeObject<JavascriptAction>(u"app.launchURL('http://localhost:3000/save');"));
    document->get_Actions()->set_BeforePrinting(
    MakeObject<JavascriptAction>(u"app.launchURL('http://localhost:3000/print');"));

    document->Save(outputFile);
}
```

## Добавление действий открытия и закрытия страницы

Требуется минимум три страницы и настройте действия на странице 3. Открытие этой страницы использует GoToAction с XYZ‑назначением; закрытие вызывает локальный URL через JavaScript.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Проверьте количество [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) и верните, если оно меньше трех.
1. Выберите страницу 3 и создайте [GoToAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotoaction/) с [XYZExplicitDestination](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/xyzexplicitdestination/) при масштабе 1.
1. Назначьте OnOpen и OnClose через [PageActionCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageactioncollection/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DocumentActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToAction.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/JavascriptAction.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/XYZExplicitDestination.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageActionCollection.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void AddPageActions(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    if (document->get_Pages()->get_Count() < 3) {
        std::cout << "Error: The document does not have at least 3 pages." << std::endl;
        return;
    }

    auto page = document->get_Pages()->idx_get(3);
    auto action = MakeObject<GoToAction>(page);
    action->set_Destination(MakeObject<XYZExplicitDestination>(page, 0, page->get_PageInfo()->get_Height(), 1));
    page->get_Actions()->set_OnOpen(action);
    page->get_Actions()->set_OnClose(
    MakeObject<JavascriptAction>(u"app.launchURL('http://localhost:3000/page/3');"));

    document->Save(outputFile);
}
```

## Удаление действий страниц

Удалите действия, привязанные к странице 3. Если PDF содержит менее трех страниц, выведите сообщение и вернитесь без сохранения.

1. Откройте ввод PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Проверьте количество [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Выберите страницу 3 и вызовите [PageActionCollection::RemoveActions()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageactioncollection/removeactions/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DocumentActionCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageActionCollection.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void RemovePageActions(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    if (document->get_Pages()->get_Count() < 3) {
        std::cout << "Error: The document does not have at least 3 pages." << std::endl;
        return;
    }

    auto page = document->get_Pages()->idx_get(3);
    page->get_Actions()->RemoveActions();

    document->Save(outputFile);
}
```

## Добавление кнопок навигации по страницам

Добавьте кнопки «Первая страница», «Предыдущая страница», «Следующая страница» и «Последняя страница» на каждую страницу. Кнопки первой и предыдущей страницы являются только для чтения на первой странице; кнопки следующей и последней страницы являются только для чтения на последней странице.

1. Откройте входные данные PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Пройдите по документу [Pages](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_pages/).
1. Создайте четыре объекта [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) на каждой странице и настройте их метки и внешний вид.
1. Установите ReadOnly на границах документа через свойства [Field](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/field/).
1. Назначьте объекты [NamedAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/namedaction/) для соответствующих значений [PredefinedAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/predefinedaction/).
1. Добавьте поля с помощью [Form::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/add/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Characteristics.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/NamedAction.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/PredefinedAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Forms;

void AddNavigationButtons(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    int totalPages = document->get_Pages()->get_Count();

    for (const auto& page : document->get_Pages()) {
        auto firstPageButton = MakeObject<ButtonField>(page, MakeObject<Rectangle>(10, 10, 110, 40, true));
        firstPageButton->set_PartialName(u"First Page");
        firstPageButton->set_Value(u"First Page");
        firstPageButton->get_Characteristics()->set_Border(Color::get_Red()->ToRgb());
        firstPageButton->get_Characteristics()->set_Background(Color::get_Orange()->ToRgb());
        firstPageButton->set_ReadOnly(document->get_Pages()->IndexOf(page) == 1);
        firstPageButton->get_Actions()->set_OnReleaseMouseBtn(
        MakeObject<NamedAction>(PredefinedAction::FirstPage));
        document->get_Form()->Add(System::StaticCast<Field>(firstPageButton));

        auto previousPageButton = MakeObject<ButtonField>(page, MakeObject<Rectangle>(120, 10, 220, 40, true));
        previousPageButton->set_PartialName(u"Previous Page");
        previousPageButton->set_Value(u"Previous Page");
        previousPageButton->get_Characteristics()->set_Border(Color::get_Red()->ToRgb());
        previousPageButton->get_Characteristics()->set_Background(Color::get_Orange()->ToRgb());
        previousPageButton->set_ReadOnly(document->get_Pages()->IndexOf(page) == 1);
        previousPageButton->get_Actions()->set_OnReleaseMouseBtn(
        MakeObject<NamedAction>(PredefinedAction::PrevPage));
        document->get_Form()->Add(System::StaticCast<Field>(previousPageButton));

        auto nextPageButton = MakeObject<ButtonField>(page, MakeObject<Rectangle>(230, 10, 330, 40, true));
        nextPageButton->set_PartialName(u"Next Page");
        nextPageButton->set_Value(u"Next Page");
        nextPageButton->get_Characteristics()->set_Border(Color::get_Red()->ToRgb());
        nextPageButton->get_Characteristics()->set_Background(Color::get_Orange()->ToRgb());
        nextPageButton->set_ReadOnly(document->get_Pages()->IndexOf(page) == totalPages);
        nextPageButton->get_Actions()->set_OnReleaseMouseBtn(
        MakeObject<NamedAction>(PredefinedAction::NextPage));
        document->get_Form()->Add(System::StaticCast<Field>(nextPageButton));

        auto lastPageButton = MakeObject<ButtonField>(page, MakeObject<Rectangle>(340, 10, 440, 40, true));
        lastPageButton->set_PartialName(u"Last Page");
        lastPageButton->set_Value(u"Last Page");
        lastPageButton->get_Characteristics()->set_Border(Color::get_Red()->ToRgb());
        lastPageButton->get_Characteristics()->set_Background(Color::get_Orange()->ToRgb());
        lastPageButton->set_ReadOnly(document->get_Pages()->IndexOf(page) == totalPages);
        lastPageButton->get_Actions()->set_OnReleaseMouseBtn(
        MakeObject<NamedAction>(PredefinedAction::LastPage));
        document->get_Form()->Add(System::StaticCast<Field>(lastPageButton));
    }

    document->Save(outputFile);
}
```

## Добавление кнопки печати

Создайте кнопку Print на странице 1 с границей в одну единицу и действием с именем File_Print.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) на странице 1.
1. Назначьте [NamedAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/namedaction/) с File_Print событию release-mouse-button.
1. Настройте [Border](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/border/) и добавьте поле через [Form::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/add/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/NamedAction.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/PredefinedAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Forms;

void AddNamedActionPrint(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);

    auto rect = MakeObject<Rectangle>(10, 10, 100, 40, true);
    auto printButton = MakeObject<ButtonField>(page, rect);
    printButton->set_PartialName(u"printButton");
    printButton->set_Value(u"Print");
    printButton->get_Actions()->set_OnReleaseMouseBtn(
    MakeObject<NamedAction>(PredefinedAction::File_Print));

    auto border = MakeObject<Border>(printButton);
    border->set_Width(1);
    printButton->set_Border(border);

    document->get_Form()->Add(printButton, 1);
    document->Save(outputFile);
}
```

## Добавление кнопки для скрытия чекбоксов

Соберите поля чекбоксов и создайте кнопку Hide Checkboxes на странице 1. Кнопка использует HideAction, хотя имя исходной функции включает NamedAction.

1. Откройте ввод PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Соберите объекты [CheckboxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/checkboxfield/) из формы.
1. Создайте [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) на странице 1.
1. назначить [HideAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/hideaction/), ориентированный на собранные аннотации, с установленным флагом hide, равным true.
1. Добавьте кнопку с [Form::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/add/).
1. Сохраните результат с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/collections/list.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/CheckboxField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/HideAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Forms;

void AddNamedActionHide(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto checkboxes = MakeObject<System::Collections::Generic::List<SharedPtr<Annotation>>>();
    for (const auto& field : document->get_Form()) {
        if (System::ExplicitCast<CheckboxField>(field)) {
            checkboxes->Add(System::ExplicitCast<WidgetAnnotation>(field));
        }
    }

    auto rect = MakeObject<Rectangle>(10, 410, 140, 440, true);
    auto hideButton = MakeObject<ButtonField>(document->get_Pages()->idx_get(1), rect);
    hideButton->set_PartialName(u"HideButton");
    hideButton->set_Value(u"Hide Checkboxes");
	auto checkboxArray = checkboxes->ToArray();
	auto hideAction = MakeObject<HideAction>(checkboxArray, true);
    hideButton->get_Actions()->set_OnReleaseMouseBtn(hideAction);

    document->get_Form()->Add(hideButton, 1);
    document->Save(outputFile);
}
```

## Добавление кнопки отправки формы

добавить кнопку Submit, нацеленную на http://localhost:3000/submit.. Действие комбинирует флаги ExportFormat и SubmitCoordinates. Создание этого PDF не отправляет никаких данных.

1. Откройте ввод PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [SubmitFormAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/submitformaction/).
1. Настройте URL [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) и назначьте его действию.
1. Установите флаги на [SubmitFormAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/submitformaction/).
1. Создайте [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/), назначьте действие его событию выпуска и зарегистрируйте его в [Form::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/add/).
1. Сохраните результат с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/SubmitFormAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Forms;

void AddSubmitAction(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto submitAction = MakeObject<SubmitFormAction>();
    auto submitUrl = MakeObject<FileSpecification>();
    submitUrl->set_FileSystem(u"URL");
    submitUrl->set_Name(u"http://localhost:8080/submit");
    submitAction->set_Url(submitUrl);
    submitAction->set_Flags(SubmitFormAction::ExportFormat | SubmitFormAction::SubmitCoordinates);

    auto rect = MakeObject<Rectangle>(10, 10, 100, 40, true);
    auto submitButton = MakeObject<ButtonField>(document->get_Pages()->idx_get(1), rect);
    submitButton->set_PartialName(u"SubmitButton");
    submitButton->set_Value(u"Submit");
    submitButton->get_Actions()->set_OnReleaseMouseBtn(submitAction);

    document->get_Form()->Add(submitButton, 1);
    document->Save(outputFile);
}
```
