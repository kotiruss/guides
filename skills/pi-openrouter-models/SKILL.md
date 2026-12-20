---
name: pi-openrouter-models
description: Структура и содержание models.json для pi-агента при работе через OpenRouter: провайдер providers.openrouter, modelOverrides, compat.openRouterRouting, ловушка maxTokens против max_completion_tokens, прочие фильтры роутера и чек-лист добавления своей модели. Использовать при настройке моделей pi через OpenRouter.
---

**Дата актуальности данных: 2026-12-15.**
Всё ниже сверено с живыми источниками в этот день: схема `https://pi.dev/schemas/models.schema.json`,
каталог `https://pi.dev/docs/models`, эндпоинты `https://openrouter.ai/api/v1/models/<id>/endpoints`
и реальный ответ роутера OpenRouter (funnel из ошибки 404).

---

## 1. Куда класть файл

Используется **штатный файл pi-агента** — тот, который харнесс читает по умолчанию, без флагов и без
указания пути. На Windows это:

```
C:\Users\User\.pi\agent\models.json
```

Правится именно он. Не нужно заводить второй конфиг рядом с проектом, передавать путь аргументом
или подменять файл на лету: pi берёт стандартный `models.json` из своей папки агента, и всё, что
описано ниже, относится к нему.

## 2. Рабочий конфиг целиком

Полное содержимое `C:\Users\User\.pi\agent\models.json`:

```json
{
  "$schema": "https://pi.dev/schemas/models.schema.json",
  "providers": {
    "openrouter": {
      "compat": {
        "supportsStrictMode": false
      },
      "modelOverrides": {
        "deepseek/deepseek-v4.1-flash-1017": {
          "maxTokens": 131072,
          "compat": {
            "openRouterRouting": {
              "order": ["sail-research/fp4", "pareto-inference/fp8", "river"],
              "allow_fallbacks": false
            }
          }
        },
        "deepseek/deepseek-v4.1-flash-1214": {
          "maxTokens": 131072,
          "compat": {
            "openRouterRouting": {
              "order": ["fireworks/spot", "pareto-inference/fp8", "cohere/fp8"],
              "allow_fallbacks": false
            }
          }
        }
      }
    }
  }
}
```

Такой файл проходит схему pi и действительно выбирает провайдеров на стороне OpenRouter.
А вот без `maxTokens` он валиден по схеме, но падает в рантайме — об этом раздел 6.

---

## 3. Почему `providers.openrouter`, а не новый провайдер

`openrouter` — встроенный провайдер pi: `baseUrl` и `api` уже прописаны, `apiKey` берётся из окружения/логина.
Если объявить свой провайдер с `baseUrl: https://openrouter.ai/api/v1` вручную, pi перестанет узнавать его
как OpenRouter, и часть openrouter-специфичных веток поведения (включая отправку routing-объекта) может не сработать.
Поэтому правится существующий провайдер, а не создаётся копия.

`compat.supportsStrictMode: false` на уровне провайдера — общая для всех моделей OpenRouter настройка:
не отправлять strict-режим структурированного вывода, который поддерживают не все апстримы.

---

## 4. Почему настройки лежат в `modelOverrides`, а не в `models`

`modelOverrides` — это патч поверх уже известной pi модели. Ключ — **точный ID модели**, тот самый,
который уходит в поле `model` запроса к OpenRouter (`deepseek/deepseek-v4.1-flash-1017`).
Опечатка в ID = молчаливое отсутствие оверрайда: pi не падает, просто ничего не применяет.

Массив `models` нужен только для моделей, которых pi не знает; для известных моделей OpenRouter
он не нужен и легко приводит к дублю с расходящимися параметрами.

Доступные в `modelOverrides` поля (по схеме): `name`, `reasoning`, `thinkingLevelMap`, `input`,
`inputLimits`, `cost`, `promptCache`, `contextWindow`, `maxTokens`, `samplingParams`,
`samplingParamsByThinkingLevel`, `compat`.

---

## 5. Почему маршрутизация — в `compat.openRouterRouting`

`openRouterRouting` — единственное место в конфиге pi, откуда поля попадают в объект `provider`
тела запроса OpenRouter:

```json
{ "model": "deepseek/deepseek-v4.1-flash-1017",
  "provider": { "order": ["..."], "allow_fallbacks": false },
  "messages": [...] }
```

Поля из `samplingParams` уходят в тело как есть, но `provider` — не sampling-параметр; если положить
`order` в `samplingParams`, OpenRouter его просто проигнорирует. Поддерживаемые схемой ключи:
`allow_fallbacks`, `require_parameters`, `data_collection`, `zdr`, `enforce_distillable_text`,
`order`, `only`, `ignore` (и `quantizations`/`sort`/`max_price` в актуальной версии OpenRouter).

Что означает связка, использованная выше:

* `order` — список **тегов эндпоинтов**, а не имён компаний. В OpenRouter один провайдер может отдавать
  модель разными эндпоинтами, и тег уточняет вариант: `sail-research/fp4`, `pareto-inference/fp8`, `river`,
  `relace/prime`, `fireworks/spot`, `cohere/fp8`. Список тегов надо брать из
  `GET https://openrouter.ai/api/v1/models/<model-id>/endpoints` (поле `tag`), иначе легко написать
  «красивое» имя, которого не существует, и получить 404.
* `allow_fallbacks: false` превращает `order` из «предпочтения» в **жёсткий белый список**: только эти
  эндпоинты, никаких запасных. Именно поэтому любая причина, по которой они выпадают, даёт не деградацию,
  а полный отказ.

