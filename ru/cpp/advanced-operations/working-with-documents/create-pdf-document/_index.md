---
title: "Создание документов PDF на C++"
linktitle: "Создание документов PDF"
type: docs
weight: 10
url: /ru/cpp/create-pdf-document/
description: "Создание документов PDF из текста и подготовка отсканированных PDF-файлов с возможностью поиска с помощью Tesseract OCR на основе Aspose.PDF for C++."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Создание текстовых PDF-файлов и PDF-файлов с возможностью поиска, полученных при сканировании, в C++"
Abstract: "Узнайте, как создать страницу PDF, содержащую текст с помощью Aspose.PDF for C++. Используйте внешний обратный вызов hOCR Tesseract для добавления искомого текста в отсканированный PDF, либо преобразуйте страницы в изображения и объедините вывод Tesseract PDF."
---

Создание документов PDF из текста и подготовка отсканированных PDF-файлов с возможностью поиска с помощью Tesseract OCR на основе Aspose.PDF for C++.

Примеры ниже охватывают три сценария: создание нового документа, добавление текста OCR через обратный вызов hOCR и восстановление документа из отрисованных страниц. Каждая функция принимает путь к выходному PDF через `outputFile`. Примеры OCR также принимают существующий PDF через `inputFile`.

## Создание PDF с текстом

