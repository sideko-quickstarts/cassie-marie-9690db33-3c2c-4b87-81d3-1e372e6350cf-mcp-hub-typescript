# connections.tools

## Module Functions

### List tools with optional pagination and refresh <a name="list"></a>

**API Endpoint**: `GET /connections/{connectionId}/tools`

#### Parameters

| Parameter      | Required | Description                 | Example                                  |
| -------------- | :------: | --------------------------- | ---------------------------------------- |
| `connectionId` |    ✓     | MCP connection UUID         | `"3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a"` |
| `cursor`       |    ✗     | Cursor for pagination       | `"string"`                               |
| `refresh`      |    ✗     | Force refresh of tools list | `true`                                   |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.connections.tools.list({
  connectionId: "3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a",
});
```

#### Response

##### Type

Array of [ToolMetadata](/src/types/tool-metadata.ts)

##### Example

```typescript
[{}]
```

### Get cached tool metadata and schema <a name="get"></a>

**API Endpoint**: `GET /connections/{connectionId}/tools/{toolName}`

#### Parameters

| Parameter      | Required | Description         | Example                                  |
| -------------- | :------: | ------------------- | ---------------------------------------- |
| `connectionId` |    ✓     | MCP connection UUID | `"3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a"` |
| `toolName`     |    ✓     |                     | `"string"`                               |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.connections.tools.get({
  connectionId: "3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a",
  toolName: "string",
});
```

#### Response

##### Type

[ToolMetadata](/src/types/tool-metadata.ts)

##### Example

```typescript
{}
```

## Submodules

- [call](call/README.md) - call
