---
title: تثبيت مكتبة C++
linktitle: التثبيت
type: docs
weight: 40
url: /ar/cpp/installation/
description: قم بتثبيت أو تحديث حزمة Aspose.PDF.Cpp NuGet وتحضير مشروع C++ لمعالجة PDF.
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: قم بتثبيت وإضافة مرجع SDK PDF الأصلي للـ C++
Abstract: أضف Aspose.PDF for C++ إلى مشروع Visual Studio من خلال NuGet أو استخدم توزيع SDK تم تنزيله. استعد الحزمة، وقم بتكوين المشروع، وتحقق من الإعداد باستخدام مثال PDF صغير.
---

## تثبيت Aspose.PDF for C++ على Windows

استخدم [حزمة Aspose.PDF.Cpp الأصلية](https://www.nuget.org/packages/Aspose.PDF.Cpp/) عند إضافة Aspose.PDF إلى مشروع C++.

### تثبيت باستخدام NuGet

1. افتح مشروع C++ الخاص بك في Visual Studio.
1. حدد **Tools > NuGet Package Manager > Package Manager Console**.
1. شغّل الأمر التالي:

   ```powershell
   Install-Package Aspose.PDF.Cpp
   ```

1. استعد الحزم وابنِ المشروع.
1. شغّل مثالًا صغيرًا لإنشاء المستند للتحقق من التكوين.

لتحديد إصدار محدد، أضف خيار `-Version` مع نسخة الحزمة المتاحة.

### تحديث تثبيت موجود

قم بتشغيل الأمر التالي في وحدة تحكم مدير الحزم:

```powershell
Update-Package Aspose.PDF.Cpp
```

أعد بناء وتحقق من تدفقات عمل PDF الخاصة بالتطبيق بعد التحديث.

### التثبيت من توزيع

قم بتنزيل SDK مناسب من [إصدارات Aspose](https://releases.aspose.com/pdf/cpp/). قم بتكوين مسارات التضمين، ومسارات المكتبة، ونشر وقت التشغيل باستخدام التعليمات المرفقة مع هذا التوزيع.

مراجعة [متطلبات النظام](/pdf/ar/cpp/system-requirements/) و [الترخيص](/pdf/ar/cpp/licensing/) قبل النشر.

## تثبيت Aspose.PDF for C++ على Linux

يتضمن أرشيف ZIP الخاص بـ Linux SDK رؤوسًا، مكتبات مشتركة، مشروعًا تجريبيًا، ووثائق الترخيص. على سبيل المثال، يحتوي `Aspose.PDF.Cpp.26.11.Linux.zip` على التخطيط التالي (يتم اختصار ملفات الرؤوس وملفات البناء المولدة):

```text
Aspose.PDF.Cpp.26.11.Linux.zip
├── ReadMe.txt
├── include/
│   ├── Aspose.PDF.Cpp/
│   │   └── ...
│   └── asposecpplib/
│       └── ...
├── lib/
│   ├── libAspose.PDF.Cpp_x86_64_libstdcpp_libc2.27.so
│   └── libcodeporting.translator.cs2cpp.framework_x86_64_libstdcpp_libc2.23.so
├── example/
│   ├── CMakeLists.txt
│   ├── build_clang.sh
│   ├── source/
│   │   └── main.cpp
│   └── build/
│       ├── Aspose.Pdf.Cpp.Example
│       ├── helloworld.pdf
│       ├── helloworld.docx
│       ├── CMakeCache.txt
│       ├── CMakeFiles/
│       │   └── ...
│       ├── cmake_install.cmake
│       └── Makefile
└── license/
    ├── 3rdParty.pdf
    └── eula.txt
```

- يصف **`ReadMe.txt`** دعم Clang في الإصدار، الحد الأدنى لـ CMake 3.18، وإعداد الخطوط للعينّة المدمجة.
- تحتوي **`include/Aspose.PDF.Cpp/`** على رؤوس واجهة برمجة التطبيقات PDF. تحتوي **`include/asposecpplib/`** على رؤوس إطار عمل C++ الداعمة. أضف كلًا من `include/` و`include/asposecpplib/` إلى مسارات include الخاصة بمشروعك، كما هو موضح في مثال CMake أدناه.
- تحتوي **`lib/`** على مكتبات المشاركة Aspose.PDF وCodePorting لنظام Linux x86-64. اربط كلا المكتبتين واجعلهما متاحتين لحمّل وقت التشغيل. احتفظ بالرؤوس والمكتبات من نفس الإصدار معًا.
- **`example/`** يحتوي على مشروع CMake وكود مصدر ينتج `helloworld.pdf` و `helloworld.docx`. الأرشيف يتضمن أيضاً ملف تنفيذ، مستندات مُولدة، وملفات بناء CMake في `example/build/`. أعد بناء العينة لبيئتك بدلاً من إعادة استخدام تكوين CMake المخزن مؤقتاً. البرنامج النصي المدمج `build_clang.sh` يحذف ويعيد إنشاء `build/` نسبياً إلى الدليل الحالي، لذا قم بتشغيله من `example/` فقط بعد حفظ أي ملفات تحتاجها هناك.
- **`license/`** يحتوي على اتفاقية ترخيص المستخدم النهائي وإشعارات الطرف الثالث. هذه المستندات لا تُفعِّل رخصة مُشتراة؛ راجع [الترخيص](/pdf/ar/cpp/licensing/) للحصول على تعليمات التفعيل.

التعليمات أدناه تستهدف Linux x86-64 وتستخدم عيّنة منفصلة تُنشئ `hello-world.pdf`. استخرج أدلة `include/` و `lib/` الخاصة بالأرشيف إلى جانب مشروعك، مع الحفاظ على هيكله الداخلي، ثم اتبع إعداد Ubuntu وخطوات CMake المشتركة أدناه.

### التثبيت على Ubuntu 18.04

على Ubuntu 18.04 (Bionic Beaver)، قم بإعداد بيئة x86-64 قبل المتابعة مع عينة Linux. اختر إصدار SDK تكون متطلباتُه تدعم هذا التوزيع؛ هذه الأوامر لا تُثبت التوافق مع كل إصدارات SDK.

ثبت Clang 6 وخط الاحتياطي للعينة:

```sh
sudo apt update
sudo apt install build-essential clang-6.0 unzip fontconfig fonts-dejavu-core
uname -m
clang++-6.0 --version
```

يوفر Ubuntu 18.04 [Clang 6 بشكل افتراضي](https://ubuntu.com/developers/docs/reference/availability/llvm/). إذا كان إصدار SDK الخاص بك يتطلب مُترجمًا أحدث، فقم بتثبيت ذلك المُترجم المدعوم واستخدم اسمه التنفيذي أدناه.

حزمة CMake 3.10 الخاصة بالتوزيعة أقدم من الحد الأدنى 3.18 المستخدم في هذا الدليل. ثبت CMake 3.18 أو أحدث من [التحميلات الرسمية لـ CMake](https://cmake.org/download/)، مع اختيار نسخة وطريقة تثبيت متوافقة مع Ubuntu 18.04. تأكد من أن التثبيت على `PATH` الخاص بك، ثم تحقق من الإصدار:

```sh
cmake --version
```

تابع بالخطوتين 2 و3 أدناه لاستخراج SDK Linux وإنشاء `CMakeLists.txt` و`src/main.cpp`. خط DejaVu Serif كافٍ كخط احتياطي للعينة؛ تثبيت خطوط Microsoft الأساسية اختياري.

في الخطوة 4، استخدم دليل بناء منفصل وحدد المُترجم المثبت صراحةً:

```sh
cmake -S . -B build/ubuntu1804 -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++-6.0
cmake --build build/ubuntu1804 --config Release
ldd ./dist/aspose-pdf-example
./dist/aspose-pdf-example
test -s hello-world.pdf
```

تحقق من أن `ldd` لا يُبلغ عن أي مكتبات كـ `not found`، ثم افتح `hello-world.pdf` وتحقق من المخرجات الموصوفة في الخطوة 4. إذا تطلبت مكتبة إصدارًا أحدث من GLIBC أو GLIBCXX، استخدم مجموعة تطوير SDK متوافقة مع Ubuntu 18.04 أو انتقل إلى نظام تشغيل يدعمه ذلك الـ SDK.

### التثبيت على Ubuntu 26.04

على Ubuntu 26.04 LTS، قم بتثبيت أدوات البناء وخط النسخة الاحتياطية للعينة:

```sh
sudo apt update
sudo apt install build-essential clang cmake unzip fontconfig fonts-dejavu-core
uname -m
clang++ --version
cmake --version
```

في هذا المثال، يجب أن يُبلغ `uname -m` عن `x86_64`. يتطلب المشروع دعم C++17 و CMake 3.18 أو أحدث. يوفر Ubuntu 26.04 [Clang 21 بشكل افتراضي](https://ubuntu.com/developers/docs/reference/availability/llvm/). تحقق من [المتطلبات وملاحظات الإصدار لإصدار SDK الخاص بك](https://releases.aspose.com/pdf/cpp/) قبل اختيار المترجم؛ توفر هذه الأدوات لا يثبت بحد ذاته دعم SDK لـ Ubuntu 26.04.

تحاول العينة استخدام Times New Roman وتعود إلى DejaVu Serif، الذي تم تثبيته أعلاه. اختياريًا، قم بتثبيت خطوط Microsoft الأساسية:

```sh
sudo apt install ttf-mscorefonts-installer
sudo fc-cache -f -v
```

أكمل الخطوتين 2 و 3 في الإعداد المشترك أدناه، ثم قم ببناء وتشغيل العينة باستخدام دليل بناء منفصل:

```sh
cmake -S . -B build/ubuntu2604 -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/ubuntu2604 --config Release
ldd ./dist/aspose-pdf-example
./dist/aspose-pdf-example
test -s hello-world.pdf
```

تحقق من أن `ldd` لا يُبلغ عن أي مكتبات كـ `not found`. افتح `hello-world.pdf` وتحقق من المخرجات الموصوفة في الخطوة 4 أدناه.

### إعداد مشروع Linux المشترك

بعد تثبيت الأدوات لإصدار Ubuntu الخاص بك (الخطوة 1)، استخدم تخطيط SDK التالي والعينة لأي توزيع. احتفظ برؤوس الملفات والمكتبات المشتركة من نفس إصدار SDK.

#### 2. إضافة حزمة SDK لنظام Linux إلى مشروعك

في [صفحة إصدارات Aspose.PDF for C++](https://releases.aspose.com/pdf/cpp/)، اختر الإصدار الخاص بك وحمّل أرشيف ZIP لنظام Linux.

إنشاء دليل مشروع واستخراج ملف ZIP `include/` و `lib/` مجلدات فيه. حافظ على هيكل الدليل داخل كلا المجلدين دون تغيير.

#### 3. إنشاء مشروع CMake والعينة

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

#### 4. بناء والتحقق من عملية التثبيت

من دليل المشروع، نفّذ:

```sh
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/release --config Release
./dist/aspose-pdf-example
test -s hello-world.pdf
```

يقوم CMake بحفظ الملف التنفيذي للإصدار في `dist/`. عند تشغيله من دليل المشروع، ينشئ `hello-world.pdf` في ذلك الدليل. افتح الـ PDF وتأكد من أنه يحتوي على صفحة واحدة بنص “Hello, world!” أصفر على خلفية زرقاء. تظهر علامة مائية للتقييم ما لم تقم بتطبيق ترخيص؛ راجع [الترخيص](/pdf/ar/cpp/licensing/) للحصول على التفاصيل.

#### استكشاف الأخطاء وإصلاحها

- **ملف رأس أو مكتبة مفقودة أثناء البناء.** تحقق من هيكل المجلد المستخرج وقارن أسماء الملفات مع `target_include_directories` و `target_link_libraries` في ملف CMake الخاص بالمشروع.
- **مكتبة مشتركة مفقودة أثناء التشغيل.** تشغيل `ldd ./dist/aspose-pdf-example` وتحقق من الإدخالات غير المحلولة. لبناء المحلي، احتفظ بالمكتبات المستخرجة في `lib/`. إذا قمت بنشر الملف التنفيذي في مكان آخر، فقم بنشر المكتبات المشتركة المطلوبة وتكوين أداة التحميل للعثور عليها في النظام المستهدف.
- **العينة تُظهر خطًا مفقودًا.** تشغيل `fc-list : family | sort -u` وتحقق من أن Times New Roman أو DejaVu Serif متاحان للحساب الذي يشغِّل العينة.

## تثبيت Aspose.PDF for C++ على macOS

استخدم مجموعة تطوير macOS مع Apple Clang و CMake لبناء تطبيق سطر أوامر ينتج ملف PDF بصفحة واحدة.

### 1. تثبيت أدوات البناء والتحقق من معمارية النظام

اتبع تعليمات Apple لـ [تثبيت أدوات سطر الأوامر في Xcode](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools/)، ثم قم بتثبيت CMake 3.18 أو أحدث باستخدام مثبت من [صفحة تنزيل CMake](https://cmake.org/download/) الذي يدعم إصدار macOS الخاص بك.

```sh
xcode-select --install
clang++ --version
cmake --version
uname -m
```

استخدم `arm64` لبناء أصلي على Apple Silicon أو `x86_64` لبناء على Intel. على Apple Silicon، شغّل الأوامر في جلسة Terminal أصلية للبناء لـ `arm64`. راجع [متطلبات النظام](/pdf/ar/cpp/system-requirements/) لإصدار SDK الخاص بك. توضح [ملاحظات إصدار 23.8](https://releases.aspose.com/pdf/cpp/release-notes/2023/aspose-pdf-for-cpp-23-8-release-notes/) تقديم دعم Apple Silicon.

العينة تستخدم خط Times New Roman وتعود إلى Arial إذا لم يتوفر. استخدم Font Book لجعل أحد هذه الخطوط متاحًا على الحساب الذي يشغل العينة.

### 2. تنزيل حزمة SDK لنظام macOS واستخراجها

في [صفحة إصدارات Aspose.PDF for C++](https://releases.aspose.com/pdf/cpp/)، اختر نسختك وحمّل أرشيف ZIP المسمّى **macOS**.

أنشئ دليل المشروع. استخرج الأرشيف وضعه `include/` و `lib/` الدلائل في دليل المشروع، مع الحفاظ على محتوياتها. من دليل المشروع، قم بإدراج المكتبات المشتركة والهياكل المعمارية المدعومة لها:

```sh
find lib -name '*.dylib' -exec file {} \;
```

حدد مكتبات Aspose.PDF و CodePorting المشتركة للمعمارية المستهدفة. يمكن أيضًا استخدام المكتبات العامة إذا كانت تشمل تلك المعمارية. احتفظ بملفات الرأس وكلا المكتبتين من نفس إصدار SDK.

### 3. إنشاء مشروع العينة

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

### 4. بناء والتحقق من عملية التثبيت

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

CMake يحفظ الملف التنفيذي في `dist/`. عندما تشغّله من دليل المشروع، ينشئ `hello-world.pdf` في ذلك الدليل. افتح PDF وتأكد من أنه يحتوي على صفحة واحدة بها "Hello, world!" بنص أصفر على خلفية زرقاء. اتبع [تعليمات الترخيص](/pdf/ar/cpp/licensing/) لتطبيق ترخيص وإزالة قيود التقييم.

### استكشاف الأخطاء وإصلاحها

- **المُربط يُبلغ عن بنية غير متوافقة.** استخدم `lipo -archs` على كل مكتبة dylib وتحقّق من أن كلاهما يحتويان على البنية التي تم تمريرها إلى CMake. استخدم دليل بناء جديد عند تبديل البنى.
- **macOS يُظهر “المكتبة غير محملة.”** تشغيل `otool -L ./dist/aspose-pdf-example` لفحص مسارات الاعتماديات المسجلة. احتفظ بمكتبات SDK في مواقعها المُكوّنة وافحص مسارات الاعتماديات الخاصة بها باستخدام `otool -L` إذا كانت المكتبة المفقودة تبعية غير مباشرة.
- **العينة تُظهر خطًا مفقودًا.** افتح Font Book وتأكد من أن Times New Roman أو Arial مثبتان ومفعّلان.
