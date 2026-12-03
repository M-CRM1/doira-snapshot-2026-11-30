# Чат «Ошибки (ворота, пульт, сторож, вход)» — снапшот 02.12 вечер → 03.12

## 1. Что за чат и зона
Исполнитель дирижёра (local_28b5ed62…). Зона: ворота сдач на ПК (`ops/gate-local`, `ops/gate-run.sh`, `ops/gate-db.sh`, шаг `calcmoney`, ночной проход), пульт сервера (`ops/ops.sh`, `ssh vps-ops`), сторожа правил и мигающие наборы, память ПК/WSL ворот, вход и права (двухэтапный вход, «Забыли пароль», самовосстановление пароля, снятие блокировки входа). Отвечает дирижёру через SendMessage (не владельцу). Каждый ход — таблица «Задача | Состояние | Где | Дальше» и строка «Ждёт пуша».

## 2. Состояние
- В main и на бою (green = main = f37b4f79e на 02.12 ~17:00): ворота «снимок схемы базы сам + догон» (ID calcmoney-e3c9996), `calcmoney`, карта pick «файл → наборы», зона «Деньги» расширена (zonepick-0e7a768), listedRole (понижение admin→manager при молчащем списке, команда `staff-source`), vhost two-step + сторож `vhost-allow-auth-targets`, «Забыли пароль» (forgot1), самовосстановление пароля двумя каналами (миграция 0931, `login-channels`), снятие блокировки входа (`login-unlock`, 9ddc…→7298f688e) и малая доработка (почта, слот, 3-е снятие: unlock2-3320d7b, в main как 49fb359e3), пульт: `two-step-check`, `live_conf`, потолок 20 с, строки `self-update` (ID twocheck-076e934, OK, 64cda8436).
- В очереди ворот моих сдач: нет.
- Готово и НЕ сдано: копия `unlock3`, коммит **4e24429fa** (поверх 3320d7b5a — при сдаче push.sh сам перенесёт на main): дефекты стенда D1–D3 по снятию блокировки — значок и кнопка в строке списка «Сотрудники» (partial `app/partials/team-list-row.php`), итог в карточке КОДОМ `unlock=…` (`LoginUnlock::noteOf`), блокировки списка одним чтением (`LoginUnlock::lockedSet`), мелочи (плашка на 390, слова лимита SMS, «Сохранить пароль» в приглашении). Дифф: `oshibki-unlock3-diff.patch` в папке заметок дирижёра. Дирижёр дал «СДАВАЙ после входа 3320d7b5a» — вход состоялся, сдача НЕ запущена: фоновый наблюдатель (сдать после малой) завершился ошибкой и не запустил push.sh. Наблюдателей сейчас нет, снимать нечего.
- В работе: сторож неопределённых имён js на весь `public/assets` (копия `jsundef`, чистая, на main c7cfd4cb7; помощник `tests/_js-undef.js` и `tests/js-no-undef-publish.php` в main). Начато только чтение; сырой проход не завершён.
- Висящее: красные наборы ночного прохода 02.12 («Mavia» починила order-buyout; «Импорт»: гонка второго процесса в import-moq-e2 ходит в базу как root без пароля — хозяину передано); известно красные ворот (окружение): client-refund-db (нужна привилегия PROCESS), kurs-prava-db (нет php-cgi); `bron-deal-mismatch` (c178be24a, копия `modflags`) не сдан; напоминание про db-наборы в push.sh (78dedd417) не сдано; убрать из `ops/gate-db-seed.txt` два набора после починки «РОПа» (rop-db-red).

## 3. Копии-worktree (.claude/worktrees/…)
Незакоммиченного нет ни в одной моей копии. Мои: calcmoney, twocheck, listedrole, forgot, forgot1, unlock, unlock2, unlock3 (4e24429fa не в main), zonepick, zonea, twostep, jsundef (чистая). Влитые убрать: `git worktree remove <путь>` из корня doirastan-crm. Служебные скрипты правок лежат в `D:\doirastan-gate\oshibki-*.php|sh` (на ПК, не в репозитории).

## 4. Как устроены ворота и выкатка
1. Сдача только `DOIRASTAN_GATE_LOCAL=1 sh ops/push.sh` из корня чистой копии (с `DOIRASTAN_GATE_HOME=/d/doirastan-gate`): быстрая проверка → `refs/queue` (ID) → круг ворот в WSL `doirastan-gate` в окна :00/:30; вердикт — `D:\doirastan-gate\verdicts\<ID>.txt` (первая строка OK/RED).
2. Принятая пачка уходит в main; облачный прогон «Проверки» двигает `green` (шаг 20–60 мин); сервер берёт `green`.
3. Замок выкатки: зона «Деньги»/«Вход»/«сервер» — бот спрашивает «Да» у владельца (в Telegram), потом деплой; в журнале `ssh vps-ops logs deploy`.
4. Шаг `calcmoney` гоняет наборы с базой; снимок схемы собирают ворота сами при пустой очереди (`gate.sh snapdb`), красное при догоне — файл `catchup-red/` и строка в `gate.sh status`, откатов нет.
5. Пульт `ssh vps-ops <команда>`; новую версию ставит владелец (`self-update`, ждёт «Да» в боте до 30 мин, это не зависание). Урок: правки скриптами PHP с «\n» ломают shell — сторож в `tests/gate-snapdb.php`.

## 5. Что ждёт владельца
Обновление пульта (`self-update`) — одно «Да» (после него работают login-channels, login-unlock, staff-source, two-step-check, live_conf); команды окружения ворот (привилегия PROCESS, php8.2-cgi); cron сброса кэша WSL и лимит памяти в `.wslconfig` (по слову дирижёра); перевод агента печати уже сделан. Удалить мусор `C:\audit` (след моего прежнего теста, исправлено).

## 6. С чего начать преемнику
1. Прочитать эту запись и `sostoyanie…` дирижёра; `git fetch`; `sh ops/gate-local.sh status` с `DOIRASTAN_GATE_HOME=/d/doirastan-gate` — очередь пуста?
2. Сдать D1–D3: в копии `unlock3` (HEAD 4e24429fa) выполнить `git fetch && git rebase origin/main`, затем `export DOIRASTAN_GATE_HOME=/d/doirastan-gate; DOIRASTAN_GATE_LOCAL=1 sh ops/push.sh` (в фоне под timeout, лог в `D:\doirastan-gate`); ID прислать дирижёру. После выкатки — повтор стенда 390/1280.
3. Взять задачу js-undef: копия `jsundef`; по каталогам `node --expose-internals tests/_js-undef.js --ext=public/assets <каталог>`; расширить список глобалов, исключить `*.min.js`, довести шум до нуля, подключить наборы по разделам (храповик); `client-door.js:4105` и `kassa-bron.js:368` не трогать (у «Одной двери»); доклад дирижёру: реальные находки по разделам и кому отданы.
