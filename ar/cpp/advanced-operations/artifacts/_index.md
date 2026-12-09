---
title: العمل مع قطع PDF في C\u002B\u002B
linktitle: العمل مع القطع
type: docs
weight: 170
url: /ar/cpp/artifacts/
description: إضافة، فحص، وإزالة قطع PDF في C\u002B\u002B، بما في ذلك الخلفيات، العلامات المائية، الرؤوس، التذييلات، وترقيم Bates.
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: إدارة قطع صفحات PDF في C\u002B\u002B
Abstract: اختر أدلة المهام لإضافة وإزالة قطع PDF، قراءة تفاصيل العلامة المائية، وحساب الأنواع الفرعية لقطع الترقيم. تستخدم الأمثلة واجهات برمجة التطبيقات الأصلية لقطع C\u002B\u002B.
---

تمثل قطع PDF عناصر الصفحة مثل الخلفيات الزخرفية، الرؤوس والتذييلات المتحركة، والعلامات المائية. في PDF مُعلام، تميز القطع هذه العناصر عن محتوى المستند المعنى.

## اختر دليلًا

### إضافة العناصر

- [إضافة خلفيات](/pdf/ar/cpp/add-backgrounds/)
- [إضافة علامات مائية](/pdf/ar/cpp/add-watermarks/)
- [إضافة ترقيم Bates](/pdf/ar/cpp/add-bates-numbering/)
- [إضافة رؤوس وتذييلات](/pdf/ar/cpp/artifacts-header-footer/)

### فحص العناصر

- [عد عناصر الترقيم حسب النوع الفرعي](/pdf/ar/cpp/counting-artifacts/)
- [استخراج تفاصيل العلامة المائية](/pdf/ar/cpp/extract-watermarks/)

### إزالة العناصر

- [إزالة الخلفيات](/pdf/ar/cpp/remove-backgrounds/)
- [إزالة العلامات المائية](/pdf/ar/cpp/remove-watermarks/)
- [إزالة ترقيم Bates](/pdf/ar/cpp/remove-bates-numbering/)
- [إزالة رؤوس وتذييلات](/pdf/ar/cpp/remove-headers-footers/)

## العمل مع API العناصر

استخدام [Page::get_Artifacts()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) للوصول إلى [ArtifactCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/). الـ [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) الفئة الأساسية توفر خصائص مشتركة لـ [BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/), [WatermarkArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/watermarkartifact/), [HeaderArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerartifact/), [FooterArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/footerartifact/), و [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).

| Task | خصائص وطرق API |
| --- | --- |
| تصنيف قطعة أثرية | فحص `get_Type()` و `get_Subtype()`. |
| قراءة تفاصيل العلامة المائية | استخدام `get_Text()` و `get_Rectangle()`. |
| تكوين النص | استخدام `get_TextState()` أو `SetTextAndState()`. |
| تكوين الموضع | تعيين محاذاة القطعة والهوامش. |
| تكوين المظهر | قم بتعيين الدوران والشفافية؛ استخدم `set_IsBackground(true)` للتوضع خلف محتوى الصفحة. |
| إضافة أو حذف قطعة | اتصال `ArtifactCollection::Add()` أو `Delete()`. |

معظم الأمثلة تعالج الصفحة الأولى. يستخدم ترقيم Bates مجموعة صفحات المستند؛ كلا مثالَي الإضافة بلغة C++ يضيفان أيضًا صفحتين فارغتين. توضح أدلة الإزالة تصنيفات الأثر التي يتم حذفها.
