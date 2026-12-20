# connections.auth.start

## Module Functions

### Start OAuth2 or bearer token authentication flow <a name="create"></a>

**API Endpoint**: `POST /connections/{connectionId}/auth/start`

#### Parameters

| Parameter      | Required | Description         | Example                                  |
| -------------- | :------: | ------------------- | ---------------------------------------- |
| `connectionId` |    ✓     | MCP connection UUID | `"3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a"` |
| `strategy`     |    ✓     |                     | `"bearer"`                               |
| `resourceUri`  |    ✗     |                     | `"string"`                               |
| `scopes`       |    ✗     |                     | `["string"]`                             |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.connections.auth.start.create({
  strategy: "bearer",
  connectionId: "3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a",
});
```

#### Response

##### Type

[AuthFlowResult](/src/types/auth-flow-result.ts)

##### Example

```typescript
{}
```
