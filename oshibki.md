# Снапшот чата «Ошибки» (ворота, пульт, сторож) — 30.11 19:11, СТОП по слову владельца

Копии: `D:\work\Рабочие папки\doirastan-crm\.claude\worktrees\<имя>`, все чистые (st=0). Круг ворот на ПК НЕ останавливал, он досчитывает.

## На бою и в воротах
- На бою `21ab3a806` (client-addr-dry), green = main = `21ab3a806`, замок чисто (deploy-status 19:11).
- Уже в main сегодня от меня: remote-сдача (gate-inbox), burn-fix («круг сгорел»), тест бюджета 1С, guard (прямой пуш → отказ), повтор мигающих + карантин В1 (+ «мигает часто»),
  photo-fix, wiz-fix, client-addr-dry. Ворота перезапущены 15:06 (heartbeat наружу идёт).
- В очереди ворот (всего 23 сдачи, круг 18:45 идёт; мои, без вердиктов): calc-nodb `…133228Z-calc-nodb-770cfb6` и `…135847Z-calc-nodb-ae94d42` (защита боевой базы от записи тестами расчёта —
  Tests::noDb, только CLI-пути, строка «база отключена для проверок»); gate-trust `…134032Z-gate-trust-b8b5e75` (КРАСНАЯ в круге 18:45, см. ниже); slim-always `…135017Z-slim-always-af6977f`
  (18 сторожей правил в быстрой проверке всегда).

## Копии с непушенным (до сдачи)
- gate-trust `91bbc2b07` (поверх b8b5e7502): лёгкий прогон по подписанной отметке (ops/gate-trust.sh, gate-key.sh, gate.yml шаг trust; ВЫКЛЮЧЕН без GATE_PC_TRUST). Коммит 91bbc2b07 чинит три
  падения круга 18:45 (id шага trust в ops-gate-autorevert, формат заметки с tree в ops-gate-local п23, убран register_shutdown_function) + e2e-тест (gate-key gen → ворота ставят подпись → gate-trust
  принимает, 1/1 зелёный). ДО СДАЧИ: после конца круга прогнать локально ops-gate-autorevert, ops-gate-local, ops-gate-run, ops-gate-trust, temp-files-hygiene, gate-night, gate-window; дифф дирижёру
  ДО очереди; сдавать ПОСЛЕ вердиктов calc-nodb ×2 и slim-always (пересадить на main). Старую сдачу b8b5e75 ворота делят пополам (она красная).
- pult-batch `9c8b4e2c1` (на main 21ab3a806): space-storefront (43b49bcaf: --yes для undo, хост ДО записи) + cleanup-unit-exempts-test (+bin/cleanup-unit-exempts-test.php) + lead-tasks-dup-pairs.
  Тесты ops-pult-batch 4/4, ops-space-storefront 9/9. ДО СДАЧИ: «сдавай» после вердиктов calc-nodb ×2/gate-trust/slim-always; ID дирижёру; затем строка владельцу (self-update → cleanup-unit-exempts-test
  показ → --apply → client-addr-dry texnoline → space-storefront mavia on --dry).
- load-watch `e50af4362`: сторож нагрузки (load_watch в gate.sh, 4/4) — готов, ждёт сдачи малой после пульта.
- quarantine-v1 `3ce31279e`: только ТЗ-кандидаты на разбор (docs), код В1 уже в main.
- Остальные копии (calc-nodb, slim-always, photo-fix, client-addr-dry) — уже сданы/в main, можно удалить после вердиктов.

## Как смотреть ворота
- `export DOIRASTAN_GATE_HOME=/d/doirastan-gate; sh ops/gate-local.sh status` (очередь, прогон, мигнувшие); журнал `/d/doirastan-gate/log/gate-20261130.log` (строки без «  |»); вердикты `D:\doirastan-gate\verdicts\<ID>.txt`;
  `ssh vps-ops deploy-status` (по одному вызову). Круг не подталкивать; drop только руками по слову дирижёра. Сдавать: `export DOIRASTAN_GATE_HOME=/d/doirastan-gate; DOIRASTAN_GATE_LOCAL=1 sh ops/push.sh` из чистой копии.
- Перезагрузка ПК в 16:51 убила цикл (поднялся сам); WSL: `MSYS_NO_PATHCONV=1 wsl -d doirastan-gate -u gate --exec bash …`.

## Задачи на завтра
1. MySQL-пользователь ТОЛЬКО на чтение для проверок расчёта (вернёт ~1,5 тыс. проверок) + защита по умолчанию: bin/test.php/test-worker сами включают noDb, если имя базы не `_test` и нет TESTS_ALLOW_LIVE_DB=1
   (локальные базы чатов: doirastan_test, shtraf_a_test, nalogi_n3v_test; спросить «Приход» и кассу; стенды «Живого тестирования» не слепить).
2. GATE_SMOKE_JOBS=7 (замер 4/6/7 при ПУСТОЙ очереди: скрипт `Claude_Cowork\jobs-bench.sh`, копия jobs-bench; дирижёр сказал «да»), затем круг без окон (GATE_LOOP_ALWAYS=1, GATE_SETTLE=60) — только после лёгкого прогона и слова дирижёра.
3. Включение лёгкого прогона — дирижёр ведёт владельца: gate-key.sh gen → секрет GATE_PC_KEY (GitHub) → GATE_PC_NAMES → GATE_PC_TRUST=1; сначала живая проба при выключенном («полный прогон: GATE_PC_TRUST не равно 1»).
4. В2/В3 по ТЗ docs/TZ-vorota-bystrye-karantin-oblasti-30-11.md; heartbeat «делю пополам, шаг N из M»; запоминать зелёные префиксы деления; ops-gate-autorevert в «всегда» при правке gate.yml/ops/gate*.sh.
5. Разведка пропусков браузерного блока в воротах (нет Chrome в WSL) → ТЗ в docs/; список 98 тестов-писателей: `Claude_Cowork\tests-db-writers-unguarded.txt`.

## Первый шаг преемнику
`sh ops/gate-local.sh status` → вердикты calc-nodb/slim-always/gate-trust в `verdicts\` → если красное — `check-*.log` (строки «✗»); затем пересадить gate-trust и сдать, потом pult-batch.
