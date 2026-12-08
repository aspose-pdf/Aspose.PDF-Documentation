---
title: "Установка библиотеки C++"
linktitle: "Установка"
type: docs
weight: 40
url: /ru/cpp/installation/
description: "Установите или обновите пакет Aspose.PDF.Cpp NuGet и подготовьте проект C++ для обработки PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Установите и используйте SDK Native C++ PDF"
Abstract: "Добавьте Aspose.PDF for C++ в проект Visual Studio через NuGet или используйте загруженное распределение SDK. Восстановите пакет, настройте проект и проверьте настройки с помощью небольшого примера PDF."
---

# Установка Aspose.PDF for C++ в Windows

Используйте собственный [Пакет Aspose.PDF.Cpp](https://www.nuget.org/packages/Aspose.PDF.Cpp/) при добавлении Aspose.PDF в проект C++.

## Установка с помощью NuGet

1. Откройте ваш проект C++ в Visual Studio.
1. Выберите Инструменты > NuGet Управление пакетами > Консоль управления пакетами.
1. Выполните следующую команду:

```powershell
Install-Package Aspose.PDF.Cpp
```

1. Восстановите пакеты и соберите проект.
1. Запустите небольшой пример создания документа для проверки конфигурации.

Чтобы выбрать конкретную версию, добавьте параметр -Version с доступной версией пакета.

## Обновите существующую установку

Выполните следующую команду в консоли Package Manager:

```powershell
Update-Package Aspose.PDF.Cpp
```

Перестройте и проверьте рабочие процессы приложения PDF после обновления.

## Установка из дистрибутива

Скачайте подходящий SDK с [Выпуски Aspose](https://releases.aspose.com/pdf/cpp/). Настройте пути включений, пути библиотек и развертывание времени выполнения с помощью инструкций, поставляемых с этим дистрибутивом.

Перед развертыванием ознакомьтесь с [Требования к системе](/pdf/ru/cpp/system-requirements/) и [Licensing](/pdf/ru/cpp/licensing/).

# Установка Aspose.PDF for C++ в Linux

Установите SDK Aspose.PDF for C++ вместе с вашим проектом, скомпилируйте его библиотеки с помощью CMake и сгенерируйте PDF для проверки настройки. Пример ниже предназначен для Linux x86-64.

## 1. Установите средства сборки и шрифт

Пример использует Clang с поддержкой C++17 и CMake 3.18 или новее. На Ubuntu или Debian установите средства сборки и шрифт-запасной для примера:

```sh
sudo apt update
sudo apt install build-essential clang cmake unzip fontconfig fonts-dejavu-core
uname -m
clang++ --version
cmake --version
```

Для этого примера на архитектуре x86-64 `uname -m` должен отображать `x86_64`. Проверьте требования к системе и примечания к выпуску для версии SDK, которую вы собираетесь использовать, особенно при сборке на другой архитектуре. [Aspose.PDF для требований к системе C++](https://docs.aspose.com/pdf/ru/cpp/system-requirements/)

Установите пакет Microsoft core fonts на машине, на которой запускается пример. На Ubuntu и Debian этот пакет называется `ttf-mscorefonts-installer`. Он предоставляет Times New Roman, который вначале пытается использовать этот пример, и Arial, который используется в примере, поставляемом разработчиком.

```sh
sudo apt install ttf-mscorefonts-installer
sudo fc-cache -f -v
```

В случае отсутствия Times New Roman этот пример использует DejaVu Serif.

## 2. Добавьте Linux SDK в ваш проект

Скачайте архив Aspose.PDF for C++ Linux ZIP для выбранной вами версии. [Aspose.PDF для загрузок C++](https://releases.aspose.com/pdf/cpp/)

Создайте каталог проекта и извлеките папки `include/` и `lib/` из ZIP-архива в него. Сохраните структуру каталогов внутри обеих папок.

## 3. Создайте проект CMake и образец

Сохраните этот файл как `CMakeLists.txt` рядом с `include/` и `lib/`. Если ваша версия SDK использует другие имена файлов библиотек, обновите две пути в `target_link_libraries`, чтобы они соответствовали файлам в `lib/`.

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

Из каталога проекта запустите:

```sh
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/release --config Release
./dist/aspose-pdf-example
test -s hello-world.pdf
```

CMake помещает исполняемый файл Release в `dist/`. Программа записывает `hello-world.pdf` в текущий рабочий каталог, который в данном примере — каталог проекта. Откройте PDF и убедитесь, что он содержит одну страницу с текстом “Hello, world!” желтого цвета на синем фоне. При запуске приложения без лицензии ожидается водяной знак оценки. [Aspose.PDF для загрузок C++](https://releases.aspose.com/pdf/cpp/)

## Устранение неполадок

- **Во время сборки отсутствует заголовок или библиотека.** Проверьте структуру каталогов, извлеченных из архива, и сравните имена файлов с `target_include_directories` и `target_link_libraries` в файле CMake проекта.
- **Во время выполнения отсутствует общая библиотека.** Запустите `ldd ./dist/aspose-pdf-example` и проверьте наличие необъявленных ссылок. Для локального сбора сохраните извлеченные библиотеки в `lib/`. Если вы развернете исполняемый файл в другом месте, разверните необходимые общие библиотеки и настройте загрузчик, чтобы он находил их на целевой системе.
- **Пример сообщает об отсутствующем шрифте.** Запустите `fc-list : family | sort -u` и убедитесь, что шрифты Times New Roman или DejaVu Serif доступны для учетной записи, запускающей пример.

# Установка Aspose.PDF for C++ в macOS

Используйте SDK macOS с Apple Clang и CMake для создания командной программы, генерирующей однотабличный PDF.

## 1. Установите инструменты сборки и проверьте архитектуру

Установите Xcode Command Line Tools и CMake 3.18 или новее. [Инструменты командной строки Apple](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools/) · [Скачивание CMake](https://cmake.org/download/)

```sh
xcode-select --install
clang++ --version
cmake --version
uname -m
```

Используйте `arm64` для сборки на Apple Silicon или `x86_64` для сборки на Intel. На Apple Silicon запускайте команды в сеансе терминала, совместимом с платформой, для сборки для `arm64`. Проверьте требования к вашей версии SDK. [Aspose.PDF для требований к системе C++](https://docs.aspose.com/pdf/ru/cpp/system-requirements/) · [Поддержка Apple Silicon от Aspose](https://releases.aspose.com/pdf/cpp/release-notes/2023/aspose-pdf-for-cpp-23-8-release-notes/)

Пример использует шрифт Times New Roman и при отсутствии этого шрифта переходит на Arial. Используйте Font Book, чтобы сделать хотя бы один из этих шрифтов доступным для учетной записи, запускающей пример.

## 2. Скачайте и извлеките SDK macOS

Скачайте ZIP-архив, помеченный **macOS** для выбранной вами версии. [Aspose.PDF для загрузок C++](https://releases.aspose.com/pdf/cpp/)

Создайте каталог проекта. Извлеките архив и поместите его `include/` и `lib/` каталоги в каталог проекта, сохраняя их содержимое. Из каталога проекта перечислите общие библиотеки и их поддерживаемые архитектуры:

```sh
find lib -name '*.dylib' -exec file {} \;
```

Определите Aspose.PDF и общие библиотеки CodePorting для вашей целевой архитектуры. Также можно использовать универсальные библиотеки, если они включают эту архитектуру. Сохраните заголовочные файлы и обе библиотеки из одного релиза SDK.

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

Из каталога проекта замените две временные пути на реальные файлы, которые вы определили в `lib/`. Установите `CMAKE_OSX_ARCHITECTURES` на `x86_64` для сборки на Intel.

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

Выполняемый файл помещается в `dist/` и записывает `hello-world.pdf` в текущую рабочую директорию. Убедитесь, что PDF содержит одну страницу с текстом “Hello, world!” жёлтого цвета на синем фоне. SDK работает в режиме оценки до тех пор, пока вы не примените лицензию. [Aspose.PDF для загрузок C++](https://releases.aspose.com/pdf/cpp/)

## Устранение неполадок

- **Соединитель сообщает об несовместимой архитектуре.** Используйте `lipo -archs` для каждого dylib и убедитесь, что оба содержат архитектуру, переданную CMake. При смене архитектуры используйте свежую директорию сборки.
- **macOS сообщает “Library not loaded.”** Запустите `otool -L ./dist/aspose-pdf-example` для просмотра записанных путей зависимостей. Оставьте библиотеки SDK в их настроенных местах и проверьте их пути зависимостей с помощью `otool -L`, если отсутствующая библиотека является косвенной зависимостью.
- **Пример сообщает о недостающем шрифте.** Откройте Font Book и убедитесь, что установлен и включён Times New Roman или Arial.
