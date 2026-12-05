# Граф: правила и сценарии

[README](README.md) · [Матрицы](MATRICES.md)

🟢 **Обычный** — допустимое действие или штатное поведение. 🩷 **Отрицательный** — попытка нарушить правило, неверный ввод или отказ/прерывание.

**Цвет не показывает успех или баг.** Результат указан отдельно. ПЛАН означает, что выполнение не подтверждено; АНАЛИЗ КОДА — статическую запись; ТЕСТ В КОДЕ — наличие assertions без заявления о свежем запуске.

**Normal (green) / negative (pink) describe scenario kind, not pass/fail.** Planned branches are not executed coverage. Original evidence and CI scope remain unchanged.

[PNG](docs/assets/boundary-matrix-graph.png) · [SVG](docs/assets/boundary-matrix-graph.svg) · [Obsidian Canvas](docs/assets/boundary-matrix-graph.canvas?raw=true) · [ZIP](docs/assets/boundary-matrix-graph.zip?raw=true)

## Obsidian

Скачай ZIP и распакуй. В Obsidian выбери **Open folder as vault / Открыть папку как хранилище**, затем открой `boundary-matrix-graph.canvas`. Ветки и карточки можно двигать. Изменение расположения не меняет результаты. В Canvas использованы обычные текстовые карточки и связи; плагины не требуются.

## Правила и сценарии

