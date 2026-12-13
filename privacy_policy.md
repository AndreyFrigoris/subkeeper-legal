<!-- locale:en -->

# Privacy Policy

Last updated: December 13, 2026

Sub Keeper ("we", "the app") respects your privacy. This policy explains what information the app processes and how.

## Delete your account

Sub Keeper is the name of the app on Google Play. If you signed in with Google or Apple, you can delete that sign-in and the data stored with it.

1. Open Sub Keeper.
2. Go to Settings → Account & Data.
3. Tap Delete cloud copy and confirm.

This deletes the sign-in and the cloud copy: the email address from that Google or Apple account, your subscriptions (names, amounts, currencies, and dates), your pricing country, and your reminder choices. The list on this phone stays unless you also choose Also erase this phone. Theme, language, and a Premium purchase stay on the phone. Premium is not cancelled. Uninstalling the app does not delete the cloud copy.

We keep the cloud copy until you delete it in the app or email support@subkeeper.app and ask us to delete it. After you do, we do not keep it.

## Summary

- Subscription data you enter is stored **locally on your device**
- A screenshot is read on your phone. If you choose a smarter read, that one image is sent to our server and Google and is not stored
- An account is **optional**. If you sign in with Google or Apple, a copy of your list is stored in Firebase so another phone can use it
- With your permission, we use **approximate location to detect your country** for regional price suggestions
- Optional feedback you send is delivered via **Telegram Bot API**
- Optional tips and Premium purchases are processed by **Google Play** or the **App Store**
- On Android and iPhone, an optional **rewarded ad** (Google AdMob) can unlock one extra subscription slot. On Android, AdMob may use the advertising ID. On iPhone the app does not ask permission to track you across other apps
- We use **Firebase Crashlytics** for crash reports (not for marketing analytics)
- Optional **ratings** go through Google Play or the App Store, not our servers
- We do **not** sell your personal data

## Information you provide

When you use the app, you may enter:

- Subscription names, amounts, currencies, billing dates, and related fields
- Custom subscription details and optional notes you choose to save
- App settings (theme, language, pricing region, default currency, notification preferences, onboarding status)
- Optional feedback text

Subscription and settings data are stored on your device using local storage (Hive). Your subscription list is sent to Firebase only if you sign in, as described below.

## Optional account

You can use the app with no account. The list then stays on this phone, and you can still export and import a file from Settings.

If you sign in with Google or Apple, in Settings → Account & Data, we store a copy in Firebase (Google), in the Netherlands. The copy includes the email address of that Google or Apple account, your subscriptions (names, amounts, currencies, dates, and the other fields you saved), your pricing country, and your reminder choices: the main switch, quiet hours, the weekly summary, the reminder time, and each subscription’s own reminder. Theme and language stay on each phone and are not part of the copy. Premium and slots earned from ads stay on the phone. Signing in does not unlock Premium and does not move a purchase to another phone.

Signing out leaves the list on the phone. The cloud copy stays until you delete it.

To delete the cloud copy, open Settings → Account & Data → Delete cloud copy. That removes the list from the account and deletes the sign-in. The list on this phone stays unless you also choose “Also erase this phone”. Uninstalling the app does not delete the cloud copy. You can also email support@subkeeper.app and ask us to delete it.

We do not sell this copy or use it for ads.

## Location data

If you allow location access, the app uses your device's approximate position to determine your **country code** (for example, UA, US, PL) via reverse geocoding (which may use platform / Google geocoding services).

We do **not** collect or store your precise GPS coordinates on our servers. The detected country may be saved locally to remember your pricing region.

You can deny location permission. The app will fall back to device region settings or let you choose the region and currency in Settings.

## Network requests

The app may:

- Download a public **price catalog** when you refresh regional prices or when bundled data is unavailable
- Request **currency exchange rates** (for example to show weekly digest totals in USD)
- Open third-party subscription management pages in your browser when you choose to
- Receive shared links from other apps (Share Target / paste) and process them **locally** to suggest a subscription

