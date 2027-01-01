# TCS 2027 Updates

This public repository is the read-only update feed for TCS 2027. It publishes signed online-upgrade packages only. Application source code is maintained separately and is not part of this repository.

- Each Release carries the signed package `TCS2027_Upgrade_<version>_<revision>_win-x64.zip` and release notes.
- The package embeds the official installer plus an RSA-3072 signed `TCS2027_Upgrade.json`; SHA-256 is verified by the client before installation.
- No account, token, or source access is granted by this repository.