| Раздел / правило | 🟢 Обычный | 🩷 Отрицательный | Записанный результат правила |
| --- | --- | --- | --- |
| HTTP-LIFECYCLE / [LG-HTTP](#lg-http) | Обычный HTTP-чат завершён; ресурсы освобождены<br>**ЗАПИСАНО** | Прерывание HTTP-чата до завершения<br>**ПЛАН · НЕ ПРОВЕРЕНО** | {"original": {"requests": 1, "status": 200, "normal_final_response": true, "active_request_tasks": 0, "app_close_calls": 0, "native_sql_usable": true, "worker_alive": true}, "local_patch": {"requests": 1, "status": 200, "normal_final_response": true, "app_close_counts_before_fixture_cleanup": [1], "native_connection_present": false, "native_sql_usable": false, "worker_alive": false, "release_assertion": true, "fixture_forced_closes": 0, "all_workers_stopped": true, "servers_stopped": true, "test_data_removed": true, "non_fixture_network_attempts": 0}} |
| HTTP-LIFECYCLE / [LG-NEXT-REQUEST](#lg-next-request) | Два обычных последовательных чата без нагрузки<br>**ЗАПИСАНО** | Повторные прерывания запросов<br>**ПЛАН · НЕ ПРОВЕРЕНО** | {"requests": 2, "both_normal_responses": true, "first_retained_before_next": true, "retained_connection_counts": [1, 2], "retained_sqlite_worker_counts": [1, 2], "in_transactions": [false, false], "http_connections_after_client_closed": 0, "conclusion": "No immediate failure of one next ordinary request observed; not a capacity or long-term availability result"} |
| WORKFLOW-LIFECYCLE / [LG-REG-01](#lg-reg-01) | Успешная сборка workflow<br>**ПЛАН · НЕ ПРОВЕРЕНО** | Ошибка builder до выделения соединения<br>**ЗАПИСАНО** | {"original": "passed", "local_patch": "passed"} |
| WORKFLOW-LIFECYCLE / [LG-REG-02](#lg-reg-02) | Обычное завершение workflow<br>**ПЛАН · НЕ ПРОВЕРЕНО** | Отмена workflow после выделения соединения<br>**ЗАПИСАНО** | {"original": "failed", "local_patch": "passed"} |
| WORKFLOW-LIFECYCLE / [LG-REG-03](#lg-reg-03) | Успешная компиляция графа<br>**ПЛАН · НЕ ПРОВЕРЕНО** | Ошибка компиляции после выделения соединения<br>**ЗАПИСАНО** | {"original": "failed", "local_patch": "passed"} |
| WORKFLOW-LIFECYCLE / [LG-REG-04](#lg-reg-04) | Явное закрытие потока освобождает соединение<br>**ЗАПИСАНО** | Исключение при явном закрытии потока<br>**ПЛАН · НЕ ПРОВЕРЕНО** | {"original": "failed", "local_patch": "passed"} |
| WORKFLOW-LIFECYCLE / [LG-REG-05](#lg-reg-05) | Внутренний поток закрыт до соединения<br>**ЗАПИСАНО** | Сбой внутреннего закрытия потока<br>**ПЛАН · НЕ ПРОВЕРЕНО** | {"original": "failed", "local_patch": "passed"} |
| WORKFLOW-LIFECYCLE / [LG-REG-06](#lg-reg-06) | Возобновление после контролируемого interrupt<br>**ЗАПИСАНО** | Повторная отмена при возобновлении<br>**ПЛАН · НЕ ПРОВЕРЕНО** | {"original": "failed", "local_patch": "passed"} |
| WORKFLOW-LIFECYCLE / [LG-REG-07](#lg-reg-07) | Узел workflow завершился штатно<br>**ПЛАН · НЕ ПРОВЕРЕНО** | Исключение внутри узла workflow<br>**ЗАПИСАНО** | {"original": "failed", "local_patch": "passed"} |
| WORKFLOW-LIFECYCLE / [LG-REG-08](#lg-reg-08) | Обычное завершение освобождает соединение<br>**ЗАПИСАНО** | Отмена на границе нормального завершения<br>**ПЛАН · НЕ ПРОВЕРЕНО** | {"original": "failed", "local_patch": "passed"} |
| WORKFLOW-LIFECYCLE / [LG-REG-09](#lg-reg-09) | Закрытие response iterator закрывает workflow<br>**ЗАПИСАНО** | Ошибка при закрытии response iterator<br>**ПЛАН · НЕ ПРОВЕРЕНО** | {"original": "failed", "local_patch": "passed"} |

## LG-HTTP

**Правило:** Finishing the chat must release resources owned by its workflow.

**Записанный результат / статус:** {"original": {"requests": 1, "status": 200, "normal_final_response": true, "active_request_tasks": 0, "app_close_calls": 0, "native_sql_usable": true, "worker_alive": true}, "local_patch": {"requests": 1, "status": 200, "normal_final_response": true, "app_close_counts_before_fixture_cleanup": [1], "native_connection_present": false, "native_sql_usable": false, "worker_alive": false, "release_assertion": true, "fixture_forced_closes": 0, "all_workers_stopped": true, "servers_stopped": true, "test_data_removed": true, "non_fixture_network_attempts": 0}}

[Исходная строка](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/d3831c96c49225155c892f0c84d4a559a0f5c368/matrices/boundaries.json)

### 🟢 Обычный

Обычный HTTP-чат завершён; ресурсы освобождены

**Ожидаем:** Владеющий ресурсом workflow освобождает его на указанном выходе.

**Основание:** ЗАПИСАНО

**Результат:** См. записанный результат правила и исходные ограничения: {"original": {"requests": 1, "status": 200, "normal_final_response": true, "active_request_tasks": 0, "app_close_calls": 0, "native_sql_usable": true, "worker_alive": true}, "local_patch": {"requests": 1, "status": 200, "normal_final_response": true, "app_close_counts_before_fixture_cleanup": [1], "native_connection_present": false, "native_sql_usable": false, "worker_alive": false, "release_assertion": true, "fixture_forced_closes": 0, "all_workers_stopped": true, "servers_stopped": true, "test_data_removed": true, "non_fixture_network_attempts": 0}}

- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/observations.json#/before_single_http)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/observations.json#/after_single_http)
### 🩷 Отрицательный

Прерывание HTTP-чата до завершения

**Ожидаем:** Владеющий ресурсом workflow освобождает его на указанном выходе.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.


**Ограничения:** No real-model, public-deployment or attacker-controlled availability test.

## LG-NEXT-REQUEST

**Правило:** The next ordinary request should still complete in this bounded control.

**Записанный результат / статус:** {"requests": 2, "both_normal_responses": true, "first_retained_before_next": true, "retained_connection_counts": [1, 2], "retained_sqlite_worker_counts": [1, 2], "in_transactions": [false, false], "http_connections_after_client_closed": 0, "conclusion": "No immediate failure of one next ordinary request observed; not a capacity or long-term availability result"}

[Исходная строка](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/d3831c96c49225155c892f0c84d4a559a0f5c368/matrices/boundaries.json)

### 🟢 Обычный

Два обычных последовательных чата без нагрузки

**Ожидаем:** Владеющий ресурсом workflow освобождает его на указанном выходе.

**Основание:** ЗАПИСАНО

**Результат:** См. записанный результат правила и исходные ограничения: {"requests": 2, "both_normal_responses": true, "first_retained_before_next": true, "retained_connection_counts": [1, 2], "retained_sqlite_worker_counts": [1, 2], "in_transactions": [false, false], "http_connections_after_client_closed": 0, "conclusion": "No immediate failure of one next ordinary request observed; not a capacity or long-term availability result"}

- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/observations.json#/unfixed_sequential_control)
### 🩷 Отрицательный

Повторные прерывания запросов

**Ожидаем:** Владеющий ресурсом workflow освобождает его на указанном выходе.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.


**Ограничения:** The count grew to two; no exhaustion threshold or outage was established.

## LG-REG-01

**Правило:** A failure before allocation must not create a connection.

**Записанный результат / статус:** {"original": "passed", "local_patch": "passed"}

[Исходная строка](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/d3831c96c49225155c892f0c84d4a559a0f5c368/matrices/boundaries.json)

### 🟢 Обычный

Успешная сборка workflow

**Ожидаем:** Владеющий ресурсом workflow освобождает его на указанном выходе.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.

### 🩷 Отрицательный

Ошибка builder до выделения соединения

**Ожидаем:** Владеющий ресурсом workflow освобождает его на указанном выходе.

**Основание:** ЗАПИСАНО

**Результат:** См. записанный результат правила и исходные ограничения: {"original": "passed", "local_patch": "passed"}

- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/red-unit.log)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/green-unit.log)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/observations.json#/regression/cases/0)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/changes.patch)

**Ограничения:** Bounded local fixture; individual results do not establish all ASGI disconnect or repeated-cancellation behavior.

## LG-REG-02

**Правило:** Covered workflow cancellation must release its owned connection.

**Записанный результат / статус:** {"original": "failed", "local_patch": "passed"}

[Исходная строка](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/d3831c96c49225155c892f0c84d4a559a0f5c368/matrices/boundaries.json)

### 🟢 Обычный

Обычное завершение workflow

**Ожидаем:** Владеющий ресурсом workflow освобождает его на указанном выходе.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.

### 🩷 Отрицательный

Отмена workflow после выделения соединения

**Ожидаем:** Владеющий ресурсом workflow освобождает его на указанном выходе.

**Основание:** ЗАПИСАНО

**Результат:** См. записанный результат правила и исходные ограничения: {"original": "failed", "local_patch": "passed"}

- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/red-unit.log)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/green-unit.log)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/observations.json#/regression/cases/1)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/changes.patch)

**Ограничения:** Bounded local fixture; individual results do not establish all ASGI disconnect or repeated-cancellation behavior.

## LG-REG-03

**Правило:** Graph compilation failure must release an allocated connection.

**Записанный результат / статус:** {"original": "failed", "local_patch": "passed"}

[Исходная строка](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/d3831c96c49225155c892f0c84d4a559a0f5c368/matrices/boundaries.json)

### 🟢 Обычный

Успешная компиляция графа

**Ожидаем:** Владеющий ресурсом workflow освобождает его на указанном выходе.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.

### 🩷 Отрицательный

Ошибка компиляции после выделения соединения

**Ожидаем:** Владеющий ресурсом workflow освобождает его на указанном выходе.

**Основание:** ЗАПИСАНО

**Результат:** См. записанный результат правила и исходные ограничения: {"original": "failed", "local_patch": "passed"}

- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/red-unit.log)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/green-unit.log)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/observations.json#/regression/cases/2)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/changes.patch)

**Ограничения:** Bounded local fixture; individual results do not establish all ASGI disconnect or repeated-cancellation behavior.

## LG-REG-04

**Правило:** Explicitly closing the stream must release the connection.

**Записанный результат / статус:** {"original": "failed", "local_patch": "passed"}

[Исходная строка](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/d3831c96c49225155c892f0c84d4a559a0f5c368/matrices/boundaries.json)

### 🟢 Обычный

Явное закрытие потока освобождает соединение

**Ожидаем:** Владеющий ресурсом workflow освобождает его на указанном выходе.

**Основание:** ЗАПИСАНО

**Результат:** См. записанный результат правила и исходные ограничения: {"original": "failed", "local_patch": "passed"}

- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/red-unit.log)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/green-unit.log)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/observations.json#/regression/cases/3)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/changes.patch)
### 🩷 Отрицательный

Исключение при явном закрытии потока

**Ожидаем:** Владеющий ресурсом workflow освобождает его на указанном выходе.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.


**Ограничения:** Bounded local fixture; individual results do not establish all ASGI disconnect or repeated-cancellation behavior.

## LG-REG-05

**Правило:** Close the inner graph iterator before closing its connection.

**Записанный результат / статус:** {"original": "failed", "local_patch": "passed"}

[Исходная строка](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/d3831c96c49225155c892f0c84d4a559a0f5c368/matrices/boundaries.json)

### 🟢 Обычный

Внутренний поток закрыт до соединения

**Ожидаем:** Владеющий ресурсом workflow освобождает его на указанном выходе.

**Основание:** ЗАПИСАНО

**Результат:** См. записанный результат правила и исходные ограничения: {"original": "failed", "local_patch": "passed"}

- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/red-unit.log)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/green-unit.log)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/observations.json#/regression/cases/4)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/changes.patch)
### 🩷 Отрицательный

Сбой внутреннего закрытия потока

**Ожидаем:** Владеющий ресурсом workflow освобождает его на указанном выходе.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.


**Ограничения:** Bounded local fixture; individual results do not establish all ASGI disconnect or repeated-cancellation behavior.

## LG-REG-06

**Правило:** Releasing a connection must preserve checkpoint interrupt/resume behavior.

**Записанный результат / статус:** {"original": "failed", "local_patch": "passed"}

[Исходная строка](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/d3831c96c49225155c892f0c84d4a559a0f5c368/matrices/boundaries.json)

### 🟢 Обычный

Возобновление после контролируемого interrupt

**Ожидаем:** Владеющий ресурсом workflow освобождает его на указанном выходе.

**Основание:** ЗАПИСАНО

**Результат:** См. записанный результат правила и исходные ограничения: {"original": "failed", "local_patch": "passed"}

- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/red-unit.log)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/green-unit.log)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/observations.json#/regression/cases/5)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/changes.patch)
### 🩷 Отрицательный

