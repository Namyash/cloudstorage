# Security policy

## Status
SpareDrive is early beta software. It has not had an independent security audit. Run it on a PC you trust, keep Windows up to date, and keep backups of anything important.

## What the encryption does and does not protect
- **Personal vaults (`My files`):** the browser encrypts file names and contents (AES-256-GCM) before upload, using a key derived from the member's vault passphrase. The host stores encrypted data only. Someone who copies the drive or the database cannot read vault files without the passphrase or the recovery key.
- **Limits:** the browser pages are served by the host PC itself. A malicious or compromised host could serve changed page code that captures a passphrase. Vault encryption therefore protects against stolen drives and curious administrators, not against a host that is actively attacked or controlled by someone hostile.
- **Family space and Guest exchange** are not vault-encrypted. They are protected by account sign-in and quotas, and stored as files on the selected drive.
- **Losing both the vault passphrase and the recovery key means the vault's files cannot be recovered.**

## Remote access
Internet access is optional. If you turn on Tailscale Funnel, the SpareDrive sign-in page is reachable from the public internet. Use strong passwords, keep the host updated, and turn the link off when you do not need it (`tailscale funnel --https=443 off`).

## Reporting a vulnerability
Please do not post details publicly first.

1. Open the repository's **Security** tab and choose **Report a vulnerability** to send a private report.
2. If you do not see that option, open an issue titled "Security contact request" with no technical details, and the maintainer will arrange a private channel.

Please include the version (`v0.x.y`), what you did, and what you expected. Reports are read by one person, so replies can take a few days.

## Supported versions
Only the latest release receives fixes.
