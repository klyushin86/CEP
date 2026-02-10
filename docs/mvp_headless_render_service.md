# MVP: Headless Render Service для ITT VIDEOTEAM Resize Builder

## 1) Цель MVP

Сделать рабочий production-процесс, где продюсер задаёт ссылки Creative Hub и параметры сборки, а система без участия моушен-дизайнера:

1. скачивает исходники A/B из Creative Hub,
2. запускает сборку и рендер в After Effects через `$.global.RB_runFromCEP(opts)`,
3. загружает финальные mp4 обратно в Creative Hub.

Ключевой принцип: **Creative Hub знает только Backend/Playwright**, а **After Effects знает только локальные файлы**.

---

## 2) Структура папок Render Station

Ниже минимальная структура, чтобы можно было отлаживать и восстанавливаться после падений.

```text
D:\render-station\
  config\
    service.env
    om_templates.json
  inbox\
    queue\                # входящие job-файлы от backend
    processing\           # job, который взял watcher
    done\                 # успешные job + метаданные
    failed\               # упавшие job + reason
  workspace\
    <jobId>\
      input\
        A\                # распакованный A.zip
        B\                # распакованный B.zip
      mapped\             # нормализованные пути по размерам
      output\             # mp4 рендеры AE
      logs\
        backend.log
        ae_watcher.log
        ae_run.log
      ae_job.json
      ae_result.json
  drops\
    A\                    # временные загрузки из CH
    B\
  scripts\
    ResizeBuilder.jsx
    RB_headless_entry.jsx
```

### Почему так

- `inbox/queue -> processing -> done/failed` даёт простую и надёжную state-machine без БД в MVP.
- `workspace/<jobId>` изолирует каждый запуск и упрощает ретраи.
- `logs` внутри job-папки ускоряет разбор инцидентов.

---

## 3) Формат `ae_job.json` (MVP-контракт)

Это единственный контракт между Backend и AE watcher. Все пути локальные, абсолютные.

```json
{
  "jobId": "rb_2026_02_10_00123",
  "createdAt": "2026-02-10T12:15:01.512Z",
  "priority": "normal",

  "mode": "90",
  "lang": "EN",
  "prefix": "MOBA_S2",
  "finalName": "MOBA_S2_EN_90",

  "creativeHub": {
    "sourceAFolderUrl": "https://creative-hub/.../folderA",
    "sourceBFolderUrl": "https://creative-hub/.../folderB",
    "outputFolderUrl": "https://creative-hub/.../folderOUT"
  },

  "sizes": {
    "1080x1920": {
      "A": "D:\\render-station\\workspace\\rb_2026_02_10_00123\\mapped\\1080x1920\\A.mp4",
      "B": "D:\\render-station\\workspace\\rb_2026_02_10_00123\\mapped\\1080x1920\\B.mp4"
    },
    "1080x1080": {
      "A": "D:\\render-station\\workspace\\rb_2026_02_10_00123\\mapped\\1080x1080\\A.mp4",
      "B": "D:\\render-station\\workspace\\rb_2026_02_10_00123\\mapped\\1080x1080\\B.mp4"
    },
    "1080x1350": {
      "A": "D:\\render-station\\workspace\\rb_2026_02_10_00123\\mapped\\1080x1350\\A.mp4",
      "B": "D:\\render-station\\workspace\\rb_2026_02_10_00123\\mapped\\1080x1350\\B.mp4"
    },
    "1920x1080": {
      "A": "D:\\render-station\\workspace\\rb_2026_02_10_00123\\mapped\\1920x1080\\A.mp4",
      "B": "D:\\render-station\\workspace\\rb_2026_02_10_00123\\mapped\\1920x1080\\B.mp4"
    }
  },

  "render": {
    "fps": 60,
    "outputRoot": "D:\\render-station\\workspace\\rb_2026_02_10_00123\\output",
    "outputModuleTemplateBySize": {
      "1080x1920": "OM_H264_1080x1920",
      "1080x1080": "OM_H264_1080x1080",
      "1080x1350": "OM_H264_1080x1350",
      "1920x1080": "OM_H264_1920x1080"
    }
  },

  "headless": {
    "enabled": true,
    "suppressUI": true,
    "failOnMissingTemplate": true,
    "maxRenderMinutes": 45
  },

  "callbacks": {
    "resultFile": "D:\\render-station\\workspace\\rb_2026_02_10_00123\\ae_result.json"
  }
}
```

### Обязательные правила валидации

1. `mode ∈ {59, 90, 120, CUT}`.
2. Все 4 размера должны присутствовать.
3. Для каждого размера должен быть `A` и `B`.
4. Все входные файлы существуют до вызова AE.
5. `fps` только `60`.
6. `outputModuleTemplateBySize[*]` должен существовать в AE (иначе fail).

---

## 4) Минимальные правки `ResizeBuilder.jsx` для headless

Ниже не рефакторинг «всё переписать», а точечные изменения для безопасного MVP.

## 4.1 Добавить headless-обёртку входа

Сохранить текущий `$.global.RB_runFromCEP(opts)` как основной путь и расширить:

- принимать `opts.headless`;
- в headless-режиме не показывать `alert/confirm/prompt`;
- все ошибки возвращать структурированно в `ae_result.json`.

