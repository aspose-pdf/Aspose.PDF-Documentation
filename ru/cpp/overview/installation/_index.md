---
title: "Установка библиотеки C++"
linktitle: "Установка"
type: docs
weight: 40
url: /ru/cpp/installation/
description: "Установите или обновите пакет Aspose.PDF.Cpp NuGet и подготовьте проект C++ для обработки PDF."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Установите и ссылайтесь на SDK Native C++ PDF"
Abstract: "Добавьте Aspose.PDF for C++ в проект Visual Studio через NuGet или используйте скачанное распределение SDK. Восстановите пакет, настройте проект и проверьте настройки с помощью небольшого примера PDF."
---

## Установка Aspose.PDF for C++ в Windows

Используйте [пакет Aspose.PDF.Cpp](https://www.nuget.org/packages/Aspose.PDF.Cpp/) при добавлении Aspose.PDF в проект C++.

### Установка с помощью NuGet

1. Откройте ваш проект C++ в Visual Studio.
1. Выберите **Tools > NuGet Package Manager > Package Manager Console**.
1. Выполните следующую команду:

   ```powershell
   Install-Package Aspose.PDF.Cpp
   ```

1. Восстановите пакеты и соберите проект.
1. Запустите небольшой пример создания документа для проверки конфигурации.

Чтобы выбрать конкретный выпуск, добавьте параметр `-Version` с доступной версией пакета.

### Обновление существующей установки

Выполните следующую команду в консоли Package Manager:

```powershell
Update-Package Aspose.PDF.Cpp
```

Перестройте и проверьте рабочие процессы PDF приложения после обновления.

### Установка из дистрибутива

Скачайте подходящий SDK из [Выпуски Aspose](https://releases.aspose.com/pdf/cpp/). Настройте пути к включаемым файлам, путям к библиотекам и развертыванию во время выполнения, следуя инструкциям, прилагаемым к этому дистрибутиву.

Ознакомьтесь с документацией [Системные требования](/pdf/ru/cpp/system-requirements/) и [Лицензирование](/pdf/ru/cpp/licensing/) перед развертыванием.

## Установка Aspose.PDF for C++ на Linux

ZIP-архив SDK для Linux включает заголовочные файлы, разделяемые библиотеки, пример проекта и лицензионные документы. Например, `Aspose.PDF.Cpp.26.11.Linux.zip` имеет следующую структуру (списки заголовочных файлов и файлов сборки сокращены):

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

- **`ReadMe.txt`** описывает поддержку Clang в выпуске, минимальную версию CMake 3.18 и настройку шрифтов для включённого примера.
- **`include/Aspose.PDF.Cpp/`** содержит заголовочные файлы API PDF. **`include/asposecpplib/`** содержит заголовочные файлы вспомогательной библиотеки C++. Добавьте каталоги `include/` и `include/asposecpplib/` в пути поиска заголовочных файлов проекта, как показано в примере CMake ниже.
- **`lib/`** содержит разделяемые библиотеки Aspose.PDF и CodePorting для Linux x86-64. Подключите обе библиотеки при компоновке и убедитесь, что загрузчик может найти их при запуске. Используйте заголовочные файлы и библиотеки из одной версии SDK.
- **`example/`** содержит проект CMake и исходный код, которые создают `helloworld.pdf` и `helloworld.docx`. Архив также включает исполняемый файл, сгенерированные документы и артефакты сборки CMake в `example/build/`. Пересоберите пример для вашей среды вместо повторного использования кэшированной конфигурации CMake. Включённый скрипт `build_clang.sh` удаляет и воссоздаёт `build/` относительно текущего каталога, поэтому запускайте его из `example/` только после сохранения всех нужных вам файлов.
- **`license/`** содержит лицензионное соглашение с конечным пользователем и уведомления о сторонних компонентах. Эти документы не активируют приобретённую лицензию; см. [Лицензирование](/pdf/ru/cpp/licensing/) для инструкций по активации.

Приведённые ниже инструкции ориентированы на Linux x86-64 и используют отдельный пример, который создаёт `hello-world.pdf`. Извлеките каталоги `include/` и `lib/` из архива рядом с вашим проектом, сохранив их внутреннюю структуру, затем настройте Ubuntu и проект CMake по инструкциям ниже.

### Установка на Ubuntu 18.04

В Ubuntu 18.04 (Bionic Beaver) подготовьте среду x86-64 перед тем, как продолжить работу с примером для Linux. Выберите версию SDK, которая поддерживает этот дистрибутив. Выполнение этих команд не гарантирует совместимость со всеми версиями SDK.

Установите Clang 6 и запасной шрифт для примера:

```sh
sudo apt update
sudo apt install build-essential clang-6.0 unzip fontconfig fonts-dejavu-core
uname -m
clang++-6.0 --version
```

Ubuntu 18.04 предоставляет [Clang 6 по умолчанию](https://ubuntu.com/developers/docs/reference/availability/llvm/). Если для вашей версии SDK нужен более новый компилятор, установите его и укажите имя его исполняемого файла в командах ниже.

В Ubuntu 18.04 доступен CMake 3.10, а для этого примера требуется версия 3.18 или новее. Скачайте совместимый с Ubuntu 18.04 установщик с [официального сайта CMake](https://cmake.org/download/) и установите CMake. Убедитесь, что каталог с исполняемым файлом указан в `PATH`, затем проверьте версию:

```sh
cmake --version
```

Перейдите к шагам 2 и 3 ниже, чтобы извлечь Linux SDK и создать `CMakeLists.txt` и `src/main.cpp`. DejaVu Serif достаточен в качестве запасного шрифта для примера; устанавливать основные шрифты Microsoft необязательно.

Для шага 4 используйте отдельный каталог сборки и явно укажите установленный компилятор:

```sh
cmake -S . -B build/ubuntu1804 -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++-6.0
cmake --build build/ubuntu1804 --config Release
ldd ./dist/aspose-pdf-example
./dist/aspose-pdf-example
test -s hello-world.pdf
```

Убедитесь, что в выводе `ldd` нет библиотек с пометкой `not found`, затем откройте `hello-world.pdf` и проверьте вывод, описанный в шаге 4. Если библиотека требует более новую версию GLIBC или GLIBCXX, используйте SDK, совместимый с Ubuntu 18.04, или перейдите на операционную систему, поддерживаемую этим SDK.

### Установка на Ubuntu 26.04

В Ubuntu 26.04 LTS установите инструменты сборки и резервный шрифт примера:

```sh
sudo apt update
sudo apt install build-essential clang cmake unzip fontconfig fonts-dejavu-core
uname -m
clang++ --version
cmake --version
```

Для этого примера `uname -m` должен сообщать `x86_64`. Для проекта необходимы поддержка C++17 и CMake 3.18 или новее. Ubuntu 26.04 предоставляет [Clang 21 по умолчанию](https://ubuntu.com/developers/docs/reference/availability/llvm/). Проверьте [требования и примечания к выпуску для версии вашего SDK](https://releases.aspose.com/pdf/cpp/) перед выбором компилятора; наличие этих инструментов само по себе не подтверждает поддержку SDK для Ubuntu 26.04.

Пример использует Times New Roman. Если этот шрифт недоступен, программа выбирает установленный ранее DejaVu Serif. При желании установите основные шрифты Microsoft:

```sh
sudo apt install ttf-mscorefonts-installer
sudo fc-cache -f -v
```

Выполните шаги 2 и 3 в приведённой ниже общей настройке, затем соберите и запустите пример в отдельном каталоге сборки:

```sh
cmake -S . -B build/ubuntu2604 -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/ubuntu2604 --config Release
ldd ./dist/aspose-pdf-example
./dist/aspose-pdf-example
test -s hello-world.pdf
```

Убедитесь, что в выводе `ldd` нет библиотек с пометкой `not found`. Откройте `hello-world.pdf` и проверьте вывод, описанный в шаге 4 ниже.

### Общая настройка проекта для Linux

После установки инструментов для вашей версии Ubuntu (шаг 1) используйте следующую структуру SDK и пример для любого дистрибутива. Используйте заголовочные файлы и разделяемые библиотеки из одной версии SDK.

#### 2. Добавление SDK для Linux в проект

На [странице выпусков Aspose.PDF for C++](https://releases.aspose.com/pdf/cpp/) выберите ваш выпуск и скачайте его ZIP‑архив для Linux.

Создайте каталог проекта и извлеките в него папки `include/` и `lib/` из архива ZIP. Сохраните внутреннюю структуру каталогов в обеих папках без изменений.

#### 3. Создание проекта CMake и примера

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

#### 4. Сборка и проверка установки

Из каталога проекта выполните команду:

```sh
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/release --config Release
./dist/aspose-pdf-example
test -s hello-world.pdf
```

CMake сохраняет исполняемый файл Release в `dist/`. При запуске из каталога проекта он создаёт `hello-world.pdf` в этом каталоге. Откройте PDF и подтвердите, что он содержит одну страницу с текстом «Hello, world!» жёлтого цвета на синем фоне. Без лицензии на странице появится водяной знак ознакомительной версии; см. [Лицензирование](/pdf/ru/cpp/licensing/) для подробностей.

#### Устранение неполадок

- **Во время сборки отсутствует заголовочный файл или библиотека.** Проверьте структуру извлечённого каталога и сопоставьте имена файлов с `target_include_directories` и `target_link_libraries`, указанными в CMake-файле проекта.
- **Во время выполнения отсутствует разделяемая библиотека.** Выполните команду `ldd ./dist/aspose-pdf-example` и проверьте наличие неразрешённых зависимостей. Для локальной сборки храните извлечённые библиотеки в `lib/`. Если исполняемый файл развертывается в другом месте, разверните необходимые разделяемые библиотеки и настройте загрузчик на их обнаружение в целевой системе.
- **В отчете указано, что отсутствует шрифт.** Запустите `fc-list : family | sort -u` и убедитесь, что учетной записи, от имени которой запускается пример, доступны шрифты Times New Roman или DejaVu Serif.

## Установка Aspose.PDF for C++ на macOS

Используйте SDK для macOS с Apple Clang и CMake для сборки консольного приложения, генерирующего одностраницовый документ PDF.

### 1. Установка инструментов сборки и проверка архитектуры

Следуйте инструкциям Apple, чтобы [установить Xcode Command Line Tools](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools/), затем установите CMake 3.18 или новее, используя установщик со [страницы загрузок CMake](https://cmake.org/download/), поддерживающей вашу версию macOS.

```sh
xcode-select --install
clang++ --version
cmake --version
uname -m
```

Используйте `arm64` для нативной сборки Apple Silicon или `x86_64` для сборки Intel. На Apple Silicon запустите команды в нативной сессии Terminal, чтобы собрать для `arm64`. Ознакомьтесь с [системными требованиями](/pdf/ru/cpp/system-requirements/) для вашего релиза SDK. [Примечания к выпуску 23.8](https://releases.aspose.com/pdf/cpp/release-notes/2023/aspose-pdf-for-cpp-23-8-release-notes/) описывают введение поддержки Apple Silicon.

В образце используется шрифт Times New Roman, который резервируется как Arial. Используйте «Библиотеку шрифтов», чтобы хотя бы один из этих шрифтов был доступен учетной записи, от имени которой запускается образец.

### 2. Скачивание и распаковка SDK для macOS

На [странице выпусков Aspose.PDF for C++](https://releases.aspose.com/pdf/cpp/) выберите свою версию и скачайте ZIP‑архив с меткой **macOS**.

Создайте каталог проекта. Извлеките архив и поместите его каталоги `include/` и `lib/` в каталог проекта, сохранив их содержимое. Из каталога проекта выведите список разделяемых библиотек и поддерживаемые ими архитектуры:

```sh
find lib -name '*.dylib' -exec file {} \;
```

Определите разделяемые библиотеки Aspose.PDF и CodePorting для целевой архитектуры. Можно также использовать универсальные библиотеки, если они включают эту архитектуру. Сохраняйте заголовочные файлы и обе библиотеки из одного релиза SDK.

### 3. Создание примера проекта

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

### 4. Сборка и проверка установки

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

CMake сохраняет исполняемый файл в `dist/`. Когда вы запускаете его из каталога проекта, он создаёт `hello-world.pdf` в этом каталоге. Откройте PDF и убедитесь, что он содержит одну страницу с текстом «Hello, world!» жёлтого цвета на синем фоне. Следуйте [инструкциям по лицензированию](/pdf/ru/cpp/licensing/), чтобы применить лицензию и снять ограничения ознакомительной версии.

### Устранение неполадок

- **Связывающий модуль сообщает о несовместимой архитектуре.** Используйте `lipo -archs` для каждой динамической библиотеки (.dylib) и убедитесь, что обе содержат архитектуру, переданную в CMake. Используйте новую директорию сборки при переключении архитектур.
- **macOS сообщает “Library not loaded.”** Запустите `otool -L ./dist/aspose-pdf-example` для просмотра записанных путей зависимостей. Оставьте библиотеки SDK в их настроенных местах и проверьте их пути зависимостей с помощью `otool -L`, если отсутствующая библиотека является косвенной зависимостью.
- **Пример сообщает о недостающем шрифте.** Откройте Font Book и убедитесь, что установлен и включен Times New Roman или Arial.