These catalog and rate requests do not include your full subscription list. Standard network metadata (such as IP address) may be processed by third-party hosts. We do not control their server logs.

## Screenshot of a charge

If you choose a screenshot, or share one into the app, the app first reads its text **on this phone** to suggest a service, amount, and date. That reading does not upload the image, and the image is not kept after reading.

If the phone cannot match the charge, or finds the service but not the charge date, you can choose a smarter read. That sends **this one image** to our server, which passes it to Google (Gemini) to read the service name, amount, currency, and date. We do not store the image. Google processes it only to return those details and does not receive your subscription list. You can cancel and add the subscription yourself instead. One smarter read is free; further smarter reads are part of Premium. A shared link is handled separately and is not read as a screenshot.

## A PDF or CSV you choose

If you choose a PDF or CSV, or share one into the app, the app reads it **on this phone** to find subscriptions it recognizes. The file might be a receipt, an export, or a bank statement. It is not uploaded and is not kept after reading. Other payments in the file are ignored. Only the subscriptions you choose to add are saved on this phone, together with the rest of your subscription list.

## Notifications

If you enable reminders, the app schedules **local notifications** on your device (including options such as quiet hours, weekly digest, custom reminder time, snooze, and price-change alerts where available). Notification content is generated locally from your subscriptions. We do not operate our own push-notification servers.

## Feedback

If you use in-app Feedback, the message text and basic app metadata (platform, app version, UI language) are sent to us through **Telegram’s Bot API**. Do not include passwords, payment card numbers, or other highly sensitive data in feedback. Telegram’s processing is subject to Telegram’s own terms and privacy policy.

## Ratings and reviews

You can open the Google Play or App Store listing from Settings to leave a public review. On a copy installed from the store we may also show the **system in-app review** dialog provided by Google or Apple. We do not receive your star rating or review text. We do not show a custom “rate 5 stars” screen or block the app until you rate.

## Purchases and tips

Optional **tips** and **Premium** purchases (when available) are processed by Apple App Store or Google Play. We receive purchase status needed to unlock features or confirm a tip. We do not receive your full payment card details. Tips / donations do **not** unlock Premium.

## Export and import

You may export or import a backup file (JSON) from Settings. Export/import happens on your device or through the system share sheet / file picker you choose. We do not host your backup files on our servers.

## Ads

On Android and iPhone, if you reach the free subscription limit, you may choose to watch an optional **rewarded ad** (Google AdMob) to unlock one extra subscription slot. We do not show banner or interstitial ads.

On Android, AdMob may process the **Advertising ID**. You can reset or limit it in your device settings. On iPhone, the app does not show Apple’s tracking permission prompt. AdMob may still process approximate device and network information and ad interaction data to deliver and measure the ad. This processing is subject to Google’s privacy policies.

Rewarded ads do **not** unlock Premium or custom-subscription features beyond the documented bonus slot.

## Crash reporting

We use **Firebase Crashlytics** (Google) to collect crash and stability reports so we can fix bugs. Reports may include device model, OS version, app version, stack traces, and similar technical diagnostics. They do **not** include your full subscription list, feedback message content, a screenshot you chose, or the text of a PDF or CSV you chose.

Crash collection is intended for release and profile builds; development (debug) builds typically do not send reports. Google’s processing of Crashlytics data is subject to Google’s privacy terms for Firebase.

We do **not** currently use Google Analytics or other third-party marketing analytics SDKs. If that changes, we will update this policy and store disclosures.

## Data retention and deletion

Local data remains on your device until you delete it in the app or uninstall the application. Uninstalling removes locally stored data. If you signed in, the cloud copy remains until you delete it in the app or ask us by email. Uninstalling removes only the data on that phone.

For feedback already sent via Telegram, contact us at the email below to request deletion where feasible. Crash reports retained by Firebase follow Google’s retention practices for Crashlytics.

## Children's privacy

