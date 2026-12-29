# Example: one implement-task session

An illustrative, shortened excerpt of the session for the "Lend this book"
dialog task. The docs in `docs/book-loans/` are a snapshot taken partway
through it, while the task was In progress. It shows the two places where the human approves the
work. It's made up, like the rest of the example.

-----

**User:** implement the next book-loans task

**Agent:** The next Backlog item is **Build the "Lend this book" dialog**.
I've read the spec, plan, tasks, and files. No open questions affect it.

> **Plan**
>
> 1. Add `createLoan(bookId, borrower, dueDate?)` to `web/src/loans/api.ts`.
> 2. Build `LendBookDialog.tsx`, with a borrower field (required) and a due
>    date (optional). On a 409, show "This book is already lent out."
> 3. Add a "Lend this book" button to `BookDetailPage.tsx` that opens the
>    dialog, and show "Lent to <name>" when a loan is open.
>
> **Files**, all inside the task's Goal whitelist:
>
> - `web/src/loans/LendBookDialog.tsx` (new): the dialog
> - `web/src/loans/LendBookDialog.test.tsx` (new): the tests
> - `web/src/loans/api.ts`: the client call
> - `web/src/books/BookDetailPage.tsx`: the button only
>
> **Commands:** `npm run lint`, `npm test -- LendBookDialog` (the Goal
> proof), `git status`, then `npm test`.
>
> Approve?

**User:** Approved. Use the existing `Dialog` component rather than building a
new one.

**Agent:** Moved the task to In progress. I'll use `Dialog` from
`web/src/ui/`.

_… implementation …_

> **Done: Build the "Lend this book" dialog**
>
> **Files changed:** the four files above.
>
> **Commands:**
>
> - `npm run lint`: clean
> - `npm test -- LendBookDialog`: pass, 3 tests
> - `git status`: only the four whitelisted files changed
> - `npm test`: pass
>
> **Docs updated:** `tasks.md` (moved to Completed), `files.md` (added
> `LendBookDialog.tsx` and its test).
>
> Ready for review. You corrected me to reuse `Dialog`. Want me to save "Use
> the components in `web/src/ui/` before building new ones" as a rule?
