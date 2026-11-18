# LayerV plugins for Codex

**Identity first, then connection.** qURL uses cryptographic invisibility to
keep your local app unreachable through qURL until the request is authorized.
LayerV builds qURL on the OpenNHP protocol. Share with an approved person or
agent, without deployment, a publisher account, an API key or a public inbound
app port.

Install it with two commands:

```bash
codex plugin marketplace add layervai/codex-plugins
codex plugin add qurl@layerv
```

Then start Codex and ask it to share what you're working on ("share my app
with ana@example.com"), or type one of the plugin's commands:

| Type | What it does |
|---|---|
| `$qurl:share [who]` | Share the app you're working on privately: email invitations, email sign-in, review, approved passkeys or a contract. Asks who it's for. |
| `$qurl:approve [who or what] [CRID]` | Decide a waiting request: a verified email (review), a passkey's approval details, a contract entitlement from your backend, or a six-digit code. Never by name. |
| `$qurl:access [change] [CRID]` | See who is invited and who has access; invite more addresses, resend, remove someone, or change the mode. |

## Complete your first share

Keep your app running on localhost, then ask Codex:

> Share my running app with one reviewer. Ask me which app and who can open it
> before you publish. Use approval before connection, then help me confirm that
> the reviewer can complete one action in the app.

The reviewer needs their own approved identity. A recipient agent can use its
own qURL CLI identity; do not give it the publisher's state or credentials.
Check the actual app response after approval. An access page alone does not
confirm that the app opened. Keep any separate app sign-in in place.

[See the browser sharing steps](https://qurl.link/share-without-deploying/?utm_source=codex-plugin-readme&utm_medium=referral&utm_campaign=first-share-pilot).
The walkthrough shows how to keep the app local and approve a reviewer before
the app receives a request through qURL. If you need help, report the step that
failed; keep private app addresses, access links and credentials out of public
threads.

The first time it shares, Codex installs the `qurl` CLI for you. To get a new
version of the plugin later, run `codex plugin marketplace upgrade layerv`.

See [plugins/qurl](plugins/qurl) for what the plugin contains.

## License

[MIT](LICENSE)
