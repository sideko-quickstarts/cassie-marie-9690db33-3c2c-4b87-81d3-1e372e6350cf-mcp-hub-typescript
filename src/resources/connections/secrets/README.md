# connections.secrets

## Module Functions

### Attach secret references and environment variables for stdio startup <a name="create"></a>

**API Endpoint**: `POST /connections/{connectionId}/secrets`

#### Parameters

| Parameter      | Required | Description         | Example                                  |
| -------------- | :------: | ------------------- | ---------------------------------------- |
| `connectionId` |    ✓     | MCP connection UUID | `"3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a"` |
| `envVars`      |    ✗     |                     | `{}`                                     |
| `secretRefs`   |    ✗     |                     | `["string"]`                             |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.connections.secrets.create({
  connectionId: "3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a",
});
```

#### Response

##### Type

[InlineResponse2002](/src/types/inline-response2002.ts)

##### Example

```typescript
{"message": "Secrets attached"}
```
