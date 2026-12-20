# connections.completions

## Module Functions

### Complete prompt or reference with arguments <a name="create"></a>

**API Endpoint**: `POST /connections/{connectionId}/completions`

#### Parameters

| Parameter      | Required | Description         | Example                                  |
| -------------- | :------: | ------------------- | ---------------------------------------- |
| `connectionId` |    ✓     | MCP connection UUID | `"3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a"` |
| `args`         |    ✗     |                     | `{}`                                     |
| `ref`          |    ✗     |                     | `"string"`                               |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.connections.completions.create({
  connectionId: "3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a",
});
```

#### Response

##### Type

[InlineResponse2008](/src/types/inline-response2008.ts)

##### Example

```typescript
{}
```
