# connections.status

## Module Functions

### Get transport, lifecycle, auth, and protocol status of connection <a name="list"></a>

**API Endpoint**: `GET /connections/{connectionId}/status`

#### Parameters

| Parameter      | Required | Description         | Example                                  |
| -------------- | :------: | ------------------- | ---------------------------------------- |
| `connectionId` |    ✓     | MCP connection UUID | `"3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a"` |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.connections.status.list({
  connectionId: "3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a",
});
```

#### Response

##### Type

[ConnectionStatus](/src/types/connection-status.ts)

##### Example

```typescript
{}
```
