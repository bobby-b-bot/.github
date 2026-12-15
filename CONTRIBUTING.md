# Contributing to Bobby B Bot

Thanks for helping! This applies to all the bot's repos: [Reddit](https://github.com/bobby-b-bot/reddit-v2), [Telegram](https://github.com/bobby-b-bot/telegram-v2) and [Discord](https://github.com/bobby-b-bot/discord-v2). Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).

## Suggest a quote

Open an issue with the **Suggest a quote** form in the repo of the bot you use. Quotes should be King Robert's own lines, as close to the show as possible.

## Report a bug

Open an issue with the **Bug report** form. The most useful details are what you did, what the bot did instead, and, if you run your own copy, the version (`BOT_VERSION` or the Releases page) and the relevant lines from `docker compose logs bot`. **Remove tokens and passwords from logs before posting them.**

Found a security problem? Don't open an issue: see the [security policy](SECURITY.md).

## Ask about your data

To see or delete what a bot stores about you, open an issue with the **Privacy / data request** form. Issues are public, so give only the user ID or username it asks for.

## Change the code

1. Fork the repo and create a branch.
2. Set up and check your change, as described in the repo's README (**Development** section):

   ```bash
   python -m venv .venv
   . .venv/bin/activate          # Windows: .venv\Scripts\activate
   pip install -e ".[dev]"
   ruff check .                  # lint
   pytest                        # tests; see the README to run the database ones too
   ```

3. Keep pull requests small and about one thing, with tests for new behaviour. A new setting goes in the README, `.env.example` and `docker-compose.yml`.
4. Open a pull request and fill in its checklist. GitHub Actions runs the lint and tests on it.

The Reddit bot is built on the [simple-reddit-trigger-bot](https://github.com/fzanettini/simple-reddit-trigger-bot) template: a change that isn't specific to Bobby B (matching, the control panel, analytics) is best made there, and the Reddit bot picks it up from the template.

## Support the project

You can also help by donating via [Ko-fi](https://ko-fi.com/L3L814HD5) to keep the servers running.