Следующий пример создает одностраничный PDF, содержащий **Hello World!**. Параметр `outputFile` задает путь к выходному PDF. Новый `Document` не содержит страниц, поэтому перед добавлением текста необходимо добавить страницу.

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Добавьте страницу через [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Добавьте на страницу [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/), содержащий «Hello World!», в параграфы.
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateNewDocument(String outputFile) {
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Hello World!"));
    document->Save(outputFile);
}
```

## Создание PDF с возможностью поиска, использующий обратный вызов hOCR

Установите Tesseract и необходимые языковые данные отдельно. Обратный вызов запускает внешний исполняемый файл OCR; Aspose.PDF обрабатывает его вывод hOCR для добавления поискового текста к отсканированному PDF. hOCR содержит распознанный текст и его положение на изображении.

Установите `tesseractExecutable` как путь к установленному исполняемому файлу и `language` как код установленного языка OCR, например `eng`. Установите `tessdata` как путь к вашей директории с языковыми данными. В приведённом примере этот путь передаётся в Tesseract через `TESSDATA_PREFIX`.

Функция `CreateSearchablePdf` открывает отсканированный PDF и передаёт обратный вызов `Document::CallBackGetHocr` в `Convert(callback, true)`. Обратный вызов записывает каждое предоставленное изображение во временный растровый файл и ожидает завершения работы Tesseract. Объект очистки удаляет растровый файл и hOCR-файл при возврате из обратного вызова или при возникновении исключения.

1. Укажите путь к исполняемому файлу Tesseract и код установленного языка OCR.
1. Создайте обратный вызов `Document::CallBackGetHocr`, сохраняющий каждое изображение во временный растровый файл.
1. Выполните Tesseract для генерации hOCR и проверить код возврата.
1. Прочитайте выходные данные hOCR и удалить временные файлы.
1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Вызовите [Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) с обратным вызовом и проверить возвращённый результат.
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <filesystem>
#include <functional>
#include <system/diagnostics/process.h>
#include <system/diagnostics/process_start_info.h>
#include <system/diagnostics/process_window_style.h>
#include <system/console.h>
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/path.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>

using namespace System;
using namespace Aspose::Pdf;

void CreateSearchablePdf(String inputFile, String outputFile)
{
	String tesseractExecutable ( u"C:\\Program Files\\Tesseract-OCR\\tesseract.exe");
	String language ( u"eng");

    Document::CallBackGetHocr callback(
        std::function<String(const SharedPtr<System::Drawing::Image>&)>(
        [tesseractExecutable, language](const SharedPtr<System::Drawing::Image>& image) {
            const auto tempFile = System::IO::Path::GetTempFileNameSafe();
            struct TemporaryFiles {
                String path;
                ~TemporaryFiles() {
                    std::error_code error;
                    std::filesystem::remove(std::filesystem::path(path.ToWCS()), error);
                    std::filesystem::remove(std::filesystem::path((path + u".hocr").ToWCS()), error);
                }
            } cleanup{tempFile};
            auto bitmap = MakeObject<System::Drawing::Bitmap>(image);
            bitmap->Save(tempFile, System::Drawing::Imaging::ImageFormat::get_Bmp());
            const auto arguments = String::Format(u"\"{0}\" \"{0}\" -l \"{1}\" hocr", tempFile, language);
            auto info = MakeObject<Diagnostics::ProcessStartInfo>(tesseractExecutable, arguments);
			const String tessdata(u"C:\\Program Files\\Tesseract-OCR\\tessdata");
			info->get_EnvironmentVariables()->Add(u"TESSDATA_PREFIX", tessdata);
            info->set_UseShellExecute(false);
            info->set_CreateNoWindow(false);
            info->set_WindowStyle(Diagnostics::ProcessWindowStyle::Normal);
            auto process = Diagnostics::Process::Start(info);
            if (process == nullptr) {
                throw InvalidOperationException(u"Could not start Tesseract.");
            }
            process->WaitForExit();
            if (process->get_ExitCode() != 0) {
                throw InvalidOperationException(u"Tesseract failed to generate hOCR.");
            }
            return System::IO::File::ReadAllText(tempFile + u".hocr");
        }));
    auto document = MakeObject<Document>(inputFile);
    if (!document->Convert(callback, true)) {
        throw InvalidOperationException(u"Searchable PDF conversion failed.");
    }
    document->Save(outputFile);
}
```

## Создание PDF с возможностью поиска из отрисованных страниц

Пример `CreateSearchablePdf2` использует вывод PDF Tesseract вместо обратного вызова hOCR. Он рендерит каждую исходную страницу в виде PNG-изображения с разрешением 600 DPI, запускает Tesseract для создания искомого PDF для этого изображения и объединяет созданные PDF-файлы по порядку страниц. Выходные данные перестраиваются из рендеренных изображений, поэтому существующие интерактивные элементы и структура документа не сохраняются в данном рабочем процессе.

Перед запуском примера установите Tesseract и требуемые языковые данные. Обновите `tesseractExecutable`, `language` и `tessdata` в соответствии с вашей установкой. Выходной каталог должен уже существовать и иметь права на запись. В этом примере повторно используются `page.png` и `page.pdf` в этом каталоге; используйте выделенный каталог без файлов с такими именами и избегайте параллельных запусков. Временные файлы удаляются после каждого успешного объединения, но могут остаться, если обработка завершится с ошибкой.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте `PngDevice` с разрешением 600 DPI.
1. Установите пути к временным файлам в выходном каталоге.
1. Создайте пустой документ для объединённого результата.
1. Отрисуйте каждую страницу во временный PNG-файл и закройте выходной поток.
1. Запустите Tesseract с параметром вывода `pdf` и проверьте код возврата.
1. Объедините сгенерированные страницы PDF в результирующий документ.
1. Удалите временные изображения и страницы PDF.
1. Сохраните объединённый искомый документ PDF в `outputFile`.

```cpp
#include <filesystem>
#include <functional>
#include <system/diagnostics/process.h>
#include <system/diagnostics/process_start_info.h>
#include <system/diagnostics/process_window_style.h>
#include <system/console.h>
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/path.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>

using namespace System;
using namespace Aspose::Pdf;

void CreateSearchablePdf2(String inputFile, String outputFile)
{
	String tesseractExecutable ( u"C:\\Program Files\\Tesseract-OCR\\tesseract.exe");
	String language (u"eng");
	String tessdata(u"C:\\Program Files\\Tesseract-OCR\\tessdata");

	auto document = MakeObject<Document>(inputFile);
	auto pngDevice = MakeObject<Aspose::Pdf::Devices::PngDevice>(MakeObject<Aspose::Pdf::Devices::Resolution>(600));
	String outputDirectory = System::IO::Path::GetDirectoryName(outputFile);
    String tempImage = System::IO::Path::Combine(outputDirectory, u"page.png");
    String tempDoc = System::IO::Path::Combine(outputDirectory, u"page");
    String tempPdf = System::IO::Path::Combine(outputDirectory, u"page.pdf");
    String tempLog = System::IO::Path::Combine(outputDirectory, u"page.log");

	auto resultDocument = MakeObject<Document>();
	const auto arguments = String::Format(u"\"{0}\" \"{1}\" -l {2} --tessdata-dir \"{3}\" pdf", tempImage, tempDoc, language, tessdata);
	System::Console::WriteLine(u"Running Tesseract with arguments: " + arguments);
	for (const auto& page : document->get_Pages())
	{
		auto stream = System::IO::File::OpenWrite(tempImage);
		pngDevice->Process(page, stream);
		stream->Close();

		auto info = MakeObject<Diagnostics::ProcessStartInfo>(tesseractExecutable, arguments);
		info->set_UseShellExecute(false);
		info->set_CreateNoWindow(true);
		info->set_WindowStyle(Diagnostics::ProcessWindowStyle::Normal);
		auto process = Diagnostics::Process::Start(info);
		if (process == nullptr) {
		    throw InvalidOperationException(u"Could not start Tesseract.");
		}
		process->WaitForExit();
		if (process->get_ExitCode() != 0) {
		    throw InvalidOperationException(u"Tesseract failed to generate hOCR.");
		}

		resultDocument->Merge(MakeArray<String>({ tempPdf }));

		System::IO::File::Delete(tempImage);
		System::IO::File::Delete(tempPdf);
	}

	resultDocument->Save(outputFile);
}
```
