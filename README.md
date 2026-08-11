# Sada Hasap

Offline notes and personal budget for iOS. No account required.

## Support

- **Email:** sgot7324@gmail.com  
- **Privacy policy:** see below  

**Common questions**

- **Lost data?** Data stays on your device. Restore from a backup file you exported (Settings → Export data). We cannot recover data from our side.
- **Import failed?** Use a `.json` backup exported from Sada Hasap. Try *Import (merge)* first.
- **Languages:** English, Russian, Turkish, Turkmen — change in Settings.

---
# Privacy policy — the maintained text

**Kind:** contract. The hosted policy must say what both binaries do, and this page is where that
text is maintained. If the two disagree, the hosted copy is wrong.

Written 2026-08-09 against the code, replacing a template last touched 1 June 2026 that named no
publisher, listed four data types out of a dozen, and mentioned neither contacts, biometrics nor
notifications. See [[store-compliance]] for the defect list it closes.

## What had to be checked before writing it

A policy is a public statement of fact, so each claim below was verified in the tree rather than
assumed:

| Claim | Evidence |
|---|---|
| No network access | Android manifest has no `INTERNET` permission; no `URLSession`/`OkHttp`/`Retrofit` anywhere in either tree; no analytics or crash SDK in `build.gradle.kts` |
| Permissions requested | `POST_NOTIFICATIONS`, `RECEIVE_BOOT_COMPLETED`, `SCHEDULE_EXACT_ALARM`, `USE_EXACT_ALARM`, `READ_CONTACTS`, `USE_BIOMETRIC`; iOS `NSContactsUsageDescription`, `NSFaceIDUsageDescription` |
| Android excluded from cloud backup | `allowBackup="false"`, `fullBackupContent="false"`, explicit `data_extraction_rules` |
| **iOS is not excluded** | no `isExcludedFromBackup` anywhere — `UserDefaults` and the ledger files are in an iCloud device backup |

**That last row is why the two platforms cannot be described in one sentence**, and the old policy —
which described iOS storage only — got it backwards. A flat "your data never leaves your phone" is
false on iOS whenever iCloud Backup is on.

## Still needed from the owner

- [ ] **A contact address.** The current review contact is a personal Gmail (`sgot7324@gmail.com`).
      A published policy for a named organisation should carry an organisation address; the text
      below uses `PRIVACY_CONTACT` as a marker so it cannot be published unfilled by accident.
- [ ] **Where it is hosted.** Today the Privacy Policy URL points at a personal GitHub repository
      README. Both stores accept it, but a policy for Belet Pikir ES hosted on an unrelated personal
      account is a weak link — and if that account goes, the app is out of compliance the same day.
- [ ] **Turkmen and Turkish.** English and Russian are below. The other two belong with the pending
      native-speaker review rather than being machine-translated into a legal document.

---

## English — canonical

> **Privacy Policy — Sada Hasap**
> Published by **Belet Pikir ES**. Last updated 9 August 2026.
>
> **The short version.** Sada Hasap has no account, no server and no internet access. Everything you
> record stays in the app's own storage on your phone. We cannot see it, and neither can anyone else
> unless you send it yourself.
>
> **We collect nothing.** There is no analytics, no advertising, no crash reporting service and no
> tracking of any kind. The Android build does not request internet permission, so it is not
> technically capable of sending your data anywhere. The iOS build contains no networking code.
>
> **What the app stores on your device.** Notes and their categories; budget entries and the wallets
> they belong to; your settings, including language and currency; business income and expenses and
> their categories; inventory items and every movement of stock; reminders; clients, including any
> name and phone number you save; and the ledger of sales, purchases, payments and unpaid debts,
> together with any exchange rate you typed in yourself. Diagnostic records are also written locally
> when the app closes unexpectedly.
>
> **Contacts.** If you choose to add a client from your address book, the app reads your contacts to
> show you the list. It reads only — it never changes or deletes a contact, and it never uploads
> one. The name and number you pick are copied into the app's own storage. If you never use that
> feature, the app never asks for the permission.
>
> **Face ID, Touch ID and fingerprint.** The optional app lock asks your phone to confirm it is you.
> Your biometric data belongs to the operating system and is never shown to, stored by, or available
> to this app.
>
> **Notifications.** Reminders and debt notices are scheduled by your phone and shown by your phone.
> Nothing is sent through any server. A debt notice deliberately names no customer and no amount, so
> that a glance at your lock screen does not reveal a customer's business to whoever is standing
> next to you.
>
> **Files you create.** Backups and PDF reports are written on your device. They go somewhere else
> only when you tap share and choose where to send them — at which point they are covered by the
> rules of whatever app or service you chose, not by this policy. A statement made for one customer
> deliberately contains no other customer's name, no shop-wide total and no phone number.
>
> **Device backups, and the one difference between the platforms.** On Android, the app's data is
> excluded from Google cloud backup and from device-to-device transfer. On iPhone and iPad, the
> app's data is included in your iCloud or computer backup if you have backups switched on, and is
> then governed by Apple's terms. This is the only route by which your records leave the device
> without you sending them, and you control it in your iOS backup settings.
>
> **Children.** The app is a tool for keeping accounts and is not directed at children.
>
> **Deleting your data.** Uninstalling the app removes everything it stored. Settings also offers
> clearing all data from inside the app. Because we never receive your data, there is nothing for us
> to delete on your behalf and no request you need to make of us.
>
> **Changes.** If this policy changes, the date above changes with it.
>
> **Contact.** PRIVACY_CONTACT
>
> © 2026 Belet Pikir ES

