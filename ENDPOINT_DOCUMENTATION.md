# GVM-LIBS HTTP Endpoints Documentation

This document details the actual HTTP endpoints hard-coded in the gvm-libs library.

## HTTP Scanner Endpoints

**Base Path**: `/{scan_prefix}/scans` (configurable via `scan_prefix`, defaults to `/scans`)

All HTTP scanner endpoints are defined in `http_scanner/http_scanner.c`.

### 1. Create Scan
- **Function**: `http_scanner_create_scan()`
- **Method**: `POST`
- **Endpoint**: `/{scan_prefix}/scans`
- **Location**: `http_scanner/http_scanner.c:505`
- **Request**: JSON scan configuration
- **Response**: Scan ID on success
- **Notes**:
  - Path is built by `build_path_prefix()` at line 476-486
  - Default path is `/scans` if no scan_prefix is configured
  - Can be prefixed with custom path (e.g., `/api/v1/scans`)

### 2. Start Scan
- **Function**: `http_scanner_start_scan()`
- **Method**: `POST`
- **Endpoint**: `/{scan_prefix}/scans/{scan_id}`
- **Location**: `http_scanner/http_scanner.c:576`
- **Request**: Action to start scan
- **Response**: Start confirmation
- **Notes**: Requires scan_id to be set in connector

### 3. Stop Scan
- **Function**: `http_scanner_stop_scan()`
- **Method**: `POST`
- **Endpoint**: `/{scan_prefix}/scans/{scan_id}`
- **Location**: `http_scanner/http_scanner.c:622`
- **Request**: Action to stop scan
- **Response**: Stop confirmation
- **Notes**: Requires scan_id to be set in connector

### 4. Get Scan Status
- **Function**: `http_scanner_get_scan_status()`
- **Method**: `GET`
- **Endpoint**: `/{scan_prefix}/scans/{scan_id}/status`
- **Location**: `http_scanner/http_scanner.c:977` (line 964 for path construction)
- **Response**: Scan status information
- **Notes**: Requires scan_id to be set in connector

### 5. Get Scan Results
- **Function**: `http_scanner_get_scan_results()`
- **Method**: `GET`
- **Endpoint**: `/{scan_prefix}/scans/{scan_id}/results` or `/{scan_prefix}/scans/{scan_id}/results?range={first}-{last}`
- **Location**: `http_scanner/http_scanner.c:670` (line 657 for path construction)
- **Parameters**:
  - `first`: First result index
  - `last`: Last result index (optional)
- **Response**: Scan results in JSON format
- **Notes**: Supports range queries for pagination

### 6. Delete Scan
- **Function**: `http_scanner_delete_scan()`
- **Method**: `DELETE`
- **Endpoint**: `/{scan_prefix}/scans/{scan_id}`
- **Location**: `http_scanner/http_scanner.c:1021`
- **Response**: Delete confirmation
- **Notes**: Requires scan_id to be set in connector

### 7. Get Scan Preferences
- **Function**: `http_scanner_get_scan_preferences()`
- **Method**: `GET`
- **Endpoint**: `/{scan_prefix}/scans/preferences`
- **Location**: `http_scanner/http_scanner.c:1358` (line 1355 for path construction)
- **Response**: Array of scan preference parameters
- **Notes**: Used to retrieve available scan configuration options

### 8. Health Check - Alive
- **Function**: `http_scanner_get_health_alive()`
- **Method**: `GET`
- **Endpoint**: `/health/alive`
- **Location**: `http_scanner/http_scanner.c:1051`
- **Response**: Health alive status

### 9. Health Check - Ready
- **Function**: `http_scanner_get_health_ready()`
- **Method**: `GET`
- **Endpoint**: `/health/ready`
- **Location**: `http_scanner/http_scanner.c:1079`
- **Response**: Health ready status

### 10. Health Check - Started
- **Function**: `http_scanner_get_health_started()`
- **Method**: `GET`
- **Endpoint**: `/health/started`
- **Location**: `http_scanner/http_scanner.c:1107`
- **Response**: Health started status

### 11. Get Version
- **Function**: `http_scanner_get_version()`
- **Method**: `HEAD`
- **Endpoint**: `/`
- **Location**: `http_scanner/http_scanner.c:462`
- **Response**: Version information in headers

---

## Agent Controller Endpoints

**Base Path**: `/api/v1/admin`

All agent controller endpoints are defined in `agent_controller/agent_controller.c`.

### API Versioning
- All agent endpoints use API versioning: `/api/v1/admin/`
- Version is hard-coded in the library

### 1. Get Agents
- **Function**: `agent_controller_get_agents()`
- **Method**: `GET`
- **Endpoint**: `/api/v1/admin/agents`
- **Location**: `agent_controller/agent_controller.c:807`
- **Response**: JSON array of agents
- **Authentication**: Requires API key

### 2. Update Agents
- **Function**: `agent_controller_update_agents()`
- **Method**: `PATCH`
- **Endpoint**: `/api/v1/admin/agents`
- **Location**: `agent_controller/agent_controller.c:891`
- **Request**: JSON payload with agent updates
- **Response**: Update confirmation or error details (400/422 on validation error)
- **Authentication**: Requires API key
- **Notes**: Uses PATCH method, not PUT

