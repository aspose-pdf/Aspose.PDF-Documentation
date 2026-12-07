---
title: فحص الصور في PDF باستخدام C++
linktitle: احصل على الصور وابحث عنها
type: docs
weight: 50
url: /ar/cpp/search-and-get-images-from-pdf-document/
description: فحص أبعاد وضع الصورة، الإحداثيات، الدقة، أنواع الألوان، وتحويلات الرسم على الصفحة الأولى من PDF باستخدام Aspose.PDF for C++
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: قراءة هندسة صورة PDF، الدقة، وأنواع الألوان في C++
Abstract: تعلم كيفية فحص إحداثيات وضع الصورة، الأبعاد، الدقة، وأنواع الألوان باستخدام Aspose.PDF for C\u002B\u002B. كما تتعقب الأمثلة مصفوفات الرسم لحساب أحجام الصورة المعروضة والدقة الفعالة في الصفحة الأولى.
---

فحص أبعاد وضع الصورة، الإحداثيات، الدقة، أنواع الألوان، وتحويلات الرسم على الصفحة الأولى من PDF باستخدام Aspose.PDF for C++

## قراءة معلمات وضع الصورة

أبعاد الموضع والإحداثيات بالوحدات النقطية (PDF points) بدلاً من بكسلات صورة المصدر. معامل outputFile غير مستخدم؛ يتم كتابة النتائج إلى وحدة التحكم.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. انتقل إلى الصفحة 1 باستخدام [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. مرّ على كل [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/).
1. اقرأ الموضع [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) العرض، الارتفاع، وإحداثيات الزاوية السفلية اليسرى.
1. اقرأ الدقة الأفقية والعمودية وطباعة النتائج.

```cpp
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DOM/Matrix.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractParams(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto rect = placement->get_Rectangle();
        std::cout << "image width: " << rect->get_Width() << "\nimage height: " << rect->get_Height()
                  << "\nimage LLX: " << rect->get_LLX() << "\nimage LLY: " << rect->get_LLY()
                  << "\nimage horizontal resolution: " << placement->get_Resolution()->get_X()
                  << "\nimage vertical resolution: " << placement->get_Resolution()->get_Y() << std::endl;
    }
}
```

## احسب أنواع ألوان وضع الصورة

يقوم هذا بحساب المواقع المكتشفة، وبالتالي يمكن أن يُحصى مورد صورة واحد أكثر من مرة. يتم تضمين نتائج BlackAndWhite و Undefined في الإجمالي ولكن ليس في عدّ أي فئة. معلمة outputFile غير مستخدمة.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. انتقل إلى الصفحة 1 باستخدام [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. اقرأ [GetColorType()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) من كل موضع [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/).
1. عدد [ColorType](https://reference.aspose.com/pdf/cpp/aspose.pdf/colortype/) القيم Grayscale و Rgb.
1. اطبع العدد الإجمالي للمواضع وعدد الفئتين.

```cpp
#include <Aspose.PDF.Cpp/ColorType.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractTypes(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    int gray = 0, rgb = 0;
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto type = placement->get_Image()->GetColorType();
        if (type == ColorType::Grayscale)
            ++gray;
        if (type == ColorType::Rgb)
            ++rgb;
    }
    std::cout << "Total Images = " << absorber->get_ImagePlacements()->get_Count()
              << "\nGrayscale Images = " << gray << "\nRGB Images = " << rgb << std::endl;
}
```

## فحص مصفوفات الرسم والدقة الفعالة

يفحص هذا المثال استدعاءات الصور المباشرة في تدفق محتوى الصفحة الأولى. لا يقوم بالتنقل المتكرر عبر Form XObjects أو بالإبلاغ عن الصور المضمنة. معلمة outputFile غير مستخدمة.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. حدد الصفحة 1 واسترجعها [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/).
1. تهيئة مكدس بالهوية [Matrix](https://reference.aspose.com/pdf/cpp/aspose.pdf/matrix/).
1. تتبع [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) و [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) العوامل وتطبيق [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/) تحويلات.
1. لكل [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) المعامل الذي يحدد مورد صورة، احسب العرض والارتفاع المعروضين من المصفوفة.
1. تجاوز النتائج ذات الحجم الصفري وحسب الدقة كحجم البكسل مضروبًا في 72 ومقسمًا على الحجم المعروض.
1. اطبع اسم المورد، والحجم المعروض، والدقة الفعلية.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DOM/Matrix.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>


#include <system/io/file.h>
#include <vector>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void ExtractInformation(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto images = page->get_Resources()->get_Images();
    std::vector<SharedPtr<Matrix>> states{MakeObject<Matrix>(1, 0, 0, 1, 0, 0)};
    for (auto& op : page->get_Contents())
    {
        if (System::ExplicitCast<GSave>(op))
            states.push_back(MakeObject<Matrix>(states.back()));
        else if (System::ExplicitCast<GRestore>(op))
        {
            if (states.size() > 1)
                states.pop_back();
        }
        else if (auto concatenate = System::ExplicitCast<ConcatenateMatrix>(op))
        {
            states.back() = states.back()->Multiply(concatenate->get_Matrix());
        }
        else if (auto draw = System::ExplicitCast<Do>(op))
        {
            const auto name = draw->get_Name();
            if (images->get_Names()->Contains(name))
            {
                auto image = images->idx_get(name);
                auto& matrix = states.back();
                double width = std::hypot(matrix->get_A(), matrix->get_B());
                double height = std::hypot(matrix->get_C(), matrix->get_D());
                if (width == 0 || height == 0)
                    continue;
                std::cout << name << " image (" << width << ":" << height << "): res "
                          << image->get_Width() * 72 / width << " x " << image->get_Height() * 72 / height
                          << std::endl;
            }
        }
    }
}
```
