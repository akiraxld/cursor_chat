# Cursor Chat: 2GIS Parking Data Parser
> Диалог из Cursor AI о разработке парсера данных парковок Алматы из 2ГИС.  
> **Формат:** Cursor AI использует перехват сетевых запросов (Playwright) вместо официального API.

---

## 💬 Сообщение 1

**Пользователь:**

в общем у меня есть вот такое техническое задание которую я должна выполнить 
прежде чем мы перейдем к коду я хочу что бы ты написал мне подробный план действии
мне не нужно что бы ты писал огромный код за раз, хочу двигаться по порядку по шагам. обьясняй свои инженерные решения и выбор библиотек и когда будем писать код хочу что бы он был чистым и понятными комментариями
по ходу задания не поддерживай все мои идеи будто они гениальные, я хочу что бы ты был критиком и честно оценивал то что я делаю и делать поправки если я где то делаю глупости, предлагай лучший архитектурный подход
id_2gis (уникальный хэш/id)
name (название)
address (адрес)
latitude (широта)
longitude (долгота)
url (ссылка)
type (городская/БЦ/ТЦ...)
target_object (к чему относится)
working_hours (часы работы)
is_paid (платная/бесплатная — булево значение)
price_per_hour (цена за час, если платная — чисто числовое поле для фильтрации)
raw_tariff (текст тарифа как есть в 2ГИС)
capacity (вместимость)
rating (рейтинг)
reviews_count (кол-во отзывов)
has_disabled_parking (места для инвалидов — Да/Нет/Нет данных)
has_ev_charging (зарядка для электрокаров — Да/Нет/Нет данных)
parsed_at (дата и время парсинга)

я собрала вот такой список полей которых можно запарсить для данных посмотрев сам тугис

раньше я уже делала проект с парсингом 2гиса и тогда я пробовала через оффициальный API и если память меня не обманывает в бесплатной версии очень жесткие ограничения по количеству данных которых можно вытащить. поэтому я хочу пойти по другому пути и есть такой вариант, оцени на сколько реально по нему двигаться
для начала использовать легкий инструмент на пример как Playwright или Selenium чтобы просто зайти на страницу 2гис Алматы и вбить в поиск парковки и вместо того чтобы кликать по элементам интерфейса скрипт перехватывает сетевые запросы  которые браузер уже отправляет к внутренней апишке 2гиса и браузер сам берет на себя всю подпись токенов прохождение капч и генерацию кук а скрипт просто ловит готовые JSON-пакеты с парковками и сохраняет их

---

**Cursor AI:**

*Сначала разберу ваш подход с перехватом сетевых запросов и посмотрю, есть ли у вас уже прошлый опыт с 2ГИС — от этого зависит план.*

Отличный набор полей и здравый инстинкт насчёт лимитов официального API. Ниже — честная оценка вашей идеи и пошаговый план, по которому имеет смысл двигаться.

---

## Оценка идеи: перехват сетевых запросов через браузер

**Вердикт: идея реалистична и для такого ТЗ — один из лучших путей.** Но формулировка «браузер сам всё решит, а скрипт только ловит JSON» — немного упрощена.

### Что в идее правда

1. **Веб-2ГИС ходит в те же API**, что описаны в документации: `catalog.api.2gis.com/3.0/items`, `.../markers`, иногда `.../items/byid`. Парковки — отдельный тип `type=parking`.
2. **Playwright/Selenium даёт готовые сессию, куки, заголовки** — не нужно вручную собирать anti-bot логику.
3. **JSON надёжнее DOM-парсинга** — структура стабильнее, меньше хрупких селекторов.
4. **Для «максимум данных по Алматы»** бесплатный официальный API почти наверняка не потянет по объёму и по `fields`.

### Где идея переоценена (важно)

| Миф | Реальность |
|-----|------------|
| «Капча не будет проблемой» | На поиске парковок капча редка, но **rate limit / 403 / пустые ответы** бывают. Нужны паузы, retry, логирование. |
| «Один поиск „парковки“ даст всё» | Нет. Выдача **ограничена пагинацией и областью карты**. Нужна стратегия покрытия города. |
| «Все поля придут в одном JSON» | Список (`/items`, `/markers`) даёт базу. **Рейтинг, отзывы, детальный тариф, EV, инвалидные места** часто только в **детальной карточке** (`byid` или отдельный запрос при открытии места). |
| «Перехват = финальная архитектура» | Перехват — отличный **этап разведки**. Для массового сбора часто выгоднее: разведка в Playwright → потом **прямые HTTP-запросы** с теми же URL/параметрами/заголовками (в 5–10 раз быстрее). |

### Playwright vs Selenium

**Playwright — однозначно лучше для этой задачи:**
- `page.on('response')` / `waitForResponse` — удобный перехват
- меньше флаков, быстрее headless
- проще сохранять HAR-like логи для отладки

Selenium имеет смысл только если у вас уже есть готовый код на нём.

### Альтернатива, которую стоит держать в уме

**Гибрид (рекомендую как целевую архитектуру):**
1. Playwright — 1–2 сессии для **reverse engineering** (какие URL, query params, какие `fields`, как пагинируется карта).
2. Python `httpx`/`aiohttp` — **массовый сбор** с заголовками, скопированными из браузера.
3. Playwright снова — только если HTTP начнёт отваливаться.

Чистый «вечный браузер на весь Алматы» — медленно и тяжело для CI/повторных прогонов.

---

## Критика вашего списка полей

Список **хороший и выше минимума ТЗ** — это плюс к оценке. Но заранее разделите поля на уровни, чтобы не ожидать невозможного:

### Уровень A — почти всегда есть в API
- `id_2gis`, `name`, `latitude`, `longitude`, `url`, `address`
- `is_paid`, `raw_tariff`, `capacity` (часто, но не всегда)
- `working_hours`
- `parsed_at` (ваше поле)

### Уровень B — есть, но нужна нормализация
- `type` — в API это скорее `purpose`, рубрика, контекст (`городская`, `у ТЦ` и т.д.). **Не ждите готовой классификации «БЦ/ТЦ»** — придётся маппить правилами.
- `target_object` — из `links` (здание, ТЦ, ближайший объект). Иногда пусто.
- `price_per_hour` — **самое коварное поле**: тарифы бывают «первые 2 часа бесплатно», «ночной тариф», тенге/час. Парсить regex'ом из `raw_tariff`, хранить `null` если не распарсилось. **Не выдумывайте число.**

### Уровень C — редко / разрозненно
- `has_disabled_parking`, `has_ev_charging` — часто **«Нет данных»** для большинства парковок. В ТЗ это не минус, если честно так и написать.
- `rating`, `reviews_count` — обычно в детальной карточке или в блоке `reviews`.

**Практичное правило:** в таблице держите и «сырой» JSON-фрагмент (`raw_attributes` опционально) — спасает при спорных полях и показывает экспертизу.

---

## Архитектура проекта (как я бы строил)

```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐    ┌──────────────┐
│  Discovery  │ →  │   Collector  │ →  │ Normalizer  │ →  │  Exporter    │
│ (Playwright)│    │ (HTTP/       │    │ (маппинг    │    │ (Google      │
│             │    │  Playwright) │    │  + дедуп)   │    │  Sheets)     │
└─────────────┘    └──────────────┘    └─────────────┘    └──────────────┘
                           ↓
                    ┌──────────────┐
                    │ SQLite/JSON  │  ← промежуточное хранилище
                    │  (raw)       │
                    └──────────────┘
```

**Почему так:**
- Google Sheets — плохое место для сбора (лимиты, нет транзакций, легко потерять данные).
- SQLite или JSONL для raw + финальная выгрузка в Sheets = профессиональный подход.
- Дедуп по `id_2gis` — обязателен (пересечения сеток поиска неизбежны).

