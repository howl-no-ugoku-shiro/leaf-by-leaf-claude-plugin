---
name: log-reading
description: Log today's reading in Leaf by Leaf (매일열장), or check reading status. Use when the user says they read a book today, gives a page they reached or a sentence they want to keep, asks whether they logged today, or asks about their streak, shelf or recent records.
---

Leaf by Leaf keeps one record per reading session: the book, the pages read, and one sentence that stayed with the reader. Use the Leaf by Leaf connector's tools. Reply in the user's language.

## Log today's reading

1. Call `reading_status`. It returns `recordedToday`, the streak, and each book being read with its `bookId` and `progressPage`. The server knows where the user's day ends, so trust `recordedToday` instead of working out the date yourself.
2. Pick the book. If the user named one, match it against the books from `reading_status`. If they named none and are reading exactly one book, use it. If several books fit, ask which one.
3. Call `record_write` with `book_id`, `page_end` and `sentence`. Leave `page_start` out: the record then continues from the page after `progressPage`.
4. Tell the user the book, the page range that was stored and the streak. Keep it to a line or two. Do not paste the raw response.

Rules for the record:

- Write `sentence` exactly as the user gave it. Do not polish, shorten, translate or complete it. If they gave no sentence, ask for one. Never invent one.
- A reaction or note of the user's own goes in `thought`, not in `sentence`.
- `record_write` always dates the record today. For any earlier date, use the `import-reading-log` skill.
- Each call adds one record. Two sessions on the same day are two records, and the streak still counts the day once.

## A book that is not on the shelf

1. Call `book_lookup` with the title or ISBN.
2. If several editions come back, show the title and author of each and let the user choose.
3. Call `record_write` with the chosen `isbn`.

## Corrections

- To fix the page or the sentence of a record you just wrote, call `record_write` again with the same `idempotency_key` and the corrected values. Use a key of your own for each record so that a correction is possible.
- To remove a record, look it up with `record_list` and pass its `id` to `record_delete`. Only records with `deletable: true` can be removed here. Those are records written or imported through a connection. Records the user wrote in the app are deleted in the app, so say that instead of retrying.
- Before deleting, tell the user which records and how many, and wait for a yes.

## When a tool fails

The error text carries a code in square brackets, for example `[page_regression]`. Read the code and act on it:

- `page_regression`: `page_end` is before the last recorded page. Ask the user to confirm the page.
- `ambiguous_book`: several shelf books share the title. Call again with `book_id`.
- `book_not_on_shelf` or `book_not_found`: find the book with `book_lookup` and use its `isbn`.
- `rate_limited`: wait and try once more later. Do not loop.

## Connecting

The first time, the connector opens a page on maeil.app. The user signs in there with Google or Kakao and presses Allow. A new user gets an account at that step, so the app is not required. A user who signed in to the app with Apple chooses "Approve in the app" on that page and enters the 8-character code in the app under Settings → Bot connection → Approve a connection. The request is valid for 30 minutes. Leave signing in and pressing Allow to the user. Never ask for a password or a key in the conversation.
