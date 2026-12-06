# MyProgram plugin marketplace for Claude

The marketplace of the [MyProgram](https://my-program.app) plugin for Claude: your training and nutrition account, connected. The plugin itself and its documentation are in [`plugins/myprogram`](plugins/myprogram/README.md).

## Install

In Claude Code:

```
/plugin install myprogram --marketplace SimonWagneur/myprogram-claude
```

or, in two steps:

```
/plugin marketplace add SimonWagneur/myprogram-claude
/plugin install myprogram@myprogram
```

Then connect the MyProgram server when Claude asks (`/mcp` in Claude Code): MyProgram asks you to confirm in its app, with no password.

In the Claude apps, without the plugin, the same connection works as a custom connector with the address `https://my-program.app/mcp`: https://my-program.app/en/help/connect-your-assistant/

## Privacy and support

- Privacy policy: https://my-program.app/en/privacy-policy/
- Help centre: https://my-program.app/en/help/
- Support: info@my-program.app
