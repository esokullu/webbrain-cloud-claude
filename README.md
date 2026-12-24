# WebBrain Cloud

**Save once. Replay in parallel.**

Import a workflow from the WebBrain browser extension into Cloud, or save the steps of a successful Cloud Act task as a named workflow. Ask Claude to replay it in 2–10 independent, ready cloud browsers with a different set of inputs for each one. You can also compare open tabs by asking the same question across browsers.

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

- “Save Cloud Act run `<run_id>` as Check returns. Leave the browsers as they are.”
- “Which inputs does Check returns take? Show me the starting site.”
- “Replay Check returns in the US and UK browsers. Confirm both targets and inputs with me first.”
- “Compare the return windows shown on the two active tabs. Leave the pages unchanged.”

The original browser must still have the task trace. To save a workflow, grant `webbrain.read` and `webbrain.workflows.write`. Reconnect if your existing authorization lacks the new permission. Questions and replays use `webbrain.read` and `webbrain.run`.

Questions read the current tab. A replay can submit forms and change website data. Review each browser’s starting page and inputs before confirming. Check each result separately. A failure in one browser can leave others running. Avoid automatic retries. Handle prompts in the dashboard. Stopping a run cannot undo earlier actions or stop browser hosting.

Runs use your existing account resources. The configured model may receive page content. Review [privacy](https://webbrain.cloud/plugin/privacy), [terms](https://webbrain.cloud/plugin/terms) and [setup help](https://webbrain.cloud/plugin/support). Revoke access through [Connected apps](https://webbrain.cloud/oauth/connections).

## License

Copyright © 2026 WebBrain. The plugin files are available under [GPL-3.0-or-later](LICENSE). WebBrain trademarks, logos and the hosted service are excluded.
