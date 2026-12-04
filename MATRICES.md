# Матрицы: короткое представление

[README](README.md) · [Маршрут по кейсу](GUIDE.md) · [Общий словарь MatrixBound](https://github.com/Keedz1Off/MatrixBound/blob/main/docs/READING-GUIDE.md)

Эта страница генерируется из файлов данного репозитория. Она не запускает исходный эксперимент и не добавляет новый результат. Дата, версия, классификация и режим CI описаны в GUIDE.md.

В индексе **11 строк**. Строка матрицы не равна отдельной новой уязвимости.

| ID | Правило | Записанное наблюдение | Статус / тип записи |
| --- | --- | --- | --- |
| [LG-HTTP](#lg-http) | Finishing the chat must release resources owned by its workflow. | {"local_patch": {"all_workers_stopped": true, "app_close_counts_before_fixture_cleanup": [1], "fixture_forced_closes": 0, "native_connection_present": false, "native_sql_usable": false, "non_fixture_network_attempts": 0, "normal_… | application_lifecycle_bug_local_fix_verified |
| [LG-NEXT-REQUEST](#lg-next-request) | The next ordinary request should still complete in this bounded control. | {"both_normal_responses": true, "conclusion": "No immediate failure of one next ordinary request observed; not a capacity or long-term availability result", "first_retained_before_next": true, "http_connections_after_client_close… | next_request_succeeded_resource_retention_observed |
| [LG-REG-01](#lg-reg-01) | A failure before allocation must not create a connection. | {"local_patch": "passed", "original": "passed"} | historical_before_after |
| [LG-REG-02](#lg-reg-02) | Covered workflow cancellation must release its owned connection. | {"local_patch": "passed", "original": "failed"} | historical_before_after |
| [LG-REG-03](#lg-reg-03) | Graph compilation failure must release an allocated connection. | {"local_patch": "passed", "original": "failed"} | historical_before_after |
| [LG-REG-04](#lg-reg-04) | Explicitly closing the stream must release the connection. | {"local_patch": "passed", "original": "failed"} | historical_before_after |
| [LG-REG-05](#lg-reg-05) | Close the inner graph iterator before closing its connection. | {"local_patch": "passed", "original": "failed"} | historical_before_after |
| [LG-REG-06](#lg-reg-06) | Releasing a connection must preserve checkpoint interrupt/resume behavior. | {"local_patch": "passed", "original": "failed"} | historical_before_after |
| [LG-REG-07](#lg-reg-07) | A node error must release the owned connection. | {"local_patch": "passed", "original": "failed"} | historical_before_after |
| [LG-REG-08](#lg-reg-08) | Normal completion must release the connection. | {"local_patch": "passed", "original": "failed"} | historical_before_after |
| [LG-REG-09](#lg-reg-09) | Closing the response iterator must close its workflow iterator. | {"local_patch": "passed", "original": "failed"} | historical_before_after |

## LG-HTTP

**Правило:** Finishing the chat must release resources owned by its workflow.

**Граница:** HTTP completion -&gt; SQLite connection / worker lifetime

**Сценарий:** Actual local HTTP chat using a deterministic model; original and patched application.

**Oracle:** Normal final response plus application close count, native connection usability and worker liveness.

**Ограничения:** No real-model, public-deployment or attacker-controlled availability test.

[Исходная матрица](matrices/HTTP-LIFECYCLE.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/observations.json) — JSON pointer `/before_single_http`
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/observations.json) — JSON pointer `/after_single_http`

<details>
<summary>Полное записанное наблюдение</summary>

```json
{
  "original": {
    "requests": 1,
    "status": 200,
    "normal_final_response": true,
    "active_request_tasks": 0,
    "app_close_calls": 0,
    "native_sql_usable": true,
    "worker_alive": true
  },
  "local_patch": {
    "requests": 1,
    "status": 200,
    "normal_final_response": true,
    "app_close_counts_before_fixture_cleanup": [
      1
    ],
    "native_connection_present": false,
    "native_sql_usable": false,
    "worker_alive": false,
    "release_assertion": true,
    "fixture_forced_closes": 0,
    "all_workers_stopped": true,
    "servers_stopped": true,
    "test_data_removed": true,
    "non_fixture_network_attempts": 0
  }
}
```

</details>

## LG-NEXT-REQUEST

**Правило:** The next ordinary request should still complete in this bounded control.

**Граница:** Retained resources -&gt; next ordinary request

**Сценарий:** Two sequential ordinary chats without load.

**Oracle:** Normal responses, connection/worker counts and transaction state.

**Ограничения:** The count grew to two; no exhaustion threshold or outage was established.

[Исходная матрица](matrices/HTTP-LIFECYCLE.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/observations.json) — JSON pointer `/unfixed_sequential_control`

<details>
<summary>Полное записанное наблюдение</summary>

```json
{
  "requests": 2,
  "both_normal_responses": true,
  "first_retained_before_next": true,
  "retained_connection_counts": [
    1,
    2
  ],
  "retained_sqlite_worker_counts": [
    1,
    2
  ],
  "in_transactions": [
    false,
    false
  ],
  "http_connections_after_client_closed": 0,
  "conclusion": "No immediate failure of one next ordinary request observed; not a capacity or long-term availability result"
}
```

</details>

## LG-REG-01

**Правило:** A failure before allocation must not create a connection.

**Граница:** Workflow/response iterator -&gt; owned resource

**Сценарий:** test_builder_error_does_not_allocate_connection

**Oracle:** The same regression assertion on original and locally patched code; retained before/after logs.

**Ограничения:** Bounded local fixture; individual results do not establish all ASGI disconnect or repeated-cancellation behavior.

[Исходная матрица](matrices/WORKFLOW-LIFECYCLE.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/red-unit.log)
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/green-unit.log)
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/observations.json) — JSON pointer `/regression/cases/0`
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/changes.patch)

<details>
<summary>Полное записанное наблюдение</summary>

```json
{
  "original": "passed",
  "local_patch": "passed"
}
```

</details>

## LG-REG-02

**Правило:** Covered workflow cancellation must release its owned connection.

**Граница:** Workflow/response iterator -&gt; owned resource

**Сценарий:** test_cancellation_releases_connection

**Oracle:** The same regression assertion on original and locally patched code; retained before/after logs.

**Ограничения:** Bounded local fixture; individual results do not establish all ASGI disconnect or repeated-cancellation behavior.

[Исходная матрица](matrices/WORKFLOW-LIFECYCLE.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/red-unit.log)
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/green-unit.log)
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/observations.json) — JSON pointer `/regression/cases/1`
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/changes.patch)

<details>
<summary>Полное записанное наблюдение</summary>

```json
{
  "original": "failed",
  "local_patch": "passed"
}
```

</details>

## LG-REG-03

**Правило:** Graph compilation failure must release an allocated connection.

**Граница:** Workflow/response iterator -&gt; owned resource

**Сценарий:** test_compile_error_releases_allocated_connection

**Oracle:** The same regression assertion on original and locally patched code; retained before/after logs.

**Ограничения:** Bounded local fixture; individual results do not establish all ASGI disconnect or repeated-cancellation behavior.

[Исходная матрица](matrices/WORKFLOW-LIFECYCLE.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/red-unit.log)
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/green-unit.log)
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/observations.json) — JSON pointer `/regression/cases/2`
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/changes.patch)

<details>
<summary>Полное записанное наблюдение</summary>

```json
{
  "original": "failed",
  "local_patch": "passed"
}
```

</details>

## LG-REG-04

**Правило:** Explicitly closing the stream must release the connection.

**Граница:** Workflow/response iterator -&gt; owned resource

**Сценарий:** test_explicit_stream_close_releases_connection

**Oracle:** The same regression assertion on original and locally patched code; retained before/after logs.

**Ограничения:** Bounded local fixture; individual results do not establish all ASGI disconnect or repeated-cancellation behavior.

[Исходная матрица](matrices/WORKFLOW-LIFECYCLE.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/red-unit.log)
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/green-unit.log)
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/observations.json) — JSON pointer `/regression/cases/3`
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/changes.patch)

