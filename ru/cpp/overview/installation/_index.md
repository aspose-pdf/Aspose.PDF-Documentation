---
title: "Установка библиотеки C++"
linktitle: "Установка"
type: docs
weight: 40
url: /ru/cpp/installation/
description: "Установите или обновите пакет Aspose.PDF.Cpp NuGet и подготовьте проект C++ для обработки PDF."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Установите и ссылайтесь на SDK Native C++ PDF"
Abstract: "Добавьте Aspose.PDF for C++ в проект Visual Studio через NuGet или используйте скачанное распределение SDK. Восстановите пакет, настройте проект и проверьте настройки с помощью небольшого примера PDF."
---

# Установка Aspose.PDF for C++ в Windows

Используйте [Aspose.PDF.Cpp пакет](https://www.nuget.org/packages/Aspose.PDF.Cpp/) при добавлении Aspose.PDF в проект C++.

## Установка с помощью NuGet

1. Откройте ваш проект C++ в Visual Studio.
1. Выберите Tools > NuGet Package Manager > Package Manager Console.
1. Выполните следующую команду:

```powershell
Install-Package Aspose.PDF.Cpp
```

1. Восстановите пакеты и соберите проект.
1. Запустите небольшой пример создания документа для проверки конфигурации.

Чтобы выбрать конкретную версию, добавьте параметр -Version с доступной версией пакета.

## Обновление существующей установки

Выполните следующую команду в консоли Package Manager:

```powershell
Update-Package Aspose.PDF.Cpp
```

Перестройте и проверьте рабочие процессы PDF приложения после обновления.

## Установка из дистрибутива

Скачайте подходящий SDK из [Выпуски Aspose](https://releases.aspose.com/pdf/cpp/). Настройте пути к включаемым файлам, путям к библиотекам и развертыванию во время выполнения, следуя инструкциям, прилагаемым к этому дистрибутиву.

Ознакомьтесь с документацией [Системные требования](/pdf/ru/cpp/system-requirements/) и [Лицензирование](/pdf/ru/cpp/licensing/) перед развертыванием.

# Установка Aspose.PDF for C++ в Linux

Установите SDK Aspose.PDF for C++ рядом с вашим проектом, свяжите его разделяемые библиотеки с помощью CMake и создайте PDF для проверки настроек. Приведенный ниже пример ориентирован на Linux x86-64.

## 1. Установите инструменты сборки и шрифты

В данном примере используется Clang с поддержкой C++17 и CMake версии 3.18 или выше. В Ubuntu или Debian установите инструменты сборки и шрифт-запасной вариант для примера:

```sh
sudo apt update
sudo apt install build-essential clang cmake unzip fontconfig fonts-dejavu-core
uname -m
clang++ --version
cmake --version
```

Для данного примера под архитектуру x86-64 `uname -m` должен сообщать `x86_64`. Проверьте системные требования и примечания к выпуску для версии SDK, которую вы планируете использовать, особенно если сборка выполняется на другой архитектуре. [Aspose.PDF — системные требования для C++](https://docs.aspose.com/pdf/ru/cpp/system-requirements/)

Установите пакет основных шрифтов Microsoft на машину, на которой запускается пример. В Ubuntu и Debian этот пакет называется `ttf-mscorefonts-installer`. Он содержит шрифты Times New Roman (который в данном примере используется в первую очередь) и Arial (который используется в примере, приведённом в выпуске поставщика).

```sh
sudo apt install ttf-mscorefonts-installer
sudo fc-cache -f -v
```

Если шрифт Times New Roman недоступен, пример использует запасной шрифт DejaVu Serif.

## 2. Добавьте SDK для Linux в ваш проект

Загрузите архив ZIP с Linux для Aspose.PDF for C++ для выбранного вами выпуска. [Aspose.PDF для загрузки C++](https://releases.aspose.com/pdf/cpp/)

Создайте каталог проекта и извлеките в него папки `include/` и `lib/` из архива ZIP. Сохраните внутреннюю структуру каталогов в обеих папках без изменений.

## 3. Создание проекта CMake и образца

Сохраните этот файл как `CMakeLists.txt` в той же папке, что и `include/` и `lib/`. Если в выпуске вашего SDK используются имена файлов динамических библиотек, отличные от приведенных, обновите два пути в `target_link_libraries`, чтобы они соответствовали файлам в `lib/`.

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

Создайте каталог `src/` и сохраните этот файл как `src/main.cpp`.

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

## 4. Сборка и проверка установки

Из каталога проекта выполните команду:

```sh
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/release --config Release
./dist/aspose-pdf-example
test -s hello-world.pdf
```

CMake помещает исполняемый файл в режиме Release в `dist/`. Программа записывает результат в файл `hello-world.pdf` в текущем рабочем каталоге — в данном примере это каталог проекта. Откройте файл PDF и убедитесь, что он содержит одну страницу с текстом «Hello, world!», отображаемым жёлтым цветом на синем фоне. При запуске приложения без лицензии ожидается появление водяного знака оценочной версии. [Aspose.PDF для загрузки C++](https://releases.aspose.com/pdf/cpp/)

## Устранение неполадок

- **Во время сборки отсутствует заголовочный файл или библиотека.** Проверьте структуру извлечённого каталога и сопоставьте имена файлов с`target_include_directories` и `target_link_libraries`, указанными в CMake-файле проекта.
- **Во время выполнения отсутствует разделяемая библиотека.** Выполните команду `ldd ./dist/aspose-pdf-example` и проверьте наличие неразрешённых зависимостей. Для локальной сборки храните извлечённые библиотеки в `lib/`. Если исполняемый файл развертывается в другом месте, разверните необходимые разделяемые библиотеки и настройте загрузчик на их обнаружение в целевой системе.
- **В отчете указано, что отсутствует шрифт.** Запустите `fc-list : family | sort -u` и убедитесь, что учетной записи, от имени которой запускается пример, доступны шрифты Times New Roman или DejaVu Serif.

# Установка Aspose.PDF for C++ на macOS

Используйте SDK для macOS с Apple Clang и CMake для сборки консольного приложения, генерирующего одностраницовый документ PDF.

## 1. Установите инструменты сборки и проверьте архитектуру

Установите инструменты командной строки Xcode и CMake версии 3.18 или более поздней. [Инструменты командной строки Apple](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools/) · [Загрузка CMake](https://cmake.org/download/)

```sh
xcode-select --install
clang++ --version
cmake --version
uname -m
```

Используйте `arm64` для сборки нативного приложения под Apple Silicon или `x86_64` для сборки под Intel. На платформе Apple Silicon выполняйте указанные команды в нативной сессии терминала для сборки под `arm64`. Проверьте требования к выпуску вашего SDK. [Aspose.PDF — системные требования для C++](https://docs.aspose.com/pdf/ru/cpp/system-requirements/) · [Поддержка Apple Silicon в Aspose](https://releases.aspose.com/pdf/cpp/release-notes/2023/aspose-pdf-for-cpp-23-8-release-notes/)

В образце используется шрифт Times New Roman, который резервируется как Arial. Используйте «Библиотеку шрифтов», чтобы хотя бы один из этих шрифтов был доступен учетной записи, от имени которой запускается образец.

## 2. Скачайте и извлеките SDK для macOS

Скачайте архив ZIP с меткой **macOS** для выбранной версии. [Aspose.PDF для загрузки C++](https://releases.aspose.com/pdf/cpp/)

Создайте каталог проекта. Извлеките архив и поместите его каталоги `include/` и `lib/` в каталог проекта, сохранив их содержимое. Из каталога проекта выведите список разделяемых библиотек и поддерживаемые ими архитектуры:

```sh
find lib -name '*.dylib' -exec file {} \;
```

Определите разделяемые библиотеки Aspose.PDF и CodePorting для целевой архитектуры. Можно также использовать универсальные библиотеки, если они включают эту архитектуру. Сохраняйте заголовочные файлы и обе библиотеки из одного релиза SDK.

## 3. Создайте пример проекта

Сохраните этот файл как `CMakeLists.txt` рядом с `include/` и `lib/`.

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

Создайте каталог `src/` и сохраните этот файл как `src/main.cpp`.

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

## 4. Сборка и проверка установки

Из каталога проекта замените два заполнителя путями к фактическим файлам, которые вы определили в разделе `lib/`. Установите `CMAKE_OSX_ARCHITECTURES` в `x86_64` для сборки под Intel.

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

Исполняемый файл помещается в `dist/` и записывает `hello-world.pdf` в текущий рабочий каталог. Убедитесь, что PDF содержит одну страницу с надписью «Hello, world!» жёлтым текстом на синем фоне. SDK работает в оценочном режиме до тех пор, пока вы не примените лицензию. [Aspose.PDF для загрузки C++](https://releases.aspose.com/pdf/cpp/)

## Устранение неполадок

- **Связывающий модуль сообщает о несовместимой архитектуре.** Используйте `lipo -archs` для каждой динамической библиотеки (.dylib) и убедитесь, что обе содержат архитектуру, переданную в CMake. Используйте новую директорию сборки при переключении архитектур.
- **macOS сообщает “Library not loaded.”** Запустите `otool -L ./dist/aspose-pdf-example` для просмотра записанных путей зависимостей. Оставьте библиотеки SDK в их настроенных местах и проверьте их пути зависимостей с помощью `otool -L`, если отсутствующая библиотека является косвенной зависимостью.
- **Пример сообщает о недостающем шрифте.** Откройте Font Book и убедитесь, что установлен и включен Times New Roman или Arial.