**Стек (предложение):**
- Python 3.11+
- Playwright — разведка + fallback
- httpx — основной сбор
- pydantic — валидация модели парковки
- pandas — опционально, для финальной чистки
- gspread + google-auth — экспорт в Sheets
- python-dotenv — ключи

---

## Стратегия покрытия Алматы (без этого проект провалится)

Один запрос «парковки Алматы» — **архитектурная ошибка**.

Нужна **географическая сетка**:
1. Взять bbox Алматы (или `region_id` города через Regions API / перехват).
2. Разбить на ячейки (например 1×1 км или по viewport карты 2ГИС).
3. Для каждой ячейки: поиск `type=parking` + пагинация `page`, `page_size`.
4. Дополнительно: текстовые запросы (`парковка`, `стоянка`, `платная парковка`) — пересечение даст полноту.
5. Объединить, дедуплицировать по `id_2gis`.

Это главный инженерный вклад, который отличает «игрушку» от рабочего парсера.

---

## Пошаговый план (двигаемся именно так)

### Шаг 0. Подготовка и критерии успеха (½ дня)
**Цель:** зафиксировать, что считаем «готово».

- [ ] README с описанием подхода и **почему не официальный API** (это прямо в ТЗ).
- [ ] Схема полей (ваша таблица + какие поля nullable).
- [ ] Метрики: сколько уникальных парковок, % заполненности ключевых полей, 0 дублей по `id_2gis`.
- [ ] Создать Google Sheet с заголовками колонок.

**Решение:** не пишем парсер, пока нет чёткого definition of done.

---

### Шаг 1. Разведка API через DevTools + минимальный Playwright (1 день)
**Цель:** понять, *какие именно* запросы шлёт 2ГИС.

Действия:
1. Вручную: 2gis.kz/almaty → поиск «парковка» → DevTools → Network → фильтр `catalog.api` / `items` / `markers`.
2. Записать: URL, query params, пример ответа, пагинация, что меняется при движении карты.
3. Мини-скрипт Playwright: открыть страницу, вбить поиск, **слушать `response`**, сохранить 5–10 JSON в папку `samples/`.

**Критерий готовности:** у вас есть документ «Endpoint map» + 3 sample JSON (список, деталь, маркеры).

**Типичная ошибка на этом шаге:** сохранить только HTML-страницу. Нужны именно XHR/fetch JSON.

---

### Шаг 2. Модель данных + нормализатор (½–1 день)
**Цель:** описать `ParkingRecord` в коде до массового сбора.

- Pydantic-модель с вашими полями.
- Функция `parse_raw_item(raw: dict) -> ParkingRecord`.
- Явные правила: `has_disabled_parking` → enum `yes/no/unknown`.
- `url` собирать как `https://2gis.kz/almaty/firm/{id}` или как в вебе (проверить на реальном id).

**Критерий:** 3 sample JSON из шага 1 успешно превращаются в строки таблицы.

---

### Шаг 3. Сбор списка парковок (основной объём, 1–2 дня)
**Цель:** максимальный список уникальных `id_2gis`.

Вариант A (старт): Playwright + перехват — проще отладить.  
Вариант B (оптимизация): httpx с параметрами из шага 1.

Логика:
- обход сетки координат;
- пагинация до `total`;
- сохранение raw в SQLite (`id`, `raw_json`, `source_cell`, `fetched_at`);
- rate limit: 0.3–1 сек между запросами, exponential backoff на 429/403.

**Критерий:** стабильный прогон без падений, счётчик уникальных id растёт предсказуемо.

---

### Шаг 4. Обогащение деталями (1 день)
**Цель:** добрать поля уровня B/C.

Для id, где нет `rating`, `reviews_count`, полного тарифа:
- запрос детальной карточки (тот endpoint, который увидите при клике на парковку);
- merge в основную запись.

**Критично:** не ходить в деталь за **всеми** id, если поле уже есть в списке — экономите лимиты и время.

---

### Шаг 5. Качество данных (½–1 день)
**Цель:** выполнить требование ТЗ «без мусора и дублей».

- Дедуп по `id_2gis`.
- Фильтр мусора: объекты без координат, не `parking`, тестовые/дубли названий с тем же id.
- Валидация координат в пределах Алматы (грубый bbox).
- Отчёт: сколько записей, % заполнения по каждому полю.

**Честная критика:** если в таблице 200 строк с пустым `type` — лучше правило «unknown», чем выдуманный «городская».

---

### Шаг 6. Экспорт в Google Sheets (½ дня)
**Цель:** финальная таблица для сдачи.

- Service Account в Google Cloud → доступ к таблице.
- `gspread`: один лист `parkings`, второй лист `metadata` (дата парсинга, версия скрипта, статистика).
- Сортировка: например по `name`.

---

### Шаг 7. Документация для оценки (½ дня)
В ТЗ явно оценивают **обоснование подхода**. Напишите:

