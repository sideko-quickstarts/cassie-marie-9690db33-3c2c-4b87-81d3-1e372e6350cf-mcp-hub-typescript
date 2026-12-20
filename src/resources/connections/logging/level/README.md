# connections.logging.level

## Module Functions

### Set logging level for connection <a name="create"></a>

**API Endpoint**: `POST /connections/{connectionId}/logging/level`

#### Parameters

| Parameter      | Required | Description         | Example                                  |
| -------------- | :------: | ------------------- | ---------------------------------------- |
| `connectionId` |    ✓     | MCP connection UUID | `"3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a"` |
| `level`        |    ✗     |                     | `"debug"`                                |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.connections.logging.level.create({
  connectionId: "3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a",
});
```

#### Response

##### Type

[InlineResponse2009](/src/types/inline-response2009.ts)

##### Example

```typescript
{"message": "Logging level set to info"}
```
