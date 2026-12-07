# Contributing to SmartX Finance

Thank you for helping. This guide applies to every SmartX Finance repository that does not have its
own.

## Before you start

- **Security problems never go in a public issue or pull request.** Report them privately: see our
  [security policy](https://github.com/SmartX-Finance/.github/blob/main/SECURITY.md).
- **For anything bigger than a small fix, open an issue first.** Say what you want to change and
  why. It saves you building something we cannot take.
- **Be kind.** Everyone taking part follows our [Code of Conduct](https://github.com/SmartX-Finance/.github/blob/main/CODE_OF_CONDUCT.md).

## The one rule every change must keep

SmartX never holds anyone's keys or funds, and a person's own wallet signs every transaction. We
will not accept a change that makes SmartX hold a key, sign on someone's behalf, or show a person
something different from what a transaction can do.

## Where to contribute

| Repository | What to know |
|---|---|
| [SmartX](https://github.com/SmartX-Finance/SmartX) | The website. Its wording was checked line by line against what is true today, so a change to a claim, number or date needs a public source we can check, such as a transaction id or a pull request. Open pull requests against the `staging` branch: every change is checked there before it reaches the live site. |
| [smartx-agentic-suite](https://github.com/SmartX-Finance/smartx-agentic-suite) | The skills library. Read its `docs/SAFETY.md` first. A new write path should prepare an unsigned transaction, with post-conditions, and leave the signing to the wallet's owner. Run `bash tools/run-all-tests.sh` before you open a pull request. |

(Post-conditions are limits written into a Stacks transaction, such as "at most this much can
leave". The chain refuses the transaction if they are broken.)

## Making a pull request

1. Fork the repository and make a branch for your change.
2. Keep the change small and about one thing.
3. Describe what changed and why, in plain words, and say how you tested it.
4. Add or update tests for any code that decides something about money.
5. Check that nothing secret is in the change: no private keys, seed phrases, passwords, API tokens
   or `.env` files.
6. Fill in the pull request template.

A maintainer reviews every pull request. We may ask for changes, and we may decline a change that
does not fit; if we do, we will say why.

## Writing style

Plain words and short sentences. Say what happens to a person and their money before you name a
function or a file.

## Licence

Contributions are made under the licence of the repository they go into. The skills library is
MIT licensed. If a repository has no licence file, ask in an issue before contributing anything
substantial.