1. Почему отказались от официального API (лимиты, стоимость, `fields`).
2. Почему network interception, а не DOM.
3. Какие альтернативы рассматривали (API, чистый scraping, покупка ключа).
4. Ограничения метода (нестабильность endpoint'ов, неполные атрибуты).
5. Как бы масштабировали на другой город.

Это может дать больше баллов, чем +5 полей в таблице.

---

## Что я бы остановил как «глупости» заранее

1. **Парсить HTML карточек** — хуже JSON, не делайте так без крайней необходимости.
2. **Писать всё сразу в Google Sheets** — только финальный экспорт.
3. **Один большой скрипт на 500 строк** — разбить на модули: `discovery`, `collector`, `parser`, `export`.
4. **Жёстко кодировать один URL** — 2ГИС меняет `api_version`; логируйте `meta.api_version` и будьте готовы обновить паттерны.
5. **Выдумывать `price_per_hour`** — лучше `null`, чем ложные данные для фильтрации.
6. **Игнорировать юридическую сторону** — для учебного ТЗ достаточно фразы «данные из публичного каталога, некоммерческое использование»; в проде нужен review ToS.

---

## Предлагаемый порядок написания кода (когда перейдём к реализации)

| Итерация | Что пишем | Результат |
|----------|-----------|-----------|
| 1 | `playwright_sniffer.py` — 20–40 строк, ловит JSON | папка `samples/` |
| 2 | `models.py` + `parser.py` | 3 записи в консоль |
| 3 | `collector_grid.py` — одна ячейка карты | 10–50 парковок в SQLite |
| 4 | полная сетка Алматы | сотни/тысячи id |
| 5 | `enricher.py` | заполненные рейтинги/тарифы |
| 6 | `export_sheets.py` | готовая таблица |

Каждый шаг — отдельный маленький PR в голове, с комментариями **почему**, не **что**.

---

## Итог по вашему вопросу «насколько реально»

**Реально, и для вашего опыта с 2ГИС — логичный путь.**  
Уверенность: **8/10**, если сделаете сетку по городу и двухфазный сбор (список + детали).  
Падает до **4/10**, если остановитесь на одном поисковом запросе и ожидании, что браузер «сам всё отдаст».

---

Когда будете готовы к коду — начнём со **Шага 1: минимальный Playwright-sniffer** (маленький, с комментариями, без лишней архитектуры). Напишите, на Python ли вы хотите работать и есть ли уже Google Cloud service account для Sheets.

*Сейчас я в Ask mode — могу только планировать и объяснять. Чтобы я сам создавал файлы и запускал код, переключите в Agent mode.*

---

## 💬 Сообщение 2

**Пользователь:**

да я буду работать на пайтон, и аккаунт есть, я сделала разветку и вот такие у него результаты
https://catalog.api.2gis.ru/3.0/items?page=1&page_size=12&rubric_id=60340&fields=items.locale,items.flags,items.search_attributes.detection_type,items.search_attributes.additional_info,search_attributes,items.search_attributes.best_keyword,items.search_attributes.relevance,items.adm_div,items.city_alias,items.region_id,items.segment_id,items.reviews,items.point,request_type,context_rubrics,query_context,items.links,items.name_ex,items.name_back,items.org,items.group,items.dates,items.external_content,items.comment,items.ads.options,items.email_for_sending.allowed,items.stat,items.description,items.geometry.centroid,items.geometry.selection,items.geometry.style,items.timezone_offset,items.context,items.address,items.is_paid,items.access,items.access_comment,items.for_trucks,items.is_incentive,items.paving_type,items.capacity,items.schedule,items.schedule_special,items.floors,items.floor_id,items.floor_plans,dym,ad,items.rubrics,items.routes,items.reply_rate,items.purpose,items.purpose_code,items.attribute_groups,items.color,items.route_logo,items.has_goods,items.has_apartments_info,items.has_pinned_goods,items.has_realty,items.has_otello_stories,items.has_payments,items.is_promoted,items.delivery,items.order_with_cart,search_type,items.has_discount,items.metarubrics,items.detailed_subtype,items.temporary_unavailable_atm_services,items.poi_category,items.has_ads_model,items.vacancies,filters,widgets&key=c7f1a769-c8a5-4636-b14d-d8c987808a12&locale=ru_KZ&search_device_type=desktop&search_user_hash=3761412998098727993&search_query_context=%7B%22best_keyword%22:%22%D0%BF%D0%B0%D1%80%D0%BA%D0%BE%D0%B2%D0%BA%D0%B0%22%7D&viewpoint1=76.797388,43.308814&viewpoint2=76.988962,43.127788&stat%5Bsid%5D=148a7830-28ab-4ddf-b542-53fe16ecb7db&stat%5Buser%5D=946e1934-8fa3-4560-a836-3665b35ed86b&shv=2026-06-10-18&r=2180589404 ссылка на адрес сервера 2гис

c:\Users\Arailym\Downloads\sample_response.json тут хранится Response сайта

page
1
page_size
12
rubric_id
60340
fields
items.locale,items.flags,items.search_attributes.detection_type,items.search_attributes.additional_info,search_attributes,items.search_attributes.best_keyword,items.search_attributes.relevance,items.adm_div,items.city_alias,items.region_id,items.segment_id,items.reviews,items.point,request_type,context_rubrics,query_context,items.links,items.name_ex,items.name_back,items.org,items.group,items.dates,items.external_content,items.comment,items.ads.options,items.email_for_sending.allowed,items.stat,items.description,items.geometry.centroid,items.geometry.selection,items.geometry.style,items.timezone_offset,items.context,items.address,items.is_paid,items.access,items.access_comment,items.for_trucks,items.is_incentive,items.paving_type,items.capacity,items.schedule,items.schedule_special,items.floors,items.floor_id,items.floor_plans,dym,ad,items.rubrics,items.routes,items.reply_rate,items.purpose,items.purpose_code,items.attribute_groups,items.color,items.route_logo,items.has_goods,items.has_apartments_info,items.has_pinned_goods,items.has_realty,items.has_otello_stories,items.has_payments,items.is_promoted,items.delivery,items.order_with_cart,search_type,items.has_discount,items.metarubrics,items.detailed_subtype,items.temporary_unavailable_atm_services,items.poi_category,items.has_ads_model,items.vacancies,filters,widgets
key
c7f1a769-c8a5-4636-b14d-d8c987808a12
locale
ru_KZ
search_device_type
desktop
search_user_hash
3761412998098727993
search_query_context
{"best_keyword":"парковка"}
viewpoint1
76.797388,43.308814
viewpoint2
76.988962,43.127788
stat[sid]
148a7830-28ab-4ddf-b542-53fe16ecb7db
stat[user]
946e1934-8fa3-4560-a836-3665b35ed86b
shv
2026-06-10-18
r
2180589404
это payload первой страницы
page
2
page_size
12
rubric_id
60340
fields
items.locale,items.flags,items.search_attributes.detection_type,items.search_attributes.additional_info,search_attributes,items.search_attributes.best_keyword,items.search_attributes.relevance,items.adm_div,items.city_alias,items.region_id,items.segment_id,items.reviews,items.point,request_type,context_rubrics,query_context,items.links,items.name_ex,items.name_back,items.org,items.group,items.dates,items.external_content,items.comment,items.ads.options,items.email_for_sending.allowed,items.stat,items.description,items.geometry.centroid,items.geometry.selection,items.geometry.style,items.timezone_offset,items.context,items.address,items.is_paid,items.access,items.access_comment,items.for_trucks,items.is_incentive,items.paving_type,items.capacity,items.schedule,items.schedule_special,items.floors,items.floor_id,items.floor_plans,dym,ad,items.rubrics,items.routes,items.reply_rate,items.purpose,items.purpose_code,items.attribute_groups,items.color,items.route_logo,items.has_goods,items.has_apartments_info,items.has_pinned_goods,items.has_realty,items.has_otello_stories,items.has_payments,items.is_promoted,items.delivery,items.order_with_cart,search_type,items.has_discount,items.metarubrics,items.detailed_subtype,items.temporary_unavailable_atm_services,items.poi_category,items.has_ads_model,items.vacancies
key
c7f1a769-c8a5-4636-b14d-d8c987808a12
locale
ru_KZ
search_device_type
desktop
search_user_hash
3761412998098727993
viewpoint1
76.797317,43.308948
viewpoint2
76.989033,43.127788
stat[sid]
148a7830-28ab-4ddf-b542-53fe16ecb7db
stat[user]
946e1934-8fa3-4560-a836-3665b35ed86b
shv
2026-06-10-18
r
4002560380

а это второй страницы, то что меняется когда меняешь страницу

key
c7f1a769-c8a5-4636-b14d-d8c987808a12
locale
ru_KZ
limit
1
zoom_level
12
k_area
0.25
k_distance
0.45
k_branches
0.05
k_from_region
0.25
min_percent_intersection_of_screen
5
distance_to_field
board
geometry
POLYGON((76.81745170672748 43.32340428663124,76.91323876070399 43.32340428663124,76.91323875506028 43.232922171097144,76.81745171237118 43.232922171097144,76.81745170672748 43.32340428663124))
stat[sid]
148a7830-28ab-4ddf-b542-53fe16ecb7db
stat[user]
946e1934-8fa3-4560-a836-3665b35ed86b
shv
2026-06-10-18
r
2326072921

дальше это то что меняется когда двигаешь картой

это полные результаты нашей разветки, давай по 3 пункту первого шага напишем мини скрипт

---

**Cursor AI:**

*Сначала разберу ваш `sample_response.json` и параметры разведки — от этого зависит, какие URL и поля ловить в мини-скрипте.*

Разведка получилась **очень хорошей** — это уже не «догадки», а рабочая карта API. Ниже разбор находок и готовый мини-скрипт.

---

## Что важного в вашей разведке

**Главная находка:** основной endpoint — `catalog.api.2gis.ru/3.0/items` с `rubric_id=60340` (рубрика «Паркинги»). Это лучше, чем голый текстовый поиск «парковка».

**Хорошие новости по полям:** в вашем `sample_response.json` уже есть почти всё из вашей схемы — в **списке**, без детального запроса:
- `id`, `name`, `point`, `is_paid`, `capacity` (включая `special_spaces` для инвалидов)
- `reviews.general_rating`, `reviews.general_review_count`
- `schedule` (часы работы)
- `attribute_groups` с тарифами (`parking_cost_parking_hour`, `parking_price_comment`)
- `group` с привязкой к зданию/парковке
- `purpose`, `purpose_name`

**Что учесть критически:**

| Находка | Что это значит |
|---------|----------------|
| `filters.rubrics`: 60340 → **100**, 409 → **19** | В текущем viewport ~119 объектов. Пагинация: `page_size=12` → ~9 страниц на рубрику. Поля `total` в ответе нет — ориентир: `filters.rubrics[].count`. |
| При пагинации меняются `page`, `r`, чуть `viewpoint` | Для сбора важен `page`; `r` — cache-buster, можно генерировать самим позже. |
| При движении карты — другой запрос с `geometry=POLYGON(...)` | Это отдельный механизм (маркеры/доска). Нужен для **покрытия города**, не для первого скрипта. |
| API key в URL | Публичный веб-ключ 2ГИС. **Не коммитьте в git** — в sniffer его хардкодить не нужно, браузер подставит сам. |
| Домен `.ru`, не `.com` | Для KZ — `catalog.api.2gis.ru`, это важно при фильтрации в скрипте. |

**Вывод:** переход на httpx возможен уже после sniffer'а. Детальный `byid` может понадобиться не для всех полей, а точечно.

---

## Мини-скрипт: Playwright network sniffer

Сохраните как `playwright_sniffer.py` в папке проекта (например `2gis-parking-parser/`).

### Установка

```bash
pip install playwright
playwright install chromium
```

### Скрипт

```python
"""
Шаг 1.3: Playwright network sniffer для 2ГИС.

Задача: открыть 2ГИС Алматы, выполнить поиск парковок,
перехватить JSON-ответы внутреннего API и сохранить в samples/.

Мы НЕ парсим HTML — только ловим готовые XHR/fetch ответы.
"""

import asyncio
import json
import re
from datetime import datetime, timezone
from pathlib import Path
from urllib.parse import parse_qs, urlparse

from playwright.async_api import async_playwright, Response

# ── Настройки ──────────────────────────────────────────────────────────────

# Прямой URL поиска надёжнее, чем кликать по UI
START_URL = "https://2gis.kz/almaty/search/%D0%BF%D0%B0%D1%80%D0%BA%D0%BE%D0%B2%D0%BA%D0%B0"

# Куда складывать перехваченные JSON
SAMPLES_DIR = Path("samples")

# Какие API-запросы нас интересуют
API_HOST_PATTERN = re.compile(r"catalog\.api\.2gis\.(ru|com)")
INTERESTING_PATHS = (
    "/3.0/items",      # список парковок (главный)
    "/3.0/markers",    # маркеры при движении карты (бонус)
)

# Сколько секунд ждать после загрузки страницы
WAIT_AFTER_LOAD_SEC = 5

# Пробовать ли перейти на 2-ю страницу результатов
TRY_SECOND_PAGE = True


# ── Вспомогательные функции ──────────────────────────────────────────────────

def _safe_filename(text: str, max_len: int = 80) -> str:
    """Делает строку безопасной для имени файла."""
    cleaned = re.sub(r"[^\w\-.]+", "_", text, flags=re.UNICODE)
    return cleaned[:max_len].strip("_") or "response"


def _extract_url_params(url: str) -> dict[str, str]:
    """Достаёт query-параметры из URL (первое значение на ключ)."""
    parsed = parse_qs(urlparse(url).query)
    return {key: values[0] for key, values in parsed.items() if values}


def _is_interesting_response(response: Response) -> bool:
    """Фильтр: только JSON-ответы нужных API-endpoint'ов."""
    if response.status != 200:
        return False

    content_type = (response.headers.get("content-type") or "").lower()
    if "json" not in content_type:
        return False

    if not API_HOST_PATTERN.search(response.url):
        return False

    path = urlparse(response.url).path
    return any(path.endswith(suffix) for suffix in INTERESTING_PATHS)


def _build_filename(response: Response) -> str:
    """
    Имя файла кодирует endpoint + ключевые параметры.
    Пример: 20260611T153045__items__page2__rubric60340.json
    """
    url = response.url
    path = urlparse(url).path
    endpoint = path.rstrip("/").split("/")[-1]  # items / markers

    params = _extract_url_params(url)
    page = params.get("page", "1")
    rubric = params.get("rubric_id", "no_rubric")

    timestamp = datetime.now(timezone.utc).strftime("%Y%m%dT%H%M%S")
    return f"{timestamp}__{endpoint}__page{page}__rubric{rubric}.json"


# ── Основная логика ──────────────────────────────────────────────────────────

async def run() -> None:
    SAMPLES_DIR.mkdir(parents=True, exist_ok=True)

    # Счётчик и множество URL — чтобы не сохранять один ответ дважды
    saved_count = 0
    seen_urls: set[str] = set()

    async def on_response(response: Response) -> None:
        nonlocal saved_count

        if not _is_interesting_response(response):
            return

        # Один и тот же URL может прийти повторно при ререндере
        if response.url in seen_urls:
            return
        seen_urls.add(response.url)

        try:
            data = await response.json()
        except Exception as exc:
            print(f"[skip] Не JSON: {response.url[:120]}... ({exc})")
            return

        filename = _build_filename(response)
        filepath = SAMPLES_DIR / filename

        # Сохраняем и сам JSON, и метаданные запроса — удобно для отладки
        payload = {
            "captured_at": datetime.now(timezone.utc).isoformat(),
            "request_url": response.url,
            "request_params": _extract_url_params(response.url),
            "response": data,
        }

        filepath.write_text(
            json.dumps(payload, ensure_ascii=False, indent=2),
            encoding="utf-8",
        )
        saved_count += 1
        print(f"[saved] {filepath.name}")

    async with async_playwright() as p:
        # headless=False на первом запуске — видно, что происходит в браузере
        browser = await p.chromium.launch(headless=False, slow_mo=100)
        context = await browser.new_context(
            locale="ru-KZ",
            viewport={"width": 1400, "height": 900},
        )
        page = await context.new_page()

        # Подписываемся на все ответы ДО навигации
        page.on("response", on_response)

        print(f"Открываю: {START_URL}")
        await page.goto(START_URL, wait_until="domcontentloaded", timeout=60_000)

        # Иногда 2ГИС показывает баннер cookies — пробуем закрыть, если есть
        for selector in [
            "button:has-text('Принять')",
            "button:has-text('Согласен')",
            "[data-testid='cookie-accept']",
        ]:
            try:
                btn = page.locator(selector).first
                if await btn.is_visible(timeout=2_000):
                    await btn.click()
                    print("Закрыл cookie-баннер")
                    break
            except Exception:
                pass

        print(f"Жду {WAIT_AFTER_LOAD_SEC} сек, пока уйдут API-запросы...")
        await page.wait_for_timeout(WAIT_AFTER_LOAD_SEC * 1000)

        # Пробуем перейти на 2-ю страницу — чтобы поймать отличия в payload
        if TRY_SECOND_PAGE:
            await _try_go_to_page_2(page)

        # Ещё немного ждём отложенные запросы
        await page.wait_for_timeout(3_000)

        await browser.close()

    print(f"\nГотово. Сохранено файлов: {saved_count}")
    print(f"Папка: {SAMPLES_DIR.resolve()}")


async def _try_go_to_page_2(page) -> None:
    """
    Пытается открыть 2-ю страницу результатов.
    Селекторы 2ГИС меняются — это эвристика, не идеал.
    Если не сработает, всё равно останутся ответы 1-й страницы.
    """
    candidates = [
        "button[aria-label='Следующая страница']",
        "button:has-text('2')",  # кнопка номера страницы
        "[data-testid='pagination-next']",
    ]

    for selector in candidates:
        try:
            loc = page.locator(selector).first
            if await loc.is_visible(timeout=3_000):
                await loc.click()
                print(f"Клик по пагинации: {selector}")
                await page.wait_for_timeout(4_000)
                return
        except Exception:
            continue

    print("[warn] Не удалось перейти на 2-ю страницу автоматически.")
    print("       Это не критично — перелистайте вручную при headless=False.")


if __name__ == "__main__":
    asyncio.run(run())
```

---

## Как запускать и что проверить

```bash
python playwright_sniffer.py
```

**Ожидаемый результат в `samples/`:**
- минимум 1 файл `*__items__page1__rubric60340.json`
- желательно 1 файл `*__items__page2__rubric60340.json`
- опционально `*__markers__*` при движении карты

**Чеклист после прогона:**
1. В `response.result.items` есть объекты с `poi_category: "parking"`.
2. В `request_params` видны `viewpoint1`, `viewpoint2`, `rubric_id=60340`.
3. В `filters.rubrics` есть `count` — это будет условие остановки пагинации.
4. Сравните ваш ручной `sample_response.json` с перехваченным — структура должна совпасть.

---

## Честные замечания к скрипту

1. **Селектор пагинации может не сработать** — 2ГИС часто меняет вёрстку. При `headless=False` можно перелистнуть вручную; скрипт всё равно перехватит запрос.
2. **Не усложняйте sniffer** — его задача сохранить 3–5 образцов, не собрать весь город.
3. **Следующий шаг после sniffer'а** — не «больше Playwright», а `parser.py`: один sample → одна строка вашей таблицы. У вас в sample уже видно, что `price_per_hour` лежит в `attribute_groups[].attributes` с тегом `parking_cost_parking_hour` (значение `"400 тнг./час"` — парсить regex'ом).

