---
title: C++ で PDF フォームデータを抽出する
linktitle: AcroForm を抽出する
type: docs
weight: 30
url: /ja/cpp/extract-form/
description: PDF のフォームフィールド値を読み取り、Aspose.PDF for C++ を使用して名前と値の JSON オブジェクトとしてエクスポートする。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で AcroForm の値を読み取り、JSON へフィールドデータをエクスポートする。
Abstract: Aspose.PDF for C++ の Form ファサードを通じてフィールド名を列挙し、値を取得する方法を学びます。JSON の例では文字列をエスケープし、2 番目のエントリーポイントは同じ実装に委譲します。
---

C++ 用に Aspose.PDF を使用して、PDF のフォームフィールド値を読み取り、名前と値の JSON オブジェクトとしてエクスポートする。

## フィールド名と値の印刷

outputFile パラメータは使用されず、結果はコンソールに出力されます。

1. 入力 PDF のための [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) ファサードを作成してください。
1. FieldNames を繰り返し処理します。
1. 各名前に対して [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 上で [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) を呼び出し、値を印刷してください。
1. フィールド数を印刷し、ファサードを閉じてください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void GetValuesFromAllFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    for (const auto &name : form->get_FieldNames())
        std::cout << name << ": " << form->GetField(name) << std::endl;

    std::cout << "Fields: " << form->get_FieldNames()->get_Length() << std::endl;
    form->Close();
}
```

## フィールド値を JSON としてエクスポートする

これは名前と値をエクスポートし、フィールド定義全体、ウィジェットジオメトリ、または外観設定はエクスポートしません。

1. 入力 PDF のために [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) ファサードを作成してください。
1. 引用符、バックスラッシュ、制御文字をエスケープするヘルパーを定義します。
1. フィールド名を繰り返し処理し、[GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) を使用して [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/). から各値を取得してください。
1. フィールド名をプロパティとして文字列値にマップする JSON オブジェクトを構築します。
1. JSONテキストを outputFile に書き込み、ファサードを閉じてください。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFormFieldsToJson(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto escape = [](const String &value) {
        String result;
        for (int i = 0; i < value.get_Length(); ++i)
        {
            char16_t c = value[i];
            if (c == u'"' || c == u'\\')
            {
                result += u'\\';
                result += c;
            }
            else if (c < 0x20)
                result += String::Format(u"\\u{0:x4}", static_cast<int>(c));
            else
                result += c;
        }
        return result;
    };
    String json = u"{\n";
    auto names = form->get_FieldNames();
    for (int i = 0; i < names->get_Length(); ++i)
    {
        auto name = names->idx_get(i);
        json += u"    \"" + escape(name) + u"\": \"" + escape(form->GetField(name)) + u"\"";
        if (i + 1 < names->get_Length())
            json += u",";
        json += u"\n";
    }
    json += u"}\n";
    System::IO::File::WriteAllText(outputFile, json);
    form->Close();
}
```

## 委譲型の JSON エントリーポイントの使用

Doc サフィックスがありますが、このラッパーは、別々のドキュメントベースの JSON シリアライゼーション API を使用しません。

1. ExtractFormFieldsToJson() の宣言と実装を維持してください。
1. 入力 PDF および出力 JSON パスを指定して ExtractFormFieldsToJsonDoc() を呼び出してください。
1. 直前の JSON エクスポート機能に処理を委譲してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFormFieldsToJsonDoc(String inputFile, String outputFile)
{
    ExtractFormFieldsToJson(inputFile, outputFile);
}
```
