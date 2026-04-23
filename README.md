# Baseline: локальная генерация Lua для MWS Octapi (Ollama + FastAPI)

Минимально полный цикл для хакатона: **уточнение → RAG-сниппеты → Ollama → извлечение ```lua → luac → reflexion (второй проход при необходимости)**. Все данные обрабатываются внутри ваших контейнеров; внешние AI API не используются.

**Подробное описание работы, API, сценариев и ограничений:** [INFO.md](INFO.md).  
**Материалы для жюри (summary, слайды, демо, схемы):** [docs/jury/](docs/jury/).  
**Спецификация интерфейса (freeze):** [docs/jury/INTERFACE_SPEC.md](docs/jury/INTERFACE_SPEC.md).  
**Инструкция запуска интерфейса:** [docs/jury/INTERFACE_RUN.md](docs/jury/INTERFACE_RUN.md).  
**Пакет передачи (handoff):** [docs/jury/HANDOFF_PACKAGE.md](docs/jury/HANDOFF_PACKAGE.md).  
**Состав релизного архива:** [docs/release/RELEASE_CONTENTS.md](docs/release/RELEASE_CONTENTS.md).  
**Чеклист команд (freeze / strict / eval / GPU):** [docs/jury/HACKATHON_CHECKLIST.md](docs/jury/HACKATHON_CHECKLIST.md).  
**Эксплуатация и масштабирование:** [docs/jury/OPERATIONS_AND_SCALING.md](docs/jury/OPERATIONS_AND_SCALING.md).  
**Память (диск / VRAM), volumes и операционные проверки:** [docs/jury/MEMORY_AND_RUNTIME_CHECKS.md](docs/jury/MEMORY_AND_RUNTIME_CHECKS.md).  
**Прогоны top_k / timeout (таблицы):** [docs/jury/EMPIRICAL_RUNBOOK.md](docs/jury/EMPIRICAL_RUNBOOK.md).
**Архитектура + бенчмарк для защиты:** [docs/jury/ARCHITECTURE_AND_BENCHMARK.md](docs/jury/ARCHITECTURE_AND_BENCHMARK.md).
**Полный свод решения (one-pager для команды/защиты):** [docs/jury/SOLUTION_FULL_OVERVIEW.md](docs/jury/SOLUTION_FULL_OVERVIEW.md).

Интерфейс `LocalScript` зафиксирован в режиме freeze: без расширения scope и без изменений ядра API/LLM-пайплайна; документы выше используются как источник для демонстрации и передачи коллегам.

## Final strict results (submission)

Актуальные финальные strict-артефакты:

- `artifacts/eval_live/heavy_four_strict_after.json` -> **4/4 success**
- `artifacts/eval_live/report_hackathon_strict_after.json` -> **18 cases: success=17, needs_clarification=1, transport_failed_case_ids=[]**

Ключевые метрики полного strict eval:

- `success_rate = 1.0`
- `syntax_ok_rate = 1.0`
- `clarification_count = 1` (ожидаемый `ambiguous_short`)
- `fallback_used_count = 0`

Исторические отчёты (например `report_freeze_2026-04-13.json`, `heavy_four_after.json`) сохранены для трассировки эволюции и сравнения, но не являются submission-baseline.

## Структура

- `docker-compose.yml` — сервисы `ollama` (по умолчанию **CPU**), одноразовый **`ollama-pull`** (авто-`pull` моделей) и **`api`** (FastAPI).
- `docker-compose.hackathon.yml` — **строгий проверочный** профиль хакатона (`num_predict=256`, см. раздел ниже); подключается вторым файлом к `docker-compose.yml`.
- `docker-compose.gpu.yml` — опционально: отдать Ollama **GPU** (NVIDIA).
- `.env.hackathon.example` — пример env для строгого профиля (дублирует ключевые лимиты из override).
- `scripts/ollama_pull_models.sh` — bootstrap моделей для compose (монтируется в `ollama-pull`).
- `scripts/vendor-entry.js` + `scripts/build-vendor.mjs` — локальный бандл фронтенд-зависимостей редактора (`api/static/vendor/app-vendor.js`) без CDN.
- `api/` — приложение: `main.py`, `orchestrator.py`, `prompts.py`, `retriever.py`, `validator.py`, `docs_snippets.json`, **`knowledge/`** (manifest + `chunks.jsonl` + `raw/` для будущих PDF/текстов), каталог `api/wheels/` (для опциональных wheel’ей при сборке).
- `scripts/ingest_knowledge.py` — проверка и сводка корпуса (`python scripts/ingest_knowledge.py --by-source`).
- `scripts/ingest_official.py` — PDF + OpenAPI zip из `api/knowledge/raw/organizers/` → `knowledge/chunks.official.jsonl` (опционально; см. `scripts/requirements-official.txt` для PDF).
- `tests/` — `test_cases.json`, `run_eval.py`, `run_heavy_four.py` для самопроверки.
- `docs/jury/` — краткий technical summary, слайды для презентации, сценарий демо, диаграммы (для жюри).

## Final evaluated configuration (freeze)

Текущие **дефолты репозитория** для повседневной работы и воспроизведения freeze (**`OLLAMA_NUM_PREDICT=288`**) — см. таблицу. Закоммиченные отчёты **`artifacts/eval_live/heavy_four_after.json`** и **`report_freeze_2026-04-13.json`** сняты при **`OLLAMA_NUM_PREDICT=288`** и **`OLLAMA_HTTP_TIMEOUT_S=220`** (это видно в `diagnostics` внутри JSON); при **`240`** с повторным прогоном метрики могут незначительно отличаться (обычно меньше `ReadTimeout`).

**`OLLAMA_HTTP_TIMEOUT_S`:** единый дефолт в **`docker-compose.yml`** и **`.env.example`** — **240 с**. Обоснование: один HTTP-вызов `api` → Ollama; при reflexion подряд идут **два** таких вызова; на CPU/GPU пиковая длительность непредсказуема. Запас **240** снижает обрывы по таймауту для **любого** долгого ответа, без привязки к конкретному id кейса (не «подгонка под тест»).

| Параметр | Значение |
|----------|-----------|
| `MODEL_NAME` | `qwen2.5-coder:7b` |
| `FALLBACK_MODEL` | `deepseek-coder:6.7b` |
| `RETRIEVAL_TOP_K` | `4` |
| `OLLAMA_NUM_PREDICT` | `288` |
| `CONTEXT_SIZE` (`num_ctx`) | `4096` |
| `GENERATION_COMPACT_PLAN` | `1` (короче план перед ```lua; см. `prompts.py`) |
| `OLLAMA_HTTP_TIMEOUT_S` | **`240`** |
| `OLLAMA_NUM_PARALLEL` (сервис **ollama**) | **`1`** (см. [документацию Ollama](https://github.com/ollama/ollama)) |
| Eval / httpx (`run_eval.py`, `run_heavy_four.py`) | **`--timeout 720`** (секунд на один кейс) |

Значения по умолчанию заданы в **`docker-compose.yml`** (сервисы `api` и `ollama` → `environment`) и продублированы в **`.env.example`**. При необходимости переопределите через `.env` в корне (Compose подхватывает переменные окружения хоста для подстановки в YAML).

### Строгий проверочный режим хакатона (`num_predict=256`)

Параметры инференса **`num_ctx` / `num_predict`** задаются **в коде** `api/orchestrator.py` при вызове `POST …/api/generate`: `options.num_ctx` ← `CONTEXT_SIZE`, `options.num_predict` ← `OLLAMA_NUM_PREDICT` (переменные окружения контейнера `api`).

Для совпадения с проверкой организаторов (**`num_ctx=4096`**, **`num_predict=256`**, один параллельный запрос на модель) используйте второй compose-файл:

```bash
docker compose -f docker-compose.yml -f docker-compose.hackathon.yml up --build
```

В **`docker-compose.hackathon.yml`** явно выставлены: `api`: `CONTEXT_SIZE=4096`, `OLLAMA_NUM_PREDICT=256`, `OLLAMA_HTTP_TIMEOUT_S=240`; `ollama`: `OLLAMA_NUM_PARALLEL=1`.

**Batch:** отдельного параметра «batch» в HTTP API этого сервиса нет; один запрос клиента → один нестриминговый вызов Ollama (`stream: false`). Микробатчинг на стороне сервера Ollama управляется внутренностями рантайма и не выставляется из репозитория.

Перезапустите стек после смены профиля. Команды smoke / heavy four / полный eval / GPU — в **[docs/jury/HACKATHON_CHECKLIST.md](docs/jury/HACKATHON_CHECKLIST.md)**.

## Reproducible startup

1. Установите **Docker Desktop** (или Engine + Compose **v2.20+**).
2. Из корня репозитория:

   ```bash
   npm install
   npm run build:vendor
   cp .env.example .env   # рекомендуется: задаёт COMPOSE_PROJECT_NAME=localscript и прочие дефолты
   docker compose up --build
   ```

   ```powershell
   # Windows: устойчивый запуск с ретраями pull (лечит TLS handshake timeout)
   powershell -ExecutionPolicy Bypass -File .\scripts\compose_up_retry.ps1
   ```

3. Дождитесь **`lua-gen-api`** в статусе **healthy** (`docker compose ps`).
4. Первый старт: загрузка моделей в volume (**ollama-pull**) может занимать **десятки минут** (размер моделей + сеть); повторный запуск с тем же volume обычно **намного быстрее**, т.к. `ollama pull` идемпотентен.

### Операционный цикл (кратко)

| Ситуация | Команда |
|----------|---------|
| **Первый запуск / смена Dockerfile `api`** | `docker compose up --build` (или `compose_up_retry.ps1` на Windows) |
| **Повторный запуск** (код не меняли, образы есть) | `docker compose up -d` |
| **Только пересобрать и поднять `api`** | `docker compose up -d --build api` |
| **Диагностика: compose, volumes, `ollama list`, `/ready`** | `scripts/compose_diagnostics.ps1` или `scripts/compose_diagnostics.sh` |
| **Проверить, что модели на месте** | `scripts/check_ollama_models.ps1` или `scripts/check_ollama_models.sh` |
| **Подсказки по командам** | `scripts/compose_start_helper.ps1` или `scripts/compose_start_helper.sh` |

**Имя проекта Compose** зафиксировано в **`docker-compose.yml`** (`name: localscript`), плюс в **`.env.example`** — **`COMPOSE_PROJECT_NAME=localscript`**. Так Docker не создаёт новый volume при каждой распаковке в папку с другим именем (иначе кажется, что модели «скачиваются заново»). Подробности и разделение диск / VRAM — **[MEMORY_AND_RUNTIME_CHECKS.md](docs/jury/MEMORY_AND_RUNTIME_CHECKS.md)**.

**Не использовать без необходимости:** `docker compose down -v` — ключ **`-v`** удаляет именованные volumes проекта (**`localscript_ollama_data`**, whoosh и т.д.), после чего следующий `up` снова выполнит полный **`ollama pull`**.

## Smoke test commands

После **healthy** для `api`:

**Bash** (на Windows для `curl` к `127.0.0.1` предпочтительно `curl.exe` и при проблемах с прокси: `--noproxy "*"`):

```bash
curl -sS http://127.0.0.1:8000/health
curl -sS -w "\nHTTP %{http_code}\n" http://127.0.0.1:8000/ready
curl -sS http://127.0.0.1:8000/models
curl -sS -X POST http://127.0.0.1:8000/generate \
  -H "Content-Type: application/json" \
  -d '{"prompt":"верни значение wf.vars.userName","context":null}'
```

**PowerShell:**

```powershell
Invoke-RestMethod http://127.0.0.1:8000/health
(Invoke-WebRequest http://127.0.0.1:8000/ready -UseBasicParsing).StatusCode
Invoke-RestMethod http://127.0.0.1:8000/models
$body = '{"prompt":"верни значение wf.vars.userName","context":null}'
Invoke-RestMethod http://127.0.0.1:8000/generate -Method Post -Body $body -ContentType "application/json"
```

Ожидания: `/health` → `200` и `{"ok":true}`; `/ready` → `200` и `"ready": true` при доступных моделях; `/generate` → `success` и `validation.syntax_ok: true` для примера выше.

## Eval commands

Из корня, на хосте с Python 3 (зависимости: `pip install -r tests/requirements.txt`):

```bash
# Полный набор кейсов (рекомендуемый timeout на кейс — 720 с)
python -u tests/run_eval.py --base-url http://127.0.0.1:8000 --timeout 720 --output artifacts/eval_live/report.json --label my_run

# Четыре «тяжёлых» кейса (repair_heavy + retrieval_iso_date), с diagnostics в ответе
python -u tests/run_heavy_four.py --base-url http://127.0.0.1:8000 --timeout 720 --output artifacts/eval_live/heavy_four_after.json
```

На Windows `httpx` в скриптах использует **`trust_env=False`**, чтобы системный HTTP(S)_PROXY не ломал запросы к `127.0.0.1`.

## Known limitations

- **Инференс на CPU** может занимать **минуты** на запрос; при коротком read-timeout к Ollama возможен **`ReadTimeout`** (два подряд таймаута primary+fallback дают порядка **2 × OLLAMA_HTTP_TIMEOUT_S** секунд до ответа API с ошибкой). Текущий дефолт в compose: **240 с** на один HTTP-вызов к Ollama; eval — **720 с** на кейс.
- На полном eval (артефакты при **220 с** на вызов) один кейс (**`loop_sum_numbers`**) дал **`ReadTimeout`** — **недетерминизм** нагрузки/очереди Ollama; при повторе может пройти. Текущий дефолт **240 с** — общий запас на длинную генерацию.
- **Уточнение (`needs_clarification`)** — эвристика по длине и ключевым словам; ложные срабатывания возможны при очень общих формулировках без доменных терминов.
- **Lua 5.5 (`luac`)** в контейнере **api** (сборка из официального исходника lua.org, см. `api/Dockerfile`) — соответствует целевой версии хакатона; оставшийся зазор возможен только по доменным отличиям Octapi; валидатор даёт **warnings** по неинициализированным чтениям `wf.vars.*`.
- **Reflexion** (второй вызов LLM) запускается только если после первого прохода **`syntax_ok`** ложен; при успешном первом проходе `iterations` остаётся **1**.
- Внешние облачные LLM API **не** используются — только **Ollama** внутри Docker.

## Docker Desktop — основной сценарий запуска

Цель: **одна команда** из корня репозитория после **запущенного Docker Desktop** (демон Linux engine активен). Не используйте для сдачи обход через uvicorn на хосте или Ollama вне Docker — только `docker compose`.

### Требования

- **Docker Desktop** (или Docker Engine + Compose plugin **v2.20+**) с поддержкой `depends_on: condition: service_completed_successfully`. В старых плагинах `docker compose` может ругаться на это условие — обновите Docker Desktop.
- **GPU не обязателен**: по умолчанию Ollama в контейнере на **CPU**.
- Для **NVIDIA** (если драйвер и Docker видят GPU):

  ```bash
  docker compose -f docker-compose.yml -f docker-compose.gpu.yml up --build
  ```

  Строгий профиль хакатона **с GPU**:  
  `docker compose -f docker-compose.yml -f docker-compose.hackathon.yml -f docker-compose.gpu.yml up --build`

  Ошибка `nvidia-container-cli ... no adapters` означает, что GPU-профиль не подходит — запускайте только `docker compose.yml`.

### Одна основная команда

```bash
cp .env.example .env   # опционально; дефолты в compose уже совпадают с .env.example
docker compose up --build
```

```powershell
# Рекомендуется на Windows при нестабильной сети/DPI к Docker Hub
powershell -ExecutionPolicy Bypass -File .\scripts\compose_up_retry.ps1
```

Цепочка старта:

1. **`ollama`** — демон и volume `ollama_data`; **healthcheck** ждёт, пока `ollama list` внутри контейнера успешен.
2. **`ollama-pull`** (одноразовый) — после `service_healthy` у `ollama` выполняет `ollama pull` для **MODEL_NAME** (`qwen2.5-coder:7b`) и **FALLBACK_MODEL** (`deepseek-coder:6.7b`). Скрипт с хоста копируется в `/tmp` и очищается от **CRLF** (Windows), чтобы не ломать `sh`.
3. **`api`** — стартует **только** если `ollama-pull` завершился **успешно** (`service_completed_successfully`). В контейнере **`OLLAMA_BASE_URL=http://ollama:11434`** (имя сервиса в compose-сети).

Первый старт может долго идти на шаге **pull** (гигабайты в volume). В логах ищите строки **`[ollama-pull] READY:`** или **`ERROR:`**.

Если видите `failed to copy ... net/http: TLS handshake timeout`, используйте `scripts/compose_up_retry.ps1`: он делает несколько попыток `docker compose pull ollama`, затем запускает `docker compose up --build --pull never`.

### Логи и состояние

```bash
docker compose ps
docker compose logs -f ollama
docker compose logs -f ollama-pull
docker compose logs -f api
```

У контейнера **`lua-gen-api`** настроен **healthcheck** на `GET /ready` внутри контейнера: в `docker compose ps` статус **healthy** означает, что Ollama доступен с точки зрения API и в каталоге есть хотя бы одна из двух моделей.

### Проверка readiness и контракта API

Базовые команды — в разделе **[Smoke test commands](#smoke-test-commands)** выше. Ожидания по кодам ответа и полям — в разделе **[API](#api)** ниже.

### Если с хоста `127.0.0.1:8000/ready` или `/generate` «ломаются», а `docker compose ps` показывает **healthy**

Иногда **Docker Desktop (Windows)** на опубликованном порту отдаёт нестабильный путь к контейнеру, тогда `/health` с хоста может быть **200**, а вызовы, идущие в Ollama, — ошибочно **503**. Проверка «как у жюри внутри сети compose»:

```bash
docker network ls   # сеть проекта: localscript_default (имя проекта задано в compose)
docker run --rm --network localscript_default curlimages/curl:8.5.0 -sS http://api:8000/ready
```

Там должен быть **200** и `"ready":true`. Одноразовый smoke `POST /generate` из контейнера API:

```bash
docker exec lua-gen-api python -c "import urllib.request,json; b=json.dumps({'prompt':'верни значение wf.vars.userName','context':None}).encode(); r=urllib.request.Request('http://127.0.0.1:8000/generate',data=b,headers={'Content-Type':'application/json'},method='POST'); print(urllib.request.urlopen(r,timeout=720).read().decode()[:500])"
```

### Если `service_completed_successfully` не поддерживается

Обновите **Docker Desktop / Compose plugin**. Временный обход:

```bash
docker compose up ollama -d
# дождитесь healthy
docker compose run --rm ollama-pull
docker compose up api -d --build
```

## Если `docker compose build` падает с SSL / PyPI (`SSLEOFError`, `EOF occurred in violation of protocol`)

Это не баг приложения: **внутри сборки контейнера** не удаётся установить TLS-сессию с хостом индекса пакетов (часто из‑за антивируса, DPI, корпоративного прокси, VPN или нестабильного канала).

**Вариант A (предпочтительно): wheel на хосте, сборка без интернета в pip**

1. Установите Python 3.11+ на Windows и в корне проекта выполните:

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\scripts\download_wheels.ps1
   ```

2. В каталоге `api/wheels/` появятся файлы `*.whl` (рядом с закоммиченным `wheels/.gitkeep`). Затем:

   ```powershell
   docker compose build --no-cache api
   ```

   Скрипт `api/install-deps.sh` при наличии любого `*.whl` в `api/wheels/` ставит зависимости **только из этой папки** (PyPI внутри build не нужен). Без wheel’ей папка всё равно есть — сборка не падает на `COPY wheels/`.

**Вариант B: другое зеркало PyPI**

В `.env` (скопируйте из `.env.example`) задайте, например:

```env
PIP_INDEX_URL=https://mirrors.aliyun.com/pypi/simple/
```

или попробуйте другой доступный вам mirror, затем `docker compose build`.

**Вариант C:** временно отключите VPN / смените сеть; в Docker Desktop проверьте **DNS** (иногда помогает `8.8.8.8` в настройках).

Не используйте `PYTHONHTTPSVERIFY=0`: это **не** чинит pip и ослабляет безопасность.

## Переменные окружения (`api`)

Таблица ниже совпадает с **freeze** в `docker-compose.yml` и `.env.example` (см. также [Final evaluated configuration](#final-evaluated-configuration-freeze)).

| Переменная | Значение по умолчанию (freeze) |
|------------|--------------------------------|
| `OLLAMA_BASE_URL` | `http://ollama:11434` |
| `MODEL_NAME` | `qwen2.5-coder:7b` |
| `FALLBACK_MODEL` | `deepseek-coder:6.7b` |
| `CONTEXT_SIZE` | `4096` |
| `OLLAMA_NUM_PREDICT` | `288` |
| `RETRIEVAL_TOP_K` | `4` |
| `GENERATION_COMPACT_PLAN` | `1` |
| `OLLAMA_HTTP_TIMEOUT_S` | `240` |
| `RETRIEVAL_DEBUG` | пусто / `1` — при `1` в ответе `POST /generate` добавляется `retrieval_debug` |

Запрос к Ollama: `POST /api/generate`, `stream: false`, `options`: `num_ctx=CONTEXT_SIZE`, `num_predict=OLLAMA_NUM_PREDICT`. Таймаут чтения ответа Ollama — **`OLLAMA_HTTP_TIMEOUT_S`** (секунд), см. `api/orchestrator.py`.

## API

### `GET /ready`

Проверка **готовности к генерации**: доступен ли Ollama по `OLLAMA_BASE_URL`, есть ли в каталоге хотя бы одна из моделей `MODEL_NAME` / `FALLBACK_MODEL`.  
Ответ **200** с `"ready": true` или **503** с полем `detail` / флагами `primary_available`, `fallback_available`.

### `GET /models`

Имена **`MODEL_NAME`** / **`FALLBACK_MODEL`** и `OLLAMA_BASE_URL` из env плюс краткое описание политики fallback (без запроса к Ollama).

### `GET /retrieve/debug`

Проверка **retrieval** без LLM: query-параметры **`q`** и опционально **`extra`**. Возвращает выбранные чанки (`chunks`), итоговую строку для промпта (`formatted`), токены запроса (`query_terms`).

### `POST /generate`

**Запрос** (`application/json`):

```json
{
  "prompt": "верни значение wf.vars.userName",
  "context": { "previous_code": "..." }
}
```

**Ответ:**

```json
{
  "status": "success",
  "code": "return wf.vars.userName",
  "clarifying_question": "",
  "message": "",
  "validation": {
    "syntax_ok": true,
    "errors": []
  },
  "iterations": 1
}
```

При успехе ожидайте `status: success`, непустой `code` и `validation.syntax_ok: true`. Если `status: error`, смотрите поле **`message`** и `validation.errors` (в PowerShell массив часто показывается как `System.Object[]` — выполните `$r.validation.errors` или `$r | ConvertTo-Json -Depth 6`).

Дополнительные поля ответа (опционально, `null` если не применимо): **`used_model`** — модель **первого** успешного вызова generate; **`fallback_used`**, **`fallback_reason`** — переход на `FALLBACK_MODEL` только при **инфраструктурной** ошибке основной модели (не из‑за `luac` или отсутствия ```lua). **`first_pass_syntax_ok`**, **`reflexion_applied`** — итог первой валидации и факт второго прохода (reflexion). При `include_diagnostics: true` в теле запроса — поле **`diagnostics`** (размеры промптов, этапы, см. `orchestrator.py`).

- `status`: `success` | `needs_clarification` | `error`
- `iterations`: `1` если один вызов Ollama на основной путь; `2` если выполнен **reflexion** (второй вызов при `syntax_ok=false` после первого прохода).
- `validation.errors` содержит и жёсткие ошибки, и предупреждения (например про `wf.vars` без инициализации).

### Поведение оркестратора (кратко)

1. **Режим правки**: в тексте есть маркеры правки (напр. «допиши» / «исправь» / «измени» / «доработай» или инфинитивы, плюс `fix`/`edit`/`modify`/`update` как отдельные англ. слова) и в `context` передан предыдущий код — уточнение по длине/ключевым словам не блокирует генерацию.
2. **Уточнение**: нет терминов предметной области (`wf.vars`, `массив`, `Lua`, …) **и** запрос короче 15 слов — отдельный вызов модели, `needs_clarification`.
3. **RAG / knowledge**: `knowledge/chunks.jsonl` + `docs_snippets.json`, ранжирование **BM25 (Whoosh)** + бонус за ключевые слова, top‑`RETRIEVAL_TOP_K` чанков в системный промпт (см. `GET /retrieve/debug`).
4. **Валидация**: `luac -p -` (**Lua 5.5** в образе `api`); для однострочных «выражений как результат» — вариант с ведущим `return`. В ответе: **`validation.hard_errors` / `warnings` / `hints`** и плоское **`validation.errors`**. Доменные правила: запреты опасных вызовов; **`wf.<поле>`** не из `vars`/`initVariables` — **warning**, кроме явного **denylist** в `validator.py` → **hard**. Плюс эвристики `_utils.array`, `require`, `return`, анти-паттерны.
5. **Reflexion**: при **`syntax_ok=false`** после первого прохода — второй вызов той же политикой моделей с промптом самопроверки (`REVIEW_REFLEXION_PROMPT_TEMPLATE`); максимум **два** вызова LLM на успешном пути. Не путать с fallback модели (fallback только при сетевых/инфра ошибках первого HTTP к Ollama).

## VRAM и параметры

- Целевая модель: **qwen2.5-coder:7b**; при сбое основной — **deepseek-coder:6.7b**.
- Параметры инференса в запросе к Ollama: `num_ctx` ← `CONTEXT_SIZE` (дефолт **4096**), `num_predict` ← `OLLAMA_NUM_PREDICT` (freeze **288**; строгий профиль — **256**). На сервисе **ollama** в compose задано **`OLLAMA_NUM_PARALLEL=1`**.
- **Про «batch=1»:** в этом репозитории нет отдельной настройки размера батча llama.cpp; подразумевается один активный запрос генерации с клиента API.
- **8 ГБ VRAM без CPU offload:** в среде Cursor/CI это **не проверено**. Чеклист на машине жюри/участника:
  1. Запуск с GPU compose (см. выше), без переменных вроде принудительного CPU-only для Ollama (по умолчанию их нет).
  2. Во время `POST /generate` в другом терминале: `nvidia-smi dmon -s u` или несколько раз подряд `nvidia-smi --query-gpu=memory.used,memory.total --format=csv` — зафиксировать **пик** `memory.used`.
  3. Убедиться, что в логах Ollama **нет** явного режима offload на CPU (формулировки зависят от версии Ollama; при сомнении смотреть `docker compose logs ollama` и документацию вашей версии).
  4. Сравнить сценарий **строгого** профиля (`num_predict=256`) — пик VRAM обычно не выше, чем при 288, при том же `num_ctx`.
- Ориентировочная оценка пикового потребления в README остаётся **инженерной гипотезой**, не автоматическим доказательством; факт — только замер `nvidia-smi` на вашем железе.

## Самопроверка (`tests/run_eval.py`)

См. раздел **[Eval commands](#eval-commands)** (рекомендуется **`--timeout 720`**). Метрики, `--output`, фильтры по категориям — в `tests/run_eval.py`.

## Зависимости Python в контейнере `api`

`fastapi`, `uvicorn`, `httpx`, `whoosh`, `luaparser`, `python-multipart`; **`luac` Lua 5.5** собирается при сборке образа `api` из официального tarball (см. `api/Dockerfile`).

## Примечание по `localscript-openapi.zip`

В baseline используется выжимка в `api/docs_snippets.json`. Полный OpenAPI можно распаковать локально и расширить сниппеты или позже подключить Whoosh/векторный поиск — контракт API уже разделён на модули (`retriever.py`).

## New advanced features

- `POST /generate` теперь возвращает:
  - `retrieved_chunks` — реально использованные фрагменты документации.
  - `explanation` — краткое объяснение (2-3 предложения) после кода.
- Добавлены эндпоинты:
  - `POST /edit` — edit mode для доработки существующего Lua-кода по инструкции.
  - `POST /validate` — валидация текущего кода из редактора.
  - `GET /docs-snippets` — список доступных чанков корпуса для отладки.
- Clarification Router переведен на LLM-классификацию (`YES/NO`), после `NO` генерируется уточняющий вопрос.
- Retriver использует Whoosh BM25 и автоматически индексирует текстовые файлы из `localscript-openapi.zip` (при наличии архива), с сохранением индекса в Docker volume.
- В `api/static/` добавлен веб-интерфейс (чат + редактор + панель валидации), открывается на `http://localhost:8000`.
- `POST /edit` теперь принимает несколько вариантов поля кода (`original_code`, `code`, `current_code` и camelCase-версии), что устраняет `422 Unprocessable Content` при несовпадении имени поля на фронтенде.

### Примеры API (новые)

`POST /generate`

```json
{
  "prompt": "верни последний элемент массива wf.vars.emails",
  "context": {}
}
```

Пример ответа (сокращенно):

```json
{
  "status": "success",
  "code": "return wf.vars.emails[#wf.vars.emails]",
  "explanation": "Использован оператор длины # и индексация массива в Lua...",
  "retrieved_chunks": [
    { "id": "zip-1-1", "source": "localscript-openapi.zip", "kind": "openapi.yaml", "score": 4.23 }
  ],
  "validation": { "syntax_ok": true, "errors": [] },
  "iterations": 1
}
```

`POST /edit`

```json
{
  "instruction": "добавь проверку на пустой массив",
  "original_code": "return wf.vars.emails[#wf.vars.emails]"
}
```

`POST /validate`

```json
{
  "code": "return wf.vars.userName"
}
```

Ответ:

```json
{
  "status": "ok",
  "validation": {
    "syntax_ok": true,
    "hard_errors": [],
    "warnings": [],
    "hints": [],
    "errors": []
  }
}
```

## Лицензия / хакатон

Код подготовлен как учебный baseline для локального запуска в изолированной среде.