The app is not directed at children under 13 (or the minimum age in your jurisdiction). We do not knowingly collect personal information from children. Store listings may further restrict access for minors where available.

## Changes to this policy

We may update this policy as features change. We will update the "Last updated" date and, where required, notify you in the app or store listing.

## Contact

Questions about privacy: support@subkeeper.app

## Your rights

Depending on your location (including the EU/EEA and Ukraine), you may have rights to access, correct, or delete personal data we process. Because most data is stored locally, you can delete it by removing subscriptions or uninstalling the app. If you signed in, you can delete the cloud copy in Settings → Account & Data, or email us. Contact us for other requests (including feedback deletion).

<!-- locale:uk -->

# Політика конфіденційності

Останнє оновлення: 13 грудня 2026

Sub Keeper («ми», «застосунок») поважає вашу конфіденційність. Ця політика пояснює, яку інформацію обробляє застосунок і як.

## Видалення облікового запису

Sub Keeper — назва застосунку в Google Play. Якщо ви входили через Google або Apple, цей вхід і дані, які зберігаються разом із ним, можна видалити.

1. Відкрийте Sub Keeper.
2. Перейдіть у Налаштування → Обліковий запис і дані.
3. Натисніть Видалити хмарну копію і підтвердьте.

Це видаляє вхід і хмарну копію: адресу електронної пошти цього облікового запису Google або Apple, ваші підписки (назви, суми, валюти і дати), країну цін і вибір нагадувань. Список на цьому телефоні лишається, якщо ви окремо не оберете «Також стерти на цьому телефоні». Тема, мова і покупка Premium лишаються на телефоні. Premium не скасовується. Видалення застосунку хмарну копію не стирає.

Хмарну копію ми зберігаємо, доки ви не видалите її в застосунку або не напишете на support@subkeeper.app і не попросите видалити її. Після цього ми її не зберігаємо.

## Коротко

- Дані про підписки зберігаються **локально на пристрої**
- Скриншот читається на телефоні. Якщо ви обираєте розумніше читання, це одне зображення надсилається на наш сервер і в Google і не зберігається
- **Обліковий запис не обов’язковий**. Якщо ви входите через Google або Apple, копія списку зберігається у Firebase, щоб нею міг скористатися інший телефон
- З вашого дозволу використовується **приблизна геолокація для визначення країни** та підказок цін
- Необов’язковий feedback надсилається через **Telegram Bot API**
- Чайові та покупки Premium обробляють **Google Play** або **App Store**
- На Android і iPhone можлива **винагороджувальна реклама** (Google AdMob) за додатковий слот. На Android AdMob може використовувати Advertising ID. На iPhone застосунок не питає дозвіл відстежувати вас в інших застосунках
- Для звітів про збої використовується **Firebase Crashlytics** (не маркетингова аналітика)
- Необов’язкові **оцінки** проходять через Google Play або App Store, не через наші сервери
- Ми **не продаємо** ваші персональні дані

## Інформація, яку ви надаєте

Ви можете вводити:

- Назви підписок, суми, валюти, дати списання та пов’язані поля
- Дані власних (custom) підписок
- Налаштування (тема, мова, регіон цін, валюта за замовчуванням, сповіщення, онбординг)
- Текст зворотного зв’язку

Підписки та налаштування зберігаються на пристрої (Hive). Список підписок надсилається у Firebase лише якщо ви входите в обліковий запис, як описано нижче.

## Необов’язковий обліковий запис

Застосунком можна користуватися без облікового запису. Тоді список лишається на цьому телефоні, а файл як і раніше можна експортувати й імпортувати в Налаштуваннях.

Якщо ви входите через Google або Apple, у Налаштуваннях → Обліковий запис і дані, ми зберігаємо копію у Firebase (Google), у Нідерландах. До копії входять адреса електронної пошти цього облікового запису Google або Apple, ваші підписки (назви, суми, валюти, дати та інші збережені поля), країна цін і вибір нагадувань: загальний перемикач, тихі години, тижневий підсумок, час нагадування і власне нагадування кожної підписки. Тема і мова лишаються на кожному телефоні і до копії не входять. Premium і слоти за рекламу лишаються на телефоні. Вхід не відкриває Premium і не переносить покупку на інший телефон.

