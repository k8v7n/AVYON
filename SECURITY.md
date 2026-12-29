# Security policy

## Supported version

Only the latest version of AVYON (5.x) receives security fixes.

## Reporting a vulnerability

Please do not describe vulnerabilities in a public issue.

1. Open the repository's **Security** tab and choose [**Report a vulnerability**](../../security/advisories/new). Only the author can read the report.
2. Include the AVYON and Windows versions, the steps to reproduce the problem and its possible impact.
3. If that option is not available, open an issue that only says you need a private channel.

Please allow a reasonable time for a fix before publishing details.

## How AVYON protects you

- Pages run with context isolation and Electron's sandbox. They reach the application only through a small, defined interface.
- A content security policy limits what each page can load.
- Navigation and new windows are blocked. External links open only for known services.
- AVYON has no accounts, so it stores no passwords or access tokens.
- Listening data and settings are stored unencrypted in `%APPDATA%\AVYON`, protected by your Windows account.

## Known limits

- Builds are not code-signed. Download AVYON only from the [Releases page](https://github.com/k8v7n/AVYON/releases/latest) and, if in doubt, [check the file](docs/USER-GUIDE.md#check-the-download).
- AVYON does not update itself. New versions are announced on the Releases page.