---

## Маппинг полей из вашего sample (превью для шага 2)

| Ваше поле | Откуда в JSON |
|-----------|---------------|
| `id_2gis` | `items[].id` |
| `name` | `items[].name` |
| `address` | собрать из `items[].address` + `adm_div` |
| `latitude` / `longitude` | `items[].point.lat` / `.lon` |
| `url` | `https://2gis.kz/almaty/firm/{id}` (проверить на реальном id) |
| `is_paid` | `items[].is_paid` |
| `raw_tariff` | `attribute_groups` → тег `parking_price_comment` или `parking_cost_parking_hour` |
| `price_per_hour` | парсить число из `parking_cost_parking_hour` |
| `capacity` | `items[].capacity.total` |
| `has_disabled_parking` | `capacity.special_spaces` где `type == "handicapped"` |
| `rating` | `reviews.general_rating` |
| `reviews_count` | `reviews.general_review_count` |
| `working_hours` | `schedule` → склеить в строку |
| `type` | эвристика: `name` + `group[].type` + `purpose_name` |
| `target_object` | `group` где `type == "building"`, или из названия («ТРК АДК») |

---

Когда прогоните скрипт — пришлите список файлов из `samples/` или один перехваченный JSON. Дальше напишем **Шаг 2: `models.py` + `parser.py`** на вашем реальном ответе.

