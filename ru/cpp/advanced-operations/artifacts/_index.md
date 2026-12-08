---
title: "Работа с артефактами PDF в C\\u002B\\u002B"
linktitle: "Работа с артефактами"
type: docs
weight: 170
url: /ru/cpp/artifacts/
description: "Добавлять, проверять и удалять артефакты PDF в C\\u002B\\u002B, включая фоны, водяные знаки, заголовки, колонтитулы и нумерацию по Бейтсу."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Управлять артефактами страниц PDF в C\\u002B\\u002B"
Abstract: "Выберите руководства по задачам для добавления и удаления артефактов PDF, чтения деталей водяных знаков и подсчёта подтипов артефактов пагинации. Примеры используют нативные C\\u002B\\u002B API артефактов."
---

Артефакты PDF представляют элементы страницы, такие как декоративные фоны, повторяющиеся заголовки и колонтитулы, а также водяные знаки. В тегированном PDF артефакты отличают эти элементы от значимого содержимого документа.

## Выберите руководство

### Добавление артефактов

- [Добавить фоны](/pdf/ru/cpp/add-backgrounds/)
- [Добавить водяные знаки](/pdf/ru/cpp/add-watermarks/)
- [Добавить нумерацию Бейтса](/pdf/ru/cpp/add-bates-numbering/)
- [Добавить заголовки и колонтитулы](/pdf/ru/cpp/artifacts-header-footer/)

### Проверка артефактов

- [Подсчитать артефакты пагинации по подтипу](/pdf/ru/cpp/counting-artifacts/)
- [Извлечь детали водяного знака](/pdf/ru/cpp/extract-watermarks/)

### Удаление артефактов

- [Удалить фоны](/pdf/ru/cpp/remove-backgrounds/)
- [Удалить водяные знаки](/pdf/ru/cpp/remove-watermarks/)
- [Удалить нумерацию Бейтса](/pdf/ru/cpp/remove-bates-numbering/)
- [Удалить заголовки и нижние колонтитулы](/pdf/ru/cpp/remove-headers-footers/)

## Работать с API артефактов

Используйте [Page::get_Artifacts()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) для доступа к [ArtifactCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/). Базовый класс [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) предоставляет общие свойства для [BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/), [WatermarkArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/watermarkartifact/), [HeaderArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerartifact/), [FooterArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/footerartifact/) и [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).

| Задача | API свойства и методы |
| --- | --- |
| Классифицировать артефакт | Проверить `get_Type()` и `get_Subtype()`. |
| Прочитать детали водяного знака | Использовать `get_Text()` и `get_Rectangle()`. |
| Настроить текст | Использовать `get_TextState()` или `SetTextAndState()`. |
| Настроить размещение | Установить выравнивание артефакта и отступы. |
| Настроить внешний вид | Установить вращение и непрозрачность; использовать `set_IsBackground(true)` для размещения за содержимым страницы. |
| Добавить или удалить артефакт | Вызвать `ArtifactCollection::Add()` или `Delete()`. |

Большинство примеров обрабатывают первую страницу. Нумерация Бейтса использует коллекцию страниц документа; оба примера добавления C++ также добавляют две пустые страницы. Руководства по удалению указывают классификации артефактов, которые они удаляют.
