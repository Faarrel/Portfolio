# Collaboration guide

This guide describes how two people can work on one change in this repository together and make sure both contributors are credited correctly on GitHub.

## Pair workflow

1. Agree on the change and split the work clearly — for example, one person drafts the content or component while the other reviews and refines it.
2. Create a dedicated branch for the change.
3. Build the change together, keeping the diff focused on one topic.
4. Commit with a co-author trailer (see below).
5. Open a pull request and confirm that both avatars appear on the commit and the PR.
6. Merge once the content and the attribution are both correct.

## Co-authored commits

Add the trailer at the end of the commit message, separated by a blank line:

```text
docs: add collaboration guide

Co-authored-by: Co-author Name <ID+username@users.noreply.github.com>
```

The email must be linked to the co-author's GitHub account. The noreply form `ID+username@users.noreply.github.com` attributes the commit without exposing a personal email address.

## Checks before merging

- The commit shows both the author and co-author avatars.
- The pull request lists both contributors.
- The change genuinely reflects both people's contributions.
- No personal email addresses, tokens, or other secrets appear in the commit message.

## Attribution ethics

Credit someone as a co-author only when they actually contributed to the change. Accurate attribution keeps the project history honest and gives credit to the right people.

## Reviews

For regular changes, request a review from the other contributor and address feedback before merging. Keep pull requests small so reviews stay quick, and run `npm run lint` and `npm run build` before requesting review.
