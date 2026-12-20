# connections

## Module Functions

### Delete or archive an MCP connection <a name="delete"></a>

**API Endpoint**: `DELETE /connections/{connectionId}`

#### Parameters

| Parameter      | Required | Description         | Example                                  |
| -------------- | :------: | ------------------- | ---------------------------------------- |
| `connectionId` |    ✓     | MCP connection UUID | `"3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a"` |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.connections.delete({
  connectionId: "3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a",
});
```

### List all MCP connections <a name="list"></a>

**API Endpoint**: `GET /connections`

#### Parameters

| Parameter | Required | Description                             | Example |
| --------- | :------: | --------------------------------------- | ------- |
| `limit`   |    ✗     | Maximum number of connections to return | `123`   |
| `offset`  |    ✗     | Offset for pagination                   | `123`   |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.connections.list();
```

#### Response

##### Type

Array of [ConnectionSummary](/src/types/connection-summary.ts)

##### Example

```typescript
[{}]
```

### Get details of a specific MCP connection <a name="get"></a>

**API Endpoint**: `GET /connections/{connectionId}`

#### Parameters

| Parameter      | Required | Description         | Example                                  |
| -------------- | :------: | ------------------- | ---------------------------------------- |
| `connectionId` |    ✓     | MCP connection UUID | `"3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a"` |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.connections.get({
  connectionId: "3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a",
});
```

#### Response

##### Type

[Connection](/src/types/connection.ts)

##### Example

```typescript
{}
```

### Create a new MCP connection <a name="create"></a>

**API Endpoint**: `POST /connections`

#### Parameters

| Parameter         | Required | Description                                       | Example                                  |
| ----------------- | :------: | ------------------------------------------------- | ---------------------------------------- |
| `authMode`        |    ✓     | Authentication mode for the connection            | `"bearer"`                               |
| `serverId`        |    ✓     | MCP server UUID to connect to                     | `"3e4666bf-d5e5-4aa7-b8ce-cefe41c7568a"` |
| `transportConfig` |    ✓     |                                                   | `{"type": "stdio"}`                      |
| `└─ httpEndpoint` |    ✗     | HTTP endpoint URL for streamable HTTP transport   | `"http://www.example.com"`               |
| `└─ stdioArgs`    |    ✗     | Arguments for stdio command                       | `["string"]`                             |
| `└─ stdioCommand` |    ✗     | Command to launch stdio subprocess                | `"string"`                               |
| `└─ type`         |    ✓     |                                                   | `"stdio"`                                |
| `metadata`        |    ✗     | Optional metadata such as workspace or owner info | `{}`                                     |

#### Example Snippet

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
const res = await client.connections.create({
  authMode: "secret_env",
  metadata: { workspaceId: "uuid-workspace-5678" },
  serverId: "uuid-server-1234",
  transportConfig: {
    stdioArgs: ["--flag"],
    stdioCommand: "/usr/local/bin/mcp-server",
    type: "stdio",
  },
});
```

#### Response

##### Type

[Connection](/src/types/connection.ts)

##### Example

```typescript
{}
```

## Submodules

- [auth](auth/README.md) - auth
- [capabilities](capabilities/README.md) - capabilities
- [completions](completions/README.md) - completions
- [connect](connect/README.md) - connect
- [disconnect](disconnect/README.md) - disconnect
- [events](events/README.md) - events
- [initialize](initialize/README.md) - initialize
- [logging](logging/README.md) - logging
- [logs](logs/README.md) - logs
- [ping](ping/README.md) - ping
- [prompts](prompts/README.md) - prompts
- [resource-templates](resource-templates/README.md) - resource-templates
- [resources](resources/README.md) - resources
- [roots](roots/README.md) - roots
- [secrets](secrets/README.md) - secrets
- [server-info](server-info/README.md) - server-info
- [status](status/README.md) - status
- [stream](stream/README.md) - stream
- [tools](tools/README.md) - tools
