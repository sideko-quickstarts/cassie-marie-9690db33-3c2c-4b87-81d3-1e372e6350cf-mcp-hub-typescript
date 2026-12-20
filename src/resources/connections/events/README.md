# connections.events

## Module Functions

### Query event history for connection <a name="list"></a>

**API Endpoint**: `GET /connections/{connectionId}/events`

#### Parameters

| Parameter      | Required | Description                        | Example                                  |
| -------------- | :------: | ---------------------------------- | ---------------------------------------- |
| `connectionId` |    ✓     | MCP connection UUID                | `"3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a"` |
| `eventType`    |    ✗     | Filter events by type              | `"string"`                               |
| `since`        |    ✗     | Filter events since this timestamp | `"1970-01-01T00:00:00"`                  |
| `until`        |    ✗     | Filter events until this timestamp | `"1970-01-01T00:00:00"`                  |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.connections.events.list({
  connectionId: "3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a",
});
```

#### Response

##### Type

Array of [EventRecord](/src/types/event-record.ts)

##### Example

```typescript
[{}]
```
