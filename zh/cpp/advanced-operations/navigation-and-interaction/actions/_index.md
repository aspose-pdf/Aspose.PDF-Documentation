---
title: 在 C++ 中使用 PDF 操作
linktitle: 操作
type: docs
weight: 20
url: /zh/cpp/actions/
description: 使用 Aspose.PDF for C++ 添加文档和页面操作、导航按钮、打印和隐藏按钮以及表单提交操作。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中配置 PDF 操作和交互按钮
Abstract: 使用 Aspose.PDF for C++ 创建 PDF 文档和页面操作。示例还添加了导航控件和用于打印、隐藏复选框以及提交表单数据的按钮。
---

PDF 操作会存储在输出文件中，并在支持的查看器中触发时运行。JavaScript 和提交示例引用了位于 http://localhost:3000. 的本地服务。添加或删除页面操作至少需要三个输入页面。

配置 Aspose.PDF for C++ SDK 并在运行保存文件的示例之前创建输出目录。代码片段保留源包含、函数参数、坐标和操作设置，省略项目运行器标题。

## 添加文档 JavaScript 操作

为打开、保存和打印 PDF 设置 JavaScript 动作。尽管函数名如此，此示例创建的是 JavascriptAction 对象，而非 LaunchAction 对象。URL 指向本地服务 http://localhost:3000.

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 为每个 launchURL 脚本创建一个 [JavascriptAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/javascriptaction/)。
1. 设置文档 [OpenAction](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/set_openaction/)。
1. 通过 [DocumentActionCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/documentactioncollection/) 设置 BeforeSaving 和 BeforePrinting。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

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

## 添加页面打开和关闭操作

要求至少有三页，并在第 3 页上配置操作。打开该页使用带有 XYZ 目标的 GoToAction；关闭时通过 JavaScript 调用本地 URL。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 检查 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 计数，如果少于三则返回。
1. 选择第 3 页并创建一个 [GoToAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotoaction/)，在缩放为 1 时使用一个 [XYZExplicitDestination](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/xyzexplicitdestination/)。
1. 通过 [PageActionCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageactioncollection/) 分配 OnOpen 和 OnClose。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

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

## 删除页面操作

删除附加在第 3 页的操作。如果 PDF 的页数少于三页，打印一条消息并返回，不进行保存。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 检查 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 的计数。
1. 选择第 3 页并调用 [PageActionCollection::RemoveActions()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageactioncollection/removeactions/)。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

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

## 添加页面导航按钮

在每页添加“首页”、“上一页”、“下一页”和“末页”按钮。在首页上，首页和上一页按钮为只读；在末页上，下一页和末页按钮为只读。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 遍历文档 [Pages](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_pages/)。
1. 在每页上创建四个 [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) 对象，并配置它们的标签和外观。
1. 通过 [Field](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/field/) 属性在文档边界设置只读。
1. 为相应的 [PredefinedAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/predefinedaction/) 值分配 [NamedAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/namedaction/) 对象。
1. 使用 [Form::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/add/).添加字段。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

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

## 添加打印按钮

在第 1 页创建一个带有 1 单位边框且具有 File_Print 命名动作的打印按钮。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 在第 1 页创建一个 [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/)。
1. 将带有 File_Print 的 [NamedAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/namedaction/) 分配给 release-mouse-button 事件。
1. 配置一个 [Border](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/border/) 并通过 [Form::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/add/) 添加字段。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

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

## 添加一个按钮来隐藏复选框

收集复选框字段并在第 1 页创建一个 “Hide Checkboxes” 按钮。该按钮使用 HideAction，尽管源函数名称中包含 NamedAction。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 从表单中收集 [CheckboxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/checkboxfield/) 对象。
1. 在第 1 页创建一个 [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/)。
1. 为已收集的注释分配一个 [HideAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/hideaction/)，并将 hide 标志设置为 true。
1. 添加按钮，使用 [Form::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/add/)。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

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

## 添加表单提交按钮

添加一个目标为 http://localhost:3000/submit. 的提交按钮。该操作结合了 ExportFormat 和 SubmitCoordinates 标志。创建此 PDF 不会提交任何数据。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 创建一个 [SubmitFormAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/submitformaction/)。
1. 配置一个 URL [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) 并将其分配给该操作。
1. 在 [SubmitFormAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/submitformaction/) 上设置标志。
1. 创建一个 [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/),，将该操作分配给其释放事件，并使用 [Form::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/add/) 注册它。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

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
