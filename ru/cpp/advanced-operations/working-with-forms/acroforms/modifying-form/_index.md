---
title: "Изменение полей формы PDF в C++"
linktitle: "Изменение AcroForm"
type: docs
weight: 50
url: /ru/cpp/modifying-form/
description: "Считывание и установка ограничений текстовых полей, изменение внешнего вида полей, удаление именованного поля и очистка текста в выбранных Form XObjects с помощью Aspose.PDF for C++."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Обновление пределов полей PDF, шрифтов и содержимого формы в C++"
Abstract: "Узнайте, как изменить настройки текстового поля и удалить именованное поле AcroForm с помощью Aspose.PDF for C++. Отдельный пример демонстрирует очистку текста внутри совпадающих XObject-форм «Печатная машинка» на первой странице."
---

Считывание и установка ограничений текстовых полей, изменение внешнего вида полей, удаление именованного поля и очистка текста в выбранных Form XObjects с помощью Aspose.PDF for C++.

## Считать ограничение на количество символов для первого текстового поля

Форма должна содержать хотя бы одно поле. Проверяется только первое поле; outputFile не используется.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Выберите индекс 0 из массива Fields формы.
1. Приведение типа поля к [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/).
1. Выведите значение MaxLen при успешном приведении типа.

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/TextBoxField.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Text;

void GetFieldLimit(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto field = document->get_Form()->get_Fields()->idx_get(0);
    if (auto textBoxField = System::ExplicitCast<TextBoxField>(field))
    {
        std::cout << (String::Format(u"Limit: {0}", textBoxField->get_MaxLen())) << std::endl;
    }
}
```

## Установка ограничения на количество символов для именованного поля

Входные данные должны содержать целевое поле. Этот фрагмент сохраняет вызов метода Save() из базового класса, полученный от источника.

1. Создайте [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) и привяжите входные данные PDF.
1. Вызовите [SetFieldLimit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) для поля «Имя» с ограничением в 15 символов.
1. Сохраните данные, используя базовую реализацию SaveableFacade.

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>

using namespace System;

void SetFieldLimit(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::FormEditor>();
    form->BindPdf(inputFile);
    form->SetFieldLimit(String(u"First Name"), 15);
    form->Aspose::Pdf::Facades::SaveableFacade::Save(outputFile);
}
```

## Изменение шрифта первого текстового поля

Форма должна содержать хотя бы одно поле, и шрифт Calibri должен быть доступен.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Выберите индекс поля формы 0 и выполните приведение к типу [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/).
1. Создайте [DefaultAppearance](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/defaultappearance/), используя шрифт Calibri из [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/), размер 10 и черный цвет текста.
1. Назначьте внешний вид при успешном выполнении операции приведения типов.
1. Сохранение PDF с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DefaultAppearance.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/TextBoxField.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

void SetFormFieldFont(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto field = document->get_Form()->get_Fields()->idx_get(0);
    if (auto textBoxField = System::ExplicitCast<TextBoxField>(field))
    {
        textBoxField->set_DefaultAppearance(MakeObject<DefaultAppearance>(
            FontRepository::FindFont(String(u"Calibri")), 10, Color::get_Black()->ToRgb()));
    }

    document->Save(outputFile);
}
```

## Удаление именованного поля AcroForm

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Вызовите Delete() для [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/), соответствующего полю с именем First Name.
1. Сохранение PDF с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

void DeleteFormField(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Form()->Delete(String(u"First Name"));
    document->Save(outputFile);
}
```

## Очистите текст в соответствующих X-объектах Typewriter

Это изменяет выбранные X-объекты форм, но не значения всех полей AcroForm.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Перечислите ресурсы [XForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/) на странице 1.
1. Выберите ресурсы, у которых тип IT — Письменная машинка (Typewriter), а подтип — Форма (Form).
1. Посетите каждый выбранный ресурс с помощью [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/).
1. Присвойте каждому обнаруженному тексту фрагмента пустую строку.
1. Сохранение PDF с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>

#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/FormType.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Text;

void ClearTextInForm(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& form : document->get_Pages()->idx_get(1)->get_Resources()->get_Forms())
    {
        if (String(u"Typewriter") == form->get_IT() && String(u"Form") == form->get_Subtype())
        {
            auto absorber = MakeObject<TextFragmentAbsorber>();
            absorber->Visit(form);

            for (auto& fragment : absorber->get_TextFragments())
            {
                fragment->set_Text(String::Empty);
            }
        }
    }
    document->Save(outputFile);
}
```