<details>
<summary>Полное записанное наблюдение</summary>

```json
{
  "original": "failed",
  "local_patch": "passed"
}
```

</details>

## LG-REG-05

**Правило:** Close the inner graph iterator before closing its connection.

**Граница:** Workflow/response iterator -&gt; owned resource

**Сценарий:** test_inner_stream_closes_before_connection

**Oracle:** The same regression assertion on original and locally patched code; retained before/after logs.

**Ограничения:** Bounded local fixture; individual results do not establish all ASGI disconnect or repeated-cancellation behavior.

[Исходная матрица](matrices/WORKFLOW-LIFECYCLE.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/red-unit.log)
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/green-unit.log)
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/observations.json) — JSON pointer `/regression/cases/4`
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/changes.patch)

<details>
<summary>Полное записанное наблюдение</summary>

```json
{
  "original": "failed",
  "local_patch": "passed"
}
```

</details>

## LG-REG-06

**Правило:** Releasing a connection must preserve checkpoint interrupt/resume behavior.

**Граница:** Workflow/response iterator -&gt; owned resource

**Сценарий:** test_interrupt_can_resume_after_connection_is_closed

**Oracle:** The same regression assertion on original and locally patched code; retained before/after logs.

**Ограничения:** Bounded local fixture; individual results do not establish all ASGI disconnect or repeated-cancellation behavior.

