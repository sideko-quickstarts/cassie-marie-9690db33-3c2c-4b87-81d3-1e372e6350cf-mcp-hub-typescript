# connections.resource-templates

## Module Functions

### List resource templates <a name="list"></a>

**API Endpoint**: `GET /connections/{connectionId}/resource-templates`

#### Parameters

| Parameter      | Required | Description         | Example                                  |
| -------------- | :------: | ------------------- | ---------------------------------------- |
| `connectionId` |    ✓     | MCP connection UUID | `"3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a"` |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.connections.resourceTemplates.list({
  connectionId: "3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a",
});
```

#### Response

##### Type

Array of [ResourceTemplate](/src/types/resource-template.ts)

##### Example

```typescript
[{}]
```
