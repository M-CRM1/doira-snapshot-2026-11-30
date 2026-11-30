# Снапшот чата «Пространство Mavia» — 30.11 ~19:10 (стоп владельца)

Исполнители остановлены, ворота не трогал. Код: `D:\work\Рабочие папки\doirastan-crm`, копии в `.claude\worktrees\`. Подробности — `C:\Users\user\Desktop\Claude_Cowork\tz\` (план проверки, проект карго, брифы, диффы `diff-*.patch`) и `TZ-mavia-servisnyj-sbor-cepochka-30-11.md`.

## На бою / в main (флаг service_fee ВЫКЛЮЧЕН, у других пространств всё прежнее)
- Каталог: `ShopCatalog::upsertOffer` (ключ variant) — main 8dd3bae86; OfferVariants (ось «Размер», ensure без дублей), модель ServiceFee/OrderChain/OrderMoney — main fbb5ffb2c; миграции 0906/0907 — 85fb24385; 0908 fee_uzs — 392d4757e; сдача 3 «заказ со сбором» (Orders::open/feeOf, oformlenie, Click-only) — main d3d0ac5ad, ждёт «Да» замка money у дирижёра.
- Пространство mavia.doiracrm.uz: настроено (склад «Под заказ», 18 разделов, 23 реквизита), витрина ЗАКРЫТА (302 на /cabinet/), «Приёмка по фото» подключена, не настроена.

## В очереди ворот (не трогать, ждать вердикты)
- push14: ID 20261130T133115Z-mavia-idx-6bd1dfd — space-storefront + site.noindex + docs (копия mavia-idx, верх 6bd1dfd63).
- push15: объединённая зонная сдача (money: Orders.php, oformlenie) — копия mavia-core, верх 25359667c; ID очереди смотреть в `scratchpad\push15.txt` (ключ «сдано в очередь»).
- Снятые мной (не восстанавливать): push12/push13 (краснели на odna-dver К4).

## Копии с непушенным
- mavia-core (25359667c, чисто): всё из push15 (А цепочка, Б «Что выкупить», витрина «три суммы», В+Г без приёма карго, ядро Orders, gab, ux).
- mavia-w2 (поверх 25359667c, ГРЯЗНО): волна блокеров проверяющего без зон — частично/не принято; исполнитель остановлен. Брать как черновик, прогнать тесты заново.
- mavia-idx (6bd1dfd63, чисто) — в очереди (push14). mavia-mig (0908/storefront, в main), mavia-o3/chain/buyout/gab/ux/vitr/upsert/money/fee — устаревшие, убрать `git worktree remove` после входа в main.

## Витрина mavia.doiracrm.uz — шаги
1) После push14 в main: чат «Ошибки» ставит обёртку `ops space-storefront <ключ> on|undo [--dry] [--index]`; 2) `--dry`, запись от www-data (site.storefront=yes, home_root=true, site.noindex=yes, задача на хост), 3) root: `php bin/space-provision.php --only=mavia --storefront`, 4) smoke /, /katalog/, robots.txt (Disallow: /), sitemap 404. Открыто с noindex; пустой каталог показывает «Здесь пока нет товаров». Снять индексацию: `--index`. Только домен doiracrm.uz.

## Блокеры включения флага (список проверяющего)
Закрыты в push15: запись shop_orders только через ядро; закуп не отдаётся cardSeen без права; приём карго убран. Открыты (волна w2 + завтра): OrderMoney при частичном выкупе (pending; «нет в наличии» без возврата — mismatch); 404 по флагу ПЕРВЫМ в order-money-api/chain-api/buyout-api; weigh — shop+sales, право boss||kassa||maySeeBuy; откат шага boss||kassa; журнал шага в той же транзакции; гонка OrderBuyout::markMany (FOR UPDATE на выкупы); «Исправить выкуп» с причиной; service-fee.php только владельцу режима «под заказ»; Orders::card() напрямую у AppsApi/bron-card.php/order-pick.php и orders-api list — проверить закуп-поля; снимок комиссии платёжки/тарифа в заказ + ship_cost_actual (миграция 0913, мой номер); оферта и SMS-шаблоны не утверждены (docs/TZ-mavia-oferta…, sms-шаблоны); full_prepay отклоняется.

## Проект приёма карго (код завтра)
`tz\proekt-priem-kargo-cherez-kassu-30-11.md`: вариант А+Б по образцу Bron::payPart, 3 сдачи: [1 вне зон] право boss||kassa, форма (способ, касса, номер перевода/причина для безнала), MoneyBook ARTICLES/DOC_KINDS 'order_cargo'; [2 money] Orders::acceptCargo+addShipPaid, KassaBook::postOrderCargo, фильтр kind=cargo в читателях платежей; [3 money] KassaShift источник «карго при получении». Допуск зоны и «ок» от дирижёра есть, диффы — ему до сдачи. Касса (чат) правит KassaBook/KassaShift после нас (доплата по чеку kind='debt').

## За владельцем
«Да» замку money (сдача 3, push15) и «база»; утверждение оферты/SMS в Eskiz; вход Габриэлы по коду (роль «Администратор» — право закупа по умолчанию есть); касса и счета mavia для приёма карго; «Приёмка по фото» — расход ИИ; платёж Click тестовый — только владелец; логотип.

## Первый шаг преемнику
Прочитать этот файл, `tz\plan-zhivoj-proverki-cepochki-mavia-30-11.md`, `scratchpad\push14.txt/push15.txt`; `sh ops/gate-local.sh status` (DOIRASTAN_GATE_HOME=/d/doirastan-gate); дождаться вердиктов push14/15; при RED — чинить по журналу, пересдавать полной командой с DOIRASTAN_GATE_LOCAL=1 (в окна :00/:30), зонные диффы показывать дирижёру ДО постановки.
