---
title: Turn on the email log
weight: 10
description: Record every outgoing message, choose whether to keep message bodies, and give staff a read-only screen to inspect them.
doc_type: how-to
---

You end up with every outgoing email recorded, and with staff able to look it up on a read-only dashboard screen, without the log ever blocking a message.

## Before you start

- `filagora/filagora-logs` installed, with its migrations run or adopted, and the plugin registered on your Filament panel.
- A user who holds the `filagora.logs.view` ability.

## Steps

1. Switch logging on. It is off by default. Turn on the `mail_log_sending` setting, on core's settings screen or in code:

   ```php
   app(\Filagora\Core\Settings\SettingsRegistry::class)->set('mail_log_sending', true);
   ```

   From then on each outgoing message is recorded with its recipients (to, cc and bcc), subject, mailer, the notification class that sent it, and its status: `sending`, then `sent` with the message id. A failure to log is reported to the application log and the message goes out regardless.

2. Choose how long to keep rows. The setting `mail_log_retention_days` is 60 by default. Core's retention run, and `filagora:compliance:prune` when compliance is installed, delete older rows.

3. Decide whether to keep message bodies. They are off by default. To keep each message's text, which then shows on the view page and in the privacy export, set this in `config/filagora-logs.php`:

   ```php
   'bodies' => [
       'enabled' => true,
       'never_store' => [
           \Illuminate\Auth\Notifications\ResetPassword::class,
           \Illuminate\Auth\Notifications\VerifyEmail::class,
           \App\Notifications\MagicLogin::class,
       ],
   ],
   ```

   Add every notification whose text carries a live token, a signed link or private content to `never_store`. Password reset and email verification are listed already. A listed class also covers its subclasses, and a message whose text holds a `token=` or `signature=` link is never kept, whatever its class.

4. Give staff access. The screen needs the `filagora.logs.view` ability, which maps to a key of the same name under `gates` in the config. With `filagora/filagora-entitlements` installed it is an entitlement, and you can point it at your own key:

   ```php
   'gates' => [
       'filagora.logs.view' => 'staff.logs.view',
   ],
   ```

## Check it worked

Send a test email, for example a password reset. A row appears on the email log screen with status `sent`. A listed notification shows no body even with bodies turned on.

## Related

- [Find and erase a person's logged email](/docs/packages/logs/find-and-erase-a-persons-logged-email/)
- [Logs package reference](/docs/packages/logs/)
