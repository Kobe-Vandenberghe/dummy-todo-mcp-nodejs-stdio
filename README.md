# Todo MCP server (stdio)

A Node.js and TypeScript MCP server with five todo tools. Each server process starts with an empty list and keeps its todos in memory until it exits. No environment variable is required.

## Setup

With Node.js 20 or later, run:

```sh
npm install
npm run build
```

Configure your MCP client to launch the server over stdio, using the absolute path to this directory:

```json
{
  "mcpServers": {
    "todo": {
      "command": "node",
      "args": ["/absolute/path/to/todo-mcp-stdio/dist/server.js"]
    }
  }
}
```

## Tools

| Tool | Arguments | Result |
| --- | --- | --- |
| `add_todo` | `title` | New todo with a generated ID and `completed: false` |
| `remove_todo` | `id` | ID of the removed todo |
| `get_todo` | `id` | Matching todo |
| `list_todos` | None | Todos in creation order |
| `edit_todo` | `id` and at least one of `title` or `completed` | Updated todo |

Use the ID returned by `add_todo` to retrieve, edit, or remove that todo. Titles are trimmed and must contain at least one character. Unknown IDs return a tool error. The server has no accounts or authentication.

Run `npm test` to build the server and exercise all five tools over stdio with the official MCP client.