*Сейчас Ask mode — я не могу создать файлы сам. Переключите Agent mode, если хотите, чтобы я разложил проект по папкам и запустил скрипт.*

---

## 💬 Сообщение 3

**Пользователь:**

```
PS C:\Users\Arailym\Downloads\some_proj> & C:\Users\Arailym\AppData\Local\Programs\Python\Python313\python.exe c:/Users/Arailym/Downloads/some_proj/playwright_sniffer.py
Открываю: https://2gis.kz/almaty/search/%D0%BF%D0%B0%D1%80%D0%BA%D0%BE%D0%B2%D0%BA%D0%B0/rubricId/60340/page/2?m=76.816214%2C43.236643%2F12
Жду 5 сек, пока уйдут API-запросы...
[warn] Не удалось перейти на 2-ю страницу автоматически.
       Это не критично — перелистайте вручную при headless=False.

Готово. Сохранено файлов: 0
Папка: C:\Users\Arailym\Downloads\some_proj\samples

не могу понять почему не работает.
я поменяла ссылку так как ссылка по которой ты показывал не правильная дата, там показывает 12к филлиалов, думаю он считает по всему казахстану
а во вторых когда у меня открывается браузер внизу и нет кнопки для того что бы даже вручную переключить страницу кажется там сделано так что бы бесконечный скролл был
думаю проблема в ссылке так как там указана страница и при старте не видим первичного xhr-запроса возможно проблема в этом
нужно исправить так что бы в первичной ссылке был только базовый алматы и без указания страниц вообще
и надо поменять смену страниц на автоматический скролл вниз с паузами чтобы спровоцировать триггер xhr-запросов items для разных страниц

давай исправим
```

---

**Cursor AI:**

Разведка у вас верная: **0 файлов** почти наверняка из‑за комбинации **неправильного URL** (без `m=` → весь Казахстан, 12k) и **старта с `/page/2`** (SSR/кэш, XHR не уходит). Ниже — исправленная логика и полный скрипт.

---

## Почему не сработало

| Проблема | Что происходит |
|----------|----------------|
| URL без `m=lon,lat/zoom` | Карта не ограничена Алматы → тысячи результатов по Казахстану, другой набор запросов |
| URL с `/page/2` | Страница может отрендериться без нового XHR к `catalog.api.2gis.ru/3.0/items` |
| Клик по пагинации | В 2ГИС список на **infinite scroll**, кнопок страниц нет |
| Жёсткий фильтр без логов | Непонятно, приходят ли ответы вообще (другой host, service worker, timing) |

**Параметр `m=76.893,43.218/12`** — центр Алматы с zoom 12 (из ваших `viewpoint1/2` в разведке). Без него географическое ограничение не работает.

---

## Исправленный `playwright_sniffer.py`

Замените содержимое файла целиком:

