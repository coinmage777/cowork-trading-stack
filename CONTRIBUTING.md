# Contributing

Issues and pull requests are welcome, in English or Korean.

## Good first contributions
- Fix a broken link, typo or outdated command in any guide.
- Add a short "what broke and how I fixed it" note to a module README.
- Add an exchange wrapper that implements the interface in `20-exchange-wrappers/`.
- Translate a guide in `ko/` to English (or the other way round).

## Ground rules
- Never commit API keys, private keys, wallet files or `.env` files. Use `*.example` files with placeholder values.
- Code that can place orders must keep the triple lock (`ENABLED`, `DRY_RUN`, `LIVE_CONFIRM`) and default to dry run.
- One topic per pull request. Describe what you ran to check it.
- Nothing in this repository is financial advice; examples are for learning how to build and operate systems.

## Reporting a security problem
Please do not open a public issue for a vulnerability. Use GitHub's private "Report a vulnerability" button on the Security tab.
