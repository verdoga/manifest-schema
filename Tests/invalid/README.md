# Отрицательные тесты

Каждый документ проверяет одно нарушение правил манифеста.

- [manifest-missing-version.xml](manifest-missing-version.xml) — **Отклонить**. Отсутствует обязательный атрибут `version`.
- [manifest-empty-version.xml](manifest-empty-version.xml) — **Отклонить**. Значение `version` пустое.
- [manifest-wrong-version.xml](manifest-wrong-version.xml) — **Отклонить**. Версия `1.0` отличается от требуемой `2.0`.
- [manifest-missing-namespace.xml](manifest-missing-namespace.xml) — **Отклонить**. Корневой элемент задан без пространства имён.
- [manifest-wrong-namespace.xml](manifest-wrong-namespace.xml) — **Отклонить**. Пространство имён `urn:example:other` не соответствует схеме.
- [manifest-wrong-root.xml](manifest-wrong-root.xml) — **Отклонить**. Корневой элемент `document` не объявлен в схеме.
- [manifest-nested.xml](manifest-nested.xml) — **Отклонить**. Вложенный элемент `manifest` запрещён.
- [manifest-unknown-child.xml](manifest-unknown-child.xml) — **Отклонить**. Дочерний элемент `extra` запрещён.
- [manifest-unknown-attribute.xml](manifest-unknown-attribute.xml) — **Отклонить**. Атрибут `extra` не объявлен.
- [manifest-text.xml](manifest-text.xml) — **Отклонить**. Элемент `manifest` содержит текст между тегами, где допустимы только элементы.
- [types/](types/) — Нарушения ограничений общих типов данных.
- [manifest-missing-meta.xml](manifest-missing-meta.xml) — **Отклонить**. Отсутствует обязательный раздел `meta`.
- [manifest-duplicate-meta.xml](manifest-duplicate-meta.xml) — **Отклонить**. Раздел `meta` встречается дважды.
- [meta-missing-course.xml](meta-missing-course.xml) — **Отклонить**. Отсутствует обязательное поле `course`.
- [meta-missing-created-at.xml](meta-missing-created-at.xml) — **Отклонить**. Отсутствует обязательное поле `created-at`.
- [meta-missing-updated-at.xml](meta-missing-updated-at.xml) — **Отклонить**. Отсутствует обязательное поле `updated-at`.
- [meta-missing-generator.xml](meta-missing-generator.xml) — **Отклонить**. Отсутствует обязательное поле `generator`.
- [meta-missing-generator-version.xml](meta-missing-generator-version.xml) — **Отклонить**. Отсутствует обязательное поле `generator-version`.
- [meta-duplicate-course.xml](meta-duplicate-course.xml) — **Отклонить**. Поле `course` встречается дважды.
- [meta-duplicate-created-at.xml](meta-duplicate-created-at.xml) — **Отклонить**. Поле `created-at` встречается дважды.
- [meta-duplicate-updated-at.xml](meta-duplicate-updated-at.xml) — **Отклонить**. Поле `updated-at` встречается дважды.
- [meta-duplicate-generator.xml](meta-duplicate-generator.xml) — **Отклонить**. Поле `generator` встречается дважды.
- [meta-duplicate-generator-version.xml](meta-duplicate-generator-version.xml) — **Отклонить**. Поле `generator-version` встречается дважды.
- [meta-duplicate-short-name.xml](meta-duplicate-short-name.xml) — **Отклонить**. Поле `short-name` встречается дважды.
- [meta-duplicate-description.xml](meta-duplicate-description.xml) — **Отклонить**. Поле `description` встречается дважды.
- [meta-forbidden-document-id.xml](meta-forbidden-document-id.xml) — **Отклонить**. Элемент `document-id` не разрешён внутри `meta`.
- [meta-forbidden-language.xml](meta-forbidden-language.xml) — **Отклонить**. Элемент `language` не разрешён внутри `meta`.
- [meta-forbidden-title.xml](meta-forbidden-title.xml) — **Отклонить**. Элемент `title` не разрешён внутри `meta`.
- [meta-forbidden-subtitle.xml](meta-forbidden-subtitle.xml) — **Отклонить**. Элемент `subtitle` не разрешён внутри `meta`.
- [meta-forbidden-state.xml](meta-forbidden-state.xml) — **Отклонить**. Элемент `state` не разрешён внутри `meta`.
- [meta-forbidden-extra.xml](meta-forbidden-extra.xml) — **Отклонить**. Элемент `extra` не разрешён внутри `meta`.
- [meta-revision.xml](meta-revision.xml) — **Отклонить**. Атрибут `revision` у `meta` запрещён.
- [manifest-revisions.xml](manifest-revisions.xml) — **Отклонить**. Раздел `revisions` запрещён.
- [README.md](README.md) — Описание содержимого каталога.
