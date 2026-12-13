# FinTrak for AI tools

Releases of FinTrak's MCP program, which lets an AI tool such as Claude read your FinTrak ledger
and, at the level you allow in the app, make changes you can see and undo on your phone.

The source lives in FinTrak's own repository; this one only holds the releases.

## Install

For Claude Code, Cursor and other tools that start a command:

```
npx -y @fintrak/mcp
```

The package is [`@fintrak/mcp` on npm](https://www.npmjs.com/package/@fintrak/mcp). The first time
it runs it shows six digits: enter them in FinTrak, in Profile → AI tools, to pair it like a device.

A one-click extension for Claude Desktop will be attached to this repository's releases.
