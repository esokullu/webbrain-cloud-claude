# WebBrain Cloud

Ask Claude a question about a page already open in your cloud browser. For repeatable tasks, choose a workflow you saved in WebBrain Cloud and follow its progress from the same conversation.

## Install in Claude Code

In the terminal, run the following commands and restart Claude Code.

```sh
claude plugin marketplace add esokullu/webbrain-cloud-claude
claude plugin install webbrain-cloud@webbrain
```

This is WebBrain’s own marketplace. To connect just the hosted MCP server, use `https://webbrain.cloud/mcp` as the URL of a custom connector in a Claude account that supports remote connectors.

## Connect

Sign in to the [Cloud dashboard](https://webbrain.cloud/), choose a ready browser and open the page you want to use. In Claude, connect WebBrain Cloud under the plugin’s connectors and review the requested permissions. In Claude Code, check the connection with `/mcp`. Sign in to websites directly in your cloud browser. Keep credentials and private records out of chat.

## Try it

- “Which of my cloud browsers are ready?”
- “List my saved workflows and the inputs each one needs.”
- “Summarize the page open in my staging browser without clicking anything.”

Questions read the current tab. A replay can submit forms and change website data. Select the correct starting page and check the workflow before running it. Handle permission requests in the dashboard. Stopping a run cannot undo earlier actions or stop browser hosting.

Runs use your existing account resources. The configured model may receive page content. Review [privacy](https://webbrain.cloud/plugin/privacy), [terms](https://webbrain.cloud/plugin/terms) and [setup help](https://webbrain.cloud/plugin/support). Revoke access through [Connected apps](https://webbrain.cloud/oauth/connections).

## License

Copyright © 2026 WebBrain. The plugin files are available under [GPL-3.0-or-later](LICENSE). WebBrain trademarks, logos and the hosted service are excluded.
