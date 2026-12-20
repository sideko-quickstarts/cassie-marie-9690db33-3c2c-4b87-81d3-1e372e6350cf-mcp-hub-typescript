# connections.prompts

## Module Functions

### List prompts with optional pagination <a name="list"></a>

**API Endpoint**: `GET /connections/{connectionId}/prompts`

#### Parameters

| Parameter      | Required | Description           | Example                                  |
| -------------- | :------: | --------------------- | ---------------------------------------- |
| `connectionId` |    ✓     | MCP connection UUID   | `"3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a"` |
| `cursor`       |    ✗     | Cursor for pagination | `"string"`                               |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.connections.prompts.list({
  connectionId: "3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a",
});
```

#### Response

##### Type

Array of [PromptMetadata](/src/types/prompt-metadata.ts)

##### Example

```typescript
[{}]
```

## Submodules

- [get](get/README.md) - get
