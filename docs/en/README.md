# Documentation (English)

*English translation of [README.md](../README.md). Version 0.5.10, as of 2026-12-29. If the English and German versions differ, the German version is authoritative.*

| Document | For whom | Contents |
|---|---|---|
| [User guide](user-guide.md) | everyone who uses the web UI | Signing in, overview, hosts, runs, roles, account, two-factor, settings, languages, command line |
| [Installation and operation](installation.md) | whoever sets up the service | Requirements (hardware, measured), download, systemd, HTTPS, Docker, updating, backing up |
| [Restricted rights](restricted-rights.md) | whoever secures hosts | a dedicated user with sudo rules, `from=` in the key, testing |
| [REST API](api.md) | whoever connects scripts | Access (tokens), endpoints, errors, security |
| [Configuration](configuration.md) | administrators | Configuration file, settings in the web UI, modules, retention, monitoring, languages and language files |
| [Security](security.md) | administrators | Protective measures, operating notes, quantum safety, known limits |

## Languages of the program

The web UI is available in German (default), English, French and Spanish. Everyone chooses their language under "My account → Language". More languages are added with language files, without rebuilding the program: see [Languages and language files](configuration.md#languages-and-language-files) in the configuration and [Languages](user-guide.md#languages) in the user guide. A template for a new language is in this repository at [`lang/vorlage.pot`](../../lang/vorlage.pot).
