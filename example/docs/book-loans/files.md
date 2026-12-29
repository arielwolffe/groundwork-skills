# Book loans — files

-----

## Frontend

- `web/src/loans/LendBookDialog.tsx`
- `web/src/loans/api.ts`
- `web/src/loans/LentOutPage.tsx` _(planned)_
- `web/src/books/BookDetailPage.tsx` — "Lend this book" button only
- `web/src/collection/CollectionHeader.tsx` — "Lent out" link only

## Backend

- `server/src/loans/schema.ts`
- `server/src/loans/router.ts`
- `server/src/loans/reminderJob.ts` _(planned)_
- `server/src/routes.ts` — loans router registration only
- `server/src/jobs.ts` — reminder job registration only
- `server/src/collection/getBook.ts` # inferred — the collection feature's exported `getBook`, used by loans

## Tests

- `server/src/loans/router.test.ts`
- `web/src/loans/LendBookDialog.test.tsx`
- `web/src/loans/LentOutPage.test.tsx` _(planned)_
- `server/src/loans/reminderJob.test.ts` _(planned)_

## Other

- None
