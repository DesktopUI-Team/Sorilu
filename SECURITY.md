# Security Policy

We take the security of Sorilu and of the people who run it seriously. This policy explains
which versions get fixes, how to report a vulnerability privately, what we consider in scope,
and what you can expect from us.

## Supported versions

Only the **latest stable release** and the current `main` branch receive security fixes.
Older versions are not patched; please update first and check whether the problem still exists.
Sorilu can update itself from public GitHub releases (Settings, Updates).

## How to report a vulnerability

**Do not open a public issue, pull request or discussion for a security problem, and do not post
details in a public chat.** Public reports let attackers see the problem before it is fixed.

Use GitHub's private vulnerability reporting:

1. Open this repository's **Security** tab.
2. Choose **Report a vulnerability**.
3. Fill in the form and submit it. Only the maintainers can see it.

(Maintainers: enable this under Settings, Code security, Private vulnerability reporting.)

Not a security problem, such as a normal bug or a feature idea?
[Create an issue](../../issues/new/choose) instead.

### What to include

- A clear description of the problem and why you think it is a security issue.
- The Sorilu version or commit, and your operating system and version.
- Step-by-step instructions to reproduce it, or a proof of concept.
- The impact: what an attacker could do, and what they would need first (local access,
  administrator rights, a network position, a crafted file, and so on).
- Whether you have shared the details with anyone else.

Please do not include real passwords, Wi-Fi keys, tokens or personal files in a report.

## What is in scope

Sorilu is early in development, so this list is general. Examples of issues we want to hear about:

- **Unsafe handling of files and paths:** path traversal, writes outside the app's own folders,
  or unsafe handling of wallpaper images and archives (for example a crafted image that crashes
  or runs code).
- **Download and update integrity:** anything that lets tampered wallpapers, updates or installers
  be fetched or run without proper verification.
- **Credential or data exposure:** Sorilu should not collect passwords, personal files or usage
  data, or contact destinations that are not documented. Anything that does so is a vulnerability.
- **Privilege problems:** any way to use Sorilu to gain higher privileges than the user already has.
- **Memory safety or code-execution bugs** in the app or its dependencies, if exploitable.

## What is out of scope

- Problems that need an already-compromised machine, with no extra gain from Sorilu.
- Bugs without a security impact (crashes, visual glitches, compatibility). Use a normal issue.
- Findings from automated scanners with no demonstrated impact.
- Social engineering, phishing, or physical attacks.
- Vulnerabilities in third-party code or the operating system; report those to their own
  maintainers. If Sorilu uses a vulnerable dependency in an exploitable way, that is in scope.
- Copyright or licensing complaints about wallpapers: use a normal issue or contact a maintainer.

## What you can expect from us

These are goals, not guarantees, because Sorilu is maintained by a small team:

- **Acknowledgement** of your report within about 7 days.
- **An initial assessment** (confirmed, needs more information, or not a vulnerability) within
  about 14 days.
- **Regular updates** while we work on a fix, and a fix or mitigation as soon as we reasonably can,
  prioritised by severity.
- **Coordinated disclosure:** we will agree a disclosure date with you. We ask you to keep the
  details private until a fixed release is available, and we aim to publish within about 90 days
  of your report at the latest.
- **Credit** in the release notes or advisory if you want it. Tell us how you would like to be named,
  or that you prefer to stay anonymous.

## Good-faith research

If you act in good faith, follow this policy, and avoid privacy violations, data destruction and
service disruption, we will not take action against you for your research. Test only on machines
and accounts you own. Do not access other people's data. This is not a legal waiver, and it does
not apply to third parties.

## Fixes and advisories

Confirmed vulnerabilities are fixed in a normal release, and may be published as a GitHub
security advisory. We do not announce fixes before a release is available. Release notes will be published with each release.
