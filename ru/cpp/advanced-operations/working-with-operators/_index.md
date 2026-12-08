---
title: "Работа с операторами PDF в C++"
linktitle: "Работа с операторами"
type: docs
weight: 80
url: /ru/cpp/operators/
description: "Используйте операторы PDF, чтобы добавить изображения, удалить выбранные графические инструкции и нарисовать переиспользуемые XForms с помощью Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Управляйте потоками содержимого PDF и переиспользуйте XForms в C++"
Abstract: "Узнайте, как манипулировать потоками содержимого страниц с помощью Aspose.PDF for C++. В примерах изображение размещается с использованием операторов графического состояния и трансформации, удаляются выбранные операторы рисования пути, и изображение рисуется дважды через переиспользуемый XForm."
---

Операторы PDF — это инструкции в потоке содержимого, которые управляют тем, как рисуются текст, изображения и векторная графика. Aspose.PDF for C++ раскрывает эти инструкции через коллекцию Contents страницы и классы в пространстве имен Aspose::Pdf::Operators.

Используйте операторы, когда требуется прямой контроль над инструкциями рисования и трансформациями. Следующие примеры модифицируют первую страницу существующего PDF. Каждая функция принимает путь к входному PDF и путь к выходному PDF.

## Добавление изображения с операторами PDF

Этот пример загружает PDFOperators.jpg из того же каталога, что и входной PDF, и добавляет его в ресурсы первой страницы. Затем он добавляет операторы для отрисовки изображения.

GSave сохраняет текущее графическое состояние, ConcatenateMatrix масштабирует и позиционирует изображение, Do отрисовывает именованный ресурс изображения, а GRestore восстанавливает предыдущее состояние. Матрица задает размещение 100 на 100, смещённое к (100, 100) в текущей системе координат.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Откройте PDFOperators.jpg как файловый поток.
1. Получите первую страницу и добавьте изображение в её коллекцию [Resources.Images](https://reference.aspose.com/pdf/cpp/aspose.pdf/resources/get_images/).
1. Добавьте [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/), чтобы сохранить графическое состояние.
1. Добавьте [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/), чтобы задать масштаб и позицию изображения.
1. Добавьте [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) с возвращённым именем ресурса изображения.
1. Добавьте [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) для восстановления графического состояния.
1. Сохраните вывод PDF с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) и закройте поток изображения.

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

## Удаление выбранных графических операторов

В этом примере собираются операторы Stroke, ClosePathStroke и Fill из потока содержимого первой страницы и удаляются после перечисления. Сбор операторов сначала предотвращает изменение коллекции во время её итерации.

В примере удаляются только эти типы операторов из потока содержимого страницы. Он не удаляет ресурсы изображений, рекурсивно не редактирует XForm'ы и не охватывает каждый оператор рисования пути. Проверьте результат по сравнению с исходным документом, потому что другие инструкции в потоке остаются.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите коллекцию [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/) первой страницы.
1. Создайте список, чтобы хранить объекты [Operator](https://reference.aspose.com/pdf/cpp/aspose.pdf/operator/) для удаления.
1. Проходите по потоку содержимого и собираете [Stroke](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/stroke/), [ClosePathStroke](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/closepathstroke/) и [Fill](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/fill/) операторы.
1. Вызовите [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/delete/) для удаления собранных операторов из [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/).
1. Сохраните обновлённый PDF с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Нарисуйте переиспользуемый XForm на странице

XForm — это форма XObject, содержимый поток которой может быть нарисован более одного раза. В этом примере создается XForm, содержащий sample-cover.jpg, и он рисуется дважды на первой странице.

Файл изображения должен находиться в том же каталоге, что и входной PDF. Матрица внутри формы масштабирует изображение до 200 на 200 единиц. Затем операторы страницы переводят форму в позиции (100, 500) и (100, 300), повторно используя тот же ресурс формы.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и потока изображения sample-cover.jpg.
1. Получите первую страницу и ее [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/) коллекцию.
1. Вставьте [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) перед существующим содержимым страницы и добавьте [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) после него, чтобы изолировать его графическое состояние.
1. Добавьте [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) для новых операций рисования.
1. Создайте [XForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/) с [XForm::CreateNewForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/createnewform/) и зарегистрируйте его в коллекции страниц [Resources.Forms](https://reference.aspose.com/pdf/cpp/aspose.pdf/resources/get_forms/).
1. Добавьте изображение в ресурсы формы с [XImageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/add/).
1. Добавьте [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/), [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/), [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) и [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) в поток содержимого формы.
1. Нарисуйте форму в каждом положении с отдельной последовательностью [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/), [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/), [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) и [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/).
1. Восстановите графическое состояние страницы.
1. Сохраните вывод PDF с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) и закройте поток изображения.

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