---

## 6. Главная ловушка: `maxTokens` против `max_completion_tokens`

pi отправляет в каждом запросе `max_tokens`. OpenRouter на шаге `Filter by Context Length` сравнивает
запрошенный максимум выхода с `max_completion_tokens` каждого эндпоинта и **выбрасывает все, у которых он меньше**.
С `allow_fallbacks: false` это фатально: белый список пустеет.

Реальный отказ (модель `1017`, `order` из трёх эндпоинтов, `max_tokens` = 943 718 — максимум модели):

```
404: No endpoints found for deepseek/deepseek-v4.1-flash-1017.
Every candidate endpoint was removed during routing:
  Filter by Tier Endpoint Rows removed fireworks/spot/flex, deepinfra/fp8/flex, fireworks/flex, fireworks/ultrafast
  Filter by Context Length removed cohere/fp8, tenstorrent/fp8, modelrun/fp4, pareto-inference/fp8,
    stepfun/fp8, baidu/fp8, sail-research/fp4/us, sail-research/fp4, streamlake/fp8, alibaba,
    deepinfra/fp8, reka, river, hyperbolic/fp8, siliconflow/fp8, venice/fp8, primeintellect,
    confidential-ai/fp8, baseten, baseten/fast
  Filter by Fallback removed relace/prime, wafer/us, ambient/fp4, ...
routing_funnel: Initial 63 -> Tier 59 -> Context 39 -> Fallback 0
```

Проверка по цифрам: выжили ровно 39 эндпоинтов, у всех `max_completion_tokens = 943 718`; все удалённые —
с 384 000 / 393 216 / 262 144 / 131 072 / 65 536. Все три эндпоинта из `order` были среди удалённых:

| модель | эндпоинт | context_length | max_completion_tokens |
|---|---|---|---|
| 1017 | sail-research/fp4 | 1 048 576 | 384 000 |
| 1017 | pareto-inference/fp8 | 1 048 576 | 131 072 |
| 1017 | river | 1 048 576 | 393 216 |
| 1214 | fireworks/spot | 1 048 576 | 943 718 |
| 1214 | pareto-inference/fp8 | 1 048 576 | 943 718 |
| 1214 | cohere/fp8 | 1 048 576 | 393 216 |

Отсюда правило:

```
maxTokens <= min(max_completion_tokens по всем эндпоинтам из order)
```

Для 1017 это 131 072 (ограничение `pareto-inference/fp8`), для 1214 — 393 216 (`cohere/fp8`).
Ставить «как у модели» 943 718 бессмысленно: это максимум самого сильного эндпоинта, а не твоего списка.

Дополнительно: `max_tokens` участвует и в проверке «prompt + max_tokens <= context_length».
При `max_tokens = 943 718` и контексте 1 048 576 под промпт остаётся ~104 000 токенов, так что
завышенный `maxTokens` ещё и режет доступный контекст.

---

## 7. Прочие фильтры, которые видно в funnel

* **Filter by Tier Endpoint Rows** — `flex` и `ultrafast` эндпоинты (`fireworks/spot/flex`,
  `deepinfra/fp8/flex`, `fireworks/ultrafast`) отбрасываются, если запрос явно не выбрал этот тир.
  Обычный `fireworks/spot` проходит. Если хочется flex/ultrafast — их надо запрашивать тиром,
  одного `order` мало.
* **Filter by Fallback** — работает только когда `allow_fallbacks: false`; удаляет всё, что не входит
  в `order`. При `true` эти эндпоинты остаются запасными, но тогда «выбор провайдера» перестаёт быть выбором.
* `data_collection`, `zdr`, `require_parameters` могут вырезать эндпоинты по политике/возможностям —
  они в funnel отображаются отдельными шагами.

---

## 8. Чек-лист для своей модели

1. Взять точный ID: `GET https://openrouter.ai/api/v1/models` → `data[].id`.
2. Взять теги и лимиты: `GET https://openrouter.ai/api/v1/models/<id>/endpoints` → `endpoints[].tag`,
   `endpoints[].context_length`, `endpoints[].max_completion_tokens`.
3. Собрать `order` из тегов (проверенных, не придуманных).
4. Посчитать `maxTokens` как минимум `max_completion_tokens` по выбранным тегам.
5. Вписать оверрайд в `modelOverrides` по точному ID, маршрутизацию — в `compat.openRouterRouting`.
6. `allow_fallbacks: false` — только если согласен на 404 вместо тихого ухода к другому провайдеру.
7. Проверить на живом запросе: если 404, читать `metadata.routing_funnel` в тексте ошибки —
   там по шагам видно, что именно выкинуло твои эндпоинты.

---

## 9. Границы применимости

* Проверено: схема pi, каталог моделей pi, эндпоинты и лимиты OpenRouter для `1017` и `1214`,
  сходимость funnel с таблицей лимитов.
* Не проверено запуском: реальные запросы к OpenRouter с ключом (в тексте ошибки выше — данные
  из ответа роутера, а не локальная симуляция). Значение `max_tokens = 943 718` выведено из funnel:
  фильтр по контексту оставил ровно эндпоинты с `max_completion_tokens = 943 718`.
* Числа (`max_completion_tokens`, набор эндпоинтов, теги) меняются: OpenRouter добавляет и убирает
  апстримы. Дата актуальности указана в начале файла — перед копированием конфига перепроверь пункт 8.2.
