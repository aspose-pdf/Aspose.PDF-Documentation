---
title: تثبيت مكتبة C\u002B\u002B
linktitle: التثبيت
type: docs
weight: 40
url: /ar/cpp/installation/
description: قم بتثبيت أو تحديث حزمة Aspose.PDF.Cpp NuGet وتحضير مشروع C++ لمعالجة PDF.
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: قم بتثبيت وإضافة مرجع SDK PDF الأصلي للـ C++
Abstract: أضف Aspose.PDF for C++ إلى مشروع Visual Studio من خلال NuGet أو استخدم توزيع SDK تم تنزيله. استعد الحزمة، وقم بتكوين المشروع، وتحقق من الإعداد باستخدام مثال PDF صغير.
---

# تثبيت Aspose.PDF for C++ على Windows

استخدم الأصلي [حزمة Aspose.PDF.Cpp](https://www.nuget.org/packages/Aspose.PDF.Cpp/) عند إضافة Aspose.PDF إلى مشروع C++.

## تثبيت باستخدام NuGet

1. افتح مشروع C++ الخاص بك في Visual Studio.
1. اختر الأدوات > NuGet Package Manager > Package Manager Console.
1. شغّل الأمر التالي:

```powershell
Install-Package Aspose.PDF.Cpp
```

1. استعادة الحزم وبناء المشروع.
1. شغّل مثالًا صغيرًا لإنشاء المستند للتحقق من التكوين.

لتحديد إصدار محدد، أضف الخيار -Version مع نسخة الحزمة المتاحة.

## تحديث تثبيت موجود

قم بتشغيل الأمر التالي في وحدة تحكم مدير الحزم:

```powershell
Update-Package Aspose.PDF.Cpp
```

أعد بناء وتحقق من تدفقات عمل PDF الخاصة بالتطبيق بعد التحديث.

## التثبيت من توزيع

قم بتنزيل SDK مناسب من [إصدارات Aspose](https://releases.aspose.com/pdf/cpp/). قم بتكوين مسارات التضمين، ومسارات المكتبة، ونشر وقت التشغيل باستخدام التعليمات المرفقة مع هذا التوزيع.

مراجعة [متطلبات النظام](/pdf/ar/cpp/system-requirements/) و [الترخيص](/pdf/ar/cpp/licensing/) قبل النشر.

# تثبيت Aspose.PDF for C++ على Linux

قم بتثبيت Aspose.PDF for C++ SDK جنبًا إلى جنب مع مشروعك، واربط المكتبات المشتركة باستخدام CMake، وقم بإنشاء ملف PDF للتحقق من الإعداد. المثال أدناه يستهدف Linux x86-64.

## 1. قم بتثبيت أدوات البناء وخط

يستخدم المثال Clang مع دعم C\u002B\u002B17 و CMake 3.18 أو لاحقًا. على Ubuntu أو Debian، قم بتثبيت أدوات البناء وخط الاحتياطي للعينات:

```sh
sudo apt update
sudo apt install build-essential clang cmake unzip fontconfig fonts-dejavu-core
uname -m
clang++ --version
cmake --version
```

لهذا المثال x86-64، `uname -m` يجب الإبلاغ `x86_64`. تحقق من متطلبات النظام وملاحظات الإصدار لإصدار SDK الذي تنوي استخدامه، خاصةً عند البناء على بنية أخرى. [متطلبات نظام Aspose.PDF for C++](https://docs.aspose.com/pdf/ar/cpp/system-requirements/)

ثبت حزمة خطوط Microsoft الأساسية على الجهاز الذي يشغِّل العينة. على Ubuntu و Debian، تُسمّى الحزمة `ttf-mscorefonts-installer`. يوفر Times New Roman، والذي يجربه هذا المثال أولاً، وArial، والذي يستخدمه مثال الإصدار من البائع.

```sh
sudo apt install ttf-mscorefonts-installer
sudo fc-cache -f -v
```

هذه العينة تعود إلى DejaVu Serif عندما يكون Times New Roman غير متاح.

## 2. أضف SDK لينكس إلى مشروعك

قم بتحميل ملف ZIP الخاص بـ Aspose.PDF for C++ لنظام Linux للإصدار الذي اخترته. [تنزيلات Aspose.PDF for C++](https://releases.aspose.com/pdf/cpp/)

إنشاء دليل مشروع واستخراج ملف ZIP `include/` و `lib/` مجلدات فيه. حافظ على هيكل الدليل داخل كلا المجلدين دون تغيير.

## 3. إنشاء مشروع CMake والعينة

احفظ هذا الملف باسم `CMakeLists.txt` بجانب `include/` و `lib/`. إذا كان إصدار SDK الخاص بك يستخدم أسماء ملفات مكتبة مشتركة مختلفة، قم بتحديث المسارين في `target_link_libraries` لمطابقة الملفات في `lib/`.

```cmake
cmake_minimum_required(VERSION 3.18)

project(aspose-pdf-example LANGUAGES CXX)

add_executable(aspose-pdf-example src/main.cpp)
set_target_properties(aspose-pdf-example PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY_RELEASE "${PROJECT_SOURCE_DIR}/dist"
)
target_compile_features(aspose-pdf-example PRIVATE cxx_std_17)
target_include_directories(aspose-pdf-example SYSTEM PRIVATE
    "${PROJECT_SOURCE_DIR}/include"
    "${PROJECT_SOURCE_DIR}/include/asposecpplib"
)
target_link_libraries(aspose-pdf-example PRIVATE
    "${PROJECT_SOURCE_DIR}/lib/libAspose.PDF.Cpp_x86_64_libstdcpp_libc2.27.so"
    "${PROJECT_SOURCE_DIR}/lib/libcodeporting.translator.cs2cpp.framework_x86_64_libstdcpp_libc2.23.so"
)
```

إنشاء `src/` الدليل واحفظ هذا الملف باسم `src/main.cpp`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Exceptions/FontNotFoundException.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SimpleExample(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto text = MakeObject<TextFragment>(u"Hello, world!");
    text->set_Position(MakeObject<Position>(100, 600));
    text->get_TextState()->set_FontSize(12);
    try
    {
        text->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    }
    catch (const FontNotFoundException&)
    {
        text->get_TextState()->set_Font(FontRepository::FindFont(u"DejaVu Serif"));
    }
    text->get_TextState()->set_BackgroundColor(Color::get_Blue());
    text->get_TextState()->set_ForegroundColor(Color::get_Yellow());
    MakeObject<TextBuilder>(page)->AppendText(text);
    document->Save(outputFile);
}

int main()
{
    SimpleExample(u"hello-world.pdf");
}
```

## 4. بناء والتحقق من عملية التثبيت

من دليل المشروع، نفّذ:

```sh
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/release --config Release
./dist/aspose-pdf-example
test -s hello-world.pdf
```

CMake يضع ملف التنفيذ للإصدار Release في `dist/`. البرنامج يكتب `hello-world.pdf` إلى الدليل العامل الحالي، وهو دليل المشروع في هذا المثال. افتح ملف PDF وتأكد من أنه يحتوي على صفحة واحدة تحتوي على “Hello, world!” بنص أصفر على خلفية زرقاء. من المتوقع ظهور علامة مائية للتقييم عندما يتم تشغيل التطبيق بدون ترخيص. [تنزيلات Aspose.PDF for C++](https://releases.aspose.com/pdf/cpp/)

## استكشاف الأخطاء وإصلاحها

- **ملف رأس أو مكتبة مفقودة أثناء البناء.** تحقق من هيكل المجلد المستخرج وقارن أسماء الملفات مع `target_include_directories` و `target_link_libraries` في ملف CMake الخاص بالمشروع.
- **مكتبة مشتركة مفقودة أثناء التشغيل.** تشغيل `ldd ./dist/aspose-pdf-example` وتحقق من الإدخالات غير المحلولة. لبناء المحلي، احتفظ بالمكتبات المستخرجة في `lib/`. إذا قمت بنشر الملف التنفيذي في مكان آخر، فقم بنشر المكتبات المشتركة المطلوبة وتكوين أداة التحميل للعثور عليها في النظام المستهدف.
- **العينة تُظهر خطًا مفقودًا.** تشغيل `fc-list : family | sort -u` وتحقق من أن Times New Roman أو DejaVu Serif متاحان للحساب الذي يشغِّل العينة.

# تثبيت Aspose.PDF for C++ على macOS

استخدم مجموعة تطوير macOS مع Apple Clang و CMake لبناء تطبيق سطر أوامر ينتج ملف PDF بصفحة واحدة.

## 1. قم بتثبيت أدوات البناء وتحقق من بنية النظام

ثبّت أدوات سطر أوامر Xcode و CMake 3.18 أو أحدث. [أدوات سطر الأوامر Apple](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools/) · [تحميلات CMake](https://cmake.org/download/)

```sh
xcode-select --install
clang++ --version
cmake --version
uname -m
```

استخدام `arm64` لبناء أصلي على Apple Silicon أو `x86_64` لبناء Intel. على Apple Silicon، قم بتشغيل الأوامر في جلسة Terminal أصلية للإنشاء لـ `arm64`. تحقق من المتطلبات لإصدار SDK الخاص بك. [متطلبات نظام Aspose.PDF for C++](https://docs.aspose.com/pdf/ar/cpp/system-requirements/) · [دعم Apple Silicon من Aspose](https://releases.aspose.com/pdf/cpp/release-notes/2023/aspose-pdf-for-cpp-23-8-release-notes/)

العينة تستخدم خط Times New Roman وتعود إلى Arial إذا لم يتوفر. استخدم Font Book لجعل أحد هذه الخطوط متاحًا على الحساب الذي يشغل العينة.

## 2. تنزيل واستخراج مجموعة تطوير macOS

قم بتنزيل أرشيف ZIP الموسوم بـ **macOS** للإصدار الذي اخترته. [تنزيلات Aspose.PDF for C++](https://releases.aspose.com/pdf/cpp/)

أنشئ دليل المشروع. استخرج الأرشيف وضعه `include/` و `lib/` الدلائل في دليل المشروع، مع الحفاظ على محتوياتها. من دليل المشروع، قم بإدراج المكتبات المشتركة والهياكل المعمارية المدعومة لها:

```sh
find lib -name '*.dylib' -exec file {} \;
```

حدد مكتبات Aspose.PDF و CodePorting المشتركة للمعمارية المستهدفة. يمكن أيضًا استخدام المكتبات العامة إذا كانت تشمل تلك المعمارية. احتفظ بملفات الرأس وكلا المكتبتين من نفس إصدار SDK.

## 3. إنشاء مشروع العينة

احفظ هذا الملف باسم `CMakeLists.txt` بجوار `include/` و `lib/`.

```cmake
cmake_minimum_required(VERSION 3.18)
project(aspose-pdf-example LANGUAGES CXX)

set(ASPOSE_PDF_LIBRARY "" CACHE FILEPATH "Aspose.PDF dylib")
set(CODEPORTING_LIBRARY "" CACHE FILEPATH "CodePorting dylib")

foreach(library IN ITEMS ASPOSE_PDF_LIBRARY CODEPORTING_LIBRARY)
    if(NOT EXISTS "${${library}}")
        message(FATAL_ERROR "Set ${library} to an existing dylib")
    endif()
endforeach()

get_filename_component(aspose_lib_dir "${ASPOSE_PDF_LIBRARY}" DIRECTORY)
get_filename_component(codeporting_lib_dir "${CODEPORTING_LIBRARY}" DIRECTORY)

add_executable(aspose-pdf-example src/main.cpp)
target_compile_features(aspose-pdf-example PRIVATE cxx_std_17)
target_include_directories(aspose-pdf-example SYSTEM PRIVATE
    "${PROJECT_SOURCE_DIR}/include"
    "${PROJECT_SOURCE_DIR}/include/asposecpplib"
)
target_link_libraries(aspose-pdf-example PRIVATE
    "${ASPOSE_PDF_LIBRARY}"
    "${CODEPORTING_LIBRARY}"
)
set_target_properties(aspose-pdf-example PROPERTIES
    BUILD_RPATH "${aspose_lib_dir};${codeporting_lib_dir}"
    RUNTIME_OUTPUT_DIRECTORY_RELEASE "${PROJECT_SOURCE_DIR}/dist"
)
```

إنشاء `src/` الدليل واحفظ هذا الملف باسم `src/main.cpp`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Exceptions/FontNotFoundException.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SimpleExample(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto text = MakeObject<TextFragment>(u"Hello, world!");
    text->set_Position(MakeObject<Position>(100, 600));
    text->get_TextState()->set_FontSize(12);
    try
    {
        text->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    }
    catch (const FontNotFoundException&)
    {
        text->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    }
    text->get_TextState()->set_BackgroundColor(Color::get_Blue());
    text->get_TextState()->set_ForegroundColor(Color::get_Yellow());
    MakeObject<TextBuilder>(page)->AppendText(text);
    document->Save(outputFile);
}

int main()
{
    SimpleExample(u"hello-world.pdf");
}
```

## 4. بناء والتحقق من عملية التثبيت

من دليل المشروع، استبدل مساري العنصر النائب بالملفات الفعلية التي حددتها تحت `lib/`. مجموعة `CMAKE_OSX_ARCHITECTURES` إلى `x86_64` لبناء إنتل.

```sh
cmake -S . -B build/release \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CXX_COMPILER=clang++ \
  -DCMAKE_OSX_ARCHITECTURES=arm64 \
  -DASPOSE_PDF_LIBRARY="$PWD/lib/<Aspose.PDF library filename>.dylib" \
  -DCODEPORTING_LIBRARY="$PWD/lib/<CodePorting library filename>.dylib"
cmake --build build/release --config Release
./dist/aspose-pdf-example
test -s hello-world.pdf
open -a Preview hello-world.pdf
```

الملف التنفيذي يذهب إلى `dist/` ويكتب `hello-world.pdf` إلى الدليل الحالي. تأكد من أن ملف PDF يحتوي على صفحة واحدة بها “Hello, world!” بنص أصفر على خلفية زرقاء. يعمل SDK في وضع التقييم حتى تقوم بتطبيق ترخيص. [تنزيلات Aspose.PDF for C++](https://releases.aspose.com/pdf/cpp/)

## استكشاف الأخطاء وإصلاحها

- **المُربط يُبلغ عن بنية غير متوافقة.** استخدم `lipo -archs` على كل مكتبة dylib وتحقّق من أن كلاهما يحتويان على البنية التي تم تمريرها إلى CMake. استخدم دليل بناء جديد عند تبديل البنى.
- **macOS يُظهر “المكتبة غير محملة.”** تشغيل `otool -L ./dist/aspose-pdf-example` لفحص مسارات الاعتماديات المسجلة. احتفظ بمكتبات SDK في مواقعها المُكوّنة وافحص مسارات الاعتماديات الخاصة بها باستخدام `otool -L` إذا كانت المكتبة المفقودة تبعية غير مباشرة.
- **العينة تُظهر خطًا مفقودًا.** افتح Font Book وتأكد من أن Times New Roman أو Arial مثبتان ومفعّلان.
