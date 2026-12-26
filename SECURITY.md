# Security policy for Corpus Fiber

## Reporting a vulnerability

Email <security@vespuc.ci> with **Fiber** in the subject line. Do not post vulnerability details or sample files in public issues, comments, or pull requests. Remove credentials, tokens, personal data, and private paths before sending a report.

## Scope

This policy covers the Fiber source and CLI in this repository (`csfiber 0.3.0-m6d` and later source versions). Security fixes, when issued, will target the current source in this repository; there are no supported downloadable binary releases at present.

Inputs that cross the trust boundary include `.fiber` recipes, `.preset` files, `.palette` files, collection inputs, saved `recipe.fiber` and `manifest.json` files, and the PNG maps that every bake reopens. Treat untrusted files of these kinds as data to be validated, not as trusted configuration.

## What is safe to share

Include these details in your private report:

- The output of `./out/csfiber --version`.
- The exact command you ran, the sample size and profile, and the exit code.
- The diagnostic JSON from stderr (for example its `code`, `field`, `value` and `rule` fields).
- The recipe fields involved, with any secrets, tokens, private paths or unreleased artwork removed.
- Your operating system, architecture and Blood version.

Never include passwords, access tokens, private keys, unpublished customer material or anything you would not want to be public.

Bug reports that contain no sensitive detail may be filed as ordinary issues. Report security concerns by email instead.
