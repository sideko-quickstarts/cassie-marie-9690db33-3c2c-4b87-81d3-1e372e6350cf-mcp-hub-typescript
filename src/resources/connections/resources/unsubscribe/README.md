# connections.resources.unsubscribe

## Module Functions

### Unsubscribe from resource updates <a name="create"></a>

**API Endpoint**: `POST /connections/{connectionId}/resources/unsubscribe`

#### Parameters

| Parameter      | Required | Description         | Example                                  |
| -------------- | :------: | ------------------- | ---------------------------------------- |
| `connectionId` |    ✓     | MCP connection UUID | `"3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a"` |
| `resourceUri`  |    ✗     |                     | `"http://www.example.com"`               |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.connections.resources.unsubscribe.create({
  connectionId: "3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a",
});
```

#### Response

##### Type

[InlineResponse2006](/src/types/inline-response2006.ts)

##### Example

```typescript
{"status": "unsubscribed"}
```
