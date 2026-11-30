# NOFire AI plugin for Cursor

[NOFire AI](https://nofire.ai) runs safe autonomous operations for production: every action starts from the right production context, then your runbooks, then your policy, then the record. This plugin brings that production context into Cursor. Ask what NOFire AI found in an investigation, what changed in a service, how risky a deploy is, or build an agent for production work, without leaving your editor.

The plugin connects Cursor to the NOFire AI MCP server (`https://mcp.nofire.ai/mcp`) and adds skills and rules.

## Install

1. Open **Customize**, then **Plugins**, and add NOFire AI from the [Cursor Marketplace](https://cursor.com/marketplace).
2. Open **Customize**, then **MCPs**, find `nofire`, and click **Connect**. Your browser opens my.nofire.ai. Sign in and approve. There is no API key to create or paste.

You need a NOFire AI account with connected infrastructure. See the [quickstart](https://docs.nofire.ai/quickstart).

### Without the plugin

Add this to `~/.cursor/mcp.json`, then connect the server the same way:

```json
{
  "mcpServers": {
    "nofire": {
      "url": "https://mcp.nofire.ai/mcp"
    }
  }
}
```

## What is included

| Component | What it does |
|---|---|
| MCP server | Remote connection to NOFire AI, no local install. |
| Skill `read-investigation` | Read what NOFire AI found in an incident: the root cause, its confidence, and whether a person confirmed it. |
| Skill `assess-deployment-risk` | Score a deploy or merge, show the blast radius and recent incidents. |
| Skill `production-context` | What changed recently, what broke before, what depends on what. |
| Skill `discover-services` | What runs in production and how it connects. |
| Skill `build-agent` | Build or edit an Agent Studio agent, its workflows and skills, then test it. |
| Rules | Always-on guidance to check production context before you merge. |

## Try it

```
Why did payment-service page last night?
```

```
What is the deployment risk for payment-service?
```

```
What changed in payment-service in the last 24 hours?
```

## Data and network

- The plugin ships configuration, rules and skill text only. It has no scripts, hooks, executables or dependencies, and it runs nothing on your machine.
- The only network destination it declares is the NOFire AI MCP server, `https://mcp.nofire.ai/mcp`. Sign-in happens in your browser on `https://my.nofire.ai` with OAuth. The plugin never sees or stores your password.
- What you can read or change follows your role in NOFire AI. The `build-agent` skill tells you what it will save and waits for your yes first.
- The plugin does not store data itself. Tool results are part of your conversation, so they are handled by Cursor and your model provider under your own plan and settings. NOFire AI handles your account data under its [privacy policy](https://www.nofire.ai/policy).

## Troubleshooting

- If the first connect fails, click **Connect** again.
- To reset, remove the server in **Customize**, then **MCPs**, and connect again.

## Links

- [Documentation](https://docs.nofire.ai/mcp/getting-started)
- [NOFire AI](https://nofire.ai)
- Support: support@nofire.ai

## License

Apache-2.0. See [LICENSE](LICENSE).

## AI policy

AI-assisted development is welcome in cursor-plugin. See [AI_POLICY.md](AI_POLICY.md).
