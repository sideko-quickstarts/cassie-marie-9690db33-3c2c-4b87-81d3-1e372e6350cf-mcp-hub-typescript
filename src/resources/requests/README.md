# requests

## Module Functions

### Inspect request, response, and error record <a name="get"></a>

**API Endpoint**: `GET /requests/{requestId}`

#### Parameters

| Parameter   | Required | Description      | Example                                  |
| ----------- | :------: | ---------------- | ---------------------------------------- |
| `requestId` |    ✓     | MCP request UUID | `"3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a"` |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.requests.get({
  requestId: "3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a",
});
```

#### Response

##### Type

[RequestRecord](/src/types/request-record.ts)

##### Example

```typescript
{}
```

## Submodules

- [cancel](cancel/README.md) - cancel
