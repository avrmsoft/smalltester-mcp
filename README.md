# Small Tester MCP

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/avrmsoft/smalltester-mcp)

Let your AI assistant drive Chrome and turn what it did into browser tests.

`smalltester-mcp` connects your AI assistant to [Small Tester](https://avrmsoft.com/smalltester?utm_source=github&utm_medium=repo&utm_campaign=mcp-listing),
a Chrome extension for AI test automation without code. It gives the assistant two things:
**browser control** and **test cases it can run again**.

This repository holds the server's description and setup. The server itself is published as the npm
package [`smalltester-mcp`](https://www.npmjs.com/package/smalltester-mcp).

## Browser control

The assistant opens pages, clicks, types, picks options, scrolls, waits and takes screenshots in a
dedicated Chrome window. It reads each page as a numbered list of the elements it can use, so it acts
on what is there. The user allows browser control once per session and can stop it at any time.

## From actions to tests

What the assistant did in the browser becomes a test step with its action script and check lines,
such as `check page contains "Thank you"`.

## Test cases

The assistant can also:

- list, create and edit test cases written as plain-language steps;
- run a case in Chrome: Record with AI marks every step pass or fail and records what it did;
- play a recorded case again;
- read the result and the report of every step, and tell you which step failed and why;
- perform other actions of Small Tester.

Works with Claude Code, Cursor, VS Code Copilot, and with any MCP client over stdio. Runs on your
computer and talks to the extension.

## Requirements

- The [Small Tester extension](https://chromewebstore.google.com/detail/fniifnigjdbnekodnlanilejlclhibch?utm_source=github&utm_medium=repo&utm_campaign=mcp-listing)
  for Chrome — free to install, with free credits to start.
- Node.js 20 or newer.

## Install

```sh
npx -y smalltester-mcp
```

Set `SMALLTESTER_MCP_TOKEN` to the pairing code Small Tester shows in its settings, where the setup for
your assistant is ready to copy.

Example for an assistant that reads an `mcpServers` configuration:

```json
{
  "mcpServers": {
    "smalltester": {
      "command": "npx",
      "args": ["-y", "smalltester-mcp"],
      "env": { "SMALLTESTER_MCP_TOKEN": "<your pairing code>" }
    }
  }
}
```

On Windows, copy the setup Small Tester shows: it is made for your system.

## Links

- Small Tester: https://avrmsoft.com/smalltester?utm_source=github&utm_medium=repo&utm_campaign=mcp-listing
- npm package: https://www.npmjs.com/package/smalltester-mcp
- Chrome Web Store: https://chromewebstore.google.com/detail/fniifnigjdbnekodnlanilejlclhibch?utm_source=github&utm_medium=repo&utm_campaign=mcp-listing
- Privacy policy: https://avrmsoft.com/privacy

## Licence

The npm package `smalltester-mcp` is licensed under Apache-2.0.