Повторная отмена при возобновлении

**Ожидаем:** Владеющий ресурсом workflow освобождает его на указанном выходе.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.


**Ограничения:** Bounded local fixture; individual results do not establish all ASGI disconnect or repeated-cancellation behavior.

## LG-REG-07

**Правило:** A node error must release the owned connection.

**Записанный результат / статус:** {"original": "failed", "local_patch": "passed"}

[Исходная строка](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/d3831c96c49225155c892f0c84d4a559a0f5c368/matrices/boundaries.json)

### 🟢 Обычный

Узел workflow завершился штатно

**Ожидаем:** Владеющий ресурсом workflow освобождает его на указанном выходе.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.

### 🩷 Отрицательный

Исключение внутри узла workflow

**Ожидаем:** Владеющий ресурсом workflow освобождает его на указанном выходе.

**Основание:** ЗАПИСАНО

**Результат:** См. записанный результат правила и исходные ограничения: {"original": "failed", "local_patch": "passed"}

- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/red-unit.log)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/green-unit.log)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/observations.json#/regression/cases/6)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/changes.patch)

**Ограничения:** Bounded local fixture; individual results do not establish all ASGI disconnect or repeated-cancellation behavior.

## LG-REG-08

**Правило:** Normal completion must release the connection.

**Записанный результат / статус:** {"original": "failed", "local_patch": "passed"}