```python
"""
Playwright network sniffer для 2ГИС — парковки Алматы.

Стратегия:
1. Открыть базовый Алматы с картой (m=), без page/rubric в URL.
2. Перейти на поиск парковок с rubricId=60340 — тоже без page.
3. Скроллить панель результатов — infinite scroll триггерит новые /3.0/items.
"""

import asyncio
import json
import re
from datetime import datetime, timezone
from pathlib import Path
from urllib.parse import parse_qs, urlparse

from playwright.async_api import Response, async_playwright

# ── Настройки ──────────────────────────────────────────────────────────────

# Шаг 1: только Алматы + карта. БЕЗ page, БЕЗ rubricId.
BASE_ALMATY_URL = "https://2gis.kz/almaty?m=76.893,43.218/12"

# Шаг 2: поиск парковок в рубрике 60340, с тем же центром карты. БЕЗ /page/N.
SEARCH_URL = (
    "https://2gis.kz/almaty/search/"
    "%D0%BF%D0%B0%D1%80%D0%BA%D0%BE%D0%B2%D0%BA%D0%B0"
    "/rubricId/60340"
    "?m=76.893,43.218/12"
)

SAMPLES_DIR = Path("samples")

# Ловим все варианты API-хостов 2ГИС
API_URL_RE = re.compile(r"https://catalog\.api\.2gis\.(ru|com|kz)/3\.0/(items|markers)")

SCROLL_ROUNDS = 12       # сколько раз прокрутить вниз
SCROLL_PAUSE_MS = 2500   # пауза между скроллами — ждём XHR
WAIT_AFTER_SEARCH_MS = 6000

# Печатать ВСЕ API-запросы в консоль (для отладки)
DEBUG_LOG_ALL_API = True


# ── Утилиты ──────────────────────────────────────────────────────────────────

def _extract_url_params(url: str) -> dict[str, str]:
    parsed = parse_qs(urlparse(url).query)
    return {k: v[0] for k, v in parsed.items() if v}


def _build_filename(response: Response) -> str:
    path = urlparse(response.url).path
    endpoint = path.rstrip("/").split("/")[-1]
    params = _extract_url_params(response.url)
    page = params.get("page", "nopage")
    rubric = params.get("rubric_id", "no_rubric")
    ts = datetime.now(timezone.utc).strftime("%Y%m%dT%H%M%S")
    return f"{ts}__{endpoint}__page{page}__rubric{rubric}.json"


# ── Скролл панели результатов ────────────────────────────────────────────────

async def _scroll_results_panel(page) -> bool:
    """
    2ГИС: скроллится не вся страница, а боковая панель со списком.
    Ищем scrollable-элемент и крутим его вниз.
    """
    scrolled = await page.evaluate(
        """() => {
            const candidates = [...document.querySelectorAll('div')].filter(el => {
                const s = getComputedStyle(el);
                const scrollable = s.overflowY === 'auto' || s.overflowY === 'scroll';
                return scrollable && el.scrollHeight > el.clientHeight + 200;
            });

            // Берём самый высокий скроллируемый блок (обычно панель результатов)
            const panel = candidates.sort(
                (a, b) => (b.clientHeight * b.clientWidth) - (a.clientHeight * a.clientWidth)
            )[0];

            if (!panel) return false;

            const before = panel.scrollTop;
            panel.scrollTop += 700;
            return panel.scrollTop > before;
        }"""
    )
    return bool(scrolled)


async def _fallback_wheel_scroll(page) -> None:
    """Запасной вариант: колесо мыши над левой частью экрана (панель результатов)."""
    await page.mouse.move(350, 500)
    await page.mouse.wheel(0, 900)


# ── Main ─────────────────────────────────────────────────────────────────────

async def run() -> None:
    SAMPLES_DIR.mkdir(parents=True, exist_ok=True)

    saved_count = 0
    seen_urls: set[str] = set()

    async def on_response(response: Response) -> None:
        nonlocal saved_count

        url = response.url

        if DEBUG_LOG_ALL_API and "catalog.api.2gis" in url:
            print(f"[api] {response.status} {url[:160]}")

        if not API_URL_RE.search(url):
            return
        if response.status != 200:
            return

        content_type = (response.headers.get("content-type") or "").lower()
        if "json" not in content_type:
            print(f"[skip] не JSON: {content_type} | {url[:120]}")
            return

        if url in seen_urls:
            return
        seen_urls.add(url)

        try:
            data = await response.json()
        except Exception as exc:
            print(f"[skip] json error: {exc}")
            return

        # Сохраняем только ответы, где есть result.items (список парковок)
        items = (data.get("result") or {}).get("items")
        if not items:
            print(f"[skip] пустой items: {url[:120]}")
            return

        filepath = SAMPLES_DIR / _build_filename(response)
        payload = {
            "captured_at": datetime.now(timezone.utc).isoformat(),
            "request_url": url,
            "request_params": _extract_url_params(url),
            "items_count": len(items),
            "response": data,
        }
        filepath.write_text(
            json.dumps(payload, ensure_ascii=False, indent=2),
            encoding="utf-8",
        )
        saved_count += 1
        print(f"[saved] {filepath.name} ({len(items)} items)")

    async with async_playwright() as p:
        browser = await p.chromium.launch(headless=False, slow_mo=50)
        context = await browser.new_context(
            locale="ru-KZ",
            viewport={"width": 1400, "height": 900},
            # Важно: service worker может «съедать» сетевые события
            service_workers="block",
        )
        page = await context.new_page()
        page.on("response", on_response)

        # ── Шаг 1: базовый Алматы ──
        print(f"1) Открываю базовый Алматы: {BASE_ALMATY_URL}")
        await page.goto(BASE_ALMATY_URL, wait_until="domcontentloaded", timeout=60_000)
        await page.wait_for_timeout(3000)

        # Cookie-баннер (если есть)
        for sel in ("button:has-text('Принять')", "button:has-text('Согласен')"):
            try:
                btn = page.locator(sel).first
                if await btn.is_visible(timeout=1500):
                    await btn.click()
                    print("   Cookie-баннер закрыт")
                    break
            except Exception:
                pass

        # ── Шаг 2: поиск парковок (без page в URL) ──
        print(f"2) Перехожу на поиск: {SEARCH_URL}")
        await page.goto(SEARCH_URL, wait_until="domcontentloaded", timeout=60_000)
        print(f"   Жду первичные XHR ({WAIT_AFTER_SEARCH_MS} мс)...")
        await page.wait_for_timeout(WAIT_AFTER_SEARCH_MS)

        # ── Шаг 3: infinite scroll ──
        print(f"3) Скроллю панель результатов ({SCROLL_ROUNDS} раз)...")
        for i in range(1, SCROLL_ROUNDS + 1):
            ok = await _scroll_results_panel(page)
            if not ok:
                print(f"   [{i}] панель не найдена, пробую wheel fallback")
                await _fallback_wheel_scroll(page)
            else:
                print(f"   [{i}] scroll ok")

            await page.wait_for_timeout(SCROLL_PAUSE_MS)

        await page.wait_for_timeout(2000)
        await browser.close()

    print(f"\nГотово. Сохранено: {saved_count} файлов")
    print(f"Папка: {SAMPLES_DIR.resolve()}")

    if saved_count == 0:
        print(
            "\nЕсли снова 0 — пришлите строки [api] из консоли.\n"
            "По ним видно: запросы не идут / блокируются / другой endpoint."
        )


if __name__ == "__main__":
    asyncio.run(run())
```

---

## Что изменилось

1. **Двухшаговый старт:** сначала `almaty?m=...`, потом search с `rubricId/60340` — без `/page/N`.
2. **`m=76.893,43.218/12`** — географическое ограничение Алматы (из ваших viewpoint).
3. **Infinite scroll** вместо клика по пагинации.
4. **`service_workers="block"`** — частая причина «тишины» в Playwright.
5. **`DEBUG_LOG_ALL_API`** — в консоли видно все `catalog.api.2gis.*` запросы.
6. **Фильтр `.ru/.com/.kz`** — на случай другого домена.
7. **Сохраняем только ответы с `result.items`** — меньше мусора, но видно `[skip] пустой items`.

---

## Как проверить прогон

**Успех выглядит так:**
```
[api] 200 https://catalog.api.2gis.ru/3.0/items?...
[saved] 20260611T...__items__page1__rubric60340.json (12 items)
[api] 200 https://catalog.api.2gis.ru/3.0/items?...page=2...
[saved] 20260611T...__items__page2__rubric60340.json (12 items)
```

**Если снова 0 файлов:**

| Что в консоли | Значение |
|---------------|----------|
| Нет строк `[api]` вообще | XHR не уходит — пришлите URL из адресной строки браузера после загрузки |
| Есть `[api]`, но `[skip] пустой items` | Ловим не тот endpoint — пришлите полный URL из `[api]` |
| `[api] 403` / `429` | Rate limit — увеличьте `SCROLL_PAUSE_MS` до 4000 |
| Только `markers`, нет `items` | Скролл не доходит до списка — увеличьте `SCROLL_ROUNDS` |

---

## На будущее (когда sniffer заработает)

Для массового сбора **не нужно скроллить UI** — в `httpx`-коллекторе достаточно:
- `rubric_id=60340`
- `viewpoint1` / `viewpoint2` из разведки
- `page=1,2,3...` пока `page * page_size < filters.rubrics[0].count`

Скролл нужен только на этапе разведки, чтобы подтвердить, что infinite scroll = те же `/3.0/items` с растущим `page`.

---

Запустите обновлённый скрипт и пришлите вывод консоли (особенно строки `[api]` и `[saved]`/`[skip]`). По ним сразу скажу, готовы ли мы к шагу 2 (`parser.py`) или нужна ещё одна мелкая правка.

*Ask mode — файлы сам не правлю. Если хотите, чтобы я применил изменения в проекте, переключите Agent mode.*

---

## 💬 Сообщение 4

**Пользователь:**