Вихід залишає список на телефоні. Хмарна копія лишається, доки ви її не видалите.

Щоб видалити хмарну копію, відкрийте Налаштування → Обліковий запис і дані → Видалити хмарну копію. Список зникне з облікового запису, і вхід буде видалено. Список на цьому телефоні лишиться, якщо ви окремо не оберете «Також стерти на цьому телефоні». Видалення застосунку хмарну копію не стирає. Можна також написати на support@subkeeper.app і попросити нас видалити її.

Ми не продаємо цю копію і не використовуємо її для реклами.

## Дані про місцезнаходження

За дозволом застосунок використовує приблизне положення, щоб визначити **код країни** через зворотне геокодування (може використовуватися платформа / сервіси Google).

Ми **не зберігаємо** точні GPS-координати на своїх серверах. Країна може зберігатися локально. Ви можете відмовити в доступі й обрати регіон вручну в Налаштуваннях.

## Мережеві запити

Застосунок може:

- Завантажувати публічний **каталог цін**
- Запитувати **курси валют** (наприклад, для підсумку дайджесту в USD)
- Відкривати сторінки керування підписками у браузері на ваш вибір
- Отримувати посилання з інших застосунків (Share / вставка) і обробляти їх **локально**

Ці запити не містять повного списку ваших підписок. Мережеві метадані (IP) можуть оброблятися сторонніми хостами.

## Скриншот списання

Якщо ви обираєте скриншот або надсилаєте його через «Поділитися», застосунок спершу читає текст **на цьому телефоні**, щоб підставити сервіс, суму і дату. Це читання нікуди не надсилає зображення, і після нього зображення не зберігається.

Якщо телефон не впізнав списання або знайшов сервіс, але не дату, ви можете обрати розумніше читання. Тоді **це одне зображення** надсилається на наш сервер, а звідти в Google (Gemini), щоб прочитати назву сервісу, суму, валюту і дату. Ми не зберігаємо зображення. Google обробляє його лише щоб повернути ці дані і не отримує список ваших підписок. Можна скасувати і додати підписку самому. Одне розумніше читання безкоштовне; подальші входять у Premium. Посилання з «Поділитися» обробляється окремо і не читається як скриншот.

## PDF або CSV, який ви обираєте

Якщо ви обираєте PDF або CSV чи надсилаєте файл через «Поділитися», застосунок читає його **на цьому телефоні**, щоб знайти знайомі підписки. Це може бути чек, експорт або банківська виписка. Файл нікуди не надсилається і не зберігається після читання. Інші платежі з файлу ігноруються. На телефоні зберігаються лише ті підписки, які ви самі додасте, разом із рештою списку.

## Сповіщення

Якщо увімкнено нагадування, застосунок планує **локальні сповіщення** на пристрої (тихі години, щотижневий дайджест, свій час, snooze, сповіщення про ціну — за наявності). Вміст формується локально. Власних push-серверів у нас немає.

## Зворотний зв’язок

Текст feedback і базові метадані (платформа, версія, мова інтерфейсу) надсилаються нам через **Telegram Bot API**. Не надсилайте паролі чи дані карток. Обробка Telegram регулюється їхніми правилами.

## Оцінки та відгуки

У Налаштуваннях можна відкрити сторінку Google Play або App Store, щоб залишити публічний відгук. У копії з магазину ми можемо також показати **системне вікно оцінки** Google або Apple. Текст і зірки відгуку нам не надходять. Ми не показуємо власний екран «поставте 5 зірок» і не блокуємо застосунок, доки ви не оціните.

## Покупки та чайові

Чайові та Premium (коли доступні) обробляють Apple або Google. Ми отримуємо статус покупки. Дані картки нам не передаються. Чайові **не** відкривають Premium.

## Експорт та імпорт