[Исходная строка](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/d3831c96c49225155c892f0c84d4a559a0f5c368/matrices/boundaries.json)

### 🟢 Обычный

Обычное завершение освобождает соединение

**Ожидаем:** Владеющий ресурсом workflow освобождает его на указанном выходе.

**Основание:** ЗАПИСАНО

**Результат:** См. записанный результат правила и исходные ограничения: {"original": "failed", "local_patch": "passed"}

- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/red-unit.log)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/green-unit.log)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/observations.json#/regression/cases/7)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/changes.patch)
### 🩷 Отрицательный

Отмена на границе нормального завершения

**Ожидаем:** Владеющий ресурсом workflow освобождает его на указанном выходе.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.


**Ограничения:** Bounded local fixture; individual results do not establish all ASGI disconnect or repeated-cancellation behavior.

## LG-REG-09

**Правило:** Closing the response iterator must close its workflow iterator.

**Записанный результат / статус:** {"original": "failed", "local_patch": "passed"}

[Исходная строка](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/d3831c96c49225155c892f0c84d4a559a0f5c368/matrices/boundaries.json)

### 🟢 Обычный

Закрытие response iterator закрывает workflow

**Ожидаем:** Владеющий ресурсом workflow освобождает его на указанном выходе.

**Основание:** ЗАПИСАНО

**Результат:** См. записанный результат правила и исходные ограничения: {"original": "failed", "local_patch": "passed"}

- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/red-unit.log)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/green-unit.log)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/evidence/observations.json#/regression/cases/8)
- [Подтверждающая запись](https://github.com/Keedz1Off/learn-with-genai-resource-lifecycle-case-study/blob/59ea74ee36db31da912d2afbe49af924fcb83cdc/changes.patch)
### 🩷 Отрицательный

Ошибка при закрытии response iterator

**Ожидаем:** Владеющий ресурсом workflow освобождает его на указанном выходе.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.


**Ограничения:** Bounded local fixture; individual results do not establish all ASGI disconnect or repeated-cancellation behavior.

## Обновление

Источником представления служит `docs/graph-scenarios.json`. Исходные матрицы и исторические измерения при перерисовке не меняются.

```sh
python scripts/render_boundary_graph.py
python scripts/render_boundary_graph.py --check
```
