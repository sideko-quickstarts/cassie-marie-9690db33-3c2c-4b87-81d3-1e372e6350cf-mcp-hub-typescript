# MCP Hub API - Typescript

Production-minded MCP Hub API and runtime for connecting to standards-compliant Model Context Protocol (MCP) servers over stdio and Streamable HTTP transports.
Acts as an MCP client/host runtime, wrapper API for frontend/admin UI, and persistence/observability layer.

## Getting Started

#### Example Client Initialization

```typescript
import { Client } from "mcp_hub_ts";

const client = new Client();
```

## Module Documentation and Snippets

### [connections](src/resources/connections/README.md)

- [create](src/resources/connections/README.md#create) - Create a new MCP connection
- [delete](src/resources/connections/README.md#delete) - Delete or archive an MCP connection
- [get](src/resources/connections/README.md#get) - Get details of a specific MCP connection
- [list](src/resources/connections/README.md#list) - List all MCP connections

### [connections.auth](src/resources/connections/auth/README.md)

- [delete](src/resources/connections/auth/README.md#delete) - Remove stored authentication state

### [connections.auth.refresh](src/resources/connections/auth/refresh/README.md)

- [create](src/resources/connections/auth/refresh/README.md#create) - Refresh authentication tokens

### [connections.auth.start](src/resources/connections/auth/start/README.md)

- [create](src/resources/connections/auth/start/README.md#create) - Start OAuth2 or bearer token authentication flow

### [connections.auth.status](src/resources/connections/auth/status/README.md)

- [list](src/resources/connections/auth/status/README.md#list) - Get current authentication state

### [connections.capabilities](src/resources/connections/capabilities/README.md)

- [list](src/resources/connections/capabilities/README.md#list) - Get negotiated protocol version and capabilities

### [connections.completions](src/resources/connections/completions/README.md)

- [create](src/resources/connections/completions/README.md#create) - Complete prompt or reference with arguments

### [connections.connect](src/resources/connections/connect/README.md)

- [create](src/resources/connections/connect/README.md#create) - Open transport and start handshake for MCP connection

### [connections.disconnect](src/resources/connections/disconnect/README.md)

- [create](src/resources/connections/disconnect/README.md#create) - Gracefully disconnect MCP connection

### [connections.events](src/resources/connections/events/README.md)

- [list](src/resources/connections/events/README.md#list) - Query event history for connection

### [connections.initialize](src/resources/connections/initialize/README.md)

- [create](src/resources/connections/initialize/README.md#create) - Run MCP initialize lifecycle step

### [connections.logging.level](src/resources/connections/logging/level/README.md)

- [create](src/resources/connections/logging/level/README.md#create) - Set logging level for connection

### [connections.logs](src/resources/connections/logs/README.md)

- [list](src/resources/connections/logs/README.md#list) - Query persisted logs for connection

### [connections.ping](src/resources/connections/ping/README.md)

- [create](src/resources/connections/ping/README.md#create) - Send MCP ping to connection

### [connections.prompts](src/resources/connections/prompts/README.md)

- [list](src/resources/connections/prompts/README.md#list) - List prompts with optional pagination

### [connections.prompts.get](src/resources/connections/prompts/get/README.md)

- [create](src/resources/connections/prompts/get/README.md#create) - Get prompt details with arguments

### [connections.resourceTemplates](src/resources/connections/resource-templates/README.md)

- [list](src/resources/connections/resource-templates/README.md#list) - List resource templates

### [connections.resources](src/resources/connections/resources/README.md)

- [list](src/resources/connections/resources/README.md#list) - List resources with optional pagination and refresh

### [connections.resources.cache](src/resources/connections/resources/cache/README.md)

- [list](src/resources/connections/resources/cache/README.md#list) - Return cached resource metadata

### [connections.resources.read](src/resources/connections/resources/read/README.md)

- [create](src/resources/connections/resources/read/README.md#create) - Read resource content by URI

### [connections.resources.subscribe](src/resources/connections/resources/subscribe/README.md)

- [create](src/resources/connections/resources/subscribe/README.md#create) - Subscribe to resource updates

### [connections.resources.unsubscribe](src/resources/connections/resources/unsubscribe/README.md)

- [create](src/resources/connections/resources/unsubscribe/README.md#create) - Unsubscribe from resource updates

### [connections.roots](src/resources/connections/roots/README.md)

- [list](src/resources/connections/roots/README.md#list) - Get client roots exposed to server
- [update](src/resources/connections/roots/README.md#update) - Replace allowed roots for connection

### [connections.secrets](src/resources/connections/secrets/README.md)

- [create](src/resources/connections/secrets/README.md#create) - Attach secret references and environment variables for stdio startup

### [connections.serverInfo](src/resources/connections/server-info/README.md)

- [list](src/resources/connections/server-info/README.md#list) - Get normalized server info and instructions

### [connections.status](src/resources/connections/status/README.md)

- [list](src/resources/connections/status/README.md#list) - Get transport, lifecycle, auth, and protocol status of connection

### [connections.stream](src/resources/connections/stream/README.md)

- [list](src/resources/connections/stream/README.md#list) - Live event stream via SSE or WebSocket

### [connections.tools](src/resources/connections/tools/README.md)

- [get](src/resources/connections/tools/README.md#get) - Get cached tool metadata and schema
- [list](src/resources/connections/tools/README.md#list) - List tools with optional pagination and refresh

### [connections.tools.call](src/resources/connections/tools/call/README.md)

- [create](src/resources/connections/tools/call/README.md#create) - Call a tool with arguments and options

### [requests](src/resources/requests/README.md)

- [get](src/resources/requests/README.md#get) - Inspect request, response, and error record

### [requests.cancel](src/resources/requests/cancel/README.md)

- [create](src/resources/requests/cancel/README.md#create) - Cancel an in-flight request

<!-- MODULE DOCS END -->