[Исходная матрица](matrices/WORKFLOW-LIFECYCLE.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/red-unit.log)
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/green-unit.log)
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/observations.json) — JSON pointer `/regression/cases/5`
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/changes.patch)

<details>
<summary>Полное записанное наблюдение</summary>

```json
{
  "original": "failed",
  "local_patch": "passed"
}
```

</details>

## LG-REG-07

**Правило:** A node error must release the owned connection.

**Граница:** Workflow/response iterator -&gt; owned resource

**Сценарий:** test_node_error_releases_connection

**Oracle:** The same regression assertion on original and locally patched code; retained before/after logs.

**Ограничения:** Bounded local fixture; individual results do not establish all ASGI disconnect or repeated-cancellation behavior.

[Исходная матрица](matrices/WORKFLOW-LIFECYCLE.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/red-unit.log)
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/green-unit.log)
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/observations.json) — JSON pointer `/regression/cases/6`
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/changes.patch)

<details>
<summary>Полное записанное наблюдение</summary>

```json
{
  "original": "failed",
  "local_patch": "passed"
}
```

</details>

## LG-REG-08

**Правило:** Normal completion must release the connection.

**Граница:** Workflow/response iterator -&gt; owned resource

**Сценарий:** test_normal_completion_releases_connection

**Oracle:** The same regression assertion on original and locally patched code; retained before/after logs.

**Ограничения:** Bounded local fixture; individual results do not establish all ASGI disconnect or repeated-cancellation behavior.

[Исходная матрица](matrices/WORKFLOW-LIFECYCLE.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/red-unit.log)
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/green-unit.log)
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/observations.json) — JSON pointer `/regression/cases/7`
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/changes.patch)

<details>
<summary>Полное записанное наблюдение</summary>

```json
{
  "original": "failed",
  "local_patch": "passed"
}
```

</details>

## LG-REG-09

**Правило:** Closing the response iterator must close its workflow iterator.

**Граница:** Workflow/response iterator -&gt; owned resource

**Сценарий:** test_response_iterator_close_closes_workflow

**Oracle:** The same regression assertion on original and locally patched code; retained before/after logs.

**Ограничения:** Bounded local fixture; individual results do not establish all ASGI disconnect or repeated-cancellation behavior.

[Исходная матрица](matrices/WORKFLOW-LIFECYCLE.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/red-unit.log)
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/green-unit.log)
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/observations.json) — JSON pointer `/regression/cases/8`
- [Открыть запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/changes.patch)

<details>
<summary>Полное записанное наблюдение</summary>

```json
{
  "original": "failed",
  "local_patch": "passed"
}
```

</details>

## Обновление представления

```sh
python scripts/render_matrix_view.py
python scripts/render_matrix_view.py --check
```

Изменение этой страницы не меняет историческое evidence. Результат конкретного нового запуска ищи в его логе и артефактах.
