# Орбитален хаос — iPhone аркада

Играта е подготвена като офлайн iPhone приложение. GitHub Actions създава Capacitor iOS проекта и компилира нативната iPhone обвивка с локално вградена игра. На устройството играта не зарежда сайт и работи офлайн.

## Как се играе

- Докосни лявата или дясната страна на екрана, за да смениш посоката.
- Избягвай метеоритите и събирай златните ядра.
- Всяко ниво изисква да оцелееш определено време и да събереш ядра. Времето, нужните ядра и скоростта се увеличават с нивото.
- Рекордът се пази на устройството.

## Качи проекта в GitHub

1. Създай празно (Private) GitHub repository.
2. Разархивирай ZIP файла напълно и качи всички файлове и папки от него в основната папка на repository-то (Add file → Upload files). Не качвай файловете вътре в друга подпапка.
3. Изчакай първото изпълнение в **Actions**. То прави iOS Simulator build без Apple подпис и без секрети. Зелена отметка значи, че приложението се компилира.

## Инсталиране на iPhone чрез TestFlight

Нужен е платен Apple Developer акаунт. Подписването е автоматично през App Store Connect API ключ, затова не ти трябват `.p12` сертификат и provisioning profile.

1. **Bundle ID:** developer.apple.com/account → Certificates, Identifiers & Profiles → Identifiers → **+** → App IDs → App → Explicit: `com.yassen.orbitalchaos`.
2. **Приложение в App Store Connect:** appstoreconnect.apple.com → Apps → **+** → New App. Платформа iOS, име „Орбитален хаос“, Bundle ID `com.yassen.orbitalchaos`, SKU напр. `orbitalchaos1`.
3. **API ключ:** App Store Connect → Users and Access → Integrations → App Store Connect API → Team Keys. Трябва да е с достъп **Admin**. Може да ползваш същия ключ, който вече си направил за други проекти (`.p8` файлът се сваля само веднъж).
4. **Secrets:** в GitHub отвори **Settings → Secrets and variables → Actions → New repository secret** и добави четири секрета (секретите са отделни за всяко repository):

| Име | Стойност |
|---|---|
| `ASC_KEY_ID` | Key ID на API ключа |
| `ASC_ISSUER_ID` | Issuer ID (най-горе на страницата с ключовете) |
| `ASC_KEY_P8` | цялото съдържание на `.p8` файла, с редовете BEGIN и END |
| `APPLE_TEAM_ID` | Team ID от developer.apple.com → Membership details |

5. Отвори **Actions → iOS build → Run workflow** и стартирай. Билдът се качва в App Store Connect → приложението → **TestFlight**.
6. След обработката от Apple (5–30 минути) добави своя Apple ID в **Internal Testing** и инсталирай приложението от TestFlight на телефона.

TestFlight е beta разпространение; публичното App Store издание изисква допълване на store listing-а и App Review.

## Технически бележки

- `www/index.html` е локалният игрови файл, включван вътре в app.
- `capacitor.config.json` определя iOS bundle ID и native app shell. `assets/icon-only.png` е иконата на приложението.
- `.github/workflows/ios.yml`: при push прави само симулаторен build (проверка); при ръчно пускане подписва автоматично и качва в TestFlight.
- `ExportOptions.plist` е за автоматично подписване; `TEAM_ID_PLACEHOLDER` се заменя по време на билда с `APPLE_TEAM_ID`.
- В ZIP няма сертификати или API ключове. Дръж ги единствено в GitHub Actions Secrets.