---

## Russian

> **Политика конфиденциальности — Sada Hasap**
> Издатель: **Belet Pikir ES**. Обновлено 9 августа 2026 года.
>
> **Коротко.** У Sada Hasap нет аккаунта, нет сервера и нет доступа в интернет. Всё, что вы
> записываете, остаётся в хранилище приложения на вашем телефоне. Мы этого не видим, и никто другой
> тоже — пока вы сами что-нибудь не отправите.
>
> **Мы ничего не собираем.** Нет аналитики, нет рекламы, нет сервиса отчётов о сбоях и нет
> отслеживания в любом виде. Сборка для Android не запрашивает разрешение на интернет, то есть
> технически не способна куда-либо передать ваши данные. В сборке для iOS нет сетевого кода.
>
> **Что приложение хранит на устройстве.** Заметки и их категории; операции бюджета и кошельки, к
> которым они относятся; настройки, включая язык и валюту; доходы и расходы бизнеса и их категории;
> товары и все движения склада; напоминания; клиентов, включая имя и телефон, если вы их сохранили;
> и книгу событий — продажи, закупки, платежи и непогашенные долги вместе с курсом, который вы ввели
> сами. При неожиданном закрытии приложения локально записываются диагностические сведения.
>
> **Контакты.** Если вы решите добавить клиента из телефонной книги, приложение читает контакты,
> чтобы показать вам список. Только читает — оно никогда не изменяет и не удаляет контакт и никогда
> его не выгружает. Выбранные имя и номер копируются в собственное хранилище приложения. Если вы не
> пользуетесь этой функцией, разрешение не запрашивается вовсе.
>
> **Face ID, Touch ID и отпечаток пальца.** Необязательная блокировка приложения просит телефон
> подтвердить, что это вы. Биометрические данные принадлежат операционной системе; приложение их не
> видит, не хранит и не имеет к ним доступа.
>
> **Уведомления.** Напоминания и сообщения о долгах планирует и показывает сам телефон. Ничего не
> проходит через сервер. Сообщение о долге намеренно не называет ни клиента, ни сумму — чтобы взгляд
> на заблокированный экран не раскрыл дела вашего покупателя тому, кто стоит рядом.
>
> **Файлы, которые вы создаёте.** Резервные копии и PDF-отчёты записываются на вашем устройстве.
> Куда-либо ещё они попадают только когда вы нажимаете «Поделиться» и выбираете, куда отправить, — и
> с этого момента действуют правила выбранного вами приложения или сервиса, а не эта политика. Выписка,
> сделанная для одного покупателя, намеренно не содержит ни имени другого покупателя, ни общей суммы
> по лавке, ни телефонных номеров.
>
> **Резервные копии устройства, и единственное различие между платформами.** На Android данные
> приложения исключены из облачной резервной копии Google и из переноса между устройствами. На iPhone
> и iPad данные приложения попадают в резервную копию iCloud или компьютера, если резервное
> копирование включено, и далее регулируются условиями Apple. Это единственный путь, которым ваши
> записи покидают устройство без вашей отправки, и он в ваших руках — в настройках резервного
> копирования iOS.
>
> **Дети.** Приложение — инструмент учёта и не адресовано детям.
>
> **Удаление данных.** Удаление приложения стирает всё, что оно хранило. В настройках также есть
> очистка всех данных изнутри приложения. Поскольку мы ваши данные не получаем, удалять на нашей
> стороне нечего и обращаться к нам не нужно.
>
> **Изменения.** Если политика меняется, меняется и дата выше.
>
> **Связь.** PRIVACY_CONTACT
>
> © 2026 Belet Pikir ES

---

## The copyright field

App Store Connect's copyright field also carried `© 2026 [Your legal name or company name]`. It
takes the same answer: **© 2026 Belet Pikir ES**.
