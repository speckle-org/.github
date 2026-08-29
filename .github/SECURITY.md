# Security Policy

Speckle is proprietary software owned by Starling Associates BV. The
repositories are private and there is no public disclosure programme or bug
bounty.

## Reporting a vulnerability

Mail **[info@starling.cloud](mailto:info@starling.cloud)**. Include:

- the repository and the commit you were looking at,
- what an attacker can do with it,
- the steps to reproduce.

You will get an acknowledgement within five working days.

**Do not open an issue for a security report**, and do not run an exploit
against a live environment to prove the point.

## Handling credentials

Every repository commits `.env.example` and never `.env`. Registry and provider
credentials live in your own machine's configuration and in organisation
secrets, never in a tree.

If you find a credential in a working tree or in history, treat it as
compromised: rotate it first, then mail the address above. Rewriting history
does not un-leak a secret that has already been pushed.

## Supported versions

Only the latest release of each package is supported. There are no backports.
