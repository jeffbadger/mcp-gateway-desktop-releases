# MCP Gateway for Linux and Windows

Connect your computer to remote MCP servers once, and offer all their tools through one MCP endpoint on this
computer, to AI apps on this computer or on other devices on your network or VPN. This is the desktop version of
[MCP Gateway for Android](https://github.com/jeffbadger/mcp-gateway-releases).

## Features

- **Add remote servers** with no sign-in, an API-key header, or OAuth sign-in in your browser, over Streamable HTTP
  or legacy SSE. Test the connection before saving, and turn on read-only mode per server.
- **Programs on this computer:** add local MCP servers that speak stdio (for example `npx` or `uvx` commands); the
  gateway starts them and offers their tools too. They run with your account's access, so add only programs you
  trust.
- **Catalog:** suggested servers and a search of the official MCP Registry.
- **One endpoint** for AI apps on this computer, or on other devices over your network or VPN, protected by an
  access token.
- **Explore** a server: read its tools and their schemas, run a tool from a form and see the result, and look back
  at your latest runs.
- **Activity** shows each tool call as it happens, with its inputs, server and any error, and the requests the
  gateway refused. With **Show protocol traffic in Activity** on (off by default), it also lists the messages
  between AI apps, the gateway, your servers and sign-in servers, and opens each to show what was sent and answered.
  The app can stay in the system tray, and its tray menu turns the gateway on or off.
- **Tool changes reach your AI apps:** when you add or remove a server, or a server's tools change, connected AI apps
  are told, including those on older MCP versions, so their tool list stays current.
- **Help** in the app explains setup and each feature, with search.

## Privacy

No account, ads or analytics; nothing goes to the developer. Header values, sign-in tokens and the access token are
kept in the system's secret store (the keyring on Linux; encrypted with Windows' own protection on Windows), and so
are programs' environment values.
Activity is kept in memory only: each call's inputs, with those values hidden, and its response only while **Keep
responses in Activity** is on (off by default), and the protocol traffic only while **Show protocol traffic in
Activity** is on (off by default), with those values hidden too, cleared when you quit, turn it off or click
**Clear**. Explore's run history stays on this computer until you clear it. Each release attaches that version's privacy policy.

## Install

Download the file for your system from the [latest release](../../releases/latest). Each is one self-contained
program: no installer and no .NET needed.

- **Linux (x64):** `mcp-gateway-<version>-linux-x64.tar.gz`. Unpack it and run `McpGateway`. Settings are kept in
  `~/.config/mcp-gateway`.
- **Windows (x64):** `mcp-gateway-<version>-win-x64.zip`. Unpack it and run `McpGateway.exe`. The program isn't
  code-signed, so Windows SmartScreen may warn the first time: choose **More info**, then **Run anyway**. Settings
  are kept in `%APPDATA%\MCP Gateway`.

To update, replace the program with the new one; your settings stay.

## Check the download

Each release lists every file's SHA-256 and has it as a `.sha256` file next to it.

```bash
sha256sum -c mcp-gateway-<version>-linux-x64.tar.gz.sha256
```

On Windows, in PowerShell: `Get-FileHash mcp-gateway-<version>-win-x64.zip` and compare it with the `.sha256` file.

## Questions

Open an [issue](../../issues).

This repository holds releases only.
