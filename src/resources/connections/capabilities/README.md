# connections.capabilities

## Module Functions

### Get negotiated protocol version and capabilities <a name="list"></a>

**API Endpoint**: `GET /connections/{connectionId}/capabilities`

#### Parameters

| Parameter      | Required | Description         | Example                                  |
| -------------- | :------: | ------------------- | ---------------------------------------- |
| `connectionId` |    ✓     | MCP connection UUID | `"3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a"` |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.connections.capabilities.list({
  connectionId: "3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a",
});
```

#### Response

##### Type

[Capabilities](/src/types/capabilities.ts)

##### Example

```typescript
{}
```
