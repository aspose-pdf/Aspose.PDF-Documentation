---
title: "C++ による PDF フォームデータのインポートおよびエクスポート"
linktitle: "フォームデータのインポートおよびエクスポート"
type: docs
weight: 40
url: /ja/cpp/import-export-form-data/
description: "Aspose.PDF for C++ を使用して、FDF、XFDF、および XML 形式で PDF フォームデータをエクスポートおよびインポートする。"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++ による FDF、XFDF、および XML を介した AcroForm データの交換"
Abstract: "Aspose.PDF for C++ を使用して、PDF と外部データファイル間でフィールドデータを移動する方法を学習します。この例では、3つの形式をエクスポートし、更新された PDF を保存する前に、対応するデータファイルをインポートします。"
---

## フォームデータをFDFにエクスポートする

1. 入力PDF用の[Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)ファサードを作成してください。
1. 書き込み可能な出力ストリームを作成してください。
1. ストリームを使用して[Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)上で[ExportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)を呼び出してください。
1. ストリームおよびファサードを閉じてください。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>

using namespace System;

void ExportDataToFdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::Create(outputFile);
    form->ExportFdf(stream);
    stream->Close();
    form->Close();
}
```

## フォームデータをXFDFにエクスポートする

1. 入力 PDF のための [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) ファサードを作成してください。
1. 書き込み可能な出力ストリームを作成してください。
1. ストリームを使用して、[Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 上で [ExportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) を呼び出してください。
1. ストリームおよびファサードを閉じてください。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExportDataToXfdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::Create(outputFile);
    form->ExportXfdf(stream);
    stream->Close();
    form->Close();
}
```

## フォームデータを XML にエクスポートします

1. 入力 PDF のための [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) ファサードを作成してください。
1. 書き込み可能な出力ストリームを作成してください。
1. [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)で[ExportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)を呼び出してストリームを使用してください。
1. ストリームとファサードを閉じてください。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExportDataToXml(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::Create(outputFile);
    form->ExportXml(stream);
    stream->Close();
    form->Close();
}
```

## FDFからフォームデータのインポート

データファイルはinputFileではなくoutputFileに対して相対的に解決されます。

1. 入力PDF用の[Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)ファサードを作成してください。
1. 出力PDFディレクトリからStudentInfoFormElectronic.fdfを開いてください。
1. ストリームを指定して、[Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)で[ImportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)を呼び出してください。
1. 変更されたPDFをoutputFileに保存してください。
1. 入力ストリームとファサードを閉じてください。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ImportDataFromFdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::OpenRead(System::IO::Path::Combine(
        System::IO::Path::GetDirectoryName(outputFile), u"StudentInfoFormElectronic.fdf"));
    form->ImportFdf(stream);
    form->Save(outputFile);
    stream->Close();
    form->Close();
}
```

## XFDFからフォームデータのインポート

データファイルはinputFileではなく、outputFileに対して相対的に解決されます。

1. 入力PDF用に[Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)ファサードを作成してください。
1. 出力PDFディレクトリからStudentInfoFormElectronic.xfdfを開いてください。
1. ストリームを使用して[Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)上で[ImportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)を呼び出してください。
1. 変更されたPDFをoutputFileに保存してください。
1. 入力ストリームとファサードを閉じてください。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ImportDataFromXfdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::OpenRead(System::IO::Path::Combine(
        System::IO::Path::GetDirectoryName(outputFile), u"StudentInfoFormElectronic.xfdf"));
    form->ImportXfdf(stream);
    form->Save(outputFile);
    stream->Close();
    form->Close();
}
```

## XMLからフォームデータのインポート

XML の例では、成功時におよび System::Exception がキャッチされたときにストリームおよびファサードを閉じた後、例外を再スローします。

1. 入力 PDF のための [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) ファサードを作成してください。
1. 出力 PDF ディレクトリから StudentInfoFormElectronic.xml を開いてください。
1. ストリームを使用して、[Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 上で [ImportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) を呼び出してください。
1. 変更された PDF を outputFile に保存してください。
1. 入力ストリームおよびファサードを閉じてください。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ImportDataFromXml(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::OpenRead(System::IO::Path::Combine(
        System::IO::Path::GetDirectoryName(outputFile), u"StudentInfoFormElectronic.xml"));

    const auto cleanup = [&]() {
        stream->Close();
        form->Close();
    };

    try {
        form->ImportXml(stream);
        form->Save(outputFile);
    }
    catch (const System::Exception&) {
        cleanup();
        throw;
    }

    cleanup();
}
```
