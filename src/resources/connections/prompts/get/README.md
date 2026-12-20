# connections.prompts.get

## Module Functions

### Get prompt details with arguments <a name="create"></a>

**API Endpoint**: `POST /connections/{connectionId}/prompts/{promptName}/get`

#### Parameters

| Parameter      | Required | Description         | Example                                  |
| -------------- | :------: | ------------------- | ---------------------------------------- |
| `connectionId` |    ✓     | MCP connection UUID | `"3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a"` |
| `promptName`   |    ✓     |                     | `"string"`                               |
| `args`         |    ✗     |                     | `{}`                                     |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.connections.prompts.get.create({
  connectionId: "3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a",
  promptName: "string",
});
```

#### Response

##### Type

[InlineResponse2007](/src/types/inline-response2007.ts)

##### Example

```typescript
{}
```
