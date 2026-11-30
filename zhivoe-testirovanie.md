# Снапшот чата «Живое тестирование» — 30.11 ~19:10 (СТОП владельца)

Роль: проверяет стенды по слову дирижёра, код не правит; прогоны ведут исполнители Sonnet (effort high). Все php-серверы стендов остановлены, исполнители остановлены. Доклады — `C:\Users\user\AppData\Local\Claude-Data\claude_pzs8sxrjxfjjc\side-session-notes\local_28b5ed62-5e94-457f-81e3-166b494b26c6\*-stend-doklad.md`; снимки — `C:\Users\user\Desktop\Claude_Cowork\snimki\<тема>-30-11\`.

## Пройдены (sha → доклад)
- Разрешения публикации: `b274651de` (бот Б1–Б8 на `fb5b21a04`) → exempt-stend-doklad.md, прошло, UX без критичных.
- Проверка ответов агента словарём: `dff5e5dc6` → agent-warn-stend-doklad.md, D1–D5 прошли (D1 со снимками).
- Малая сдача экрана кассы: `8470e1151` → kassa-ux1-stend-doklad.md, прошло; «На кассира N» пишет приход на 100 000 вместо введённых 10 000 — вопрос по деньгам.
- Корзина чата (шаг 6): `61511b175`, перепроверка `3710ea409` → kassa-shag6-korzina-stend-doklad.md, прошло.
- Налоги Н4: `44f52d2d1`, проход 390/тёмная `32a7ffcdc` → nalogi-n4-stend-doklad.md, 12 из 12.
- Договор и подписи: `c8927b947` → hr-docs-stend-doklad.md. Р2/Р3 РОП, Импорт 1688 (`e6edc4a0c`) — свои доклады рядом.

## С дефектами, ждут правок и перегона
- Шаг 7 кассы: `00bc37b14` → `9b6c4088e`/`8d54cddcc` (kassa-shag7-k-utru-stend-doklad.md). Не исправлены Д1, Д2 (тёмная), Д4, З1 (старые доставки = now), дефекты 2 (чек в долг без состояния), 7 (фокус), 8 (тост). Границу суток по часам сервера не проверяли.
- Налоги Н3: `4e70e25d0` → nalogi-n3-stend-doklad.md: Д1 (уволенный: соцналог без начислений), Д2, Д3 (листок руководителя), ведомость на 390.
- Находка Н4: `MyMonth.php:726,806` — при утверждённой ведомости «Мой месяц» расходится с «Окончательным расчётом».

## Не закончен / не начат
- «Одна дверь» Д3: `6c1e452f1` (копия `odna-dver-d3b`). Готово: 34 брони побайтно как `main`, `address_id` по правилам. Осталось: без 0910 (миграции 0910 в sha нет — исполнитель клал файл из заметок), права person 5, 1440/390/тёмная, UX, раздел «Шторка «В бронь»» (16 шагов). Доклад не написан.
- Не начато: Подбор П3/П5, цепочка Mavia (после входа в main); перегоны по новым sha после правок (Н3, шаг 7, Д3).
- Зонная пачка (а)–(г) на бою — ждёт «Да» замку №1808 и выкатки `f802c92`; проверить после выкатки (см. proveryayushchij-spisok-zonnyh-sdach-30-11.md).

## Где копии и базы
- Копии `...\Рабочие папки\doirastan-crm\.claude\worktrees\*-qa`: `exempt-qa`, `agent-warn-qa`, `korzina-qa`, `kassa-ux1-qa`, `shag7-qa`, `nalogi-n3-qa`, `nalogi-n4-qa`, `odna-dver-d3b-qa`, `qa-live`. Убирать `git worktree remove --force <путь>` (чужие копии без этого суффикса не трогать).
- Базы `*_test` на mysqld 3398 (рядом остались, при желании `DROP`): kassa_stand_test, korzina_stand_test, exempt_*, agent_warn_*, shag7b_*, nalogi_*, kassa_ux1_*, d3_*, rop_*, hrd_*, vykup_stend_test, import_1688_stend_test.

## Как поднять стенд
1. Базы: mysqld 3398 (`...\Temp\claude\7bafe6f72fb4bfb2\222c48a0-...\scratchpad\f2-stand\mysqldata`, `C:\Users\user\tools\mysql80-dist`), 3399 (`C:\Users\user\doirastan-testdb`), прокси 3306→3398 (`node proxy.mjs` из scratchpad 97c14673-...). После перезагрузки ПК всё это умирает.
2. Копия: `git worktree add --detach .claude/worktrees/<имя>-qa <sha>`; `app/config.php` и `var/` из `qa-shag4`/`korzina-qa` ($var в строке 3 → своя копия).
3. php: `php -d auto_prepend_file=<копия>/tests/qa/kassa-stand/db-local.php -S 127.0.0.1:<порт> -t public dev/router-site.php` с SPACE=texnoline KZ_DB_PORT=3398 KZ_DB_USER=root KZ_DB_PASS=; мок 1С `php -S ... dev/mock-1c/router.php`. Стенд только в СВОЕЙ копии и базе; чужие копии не трогать.
4. Сиды — штатным путём (классы, не INSERT); прямой INSERT только с пометкой «сид мимо бизнес-логики».

## Первый шаг преемнику
Прочитать список правок от дирижёра по шагу 7, Н3, Н4 и Д3 с новыми sha, поднять базы (п.1) и перегнать Д3 на `6c1e452f1` (+0910), затем шаг 7 и Н3 на новых sha. Правила: живые сделки не открывать, «Смотреть как» не включать, исполнители `Agent` — sonnet, эффорт high, доклад по каждому стенду сразу.
