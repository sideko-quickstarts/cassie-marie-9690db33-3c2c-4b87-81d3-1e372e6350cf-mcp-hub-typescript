# connections.ping

## Module Functions

### Send MCP ping to connection <a name="create"></a>

**API Endpoint**: `POST /connections/{connectionId}/ping`

#### Parameters

| Parameter      | Required | Description         | Example                                  |
| -------------- | :------: | ------------------- | ---------------------------------------- |
| `connectionId` |    ✓     | MCP connection UUID | `"3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a"` |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.connections.ping.create({
  connectionId: "3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a",
});
```

#### Response

##### Type

[InlineResponse2001](/src/types/inline-response2001.ts)

##### Example

```typescript
{"latencyMs": 123, "status": "ok"}
```
