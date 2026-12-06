API Quality Lab — JSONL 1.1

jsonl-1.1.schema.json — JSON Schema Draft 2020-12 для отдельной записи.
example-run.jsonl — полный успешный прогон, четыре типа записей.
example-204.jsonl — полный успешный прогон с HTTP 204, response.body_state=absent и body_absent=true (AN-AT-01).
example-json-null.jsonl — сохранённое JSON-значение null, body_state=json.
example-omitted.jsonl — опущенное тело, body_state=omitted и body_truncated=true.
example-cancel-between-attempts.jsonl — отмена после timeout до следующей попытки; новая попытка не создаётся.
example-interrupted.jsonl — run_start и attempt без step_result и run_end: частичный журнал.
invalid-version-examples.jsonl — намеренно неверная версия, все записи должны отклоняться.

Каждая физическая строка — один JSON-объект UTF-8. Все перечисленные поля обязательны, в том числе nullable. Дополнительные поля запрещены версией 1.1. Валидатор читает строки последовательно и проверяет каждую схему; связи, порядок, счётчики и исключение отмены дополнительно проверяются Analytics по приложению 2 ТЗ. Schema описывает журнал наблюдений, поэтому результат нарушения HTTP-контракта допускается как корректная запись с неуспешными assertions.
