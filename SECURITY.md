# Security policy

SmartX never holds anyone's keys or funds. Its job is to prepare a transaction that a person reads
and then signs in their own wallet. So the security that matters most is simple to say: what a
person is shown before they sign must match what the transaction can do. If you find a way to
break that, or anything else listed below, please tell us privately.

This policy covers every repository in the SmartX Finance organisation that does not have its own.

## How to report

Please do not open a public issue, discussion or pull request about a security problem.

Use either of these private routes:

1. **GitHub private reporting.** In the repository concerned, open the **Security** tab and choose
   **Report a vulnerability**. Only the maintainers can see what you send.
2. **Email** [hello@smartx.finance](mailto:hello@smartx.finance), with "Security" in the subject.

For the app at app.smartx.finance, whose repository is private, use the email, or **Report a
vulnerability** on the Security tab of the organisation's
[`.github` repository](https://github.com/SmartX-Finance/.github/security).

If you are not sure whether something is a security problem, report it privately anyway.

A good report says:

- what is affected: the website, the app, or a skill (and which one)
- how to reproduce it, step by step, and what you expected to happen instead
- what someone could do with it, and to whom
- any transaction ids involved (these are public on chain, so they are safe to share)
- whether, and how, you would like to be credited

Never send a private key, a seed phrase (secret recovery phrase) or a password, yours or anyone
else's. We will never ask for one.

## In scope

- **The app at [app.smartx.finance](https://app.smartx.finance/)**, above all the path that prepares
  a transaction: anything that could make a person sign something different from what they were
  shown, such as a different coin, a larger amount, or a different destination; anything that
  shows a check as passed when it could not run; and any way to see or act on another person's
  session or data.
- **The website at [smartx.finance](https://smartx.finance/)**: for example a way to change what
  the page shows, or to make one of its links point somewhere harmful.
- **The public skills library,
  [smartx-agentic-suite](https://github.com/SmartX-Finance/smartx-agentic-suite)**: a skill that
  can build a transaction that moves more than it reports, or a safety gate that can be pushed into
  reporting "safe" when it should refuse.
- **Any repository in this organisation**: a secret, key or credential committed by mistake.

## Out of scope

- Bugs in the protocols, contracts and wallets SmartX reads from or prepares transactions for,
  such as Stacks itself, Bitflow, Zest, Hermetica or Granite. Please report those to their own
  teams. If such a bug makes SmartX show or prepare something wrong, that part is in scope here.
- Denial of service, load testing, or anything that slows the service down for other people.
- Social engineering, phishing and physical attacks.
- Reports from automated scanners that do not show a real effect.

## Rules for testing

- Test only with your own wallet and your own funds, and use small amounts.
- Do not access, change or delete anyone else's data. If you reach data that is not yours, stop
  there and tell us.
- Do not try to guess the app's password by brute force. If you need access to test something,
  ask us.
- Give us a fair chance to fix a problem before you talk about it in public.

## What happens next

We will confirm that we have your report, tell you what we found, and tell you when it is fixed.

A fix to the safety of a skill that is already public is published as soon as it is ready. It does
not wait for a planned release.

## Rewards

There is no bug bounty at the moment, and none is promised. If you would like credit, we will
gladly name you when the fix is published.

## Supported versions

Only what is live: the website, the app, and the `main` branch of the skills library. Older
commits are not patched separately.

The read-only archive, smartx-skills-archive, is not maintained and is not patched; its known issues
are listed in its README.