```
PS C:\Users\Arailym\Downloads\some_proj> & C:\Users\Arailym\AppData\Local\Programs\Python\Python313\python.exe c:/Users/Arailym/Downloads/some_proj/playwright_sniffer.py
1) Открываю базовый Алматы: https://2gis.kz/almaty?m=76.893,43.218/12
[api] 200 https://catalog.api.2gis.ru/3.0/profile/data?key=c7f1a769-c8a5-4636-b14d-d8c987808a12&user_id=bd8176e3-e9e3-4732-ad09-1e2541d0b863&stat%5Bsid%5D=cd48fe4d-875a-4
[api] 200 https://catalog.api.2gis.ru/3.0/ads/advise/gta/online?key=c7f1a769-c8a5-4636-b14d-d8c987808a12&stat%5Bsid%5D=cd48fe4d-875a-4ba4-83fb-22f6db91cbbf&stat%5Buser%5D
[api] 200 https://catalog.api.2gis.ru/3.0/items/byid?id=70000001076150305&key=c7f1a769-c8a5-4636-b14d-d8c987808a12&locale=ru_KZ&fields=items.locale,items.flags,items.sear
[saved] 20260613T073231__byid__pagenopage__rubricno_rubric.json (1 items)
2) Перехожу на поиск: https://2gis.kz/almaty/search/%D0%BF%D0%B0%D1%80%D0%BA%D0%BE%D0%B2%D0%BA%D0%B0/rubricId/60340?m=76.893,43.218/12
   Жду первичные XHR (6000 мс)...
[api] 200 https://catalog.api.2gis.ru/3.0/profile/data?key=c7f1a769-c8a5-4636-b14d-d8c987808a12&user_id=bd8176e3-e9e3-4732-ad09-1e2541d0b863&stat%5Bsid%5D=cd48fe4d-875a-4
[api] 200 https://catalog.api.2gis.ru/3.0/markers/clustered?key=c7f1a769-c8a5-4636-b14d-d8c987808a12&map_width=984&map_height=844&locale=ru_KZ&rubric_id=60340&allow_delet
[saved] 20260613T073237__clustered__pagenopage__rubric60340.json (103 items)
3) Скроллю панель результатов (12 раз)...
   [1] панель не найдена, пробую wheel fallback
   [2] scroll ok
   [3] панель не найдена, пробую wheel fallback
   [4] панель не найдена, пробую wheel fallback
   [5] панель не найдена, пробую wheel fallback
   [6] панель не найдена, пробую wheel fallback
   [7] панель не найдена, пробую wheel fallback
   [8] панель не найдена, пробую wheel fallback
   [9] панель не найдена, пробую wheel fallback
   [10] панель не найдена, пробую wheel fallback
   [11] панель не найдена, пробую wheel fallback
   [12] панель не найдена, пробую wheel fallback

Готово. Сохранено: 2 файлов
Папка: C:\Users\Arailym\Downloads\some_proj\samples
PS C:\Users\Arailym\Downloads\some_proj> 

вот такой результат я получила с двумя очень хорошими джсон файлами, в одном из них удалось даже собрать 103 парковок города. 
c:\Users\Arailym\Downloads\some_proj\samples\20260613T073231__byid__pagenopage__rubricno_rubric.json c:\Users\Arailym\Downloads\some_proj\samples\20260613T073237__clustered__pagenopage__rubric60340.json 
если что то нужно исправить что скажи, меня смущает 11 строк где панель не найдена, это нормально?

и прежде чем мы перейдем к 2 шагу можешь по подробнее рассказать про шаг 2
```

---

**Cursor AI:**

*Разберу оба сохранённых JSON — от этого зависит, нормален ли скролл и как устроить шаг 2.*

Отличный результат — **Шаг 1 можно считать выполненным**. Ниже разбор прогона, что смущает (и нормально ли это), и подробный план Шага 2.

---

## Оценка вашего прогона

### Что получилось хорошо

1. **API реально отвечает** — в консоли видны `catalog.api.2gis.ru` запросы, фильтры и сохранение работают.
2. **`markers/clustered` с 103 объектами** — ценная находка: один запрос даёт почти весь видимый viewport Алматы по рубрике 60340.
3. **`items/byid`** — полезный образец детальной карточки (адрес, `is_paid`, `capacity`, `attribute_groups` и т.д.), даже если этот конкретный объект — не парковка (случайный клик/подсветка на карте при загрузке Алматы).

### Про «панель не найдена» 11 раз — это нормально?

**Да, для текущего этапа это нормально и не блокер.**

Причины:

| Факт | Объяснение |
|------|------------|
| Данные уже пришли **до** скролла | На шаге 2 сразу ушёл `markers/clustered` → 103 items. Скролл ничего нового не добавил. |
| 2ГИС в этом режиме грузит **карту**, не список `/3.0/items` | Infinite scroll в боковой панели может отсутствовать или не быть scrollable-div в DOM. |
| `[2] scroll ok` — единичный успех | Эвристика иногда находит элемент, но это не стабильный механизм загрузки. |
| Новых `[saved]` после скролла нет | Значит скролл **не триггерил** новые XHR — и для разведки это ок. |

**Вывод:** предупреждения можно оставить или убрать из финального sniffer'а — на сбор данных это не влияет. Для Шага 3 (массовый сбор) скролл UI вообще не понадобится.

---

## Важное уточнение по двум JSON (критично для Шага 2)

Вы поймали **два разных endpoint'а** с **разной полнотой данных**:

| Endpoint | Что дал | Чего нет |
|----------|---------|----------|
| `/3.0/markers/clustered` (103 шт.) | `id`, `name`, `lat`/`lon`, `reviews`, `schedule`, тариф в `context.stop_factors` | `is_paid`, `capacity`, `address`, `attribute_groups`, `links`, `purpose` |
| `/3.0/items` (ваш ранний `sample_response.json`) | **Почти все ваши поля** | — |
| `/3.0/items/byid` | Максимум деталей по одному объекту | Нужен отдельный запрос на каждый id |

**Честная оценка:** 103 парковки из `clustered` — это хороший **список-кандидат**, но **не финальный источник** для таблицы. Парсер на Шаге 2 нужно писать в первую очередь под формат **`/3.0/items`** (ваш `sample_response.json` из Downloads). `clustered` — вторичный, урезанный формат.

Архитектурно на Шаге 3 будет так:
```
clustered/items → список id + координаты
       ↓
/3.0/items (пагинация) или /byid → полные поля
```

---

## Нужно ли что-то исправить в sniffer сейчас?

**Нет, для перехода к Шагу 2 — не обязательно.**

Опционально (когда дойдёте до коллектора, не сейчас):
- добавить в фильтр `/3.0/items` (не только `items|markers`);
- для sniffer'а пометить `clustered` отдельным типом в имени файла (у вас уже `__clustered__` — ок);
- убрать или понизить уровень warn про панель, чтобы не путало.

---

## Шаг 2 подробно: модель данных + нормализатор

### Цель Шага 2

Превратить **сырой JSON одной парковки** в **чистую структурированную запись** вашей таблицы — без браузера, без Google Sheets, без сбора всего города.

Это слой, который отделяет «как 2ГИС отдаёт данные» от «как мы их храним».

```
sample_response.json
        ↓
   parser.py  →  ParkingRecord (Pydantic)
        ↓
   print / CSV / 3 строки в консоль
```

Если парсер работает на 3–5 sample-объектах — можно строить коллектор (Шаг 3).

---

### Структура файлов проекта (минимум)

```
some_proj/
├── samples/                    # сырые JSON (уже есть)
├── src/
│   ├── __init__.py
│   ├── models.py               # схема ParkingRecord
│   ├── parser.py               # логика извлечения полей
│   └── utils.py                # мелкие хелперы (regex, schedule, address)
├── tests/
│   └── test_parser.py          # или блок if __name__ в parser.py
├── requirements.txt
└── README.md
```

