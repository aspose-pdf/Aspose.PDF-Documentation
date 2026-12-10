---
title: "Работа с артефактами PDF в C++"
linktitle: "Работа с артефактами"
type: docs
weight: 170
url: /ru/cpp/artifacts/
description: "Добавление, просмотр и удаление артефактов PDF в C++, включая фоновые элементы, водяные знаки, колонтитулы (верхние и нижние) и нумерацию Бейтса."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Управление артефактами страниц PDF в C++"
Abstract: "Выбор руководств для добавления и удаления артефактов PDF, чтения сведений о водяных знаках и подсчёта подтипов артефактов нумерации. В примерах используются нативные API артефактов C++."
---

Артефакты PDF представляют собой элементы страниц, такие как декоративные фоны, повторяющиеся колонтитулы (верхние и нижние) и водяные знаки. В тегированном документе PDF артефакты позволяют отличать эти элементы от содержательного содержимого документа.

## Выберите руководство

### Добавление артефактов

- [Добавление фонов](/pdf/ru/cpp/add-backgrounds/)
- [Добавление водяных знаков](/pdf/ru/cpp/add-watermarks/)
- [Добавление номерации Бейтса](/pdf/ru/cpp/add-bates-numbering/)
- [Добавление колонтитулов](/pdf/ru/cpp/artifacts-header-footer/)

### Проверка артефактов

- [Подсчет артефактов нумерации по подтипу](/pdf/ru/cpp/counting-artifacts/)
- [Извлечь сведения о водяном знаке](/pdf/ru/cpp/extract-watermarks/)

### Удаление артефактов

- [Удалить фон](/pdf/ru/cpp/remove-backgrounds/)
- [Удалить водяные знаки](/pdf/ru/cpp/remove-watermarks/)
- [Удалить нумерацию Бейтса](/pdf/ru/cpp/remove-bates-numbering/)
- [Удалить заголовки и подвалы](/pdf/ru/cpp/remove-headers-footers/)

## Работа с API артефактов

Используйте [Page::get_Artifacts()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) для доступа к [ArtifactCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/). Базовый класс [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) предоставляет общие свойства для [BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/), [WatermarkArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/watermarkartifact/), [HeaderArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerartifact/), [FooterArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/footerartifact/) и [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).

| Задача | Свойства и методы API |
| --- | --- |
| Классификация артефакта | Исследование `get_Type()` и `get_Subtype()`. |
| Чтение сведений о водяном знаке | Использование `get_Text()` и `get_Rectangle()`. |
| Настройка текста | Используйте `get_TextState()` или `SetTextAndState()`. |
| Настройка размещения | Установите выравнивание и отступы артефакта. |
| Настройка внешнего вида | Установите поворот и непрозрачность; используйте `set_IsBackground(true)` для размещения за содержимым страницы. |
| Добавление или удаление артефакта | Позвоните по номеру `ArtifactCollection::Add()` или `Delete()`. |

Большинство примеров обрабатывают первую страницу. Нумерация Бейтса использует коллекцию страниц документа; оба примера добавления на C++ также добавляют две пустые страницы. Руководства по удалению указывают классификацию удаляемых артефактов.
