---
title: "Извлечение данных таблицы из PDF на C++"
linktitle: "Извлечение данных из таблицы"
type: docs
weight: 40
url: /ru/cpp/extract-data-from-table-in-pdf/
description: "Чтение обнаруженных PDF таблиц, фильтрация их по выделенному региону или преобразование документа в Excel с помощью Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Чтение PDF таблиц и экспортирование в Excel на C++"
Abstract: "Изучите, как обходить таблицы, строки и ячейки, обнаруженные TableAbsorber в Aspose.PDF for C++. Примеры также фильтруют таблицы по квадратной области аннотации и экспортируют документ PDF в Excel."
---

Чтение обнаруженных PDF таблиц, фильтрация их по выделенному региону или преобразование документа в Excel с помощью Aspose.PDF for C++.

## Чтение обнаруженных таблиц

Вывести текст из таблиц, обнаруженных на каждой странице.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Пройти по страницам.
1. Создайте [TableAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/) и посетить каждую страницу.
1. Обойти обнаруженные таблицы, строки, ячейки, фрагменты и сегменты.
1. Объединить текст ячеек и фрагментов с помощью разделителей и вывести каждую строку.

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/TextSegmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedRow.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedCell.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ExtractTablesFromPdf(System::String inputFile) {
    auto document = MakeObject<Document>(inputFile);
    for (auto& page : document->get_Pages()) {
        auto absorber = MakeObject<TableAbsorber>();
        absorber->Visit(page);

        for (auto& table : absorber->get_TableList()) {
            System::Console::WriteLine(u"Table");
            for (auto& row : table->get_RowList()) {
                auto rowText = MakeObject<System::Text::StringBuilder>();
                for (auto& cell : row->get_CellList()) {
                    if (rowText->get_Length() > 0) {
                        rowText->Append(u"|");
                    }
                    auto cellText = MakeObject<System::Text::StringBuilder>();
                    for (auto& fragment : cell->get_TextFragments()) {
                        auto fragmentText = MakeObject<System::Text::StringBuilder>();
                        for (auto& segment : fragment->get_Segments()) {
                            fragmentText->Append(segment->get_Text());
                        }
                        if (cellText->get_Length() > 0) {
                            cellText->Append(u"|");
                        }
                        cellText->Append(fragmentText);
                    }
                    rowText->Append(cellText);
                }
                System::Console::WriteLine(rowText);
            }
        }
    }
}
```

## Читать таблицы внутри квадратной аннотации

Использовать первую квадратную аннотацию на странице 1 в качестве фильтра области.

Проверки границ используют строгие неравенства; таблицы, касающиеся границы аннотации, исключаются.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Найти первую квадратную аннотацию на странице 1.
1. Вернуться, если не найдена квадратная аннотация.
1. Перейдите на страницу с [TableAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/).
1. Сравните каждый обнаруженный прямоугольник таблицы с прямоугольником аннотации.
1. Выводите строки только для таблиц, строго находящихся внутри аннотации.

```cpp
#include <system/console.h>
#include <system/text/string_builder.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>

#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/TextSegmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedRow.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedCell.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Annotations;

void ExtractTableFromSpecificArea(System::String inputFile) {
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);

    SharedPtr<Annotation> squareAnnotation = nullptr;
    for (auto& annotation : page->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Square) {
            squareAnnotation = annotation;
            break;
        }
    }

    if (squareAnnotation == nullptr) {
        System::Console::WriteLine(u"No square annotation found.");
        return;
    }

    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);

    for (auto& table : absorber->get_TableList()) {
        auto tableRect = table->get_Rectangle();
        auto annotationRect = squareAnnotation->get_Rect();

        bool isInRegion = annotationRect->get_LLX() < tableRect->get_LLX()
            && annotationRect->get_LLY() < tableRect->get_LLY()
            && annotationRect->get_URX() > tableRect->get_URX()
            && annotationRect->get_URY() > tableRect->get_URY();

        if (isInRegion) {
            for (auto& row : table->get_RowList()) {
                auto rowText = MakeObject<System::Text::StringBuilder>();
                for (auto& cell : row->get_CellList()) {
                    if (rowText->get_Length() > 0) {
                        rowText->Append(u"|");
                    }
                    auto cellText = MakeObject<System::Text::StringBuilder>();
                    for (auto& fragment : cell->get_TextFragments()) {
                        auto fragmentText = MakeObject<System::Text::StringBuilder>();
                        for (auto& segment : fragment->get_Segments()) {
                            fragmentText->Append(segment->get_Text());
                        }
                        if (cellText->get_Length() > 0) {
                            cellText->Append(u"|");
                        }
                        cellText->Append(fragmentText);
                    }
                    rowText->Append(cellText);
                }
                System::Console::WriteLine(rowText);
            }
        }
    }
}
```

## Экспорт PDF в Excel

Сохранить содержимое документа в формате XLSX с помощью опций конвертации Excel.

Это конвертирует документ в Excel; не экспортирует результат TableAbsorber.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/) и установить Формат на XLSX.
1. Передайте путь для сохранения и параметры сохранения в [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

using namespace Aspose::Pdf;
using namespace System;

void ExportTablesToExcel(System::String inputFile, System::String outputFile) {
    auto document = MakeObject<Document>(inputFile);
    auto excelSave = MakeObject<ExcelSaveOptions>();
    excelSave->set_Format(ExcelSaveOptions::ExcelFormat::XLSX);
    document->Save(outputFile, excelSave);
}
```
