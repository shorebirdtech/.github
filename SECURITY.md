# Security Policy

## Reporting a vulnerability

Please don't report security vulnerabilities in public GitHub issues,
discussions or pull requests.

Email **contact@shorebird.dev** with:

- what the problem is and what it affects (the CLI, Shorebird's fork of
  Flutter, the updater, or the hosted service),
- the steps to reproduce it,
- any proof of concept you have, and
- its cause and a fix you'd suggest, if you know them.

Shorebird doesn't run a bug bounty program. The
[Vulnerability Management Policy](https://handbook.shorebird.dev/compliance/vulnerability-management-policy/)
describes how reports are handled.

A vulnerability that also affects upstream Flutter or Dart, not just
Shorebird's fork, should go to the
[Flutter project](https://github.com/flutter/flutter/security/policy) as well.

## Testing the hosted service

When testing Shorebird's hosted service (the console, the API and patch
delivery):

- use only accounts and apps you own,
- don't run denial-of-service or load tests, and
- don't access, change or delete other customers' data. If you reach it by
  accident, stop and tell us in your report.

## Security and compliance

Shorebird's compliance status and documents are in its
[Trust Center](https://trust.shorebird.dev). How Shorebird handles your data and
protects the patches it delivers is described on the
[Security](https://docs.shorebird.dev/system/security/) page of the docs.
