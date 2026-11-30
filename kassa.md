# Снапшот чата кассы, 30.11 ~19:15 (СТОП владельца). Копии: D:\work\Рабочие папки\doirastan-crm\.claude\worktrees\<имя>, все detached, git не трогал.
## На бою: ничего из этого вечера (main ~21ab3a806). Подробности: память kassa-chat-sostoyanie-rabot.md, snapshot-2026-11-30-kassa.md.
## В очереди ворот (push.sh в фоне ждёт вердикта, не перезапускать):
- шаг 1 sdelka+kassa-pin+chek-qr верх 079e45691, ID 20261130T130420Z-sdelka-pokupki-079e456 (зона money app/Orders.php, чтение) — лог Claude_Cowork\vorota-shag1.log
- тест брони bron-pokupka-db 2273cda89 (tests/, без зон), ID 20261130T130731Z-bron-zadatok-test-2273cda — vorota-bron-zadatok-test.log
- UX кассы kassa-ux1: 9534bf85f + 8470e1151 + 4d4206bc4 (шторка «Выдать», перевод на карту, долг в карточке; kassa.php без зон) — vorota-ux-kassy2.log (первая сдача отбита chat-sell, починено 4d4206bc4)
## Копии с непушенным (путь, верх, состояние):
- basket-shtuka e93b6d3e6 чистая = шаг 5; шаг 4 b69985ebf (0887), шаг 5 e93b6d3e6; ставить по одной после OK шага 1.
- korzina-k0 d2bfab8bb чистая = шаг 6 корзина чата (0888, зона db; Д1б права, Д2, Д3, тест на базе 3399 chat-korzina-db-scenario); сдавать после шагов 1–5 и «прошло» стенда.
- shag7 ce8cd7a82 чистая: шаг 7 (0905 db, Kassa.php money, Cabinet.php auth), поверх шага 6 d2bfab8bb; ждёт перегона «Живого тестирования» (shag7-qa, 390 в браузере) и «сдавай» дирижёра; после шага 6.
- c3-ozhidaniya 5b36ba63d чистая: Ц3 (цена штуки, KassaPrice money, `own_sell` только где pricesOurs) + тесты + UnitReprice; basket-shtuka c6159f487 (тоже в этой копии, money) — НЕ утром: B-1…B-3, стык со сбором Mavia; зонные диффы в заметках дирижёра (c3-1-zonnyj-diff.md).
- doplata-yadro 043e29a5a ГРЯЗНАЯ (2 файла, правки по блокерам дирижёра прерваны): ядро «Принять доплату» ReceiptDebt, m=debt-pay, миграция сейчас 0913 → должна быть 0914; блокер: наличные доплаты в KassaShift::summary (новая функция + 1 строка), срок из pay_due, hasReturn, ReceiptDebt в DeployGate money, advance/warn, due_default, byClient.
- doplata-karta ccef0c956 ГРЯЗНАЯ (5 файлов): экран доплаты (карточка, шторка #dpay, список должников «Срок»); осталось: кнопка «Принять оплату» в строке должника, заголовок «Чек ЧК-… · долг K», «Принято N · остаток», «Мы просрочили» у поставщиков, плашка аванса.
- bron-zadatok-test, sdelka-pokupki, kassa-pin, chek-qr чистые (в очереди/в составе шага 1).
## Блокеры и решения дирижёра: шаги 1→2→3→6→7 по одному после OK; check_link не включать; «Одна дверь»/Mavia: KassaBook/KassaShift — кто сдал первым, второй пересаживается (Mavia правит summary/bronAdvances завтра под карго); номера миграций: мои 0914 (0905 — шаг 7); Ц3-1 исправлен; шаг 7: З1 — старые доставки не трогать; макет «Доплата и переплата» принят владельцем («Да, в код»), Figma 5777-6394, файл doplata-pereplata-ux-voprosy-30-11.md.
## Тесты на базе 3399 с shop_receipt_delivery: наборы теперь независимы (GET_LOCK), 3398/3399 поднимает «Живое тестирование».
## Первый шаг преемнику: смотреть vorota-*.log и /d/doirastan-gate/verdicts; после OK шага 1 запускать шаг 2 (копия basket-shtuka, git checkout b69985ebf, полная команда push.sh с DOIRASTAN_GATE_LOCAL=1), затем шаг 3; дальше шаги 6 и 7 и UX. Доплату — дозавершить ядро по списку выше, затем экран.