Ви можете експортувати / імпортувати резервну копію (JSON) у Налаштуваннях. Файли залишаються у вас (share sheet / файловий менеджер). Ми не хостимо ваші бекапи.

## Реклама

На Android і iPhone після досягнення безкоштовного ліміту підписок ви можете за бажанням переглянути **винагороджувальну рекламу** (Google AdMob), щоб отримати +1 слот. Банерів і interstitial немає.

На Android AdMob може обробляти **Advertising ID**. Його можна скинути або обмежити в налаштуваннях пристрою. На iPhone застосунок не показує системне вікно дозволу на відстеження. AdMob усе одно може обробляти приблизні дані пристрою/мережі та взаємодію з рекламою, щоб показати ролик і виміряти його. Це регулюється політиками Google.

Реклама **не** відкриває Premium і не розблоковує custom поза задокументованим бонус-слотом.

## Звіти про збої

Ми використовуємо **Firebase Crashlytics** (Google) для звітів про збої: модель пристрою, версія ОС і застосунку, stack trace та подібна технічна діагностика. **Повний список підписок**, текст feedback, скриншот, який ви обрали, і текст PDF або CSV, який ви обрали, туди не потрапляють.

Збір зазвичай увімкнено в release / profile; у debug-збірках звіти зазвичай не надсилаються. Обробка Google — за умовами Firebase.

**Google Analytics** та інші маркетингові SDK аналітики зараз **не** використовуються. При зміні оновимо політику.

## Зберігання та видалення

Локальні дані можна видалити в застосунку або деінсталяцією. Якщо ви входили, хмарна копія зберігається, доки ви не видалите її в застосунку або не попросите нас електронною поштою. Видалення застосунку стирає лише дані на цьому телефоні. Щодо вже надісланого feedback — напишіть на email нижче. Звіти Crashlytics зберігаються за практиками Google.

## Діти

Застосунок не призначений для дітей до 13 років (або мінімального віку у вашій юрисдикції).

## Зміни політики

Ми можемо оновлювати політику. Дата оновлення змінюється; за потреби повідомимо в застосунку або в магазині.

## Контакт

support@subkeeper.app

## Ваші права

Залежно від місця проживання (зокрема ЄС/ЄЕЗ та Україна) ви можете мати права на доступ, виправлення чи видалення даних. Більшість даних локальні — їх можна видалити в застосунку. Якщо ви входили, хмарну копію можна видалити в Налаштуваннях → Обліковий запис і дані або написавши нам. Інші запити — на email вище.

<!-- locale:ru -->

# Политика конфиденциальности

Последнее обновление: 13 декабря 2026

Sub Keeper («мы», «приложение») уважает вашу конфиденциальность. Эта политика объясняет, какую информацию обрабатывает приложение и как.

## Удаление учётной записи

Sub Keeper — название приложения в Google Play. Если вы входили через Google или Apple, этот вход и данные, которые хранятся вместе с ним, можно удалить.

1. Откройте Sub Keeper.
2. Перейдите в Настройки → Учётная запись и данные.
3. Нажмите Удалить облачную копию и подтвердите.

Это удаляет вход и облачную копию: адрес электронной почты этого аккаунта Google или Apple, ваши подписки (названия, суммы, валюты и даты), страну цен и выбор напоминаний. Список на этом телефоне остаётся, если вы отдельно не выберете «Также стереть на этом телефоне». Тема, язык и покупка Premium остаются на телефоне. Premium не отменяется. Удаление приложения облачную копию не стирает.

Облачную копию мы храним, пока вы не удалите её в приложении или не напишете на support@subkeeper.app и не попросите удалить её. После этого мы её не храним.

## Кратко

