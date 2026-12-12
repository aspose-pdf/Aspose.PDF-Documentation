---
title: C++ で AcroForm データを抽出する
linktitle: AcroForm からデータを抽出する
type: docs
weight: 50
url: /ja/cpp/extract-data-from-acroform/
description: PDF のフォームフィールドを読み取り、XML、FDF、XFDF、または JSON スタイルのファイルへ値をエクスポートする（Aspose.PDF for C++ を使用）。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF のフォームフィールド値を読み取り、エクスポートする
Abstract: AcroForm のフィールド名と値を Aspose.PDF for C++ を使用して読み取る方法について学びます。この例では、フォームデータを XML、FDF、および XFDF にエクスポートし、フィールド値を JSON スタイルのファイルに書き込みます。
---

C++ 用の Aspose.PDF を使用して、PDF のフォームフィールドを読み取り、XML、FDF、XFDF、または JSON スタイルのファイルへ値をエクスポートする。

## フィールド名と値を読み取ります

各フォームフィールドの部分名と値を出力します。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ドキュメントのフォームフィールドを取得してください。
1. フィールドを反復処理し、PartialName と Value を読み取ってください。
1. 各名前と値を出力してください。

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFormFields(System::String inputFile)
{
    // Open document
    auto document = MakeObject<Document>(inputFile);

    // Get values from all fields
    for (auto& formField : document->get_Form()->get_Fields()) {
        System::Console::WriteLine(u"Field Name : {0}", formField->get_PartialName());
        System::Console::WriteLine(u"Value : {0}", formField->get_Value());
    }
}
```

## フォーム データを XML にエクスポートする

フォーム データを XML 出力ストリームに書き込む。

1. 入力ファイルから [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) ファサードを作成してください。
1. 書き込み可能な出力ストリームを開いてください。
1. ストリームを渡して [ExportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) を呼び出してください。
1. 出力ストリームを閉じてください。

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Facades/Form.h>

void ExtractFormFieldsToXML(System::String inputFile, System::String outputFile)
{

    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto fdfOutputStream = System::IO::File::OpenWrite(outputFile);

    // Export data
    form->ExportXml(fdfOutputStream);

    // Close file stream
    fdfOutputStream->Close();
}
```

## FDF にフォームデータのエクスポート

フォームデータを FDF 出力ストリームへ書き込む。

1. 入力ファイルから [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) ファサードを作成してください。
1. 書き込み可能な出力ストリームを開いてください。
1. ストリームで [ExportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) を呼び出してください。
1. 出力ストリームを閉じてください。

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Facades/Form.h>

void ExtractFormExportFDF(System::String inputFile, System::String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);

    auto fdfOutputStream = System::IO::File::OpenWrite(outputFile);

    // Export data
    form->ExportFdf(fdfOutputStream);

    // Close file stream
    fdfOutputStream->Close();
}
```

## フォームデータを XFDF にエクスポートします

フォームデータを XFDF 出力ストリームに書き込みます。

1. 入力ファイルから[Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)ファサードを作成してください。
1. 書き込み可能な出力ストリームを開いてください。
1. ストリームを使って[ExportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)を呼び出してください。
1. 出力ストリームを閉じてください。

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Facades/Form.h>

void ExtractFormExportXFDF(System::String inputFile, System::String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);

    auto fdfOutputStream = System::IO::File::OpenWrite(outputFile);

    // Export data
    form->ExportXfdf(fdfOutputStream);

    // Close file stream
    fdfOutputStream->Close();
}
```

## フィールド値をJSON形式のファイルにエクスポートします

入力 PDF の隣に、フィールド名を値にマッピングするオブジェクトを構築して書き込みます。

このヘルパーはバックスラッシュと引用符のみをエスケープします。改行などの制御文字を含む値については、追加のJSONエスケープが必要です。この例では、派生されたJSON出力パスを上書きします。

1. 入力ファイルから [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) ファサードを作成してください。
1. フィールド名を読み取り、[GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/). を使って各値を取得してください。
1. 渡されたヘルパーを使用してバックスラッシュと引用符をエスケープします。
1. StringBuilder を使ってオブジェクトのテキストを構築します。
1. テキストを inputFile + ".json" に保存してください。

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/Form.h>

using namespace System;
using namespace Aspose::Pdf::Facades;

static String escapeJson(String value) {
    if (value == nullptr) {
        return String::Empty;
    }
    return value
        .Replace(u"\\", u"\\\\")
        .Replace(u"\"", u"\\\"");
}

void ExtractFormFieldsToJSON(System::String inputFile)
{
    auto form = MakeObject<Form>(inputFile);

    auto json = MakeObject<System::Text::StringBuilder>();
    json->Append(u"{\n");
    auto fieldNames = form->get_FieldNames();
    for (int i = 0; i < fieldNames->get_Length(); i++) {
        String fieldName = fieldNames[i];
        json->Append(u"    \"")
            ->Append(escapeJson(fieldName))
            ->Append(u"\": \"")
            ->Append(escapeJson(form->GetField(fieldName)))
            ->Append(u"\"");
        if (i < fieldNames->get_Length() - 1) {
            json->Append(u",");
        }
        json->Append(u"\n");
    }
    json->Append(u"}\n");
    System::IO::File::WriteAllText(inputFile + u".json", json->ToString());
}
```
