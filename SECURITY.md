# Security Policy

## Supported Versions

This repository represents a live GitHub profile with automated workflows. Only the latest commit on the default branch (`main`) is supported and receives updates.

| Branch / Version | Supported |
| :--- | :--- |
| `main` (latest commit) | Yes |
| Older commits / tags | No |

## Scope

Security concerns relevant to this repository include:

- GitHub Actions workflow configurations (`.github/workflows/`) and action pinning
- Token or secret exposure (specifically `GITHUB_TOKEN` and `WAKATIME_API_KEY`)
- Vulnerabilities in `.github/scripts/update_waka.py`
- Malicious or compromised external links, SVGs, or badge endpoints embedded in `README.md`

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.**

Instead, report them privately using one of the following methods:

1. **Email the maintainer directly**: [inbox.DivyanshGupta1@protonmail.com](mailto:inbox.DivyanshGupta1@protonmail.com) with the subject line `[SECURITY] Divyanshgupta2580 - <short summary>`.
2. **GitHub Private Vulnerability Reporting** (if enabled on the repository): use the **Report a vulnerability** button under the repository's **Security** tab.

When reporting, please include:

- A clear description of the issue and potential impact
- Affected file(s), workflow(s), or URL(s)
- Steps to reproduce or a proof of concept, if applicable

## Response Expectations

- **Initial acknowledgment**: Within 72 hours of receiving your report
- **Assessment & updates**: Best-effort status updates as the issue is investigated and remediated
- **Disclosure**: Please allow time for a fix (and secret rotation, if needed) to be deployed before publicly disclosing the issue
