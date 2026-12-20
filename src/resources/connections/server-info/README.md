# connections.server-info

## Module Functions

### Get normalized server info and instructions <a name="list"></a>

**API Endpoint**: `GET /connections/{connectionId}/server-info`

#### Parameters

| Parameter      | Required | Description         | Example                                  |
| -------------- | :------: | ------------------- | ---------------------------------------- |
| `connectionId` |    ✓     | MCP connection UUID | `"3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a"` |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.connections.serverInfo.list({
  connectionId: "3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a",
});
```

#### Response

##### Type

[ServerInfo](/src/types/server-info.ts)

##### Example

```typescript
{}
```
