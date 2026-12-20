# connections.roots

## Module Functions

### Get client roots exposed to server <a name="list"></a>

**API Endpoint**: `GET /connections/{connectionId}/roots`

#### Parameters

| Parameter      | Required | Description         | Example                                  |
| -------------- | :------: | ------------------- | ---------------------------------------- |
| `connectionId` |    ✓     | MCP connection UUID | `"3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a"` |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.connections.roots.list({
  connectionId: "3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a",
});
```

#### Response

##### Type

Array of [Root](/src/types/root.ts)

##### Example

```typescript
[{}]
```

### Replace allowed roots for connection <a name="update"></a>

**API Endpoint**: `PUT /connections/{connectionId}/roots`

#### Parameters

| Parameter      | Required | Description         | Example                                  |
| -------------- | :------: | ------------------- | ---------------------------------------- |
| `connectionId` |    ✓     | MCP connection UUID | `"3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a"` |
| `data`         |    ✓     |                     | `[{}]`                                   |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.connections.roots.update({
  data: [{}],
  connectionId: "3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a",
});
```

#### Response

##### Type

[InlineResponse20011](/src/types/inline-response20011.ts)

##### Example

```typescript
{"message": "Roots replaced successfully"}
```
