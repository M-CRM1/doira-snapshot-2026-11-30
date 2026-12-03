# Снапшот чата «Подбор товаров в чате» (исполнитель, Sonnet 5.5) — 02–03.12

## 1. Зона
Подбор товаров клиенту в чате (наборы ChatOffer, «Клиент ищет», лист ожидания), цены/акции в наборе, чек и гарантия по брони (BronDocs/WarrantyPrint), отправка в Instagram/Telegram. Репозиторий doirastan-crm, копии — detached worktree в `.claude/worktrees/`.

## 2. Состояние
**В main (сдано через ворота):**
- (б)(в)(г) — 1a3adf190 (сдача 20261202T090745Z-podbor-hvosty-0487eef)
- (а) акции в наборе — c8566dd0a (20261202T100817Z-podbor-akciya-sd-c701a83)
- хвосты (1)(2) — 3e5511681 (20261202T110304Z-podbor-tails-ee3a1c5; DB: chat-offer-price 23/23, chat-offer-send 7/7, kassa-c3-rezhim-1c-db 7/7, kit-pair 39/39, stan OK)
- ранее: openFor b5e652ba0, сценарий корзины 54f34add8, малая 2 196d5def9, 70a42dc91, «Клиент ищет» 7d9b4769c, плитка 70d01e29c.
- origin/main на момент снапшота: f37b4f79e.

**Готово и НЕ сдано:**
- Малая 3 — копия `podbor-malaya3`, коммит d8d92bbb5; пересаженная на свежий main копия `podbor-m3`, коммит a09339bdd (cherry-pick выполнен, чисто). Слова «уже отправляли ДД.ММ в ЧЧ:ММ», Instagram «Имя: текст», Pdf::ENGINE_DOWN/BronDocs::NO_ENGINE, запись novoe 2026-12-02-nabor-povtor-ig-pdf.json. DB-сценарии/stan после пересадки НЕ прогнаны.
- (д) «товар появился» cron — копия `podbor-cron`, 43ea77d71 (bin/wait-arrived, system-map, ops install-cron `*/10`). Дифф «Сервер» дирижёр принял. После сдачи `ops install-cron` ставит владелец.

**В очереди ворот:** ничего.
**В работе:** ничего.

## 3. Копии (все чистые, незакоммиченного нет)
podbor-m3 (a09339bdd), podbor-malaya3 (d8d92bbb5), podbor-cron (43ea77d71), podbor-tails, podbor-hvosty, podbor-akciya, podbor-akciya-sd — три последние и tails/hvosty уже влиты, можно `git worktree remove`. podbor-cena2/malaya2 держит процесс — у «Ошибок».

## 4. Действующие решения дирижёра
- Вместо полного smoke --static: «мир ворот» (`ops/gate-world.sh`, читатели изменённых файлов) + все DB-сценарии, читающие изменённые файлы (обязательно шаг calcmoney) + `php bin/stan.php`. В докладе по сдаче — список прогнанных DB-сценариев.
- Сдача только `DOIRASTAN_GATE_LOCAL=1 sh ops/push.sh` (команда в CLAUDE.md), окна :00/:30, из очереди сам не снимать.
- Чаты/сессии не создавать. Живой кабинет под владельцем — только дирижёр.
- Порядок поручения: малая 3 → (д) → кадры 390 стенду по всем кускам → вердикт → память → «чат можно закрывать».
- Ревью диффа «Одной двери» (перенос deal_id при слиянии в FunnelMerge::moveToKeep для crm_chat_offers/shop_wait_list): не ломает ли «уже отправляли» (ChatOffer::history) и ChatShopDemand::arrive (merged_into, атомарный claim); FunnelMerge не трогать. Диф ещё не прочитан.

## 5. Ждёт владельца
Только `ops install-cron` после сдачи (д). Дыра зоны «Деньги» (ChatOffer.php/kassa-api.php нет в DeployGate::zoneOf) — у дирижёра/«Ошибок».

## 6. Начать преемнику
1. `git -C "D:/work/Рабочие папки/doirastan-crm" fetch origin`; в `.claude/worktrees/podbor-m3` — `git rebase origin/main`; БД 3399/doirastan_test; прогнать: bron-docs-povtor-db-scenario, bron-notify-povtor-db-scenario, bron-unsure-db-scenario, bron-zhurnal-sms (BRON_NOTIFY_DB=1), chat-offer-price-db-scenario (CHAT_OFFER_PRICE_DB=1), chat-offer-send-db-scenario (CHAT_OFFER_DB=1); `sh ops/gate-world.sh`; `php bin/stan.php`; `php bin/novoe-check.php`. Сдать в окне.
2. То же для podbor-cron (43ea77d71): пересадить на main, сдать; дирижёру — «ops install-cron ждёт владельца».
3. После входа в main — кадры 390 стенду (б)(в)(г), (а), хвосты, малая 3; прочитать присланный диф «Одной двери»; обновить память `sostoyanie-chata-podbor-02-12.md` (pull --rebase, add/commit/push); убрать копии `git worktree remove`; сообщить «работы нет, чат можно закрывать».
Оговорка: chain-sms-db-scenario и order-extra-pay-db-scenario (MAVIA_W2_DB, база mig_w2_test) локально не гонялись.
