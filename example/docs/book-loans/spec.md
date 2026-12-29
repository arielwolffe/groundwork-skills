# Book loans — spec

Lets a Shelfie user record that they've lent a book to someone, see who has
what, and get a reminder when a loan runs past its due date.

Owners: @example-owner
Created: 2026-12-29
Last updated: 2026-12-29
Source: [Lending books to friends](https://example.com/briefs/book-loans) — ready for development, 2026-12-15

-----

## Overview

Shelfie users lend books to friends and lose track of them. Today the only
record is the book's place in the collection, and nothing shows that it's out
of the house. This feature adds a loan record to a book, a "Lent out" page, and
a reminder when a loan is overdue.

It builds on the collection feature (`docs/collection/spec.md`, not included
in this example), which owns books.

_Source: brief, §Summary, §Problem statement._

## Acceptance criteria

- Goal: a user can create a loan on a book they own, see it on the "Lent out"
  page with the borrower and due date, and mark it returned, and the API
  refuses a second open loan on the same book, proven by `npm test -- loans`
  exiting 0 in both `web/` and `server/` and `npm run lint` clean.
  Constraints: change only files under `web/src/loans/` and
  `server/src/loans/`, plus the entry points in
  `web/src/books/BookDetailPage.tsx` and
  `web/src/collection/CollectionHeader.tsx`, and the registrations in
  `server/src/routes.ts` and `server/src/jobs.ts`; don't delete, rewrite, or
  refactor unrelated code; add no new dependencies; `git status` shows only
  those files plus their tests.
- Human-verified: the day after a loan's due date, the lender receives a
  reminder email, checked in the staging mail inbox.

## Scope boundary

**In scope**

- Recording a loan: the borrower's name, the date lent, and an optional due
  date.
- A "Lent out" page listing open loans.
- Marking a loan as returned.
- A reminder email to the lender when a loan becomes overdue. How often it
  repeats is an open question.

**Out of scope**

- Borrowers having Shelfie accounts, or being notified themselves.
- Lending more than one copy of the same book.
- Loan history analytics.

_Source: brief, §Scope boundary._

## User capabilities

- Lend a book from its detail page by entering a borrower name and an optional
  due date.
- See every open loan on a "Lent out" page, overdue loans first.
- Mark a loan as returned from the book's detail page or the "Lent out" page.

## API capabilities

- Create, list, and close loans for the authenticated user's books.
- Reject a new loan on a book that already has an open loan.
- A daily job that finds overdue loans and queues reminders.

## Entry points and routing

- "Lent out" is a new page at `/loans`, linked from the collection header.
  Signed-in users only.
- "Lend this book" is a dialog on the existing book detail page. It has no URL
  of its own.

## Security risks and constraints

- Borrower names are personal data entered by the user. Store only the name,
  never contact details, and delete loans when the user deletes their account.
- All loan endpoints are scoped to the authenticated user's own books.

## Non-functional requirements

- The "Lent out" page loads in under one second for up to 500 loans.
- The dialog and page meet the app's existing accessibility baseline: labels,
  keyboard focus order, and colour contrast.

## Open questions

- Should a returned loan stay visible anywhere, or disappear completely?
  (Owner: product)
- Should the overdue reminder repeat (for example weekly), or fire only once?
  (Owner: product) This blocks the reminder job task.