- Данные о подписках хранятся **локально на устройстве**
- Скриншот читается на телефоне. Если вы выбираете более умное чтение, это одно изображение отправляется на наш сервер и в Google и не хранится
- **Учётная запись не обязательна**. Если вы входите через Google или Apple, копия списка хранится в Firebase, чтобы ею мог воспользоваться другой телефон
- С вашего разрешения используется **приблизительная геолокация для определения страны** и подсказок цен
- Необязательный feedback отправляется через **Telegram Bot API**
- Чаевые и покупки Premium обрабатывают **Google Play** или **App Store**
- На Android и iPhone возможна **вознаграждаемая реклама** (Google AdMob) за дополнительный слот. На Android AdMob может использовать Advertising ID. На iPhone приложение не спрашивает разрешение отслеживать вас в других приложениях
- Для отчётов о сбоях используется **Firebase Crashlytics** (не маркетинговая аналитика)
- Необязательные **оценки** проходят через Google Play или App Store, не через наши серверы
- Мы **не продаём** ваши персональные данные

## Информация, которую вы предоставляете

Вы можете вводить:

- Названия подписок, суммы, валюты, даты списания и связанные поля
- Данные своих (custom) подписок
- Настройки (тема, язык, регион цен, валюта по умолчанию, уведомления, онбординг)
- Текст обратной связи

Подписки и настройки хранятся на устройстве (Hive). Список подписок отправляется в Firebase только если вы вошли, как описано ниже.

## Необязательная учётная запись

Учётная запись не обязательна. Без неё список остаётся на этом телефоне, файл по-прежнему можно экспортировать и импортировать в Настройках.

Если вы входите через Google или Apple, в Настройках → Учётная запись и данные, мы храним копию в Firebase (Google), в Нидерландах. В копию входят адрес электронной почты этого аккаунта Google или Apple, ваши подписки (названия, суммы, валюты, даты и остальные сохранённые поля), страна цен и выбор напоминаний: общий переключатель, тихие часы, сводка на неделю, время напоминания и собственное напоминание каждой подписки. Тема и язык остаются на каждом телефоне и в копию не входят. Premium и слоты за рекламу остаются на телефоне. Вход не открывает Premium и не переносит покупку на другой телефон.

Выход оставляет список на телефоне. Облачная копия остаётся, пока вы её не удалите.

Чтобы удалить облачную копию, откройте Настройки → Учётная запись и данные → Удалить облачную копию. Список исчезнет из учётной записи, и вход будет удалён. Список на этом телефоне останется, если вы отдельно не выберете «Также стереть на этом телефоне». Удаление приложения облачную копию не стирает. Можно также написать на support@subkeeper.app и попросить нас удалить её.

Мы не продаём эту копию и не используем её для рекламы.

## Данные о местоположении

При разрешении приложение использует приблизительное положение, чтобы определить **код страны** через обратное геокодирование (может использоваться платформа / сервисы Google).

Мы **не храним** точные GPS-координаты на своих серверах. Страна может сохраняться локально. Вы можете отказать в доступе и выбрать регион вручную в Настройках.

## Сетевые запросы

Приложение может:

- Загружать публичный **каталог цен**
- Запрашивать **курсы валют** (например, для итога дайджеста в USD)
- Открывать страницы управления подписками в браузере по вашему выбору
- Получать ссылки из других приложений (Share / вставка) и обрабатывать их **локально**

Эти запросы не содержат полного списка ваших подписок. Сетевые метаданные (IP) могут обрабатываться сторонними хостами.

## Скриншот списания

Если вы выбираете скриншот или отправляете его через «Поделиться», приложение сначала читает текст **на этом телефоне**, чтобы подставить сервис, сумму и дату. Это чтение никуда не отправляет изображение, и после него изображение не хранится.

Если телефон не узнал списание или нашёл сервис, но не дату, вы можете выбрать более умное чтение. Тогда **это одно изображение** отправляется на наш сервер, а оттуда в Google (Gemini), чтобы прочитать название сервиса, сумму, валюту и дату. Мы не храним изображение. Google обрабатывает его только чтобы вернуть эти данные и не получает список ваших подписок. Можно отменить и добавить подписку самому. Одно более умное чтение бесплатно; следующие входят в Premium. Ссылка из «Поделиться» обрабатывается отдельно и не читается как скриншот.

