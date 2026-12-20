# connections.initialize

## Module Functions

### Run MCP initialize lifecycle step <a name="create"></a>

**API Endpoint**: `POST /connections/{connectionId}/initialize`

#### Parameters

| Parameter      | Required | Description         | Example                                  |
| -------------- | :------: | ------------------- | ---------------------------------------- |
| `connectionId` |    ✓     | MCP connection UUID | `"3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a"` |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.connections.initialize.create({
  connectionId: "3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a",
});
```

#### Response

##### Type

[InitializationResult](/src/types/initialization-result.ts)

##### Example

```typescript
{}
```
