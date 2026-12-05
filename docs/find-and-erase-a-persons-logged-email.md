---
title: Find and erase a person's logged email
weight: 20
description: Look up the logged messages that list a person's address, and see how exports, erasures and retention cover them.
doc_type: how-to
---

You end up knowing how to find every logged message for an address, and how the package includes the log in a person's privacy export and erasure.

## Before you start

- `filagora/filagora-logs` installed, with the email log [turned on](/docs/packages/logs/turn-on-the-email-log/).
- For privacy requests, `filagora/filagora-compliance` installed.

## Steps

1. Find a person's rows with the `forRecipient` scope on the model:

   ```php
   use Filagora\Logs\Models\EmailLog;

   $rows = EmailLog::forRecipient('ada@example.com')->latest()->get();
   ```

   It matches the address in the spelling you give and in lowercase. A blank address matches nothing, so a missing address never selects the whole table.

2. Let privacy requests do the rest. Logs registers a privacy contributor for the rows that list a person's address. A privacy export includes them, and an erasure removes them.

3. Let retention do the long-term clean-up. A retention rule deletes rows older than the `mail_log_retention_days` setting (60 days by default). Run it with core's retention run, or with compliance:

   ```bash
   php artisan filagora:compliance:prune --dry-run
   ```

   The report lists the logs rule and how many rows it would remove.

## Check it worked

`forRecipient()` returns the rows for an address you know received mail. After an erasure request is fulfilled for that person, it returns none.

## Related

- [Turn on the email log](/docs/packages/logs/turn-on-the-email-log/)
- [Include your data in exports and erasures](/docs/packages/compliance/include-your-data-in-exports-and-erasures/)
- [Logs package reference](/docs/packages/logs/)
