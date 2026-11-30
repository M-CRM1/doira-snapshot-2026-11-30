# Снапшот 30.11 ~19:10 — чат «Импорт товаров из 1688 (Mavia)» (исполнитель Sonnet)

## Что на бою
- Миграция 0899 (таблицы shop_import_1688 + журнал) и ТЗ docs/TZ-import-1688-mavia-30-11.md — в main (78e873acc и далее). Кода импорта на бою НЕТ.
## В очереди ворот (не трогать)
- И1: ID 20261130T130448Z-import-1688-mig-783db0c, коммит 783db0caa (копия .claude\worktrees\import-1688-mig, чисто). Цепочка: код И1 + Import1688Store::forProduct (6cc443bf2) + DB-сценарий. Прежняя 6bf1286 — RED (снята).
## Копии с непушенным (.claude\worktrees\..., все чистые)
- fix-stub-1140 — d8d22bdf2: СРОЧНО, общий код. Publications::stub() (`t.space_id = ?`, params [sid,sid,price]) + publish/api.php, tg-api.php (PDOException не показывать сырым) + тесты sql-aggregate-subquery и publications-stub-db-scenario (3399, PUBLICATIONS_DB=1). phpstan rc=0, зоны — вне. НЕ поставлена (waiter остановлен): поставить полной командой в окно :00/:30.
- import-1688-a — 8d5b31da6: 0902 (7dcd9d697-аналог 8780c6a7b, зона «База») + И2а (fd4415a3a, e14c48076, карта системы 8d5b31da6) поверх 6cc443bf2. Сдавать ПОСЛЕ входа И1 в main, затем ребейз (в А нет DB-сценария 783db0caa).
- import-1688-b — 2fd4ea112: И3 поверх 8d5b31da6 (с блокерами ревью 1–4 и пп. 6–12 закрыты; тесты 164/164 с IMPORT_1688_DB=1 на 3399). Сдавать после И2а, по слову дирижёра; cron на бою не включать.
- import-1688 (старый) и import-1688-i2a/-i3 — устаревшие цепочки, не сдавать (старая база, app/config.php стенда лежит в import-1688 — среда ПК, из-за него краснел ПРМ-52).
## Блокеры и формула
- До включения флага у Mavia: Import1688Price — режим «товар без наценки/доставки» (price_mode) под ServiceFee::compute из main (item=¥×курс×(1+запас 3 %); сбор 12 % мин. 30 000 и карго — отдельно); тест «цена карточки = item из ServiceFee». Ключи modules.shop.service_fee.* у чата «Mavia». Цена карточки = item (+ fee?) — подтвердить с ним.
- Доработка И2а: draft() ставит seo_title/seo_description (+uz); «Текст для покупателя» — за хозяйкой. Рекомендации ux-audit-30-11.md (раздел импорта) не разбирались.
- Правила ворот для новых шторок: asset_url (не filemtime), MoneyFmt, ui-form-adopted (_min 84), .table-wrap, запись карты системы; smoke --static на ПК красный только wiz-step4 (среда).
## Платное / за владельцем
- Тариф TMAPI не куплен (тестовый ключ: осталось ≤12 вызовов, без слова дирижёра не тратить; ключ в tmapi-test-key.txt — не печатать). Флаг modules.shop.import_1688.on у Mavia, ключ сервиса, cron перепроверки — только владелец/дирижёр.
- В общей тестовой базе 3399 вручную накатан только файл 0899 (без записи в migrations).
## Первый шаг преемнику
1) Посмотреть вердикт 20261130T130448Z-import-1688-mig-783db0c в D:\doirastan-gate\verdicts. 2) Поставить fix-stub-1140 (d8d22bdf2) полной командой: `export DOIRASTAN_GATE_HOME=/d/doirastan-gate; unset DOIRASTAN_SLIM_MUST_BUDGET DOIRASTAN_SLIM_BUDGET DOIRASTAN_SLIM_SOFT_MUST DOIRASTAN_SLIM_LIGHT; DOIRASTAN_GATE_LOCAL=1 sh ops/push.sh` из корня копии. 3) После И1 в main — ребейз import-1688-a и сдача 0902, затем И2а, затем И3.
