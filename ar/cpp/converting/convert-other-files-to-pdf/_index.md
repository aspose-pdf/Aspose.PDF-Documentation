---
title: تحويل صيغ ملفات أخرى إلى PDF باستخدام C++
linktitle: تحويل صيغ ملفات أخرى إلى PDF
type: docs
weight: 80
url: /ar/cpp/convert-other-files-to-pdf/
description: حوّل النص، LaTeX، Markdown، PostScript، XPS، وXML باستخدام أوراق أنماط XSL-FO إلى PDF باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: إنشاء ملفات PDF من النص، LaTeX، Markdown، وXPS في C++
Abstract: تعلم كيفية إنشاء ملفات PDF من نص عادي أو منسق مسبقًا، LaTeX، Markdown، PostScript، XPS، وXML باستخدام Aspose.PDF for C++. تغطي الأمثلة فواصل الصفحات، مجلدات خطوط PostScript المخصصة، وتحويل XML باستخدام ورقة أنماط XSL-FO.
---

إنشاء مستندات PDF من النصوص، والوسم، وصيغ وصف الصفحات باستخدام Aspose.PDF for C++. استخدم خيارات التحميل الخاصة بكل صيغة لـ LaTeX وMarkdown وPostScript وXPS وXML مع ورقة أنماط XSL-FO، أو أنشئ فقرات PDF من ملفات النص.

## تحويل النص العادي إلى PDF

قراءة ملف نصي بالكامل ووضع محتوياته في قطعة نصية من PDF.

1. اقرئ ملف الإدخال باستخدام System::IO::File::ReadAllText().
1. أنشئ كائنًا فارغًا من الفئة [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وإضافة صفحة مع [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. أنشئ [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) يحتوي على النص.
1. أضف الجزء إلى الصفحة [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) مجموعة.
1. احفظ ملف الإخراج باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertTextToPDF(String path_infile, String path_outfile)
{
	String content = System::IO::File::ReadAllText(path_infile);
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	auto text = MakeObject<TextFragment>(content);
	auto paragraphs = page->get_Paragraphs();
	paragraphs->Add(text);
	document->Save(path_outfile);
}
}
```

## تحويل النص المُنسق مسبقًا مع فواصل الصفحات

معالجة ملف نصي سطرًا بسطر باستخدام خط ثابت العرض وعلامات تغذية النموذج الصريحة.

تأكد من توفر Courier New. يُعامل السطر الذي يبدأ بأمر تغذية النموذج كعلامة فاصل صفحات؛ أي نص آخر على ذلك السطر لا يُضاف. عند تلك العلامة، يتوقف المعالجة إذا كان عدد الصفحات بالفعل أكبر من 3.

1. اقرأ ملف الإدخال باستخدام System::IO::File::ReadAllLines().
1. أنشئ كائنًا فارغًا من الفئة [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وإضافة صفحة مع [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. اضبط الهوامش اليسرى واليمنى وتكوين خط Courier New بحجم 12 نقطة عبر [PageInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageinfo/).
1. تكرّر عبر الأسطر وتحقّق من وجود حرف الفورم‑فيد في البداية.
1. أضف صفحة وإعادة تطبيق التنسيق عند العثور على علامة تغذية النموذج، مع مراعاة حارس عدد الصفحات للمصدر.
1. للسطر الأخرى، أضف a [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) إلى الصفحة.
1. احفظ ملف الإخراج باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertTextPreformattedToPdf(String path_infile, String path_outfile)
{
	// Read the text file as array of string
	auto lines = System::IO::File::ReadAllLines(path_infile);

	// Instantiate a Document object by calling its empty constructor
	auto document = MakeObject<Document>();

	// Add a new page in Pages collection of Document
	auto page = document->get_Pages()->Add();

	// Set left and right margins for better presentation
	page->get_PageInfo()->get_Margin()->set_Left(20);
	page->get_PageInfo()->get_Margin()->set_Right(10);
	page->get_PageInfo()->get_DefaultTextState()->set_Font(FontRepository::FindFont(u"Courier New"));
	page->get_PageInfo()->get_DefaultTextState()->set_FontSize(12);

	for (int index = 0; index < lines->get_Length(); index++)
	{
		// check if line contains "form feed" character
		// see https://en.wikipedia.org/wiki/Page_break
		auto line = lines->idx_get(index);
		if (line.StartsWith(u"\x0c"))
		{
			if (document->get_Pages()->get_Count() > 3) break;
			page = document->get_Pages()->Add();
			// Set left and right margins for better presentation
			page->get_PageInfo()->get_Margin()->set_Left(20);
			page->get_PageInfo()->get_Margin()->set_Right(10);
			page->get_PageInfo()->get_DefaultTextState()->set_Font(FontRepository::FindFont(u"Courier New"));
			page->get_PageInfo()->get_DefaultTextState()->set_FontSize(12);
		}
		else
		{
			// Create an instance of TextFragment and
			// pass the line to its constructor as argument
			auto text = MakeObject<TextFragment>(line);

			// Add a new text paragraph in paragraphs collection and pass the TextFragment object
			page->get_Paragraphs()->Add(text);
		}
	}

	// Save resultant PDF file
	document->Save(path_outfile);
}
}
```

## تحويل LaTeX إلى PDF

حمّل مصدر LaTeX مع خيارات مخصصة للتنسيق واحفظه كملف PDF.

1. أنشئ [TeXLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/texloadoptions/).
1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) مع مسار ملف الإدخال وخيارات التحميل.
1. احفظ ملف الإخراج باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/TeXLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertLaTeXtoPDF(String path_infile, String path_outfile)
	{
		auto options = MakeObject<TeXLoadOptions>();
		auto document = MakeObject<Document>(path_infile, options);
		document->Save(path_outfile);
	}
}
```

## تحويل Markdown إلى PDF

حمّل مصدر Markdown مع خيارات خاصة بالتنسيق واحفظه كـ PDF.

1. أنشئ [MdLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/mdloadoptions/).
1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) مع مسار ملف الإدخال وخيارات التحميل.
1. احفظ ملف الإخراج باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/MdLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ConvertMarkdownToPDF(String path_infile, String path_outfile)
{
    auto options = MakeObject<MdLoadOptions>();
    auto document = MakeObject<Document>(path_infile, options);
    document->Save(path_outfile);
}
```

