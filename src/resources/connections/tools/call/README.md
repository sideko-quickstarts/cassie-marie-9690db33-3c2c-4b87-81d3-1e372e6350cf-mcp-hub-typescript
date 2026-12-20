# connections.tools.call

## Module Functions

### Call a tool with arguments and options <a name="create"></a>

**API Endpoint**: `POST /connections/{connectionId}/tools/{toolName}/call`

#### Parameters

| Parameter       | Required | Description                      | Example                                  |
| --------------- | :------: | -------------------------------- | ---------------------------------------- |
| `connectionId`  |    ✓     | MCP connection UUID              | `"3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a"` |
| `toolName`      |    ✓     |                                  | `"string"`                               |
| `args`          |    ✗     | Arguments for the tool call      | `{}`                                     |
| `progressToken` |    ✗     | Token for progress notifications | `"string"`                               |
| `timeoutMs`     |    ✗     | Timeout in milliseconds          | `123`                                    |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.connections.tools.call.create({
  connectionId: "3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a",
  toolName: "string",
});
```

#### Response

##### Type

[InlineResponse2003](/src/types/inline-response2003.ts)

##### Example

```typescript
{}
```
