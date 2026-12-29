# Book loans — tasks

The first item in Backlog is always the next task.

-----

## In progress

- [ ] **Build the "Lend this book" dialog**
  - Add a dialog on the book detail page that creates a loan and then shows
    "Lent to <name>" on the book.
  - Files: `web/src/loans/LendBookDialog.tsx`, `web/src/loans/api.ts`,
    `web/src/books/BookDetailPage.tsx`
  - Tests: `web/src/loans/LendBookDialog.test.tsx` — submits a valid loan,
    blocks an empty borrower name, and shows the API's "already lent" error
  - Done: lending a book from its detail page shows "Lent to <name>", and
    `npm test -- LendBookDialog` passes
  - Goal: the book detail page opens a "Lend this book" dialog that creates a
    loan and shows "Lent to <name>" on success, proven by
    `cd web && npm test -- LendBookDialog` exiting 0 and `npm run lint` clean.
    Constraints: change only `web/src/loans/LendBookDialog.tsx`,
    `web/src/loans/api.ts`, `web/src/books/BookDetailPage.tsx` (the button
    only), and the dialog's test; don't delete, rewrite, or refactor unrelated
    code; add no new dependencies; `git status` shows only those files.

## Backlog

- [ ] **Add the list-open-loans endpoint**
  - `GET /loans?status=open` returns the user's open loans with book title,
    borrower, and due date, overdue loans first.
  - Files: `server/src/loans/router.ts`
  - Tests: `server/src/loans/router.test.ts` — ordering, scoping to the user,
    and an empty list
  - Done: the endpoint returns loans in the specified order, and the tests pass
  - Goal: `GET /loans?status=open` returns only the caller's open loans,
    overdue first, proven by `cd server && npm test -- loans` exiting 0.
    Constraints: change only `server/src/loans/router.ts` and its test; don't
    delete, rewrite, or refactor unrelated code; add no new dependencies;
    `git status` shows only those two files.

- [ ] **Build the "Lent out" page**
  - A page at `/loans`, linked from the collection header, that lists open
    loans and lets the user mark one returned. It uses the list endpoint
    above.
  - Files: `web/src/loans/LentOutPage.tsx` _(planned)_,
    `web/src/loans/api.ts`, `web/src/collection/CollectionHeader.tsx`
  - Tests: `web/src/loans/LentOutPage.test.tsx` _(planned)_ — renders
    overdue loans first, shows the empty state, and removes a row when it's
    marked returned
  - Done: the page lists open loans, marking one returned works, and the tests
    pass
  - Goal: the "Lent out" page lists open loans, overdue first, and removes a
    row when it's marked returned, proven by
    `cd web && npm test -- LentOutPage` exiting 0. Constraints: change only
    `web/src/loans/LentOutPage.tsx`, `web/src/loans/api.ts`,
    `web/src/collection/CollectionHeader.tsx` (the link only), and the page's
    test; don't delete, rewrite, or refactor unrelated code; add no new
    dependencies; `git status` shows only those files.

- [ ] **Register the overdue reminder job**
  - Add a daily job that queues reminder emails for overdue loans, and
    register it in the job registry.
  - Blocked by: open question "Should the overdue reminder repeat, or fire
    only once?"
  - Files: `server/src/loans/reminderJob.ts` _(planned)_,
    `server/src/jobs.ts`
  - Tests: `server/src/loans/reminderJob.test.ts` _(planned)_ — selects
    overdue loans, skips returned loans, and follows the agreed repeat rule
  - Done: the job's tests pass, and a staging run sends the reminder
  - Goal: the overdue reminder job queues reminders according to the agreed
    repeat rule, proven by `cd server && npm test -- reminderJob` exiting 0,
    with the staging email checked by a human (human-verified). Constraints:
    change only `server/src/loans/reminderJob.ts`, its test, and one
    registration line in `server/src/jobs.ts`; don't delete, rewrite, or
    refactor unrelated code; add no new dependencies; `git status` shows only
    those files.

## Completed

- [x] **Add the loans table and create/close endpoints**
  - Create the `loans` table with a partial unique index on open loans, plus
    `POST /loans` and `POST /loans/:id/return`, scoped to the user's own books.
  - Files: `server/src/loans/schema.ts`, `server/src/loans/router.ts`,
    `server/src/routes.ts`
  - Tests: `server/src/loans/router.test.ts` — creates a loan, rejects a
    second open loan on the same book, rejects another user's book, and closes
    a loan
  - Done: the endpoints respond as specified, and `npm test -- loans` passes
  - Goal: `POST /loans` and `POST /loans/:id/return` work for the
    authenticated user's own books, and a second open loan on a book returns
    409, proven by `cd server && npm test -- loans` exiting 0 and
    `npm run lint` clean. Constraints: change only `server/src/loans/*` and
    one registration line in `server/src/routes.ts`; don't delete, rewrite, or
    refactor unrelated code; add no new dependencies; `git status` shows only
    those files plus the test.
