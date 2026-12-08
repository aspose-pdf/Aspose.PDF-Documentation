---
title: "Создание документов PDF на C++"
linktitle: "Создание документов PDF"
type: docs
weight: 10
url: /ru/cpp/create-pdf-document/
description: "Создать документы PDF из текста и сделать отсканированные PDF-файлы searchable с помощью Tesseract OCR, используя Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Создать текстовые PDF и поисковые отсканированные документы на C++"
Abstract: "Узнайте, как создать страницу PDF, содержащую текст с помощью Aspose.PDF for C++. Используйте внешний Tesseract hOCR callback для добавления searchable текста к отсканированному PDF, или отрендерите страницы в изображения и объедините вывод Tesseract PDF."
---

Создать документы PDF из текста и сделать отсканированные PDF searchable с помощью Tesseract OCR, используя Aspose.PDF for C++.

Приведённые ниже примеры охватывают три рабочего процесса: создание нового документа, добавление OCR‑текста через hOCR callback и восстановление документа из отрендеренных страниц. Каждая функция принимает путь к выходному PDF через `outputFile`. Примеры OCR также принимают существующий PDF через `inputFile`.

## Создание PDF с текстом

Следующий пример создает одностраничный PDF, содержащий **Hello World!**. Параметр `outputFile` указывает путь назначения PDF. Новый `Document` не имеет страниц, поэтому добавьте страницу перед добавлением текста.

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Добавьте страницу через [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Добавьте [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/), содержащий Hello World!, в абзацы страницы.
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

## Создание PDF с возможностью поиска с помощью обратного вызова hOCR

Установите Tesseract и требуемые языковые данные отдельно. Коллбэк вызывает внешнее OCR‑исполняемое приложение; Aspose.PDF использует его hOCR‑вывод для добавления поискового текста к отсканированному PDF. hOCR содержит распознанный текст и его позицию в изображении.

Установите `tesseractExecutable` в установленный исполняемый файл и `language` в установленный код языка, например `eng`. Установите `tessdata` в ваш каталог language-data. В примере этот путь передаётся Tesseract через `TESSDATA_PREFIX`.

Функция `CreateSearchablePdf` открывает отсканированный PDF и передаёт callback `Document::CallBackGetHocr` в `Convert(callback, true)`. Callback записывает каждый предоставленный образ в временный bitmap и ждёт завершения Tesseract. Его объект очистки удаляет bitmap и файл hOCR, когда callback возвращается или происходит исключение.

1. Укажите путь к исполняемому файлу Tesseract и установленный код языка OCR.
1. Создайте callback `Document::CallBackGetHocr`, который сохраняет каждый образ как временный bitmap.
1. Запустите Tesseract для создания hOCR и проверьте его код завершения.
1. Прочитайте вывод hOCR и очистите временные файлы.
1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Вызовите [Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) с callback и проверьте возвращённый результат.
1. Сохраните результат с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

Пример `CreateSearchablePdf2` использует вывод PDF от Tesseract вместо hOCR‑колбэка. Он отрисовывает каждую исходную страницу как PNG‑изображение с разрешением 600 DPI, запускает Tesseract для создания поискового PDF для этого изображения и объединяет полученные PDF‑файлы в порядке страниц. Вывод восстанавливается из отрисованных изображений, поэтому существующие интерактивные элементы и структура документа не сохраняются этим рабочим процессом.

Установите Tesseract и необходимые языковые данные перед запуском примера. Обновите `tesseractExecutable`, `language` и `tessdata` в соответствии с вашей установкой. Каталог вывода должен уже существовать и быть доступным для записи. Этот пример повторно использует `page.png` и `page.pdf` в этом каталоге; используйте отдельный каталог без файлов с этими именами и избегайте пересекающихся запусков. Временные файлы удаляются после каждого успешного объединения, но могут остаться, если обработка завершится ошибкой.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте `PngDevice` с разрешением 600 DPI.
1. Установите пути к временным файлам в каталоге вывода.
1. Создайте пустой документ для объединённого результата.
1. Отобразите каждую страницу во временный PNG‑файл и закрыть поток вывода.
1. Запустите Tesseract с параметром вывода `pdf` и проверить его код выхода.
1. Объедините сгенерированную страницу PDF в итоговый документ.
1. Удалите временное изображение и страницу PDF.
1. Сохраните объединённый поисковый PDF в `outputFile`.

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
