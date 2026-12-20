# connections.resources

## Module Functions

### List resources with optional pagination and refresh <a name="list"></a>

**API Endpoint**: `GET /connections/{connectionId}/resources`

#### Parameters

| Parameter      | Required | Description                     | Example                                  |
| -------------- | :------: | ------------------------------- | ---------------------------------------- |
| `connectionId` |    ✓     | MCP connection UUID             | `"3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a"` |
| `cursor`       |    ✗     | Cursor for pagination           | `"string"`                               |
| `refresh`      |    ✗     | Force refresh of resources list | `true`                                   |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.connections.resources.list({
  connectionId: "3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a",
});
```

#### Response

##### Type

Array of [ResourceMetadata](/src/types/resource-metadata.ts)

##### Example

```typescript
[{}]
```

## Submodules

- [cache](cache/README.md) - cache
- [read](read/README.md) - read
- [subscribe](subscribe/README.md) - subscribe
- [unsubscribe](unsubscribe/README.md) - unsubscribe
