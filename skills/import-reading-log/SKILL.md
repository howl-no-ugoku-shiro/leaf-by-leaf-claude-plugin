---
name: import-reading-log
description: Move an old reading log into Leaf by Leaf (매일열장) with its original dates, or undo an import. Use when the user shares a spreadsheet, CSV, notes or an export from another reading app with past dates, asks to import or migrate reading history, or asks to remove records that were imported.
---

`record_import` saves past reading records on their own dates. It sends no notification to anyone. Imported records count toward the calendar, statistics and the streak. Use the Leaf by Leaf connector's tools. Reply in the user's language.

## Import

1. Read the user's file or notes and build one record per reading session:
   - `date` as `YYYY-MM-DD`, between 2000-01-01 and today
   - `page_end`, and `page_start` when the log has it
   - `sentence`, required for every record, copied exactly as written
   - the book as `book_id`, `isbn` or `book_title`
   - `ref`, your own label for the row, such as the row number, so that errors can be traced back
2. If the log has books that a book search may not know, add them to `books` with title, author and `total_pages`.
3. Call `record_import` with `dry_run: true`. Nothing is saved. Tell the user how many records would be created, skipped and rejected, and list the rejected rows with their reason.
4. Wait for the user to agree. Then call `record_import` again without `dry_run`.
5. Send at most 300 records per call. Split a longer log into batches and report progress after each one. One day accepts up to 3,000 imported records.
6. Finish with the totals, and keep the `certificationIds` from each result in case the user wants to undo.

Rules:

- A row with no sentence is rejected with `sentence_required`. Show those rows to the user and ask what to do. Never write a sentence for them.
- A record whose book, date and `page_end` already exist is skipped. Sending the same batch twice is safe.
- A rejected record does not stop the others. `errors` gives the `index`, your `ref`, a `code` and a message.
- Records follow the user's normal visibility setting. Pass `private: true` only when the user asks to keep the whole batch to themselves.
- `rate_limited` means wait. Do not retry in a loop.

Error codes: `future_date`, `date_too_old`, `sentence_required`, `sentence_too_long`, `invalid_page_range`, `book_required`, `book_not_found`, `isbn_not_found` (send `book_title` with the isbn), `ambiguous_book`.

## Undo an import

1. Tell the user how many records will be deleted and from which import, and wait for a yes.
2. Call `record_delete` with the `certificationIds` that `record_import` returned, at most 300 per call.
3. If the ids are gone from the conversation, find the records with `record_list` and use the ones marked `deletable: true`.

`record_delete` removes only records written or imported through a connection. If one id in the call is not deletable, the call fails with `not_deletable` and nothing is deleted. Remove that id and call again.