## PDF или CSV, который вы выбираете

Если вы выбираете PDF или CSV или отправляете файл через «Поделиться», приложение читает его **на этом телефоне**, чтобы найти знакомые подписки. Это может быть чек, экспорт или банковская выписка. Файл никуда не отправляется и не хранится после чтения. Остальные платежи из файла игнорируются. На телефоне сохраняются только те подписки, которые вы сами добавите, вместе с остальным списком.

## Уведомления

Если напоминания включены, приложение планирует **локальные уведомления** на устройстве (тихие часы, еженедельный дайджест, своё время, snooze, уведомления о цене — при наличии). Содержание формируется локально. Собственных push-серверов у нас нет.

## Обратная связь

Текст feedback и базовые метаданные (платформа, версия, язык интерфейса) отправляются нам через **Telegram Bot API**. Не отправляйте пароли или данные карт. Обработка Telegram регулируется их правилами.

## Оценки и отзывы

В Настройках можно открыть страницу Google Play или App Store, чтобы оставить публичный отзыв. В копии из магазина мы можем также показать **системное окно оценки** Google или Apple. Текст и звёзды отзыва нам не приходят. Мы не показываем собственный экран «поставьте 5 звёзд» и не блокируем приложение, пока вы не оцените.

## Покупки и чаевые

Чаевые и Premium (когда доступны) обрабатывают Apple или Google. Мы получаем статус покупки. Данные карты нам не передаются. Чаевые **не** открывают Premium.

## Экспорт и импорт

Вы можете экспортировать / импортировать резервную копию (JSON) в Настройках. Файлы остаются у вас (share sheet / файловый менеджер). Мы не хостим ваши бэкапы.

## Реклама

На Android и iPhone после достижения бесплатного лимита подписок вы можете по желанию посмотреть **вознаграждаемую рекламу** (Google AdMob), чтобы получить +1 слот. Баннеров и interstitial нет.

На Android AdMob может обрабатывать **Advertising ID**. Его можно сбросить или ограничить в настройках устройства. На iPhone приложение не показывает системное окно разрешения на отслеживание. AdMob всё равно может обрабатывать приблизительные данные устройства/сети и взаимодействие с рекламой, чтобы показать ролик и измерить его. Это регулируется политиками Google.

Реклама **не** открывает Premium и не разблокирует custom сверх задокументированного бонус-слота.

## Отчёты о сбоях

Мы используем **Firebase Crashlytics** (Google) для отчётов о сбоях: модель устройства, версия ОС и приложения, stack trace и похожая техническая диагностика. **Полный список подписок**, текст feedback, скриншот, который вы выбрали, и текст PDF или CSV, который вы выбрали, туда не попадают.

Сбор обычно включён в release / profile; в debug-сборках отчёты обычно не отправляются. Обработка Google — по условиям Firebase.

**Google Analytics** и другие маркетинговые SDK аналитики сейчас **не** используются. При изменении обновим политику.

## Хранение и удаление

Локальные данные можно удалить в приложении или деинсталляцией. Если вы входили, облачная копия хранится, пока вы не удалите её в приложении или не попросите нас по электронной почте. Удаление приложения стирает только данные на этом телефоне. По уже отправленному feedback — напишите на email ниже. Отчёты Crashlytics хранятся по практикам Google.

## Дети

Приложение не предназначено для детей до 13 лет (или минимального возраста в вашей юрисдикции).

## Изменения политики

Мы можем обновлять политику. Дата обновления меняется; при необходимости сообщим в приложении или в магазине.

## Контакт

support@subkeeper.app

## Ваши права

В зависимости от места проживания (включая ЕС/ЕЭЗ и Украину) вы можете иметь права на доступ, исправление или удаление данных. Большинство данных локальные — их можно удалить в приложении. Если вы входили, облачную копию можно удалить в Настройках → Учётная запись и данные или написав нам. Другие запросы — на email выше.