На Шаге 2 **не нужны**: Playwright, httpx, Google Sheets, SQLite.

---

### Часть A: `models.py` — контракт данных

Опишите **финальную строку таблицы** как Pydantic-модель. Это контракт: коллектор и экспортёр подчиняются ему.

```python
from datetime import datetime
from enum import Enum
from typing import Optional

from pydantic import BaseModel, Field

class Tristate(str, Enum):
    YES = "Да"
    NO = "Нет"
    UNKNOWN = "Нет данных"

class ParkingRecord(BaseModel):
    id_2gis: str
    name: str
    address: Optional[str] = None
    latitude: float
    longitude: float
    url: str
    type: Optional[str] = None              # городская / ТЦ / БЦ ...
    target_object: Optional[str] = None
    working_hours: Optional[str] = None
    is_paid: Optional[bool] = None
    price_per_hour: Optional[float] = None
    raw_tariff: Optional[str] = None
    capacity: Optional[int] = None
    rating: Optional[float] = None
    reviews_count: Optional[int] = None
    has_disabled_parking: Tristate = Tristate.UNKNOWN
    has_ev_charging: Tristate = Tristate.UNKNOWN
    parsed_at: datetime = Field(default_factory=datetime.utcnow)
```

**Инженерные решения:**

- `Optional` там, где 2ГИС часто не отдаёт поле — лучше `null`, чем выдумка.
- `Tristate` для инвалидных мест и EV — явно показывает «нет данных».
- `parsed_at` ставит коллектор/парсер, не 2ГИС.
- Pydantic ловит битые типы на раннем этапе (рейтинг строкой и т.п.).

---

### Часть B: `parser.py` — одна входная функция

```python
def parse_parking_item(raw: dict, *, source: str = "items") -> ParkingRecord:
    ...
```

- `raw` — один элемент из `response.result.items[]`.
- `source` — `"items"` | `"clustered"` | `"byid"` (разные форматы; на Шаге 2 начинаете с `"items"`).

**Принцип:** одна функция-фасад + маленькие приватные хелперы:

```
parse_parking_item()
├── _extract_coords(raw)
├── _extract_address(raw)
├── _extract_tariff(raw)      → raw_tariff + price_per_hour
├── _extract_capacity(raw)
├── _extract_working_hours(raw)
├── _extract_disabled_parking(raw)
├── _extract_type_and_target(raw)
└── _build_url(id_2gis)
```

Каждый хелпер — 10–25 строк, с комментарием *почему* так, не *что* делает каждая строка.

---

### Часть C: маппинг полей (по вашему `sample_response.json` /items)

| Поле | Логика извлечения |
|------|-------------------|
| `id_2gis` | `raw["id"]` |
| `name` | `raw.get("name")` или `raw["name_ex"]["primary"]` |
| `latitude` / `longitude` | `raw["point"]["lat"]` / `["lon"]` — в clustered: `raw["lat"]` / `["lon"]` |
| `address` | `raw.get("address_name")` или собрать из `address.components[]` + район из `adm_div` |
| `url` | `https://2gis.kz/almaty/firm/{id}` — **проверить** на 1–2 id в браузере |
| `is_paid` | `raw.get("is_paid")` — только в `items`/`byid` |
| `raw_tariff` | из `attribute_groups`: тег `parking_price_comment`; fallback — склеить `parking_cost_parking_hour` + `parking_cost_parking_day` |
| `price_per_hour` | regex из атрибута с тегом `parking_cost_parking_hour`, напр. `"400 тнг./час"` → `400.0`; если не распарсилось → `None` |
| `capacity` | `int(raw["capacity"]["total"])` если есть |
| `rating` | `raw["reviews"]["general_rating"]` |
| `reviews_count` | `raw["reviews"]["general_review_count"]` |
| `working_hours` | `schedule` → `"Пн: 10:00–24:00; ..."` или `"круглосуточно"` если `is_24x7` |
| `has_disabled_parking` | `capacity.special_spaces` где `type == "handicapped"`: count > 0 → YES, иначе NO; нет блока → UNKNOWN |
| `has_ev_charging` | искать в `attribute_groups` теги вроде `parking_ev` / «зарядка»; чаще будет UNKNOWN |
| `type` | эвристика: `purpose_name`, `name` («ТРК», «БЦ»), `group[].type` |
| `target_object` | из `name` («Парковка **ТРК АДК**» → «ТРК АДК») или `group` с `type=="building"` |

**Критично:** `price_per_hour` и `type` — **эвристики**. В коде явно комментируйте: «может быть None / unknown — это ожидаемо».

---

### Часть D: `utils.py` — только то, что реально переиспользуется

```python
def parse_price_from_text(text: str) -> Optional[float]: ...
def format_schedule(schedule: dict) -> str: ...
def build_address(raw: dict) -> Optional[str]: ...
def get_attribute_by_tag(raw: dict, tag: str) -> Optional[str]: ...
```

Не выносите в utils одноразовые 2-строчные операции — иначе over-engineering.

---

### Часть E: тест на sample-файлах

Минимальный тест без pytest:

```python
# tests/test_parser.py или внизу parser.py
import json
from pathlib import Path

def main():
    path = Path("samples/../Downloads/sample_response.json")  # ваш полный items sample
    data = json.loads(path.read_text(encoding="utf-8"))
    items = data["result"]["items"]

    for raw in items[:3]:
        record = parse_parking_item(raw, source="items")
        print(record.model_dump())

if __name__ == "__main__":
    main()
```

**Критерий готовности Шага 2:**
- [ ] 3 объекта из `items` парсятся без exception
- [ ] у платной парковки заполнены `is_paid`, `raw_tariff`
- [ ] координаты — числа, не строки
- [ ] `has_disabled_parking` корректен там, где в JSON есть `special_spaces`
- [ ] нет дублей логики между полями

---

### Порядок реализации (маленькими итерациями)

| Итерация | Что делаем | Проверка |
|----------|------------|----------|
| **2.1** | `models.py` | импорт без ошибок |
| **2.2** | coords + id + name + url | 1 объект в консоль |
| **2.3** | address + working_hours | адрес читаемый |
| **2.4** | is_paid + tariff + price_per_hour | 400 из «400 тнг./час» |
| **2.5** | capacity + reviews + disabled | совпадает с sample |
| **2.6** | type + target_object (эвристики) | разумные значения, много `None` ок |
| **2.7** | опционально: ветка `source="clustered"` | partial record, без падений |

**Не делайте на Шаге 2:** SQLite, httpx, Google Sheets, обход всего города.

---

### Типичные ошибки (буду поправлять, если сделаете)

1. **Писать парсер только под `clustered`** — потеряете половину полей.
2. **Всегда ставить `is_paid=False`** — если поля нет, должно быть `None`.
3. **Гигантская функция на 200 строк** — разбить на хелперы.
4. **Смешивать парсинг и сохранение в файл** — parser только возвращает `ParkingRecord`.
5. **Жёстко кодировать пути** — `Path(__file__).parent` или аргумент CLI.

---

## Что у вас уже есть для старта Шага 2

| Файл | Роль |
|------|------|
| `Downloads/sample_response.json` | **главный** эталон для парсера (`/3.0/items`) |
| `samples/...__clustered__.json` | вторичный формат, позже — ветка `source="clustered"` |
| `samples/...__byid__.json` | образец максимальной детализации |

---

## Следующий шаг, когда скажете «поехали»

Начнём с **итерации 2.1 + 2.2**: `models.py` и извлечение `id`, `name`, координат, `url` — маленький код с комментариями, прогон на первой парковке из `sample_response.json` («Парковка ТРК АДК»).

*Ask mode — код в файлы сам не пишу. Переключите Agent mode, если хотите, чтобы я создал структуру проекта и мы шли итерация за итерацией.*
