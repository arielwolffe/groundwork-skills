# Book loans — plan

-----

## Approach

Loans get their own folder on each side: `web/src/loans/` and
`server/src/loans/`. Loans code reads book details only through the
collection feature's exported `getBook` function, and never imports its
internals.

Code shared with other features changes in four small places only:

- `server/src/routes.ts`: one line to register the loans router.
- `server/src/jobs.ts`: one line to register the reminder job.
- `web/src/books/BookDetailPage.tsx`: a "Lend this book" button that opens
  the dialog.
- `web/src/collection/CollectionHeader.tsx`: a link to the "Lent out" page.

## Key decisions

| Decision | Option chosen | Reason |
|----------|---------------|--------|
| Where loans live | Their own `loans` folders | The collection feature owns books, not who has them. A separate folder keeps the collection code unchanged. |
| One open loan per book | Partial unique index on `(book_id)` where `returned_at` is null | Enforced in the database, so a double click can't create two loans. |
| How reminders are triggered | A daily scheduled job | Simple, and it uses the existing scheduler. How often it repeats waits on the open question. |

## Dependencies

- The existing scheduler and its job registry (`server/src/jobs.ts`).
- The existing transactional mailer.
- The collection feature's exported `getBook` function.

## Known tradeoffs

- A borrower is free text, so the same friend can appear under two spellings.
  We're accepting this to avoid building contacts.
- Overdue loans are found once a day, so a reminder can arrive up to 24 hours
  after the loan actually becomes overdue.
