# connections.auth

## Module Functions

### Remove stored authentication state <a name="delete"></a>

**API Endpoint**: `DELETE /connections/{connectionId}/auth`

#### Parameters

| Parameter      | Required | Description         | Example                                  |
| -------------- | :------: | ------------------- | ---------------------------------------- |
| `connectionId` |    ✓     | MCP connection UUID | `"3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a"` |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.connections.auth.delete({
  connectionId: "3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a",
});
```

## Submodules

- [refresh](refresh/README.md) - refresh
- [start](start/README.md) - start
- [status](status/README.md) - status
