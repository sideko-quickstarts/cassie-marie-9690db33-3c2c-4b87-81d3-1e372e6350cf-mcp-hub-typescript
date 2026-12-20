# connections.disconnect

## Module Functions

### Gracefully disconnect MCP connection <a name="create"></a>

**API Endpoint**: `POST /connections/{connectionId}/disconnect`

#### Parameters

| Parameter      | Required | Description         | Example                                  |
| -------------- | :------: | ------------------- | ---------------------------------------- |
| `connectionId` |    ✓     | MCP connection UUID | `"3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a"` |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.connections.disconnect.create({
  connectionId: "3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a",
});
```

#### Response

##### Type

[InlineResponse200](/src/types/inline-response200.ts)

##### Example

```typescript
{"message": "Disconnected successfully"}
```