## 4.2 Ввести единый адаптер логирования

Минимум 3 функции:

- `RB_logInfo(msg)`
- `RB_logWarn(msg)`
- `RB_logError(msg)`

В UI-режиме можно дублировать в console/alert, в headless — только файл/консоль.

## 4.3 Fail-fast проверки до рендера

Перед импортом и постановкой в render queue:

- проверка `fps == 60`;
- проверка существования всех input-файлов;
- проверка доступности Output Module Template;
- проверка доступности output-папки на запись.

Если хоть один пункт не проходит — завершать job как `failed` без частичного рендера.

## 4.4 Отдельная entry-точка для watcher

Добавить `RB_headless_entry.jsx` (тонкий слой):

1. читает путь к `ae_job.json` из аргумента,
2. парсит json,
3. вызывает `$.global.RB_runFromCEP(opts)` c маппингом полей,
4. пишет `ae_result.json`.

Это позволяет не трогать CEP UI-слой и вызывать AE одинаково для всех job.

---

## 5) `ae_result.json` (ответ AE watcher/backend)

```json
{
  "jobId": "rb_2026_02_10_00123",
  "status": "ok",
  "startedAt": "2026-02-10T12:16:10.000Z",
  "finishedAt": "2026-02-10T12:23:41.000Z",
  "durationSec": 451,
  "outputs": {
    "1080x1920": "D:\\render-station\\workspace\\rb_2026_02_10_00123\\output\\MOBA_S2_EN_90_1080x1920.mp4",
    "1080x1080": "D:\\render-station\\workspace\\rb_2026_02_10_00123\\output\\MOBA_S2_EN_90_1080x1080.mp4",
    "1080x1350": "D:\\render-station\\workspace\\rb_2026_02_10_00123\\output\\MOBA_S2_EN_90_1080x1350.mp4",
    "1920x1080": "D:\\render-station\\workspace\\rb_2026_02_10_00123\\output\\MOBA_S2_EN_90_1920x1080.mp4"
  },
  "warnings": [],
  "error": null
}
```

Если ошибка:

```json
{
  "jobId": "rb_2026_02_10_00123",
  "status": "failed",
  "error": {
    "code": "OM_TEMPLATE_NOT_FOUND",
    "message": "Output Module Template OM_H264_1080x1350 not found",
    "stage": "preflight"
  }
}
```

---

## 6) AE watcher: логика MVP (без UI)

Watcher — отдельный процесс на Render Station, который работает в цикле.

1. Берёт следующий `*.json` из `inbox/queue`.
2. Атомарно переносит в `inbox/processing`.
3. Валидирует схему `ae_job.json`.
4. Запускает AE-скрипт `RB_headless_entry.jsx` с путём к job.
5. Ждёт `ae_result.json` или timeout.
6. Если `status=ok`:
   - проверяет наличие всех 4 mp4;
   - передаёт backend сигнал для upload через Playwright.
7. Если `failed`/timeout:
   - пишет reason,
   - переносит job в `inbox/failed`.
8. После успешного upload — переносит job в `inbox/done`.

### Критичные детали надёжности

- **Lock-файл на job**: исключить двойной запуск.
- **Heartbeat watcher** (файл с timestamp): быстрый health-check.
- **Idempotency key = jobId**: повторная обработка не должна плодить дубликаты upload.
- **Жёсткий timeout на рендер** и корректный kill/cleanup.

---

## 7) Orchestration с Creative Hub (через Playwright)

В MVP разделить на 3 последовательных шага:

1. `downloadInputs(job)`
   - логин сервис-аккаунтом,
   - открыть A folder URL и B folder URL,
   - выбрать 4 файла в каждой папке,
   - нажать Download,
   - получить `A.zip` и `B.zip`.
2. `runAE(job)`
   - распаковка,
   - маппинг по размерам,
   - генерация `ae_job.json`,
   - постановка в очередь watcher.
3. `uploadOutputs(job)`
   - открыть output folder URL,
   - загрузить 4 mp4,
   - подтвердить завершение job для продюсера.

Важно: все шаги логируют URL, имена файлов и контрольные размеры (без чувствительных токенов).

---

## 8) CUT-режим в MVP

Чтобы избежать неоднозначности на старте:

- `CUT` в `ae_job.json` проходит тем же пайплайном, что и другие режимы;
- различие только в `opts.mode` и внутренней логике `ResizeBuilder.jsx`;
- вход/выход всегда те же 4 размера и те же правила output template.

---

## 9) Что нужно сделать первым спринтом (практично)

1. Зафиксировать JSON-схему `ae_job.json` + валидатор.
2. Добавить `RB_headless_entry.jsx` и минимальные headless-правки в `ResizeBuilder.jsx`.
3. Поднять watcher с `queue/processing/done/failed` и timeout-логикой.
4. Сделать Playwright-сценарии download/upload под сервис-аккаунт.
5. Сквозной e2e на 1 job (mode=59), затем на 90/120/CUT.

Результат этого этапа: продюсер может дать 3 ссылки + параметры и получить готовые mp4 в нужной папке Creative Hub без участия дизайнера.
