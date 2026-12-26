# Положительные тесты

Примеры корректных манифестов.

- [manifest.xml](manifest.xml) — **Принять**. Минимальный манифест версии `2.0` содержит обязательные поля `meta` и реестр с одной нодой `root`.
- [types/](types/) — Корректные значения общих типов данных.
- [meta-complete.xml](meta-complete.xml) — **Принять**. Заполнены оба необязательных поля.
- [meta-unordered.xml](meta-unordered.xml) — **Принять**. Обязательные поля перечислены в обратном порядке.
- [meta-with-short-name.xml](meta-with-short-name.xml) — **Принять**. Из необязательных полей заполнено только `short-name`.
- [meta-with-description.xml](meta-with-description.xml) — **Принять**. Из необязательных полей заполнено только `description`.
- [nodes/](nodes/) — Положительные тесты полей нод курса.
- [nodes.xml](nodes.xml) — **Принять**. Все допустимые связи, вложенные разделы и повторное включение урока с разной видимостью.
- [manifest-forward-parent.xml](manifest-forward-parent.xml) — **Принять**. Родитель указан после урока. В нумерации есть пропуск.
- [README.md](README.md) — Описание содержимого каталога.
