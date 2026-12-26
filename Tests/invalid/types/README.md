# Ошибки в значениях

Нарушения ограничений общих типов данных.

- [non-blank-string-course-empty.xml](non-blank-string-course-empty.xml) — **Отклонить**. Поле `course` пусто.
- [non-blank-string-course-blank.xml](non-blank-string-course-blank.xml) — **Отклонить**. Поле `course` содержит только пробелы.
- [non-blank-string-short-name-empty.xml](non-blank-string-short-name-empty.xml) — **Отклонить**. Поле `short-name` пусто.
- [non-blank-string-short-name-blank.xml](non-blank-string-short-name-blank.xml) — **Отклонить**. Поле `short-name` содержит только пробелы.
- [non-blank-string-description-empty.xml](non-blank-string-description-empty.xml) — **Отклонить**. Поле `description` пусто.
- [non-blank-string-description-blank.xml](non-blank-string-description-blank.xml) — **Отклонить**. Поле `description` содержит только пробелы.
- [non-blank-string-generator-empty.xml](non-blank-string-generator-empty.xml) — **Отклонить**. Поле `generator` пусто.
- [non-blank-string-generator-blank.xml](non-blank-string-generator-blank.xml) — **Отклонить**. Поле `generator` содержит только пробелы.
- [non-whitespace-string-generator-version-empty.xml](non-whitespace-string-generator-version-empty.xml) — **Отклонить**. Поле `generator-version` пусто.
- [non-whitespace-string-generator-version-blank.xml](non-whitespace-string-generator-version-blank.xml) — **Отклонить**. Поле `generator-version` содержит только пробелы.
- [non-whitespace-string-space.xml](non-whitespace-string-space.xml) — **Отклонить**. Внутри версии генератора есть пробел.
- [date-time-timezone-created-at-missing-zone.xml](date-time-timezone-created-at-missing-zone.xml) — **Отклонить**. У `created-at` отсутствует часовой пояс.
- [date-time-timezone-updated-at-missing-zone.xml](date-time-timezone-updated-at-missing-zone.xml) — **Отклонить**. У `updated-at` отсутствует часовой пояс.
- [date-time-timezone-calendar.xml](date-time-timezone-calendar.xml) — **Отклонить**. В феврале нет 30-го числа.
- [date-time-timezone-offset.xml](date-time-timezone-offset.xml) — **Отклонить**. Смещение `+15:00` вне допустимого диапазона.
- [order-zero.xml](order-zero.xml) — **Отклонить**. Позиция равна нулю.
- [strict-boolean-number.xml](strict-boolean-number.xml) — **Отклонить**. Число `1` в поле `hidden` запрещено.
- [README.md](README.md) — Описание содержимого каталога.
