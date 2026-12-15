# Security policy

## Reporting a vulnerability

Please **don't open a public issue** for a security problem. Report it privately instead: in the affected repo, open the **Security** tab and click **Report a vulnerability**. Only the maintainers can see the report.

Useful details: what the problem is, how to reproduce it, and what someone could do with it. You'll get an answer as soon as possible, and a fix will be released and credited to you unless you'd rather stay anonymous.

## Supported versions

Only the latest release of each bot gets security fixes: see each repo's **Releases** page. If you run your own copy, update to the latest release before reporting.

## Keeping your own copy safe

- Never commit `.env` or post bot tokens, API secrets or passwords in issues or logs. If one leaks, reset it right away (Developer Portal, @BotFather or Reddit app settings).
- Set `WEB_UI_PASSWORD`, and don't expose the control panel to the internet without HTTPS in front of it.
