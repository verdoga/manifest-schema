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
- [manifest-text.xml](manifest-text.xml) — **Отклонить**. Элемент `manifest` содержит текст при пустой модели содержимого.
- [README.md](README.md) — Описание содержимого каталога.