## تحويل PostScript إلى PDF

حمّل مصدر PostScript مع خيارات خاصة بالتنسيق واحفظه كملف PDF.

1. أنشئ [PsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/psloadoptions/).
1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) مع مسار ملف الإدخال وخيارات التحميل.
1. احفظ ملف الإخراج باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PsLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertPostscriptToPDF(String path_infile, String path_outfile)
{
	auto options = MakeObject<PsLoadOptions>();
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## تحويل PostScript باستخدام مجلدات خطوط مخصصة

قدّم مجلدات بحث الخطوط عند تحميل ملف PostScript.

استبدل مسارات مجلد Windows النموذجية بأدلة متوفرة على نظامك. يحتفظ اسم ملف المصدر والدالة بالخطأ الإملائي “avdanced” من المثال المرفق.

1. أنشئ [PsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/psloadoptions/).
1. أنشئ مصفوفة تحتوي على مسارات مجلد الخطوط.
1. اضبط المصفوفة إلى FontsFolders.
1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) من مسار الإدخال والخيارات.
1. احفظ ملف الإخراج باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PsLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertPostscriptToPDFAvdanced(String path_infile, String path_outfile)
{
	auto options = MakeObject<PsLoadOptions>();
	auto folders = MakeArray<String>({ String(u"E:\\Samples\\Conversion\\Fonts"), String(u"C:\\tmp\\") });

	options->set_FontsFolders(folders);

	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## تحويل XPS إلى PDF

تحميل مصدر XPS مع خيارات خاصة بالتنسيق وحفظه كـ PDF.

1. أنشئ [XpsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xpsloadoptions/).
1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) مع مسار ملف الإدخال وخيارات التحميل.
1. احفظ ملف الإخراج باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/XpsLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertXPStoPDF(String path_infile, String path_outfile)
	{
		auto options = MakeObject<XpsLoadOptions>();
		auto document = MakeObject<Document>(path_infile, options);
		document->Save(path_outfile);
	}
}
```

## تحويل XML باستخدام ورقة الأنماط XSL-FO {#convert-xml-with-an-xsl-fo-stylesheet}

تحميل XML مع ورقة أنماط XSLT مرافقة عبر XslFoLoadOptions.

زوِّد كلاً من ملف XML وملف XSLT المقابل. استبدال المسار يتوقع .xml بأحرف صغيرة؛ تم تكوين أخطاء التحليل لرفع استثناء على الفور.

1. استخرج مسار ورقة الأنماط عن طريق استبدال .xml في مسار الإدخال بـ .xslt.
1. أنشئ [XslFoLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xslfoloadoptions/) مع مسار ورقة الأنماط.
1. اضبط ParsingErrorsHandlingType إلى ThrowExceptionImmediately.
1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) من مسار XML والخيارات.
1. احفظ ملف الإخراج باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/XslFoLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertXSLFO_to_PDF(String path_infile, String path_outfile)
	{
		String infilenameXSL = path_infile.Replace(u".xml", u".xslt");
		// Instantiate XslFoLoadOption object
		auto options = MakeObject<XslFoLoadOptions>(infilenameXSL);

		// Set error handling strategy
		options->ParsingErrorsHandlingType = XslFoLoadOptions::ParsingErrorsHandlingTypes::ThrowExceptionImmediately;
		// Create Document object
		auto document = MakeObject<Document>(path_infile, options);
		document->Save(path_outfile);
	}
}
```
