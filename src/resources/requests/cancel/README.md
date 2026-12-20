# requests.cancel

## Module Functions

### Cancel an in-flight request <a name="create"></a>

**API Endpoint**: `POST /requests/{requestId}/cancel`

#### Parameters

| Parameter   | Required | Description      | Example                                  |
| ----------- | :------: | ---------------- | ---------------------------------------- |
| `requestId` |    ✓     | MCP request UUID | `"3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a"` |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.requests.cancel.create({
  requestId: "3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a",
});
```

#### Response

##### Type

[InlineResponse20010](/src/types/inline-response20010.ts)

##### Example

```typescript
{"message": "Request cancelled"}
```