### 3. Delete Agents
- **Function**: `agent_controller_delete_agents()`
- **Method**: `POST`
- **Endpoint**: `/api/v1/admin/agents/delete`
- **Location**: `agent_controller/agent_controller.c:978`
- **Request**: JSON array of agent IDs to delete
- **Response**: Delete confirmation
- **Authentication**: Requires API key
- **Notes**: Uses POST to `/agents/delete`, not DELETE method

### 4. Get Scan Agent Config
- **Function**: `agent_controller_get_scan_agent_config()`
- **Method**: `GET`
- **Endpoint**: `/api/v1/admin/scan-agent-config`
- **Location**: `agent_controller/agent_controller.c:1123`
- **Response**: Scan agent configuration
- **Authentication**: Requires API key

### 5. Update Scan Agent Config
- **Function**: `agent_controller_update_scan_agent_config()`
- **Method**: `PUT`
- **Endpoint**: `/api/v1/admin/scan-agent-config`
- **Location**: `agent_controller/agent_controller.c:1183`
- **Request**: JSON payload with config updates
- **Response**: Update confirmation
- **Authentication**: Requires API key

### 6. Get Agent Updates
- **Function**: `agent_controller_get_agent_updates()`
- **Method**: `GET`
- **Endpoint**: `/api/v1/admin/agents/updates`
- **Location**: `agent_controller/agent_controller.c:1241`
- **Response**: Available agent updates
- **Authentication**: Requires API key

---

## Request/Response Formats

### HTTP Scanner
- **Request Format**: JSON
- **Response Format**: JSON
- **Authentication**: API key (optional, via connector)
- **TLS**: Supports custom CA certificates via connector

### Agent Controller
- **Request Format**: JSON
- **Response Format**: JSON
- **Authentication**: API key (required, passed in request)
- **Error Codes**:
  - 400: Bad request
  - 422: Unprocessable entity (validation errors)
  - 200: Success

---

## Key Implementation Details

### HTTP Scanner Path Construction
The `build_path_prefix()` function (http_scanner/http_scanner.c:476) constructs the base path:
```c
GString *path = g_string_new ("");
if (conn != NULL && conn->scan_prefix != NULL && conn->scan_prefix[0] != '\0')
  {
    g_string_append (path, "/");
    g_string_append (path, conn->scan_prefix);
  }
g_string_append (path, "/scans");
```

This allows for flexible API versioning by configuring `scan_prefix`.

### Agent Controller HTTP Method Mapping
Note the interesting design choices:
- **Update agents** uses `PATCH` (not `PUT`)
- **Delete agents** uses `POST /agents/delete` (not `DELETE /agents`)
- All endpoints are versioned with `/api/v1/`

### Authentication
- **HTTP Scanner**: Optional API key via connector configuration
- **Agent Controller**: Required API key passed with each request

---

## Summary Table

| Function | Method | Endpoint | File | Line |
|----------|--------|----------|------|------|
| `http_scanner_create_scan()` | POST | `/{prefix}/scans` | http_scanner.c | 505 |
| `http_scanner_start_scan()` | POST | `/{prefix}/scans/{id}` | http_scanner.c | 576 |
| `http_scanner_stop_scan()` | POST | `/{prefix}/scans/{id}` | http_scanner.c | 622 |
| `http_scanner_get_scan_status()` | GET | `/{prefix}/scans/{id}/status` | http_scanner.c | 977 |
| `http_scanner_get_scan_results()` | GET | `/{prefix}/scans/{id}/results` | http_scanner.c | 670 |
| `http_scanner_delete_scan()` | DELETE | `/{prefix}/scans/{id}` | http_scanner.c | 1021 |
| `http_scanner_get_scan_preferences()` | GET | `/{prefix}/scans/preferences` | http_scanner.c | 1358 |
| `http_scanner_get_health_alive()` | GET | `/health/alive` | http_scanner.c | 1051 |
| `http_scanner_get_health_ready()` | GET | `/health/ready` | http_scanner.c | 1079 |
| `http_scanner_get_health_started()` | GET | `/health/started` | http_scanner.c | 1107 |
| `http_scanner_get_version()` | HEAD | `/` | http_scanner.c | 462 |
| `agent_controller_get_agents()` | GET | `/api/v1/admin/agents` | agent_controller.c | 807 |
| `agent_controller_update_agents()` | PATCH | `/api/v1/admin/agents` | agent_controller.c | 891 |
| `agent_controller_delete_agents()` | POST | `/api/v1/admin/agents/delete` | agent_controller.c | 978 |
| `agent_controller_get_scan_agent_config()` | GET | `/api/v1/admin/scan-agent-config` | agent_controller.c | 1123 |
| `agent_controller_update_scan_agent_config()` | PUT | `/api/v1/admin/scan-agent-config` | agent_controller.c | 1183 |
| `agent_controller_get_agent_updates()` | GET | `/api/v1/admin/agents/updates` | agent_controller.c | 1241 |
