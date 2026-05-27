# Development Notes

Recommended incremental refactor targets (mirrors Agents Guide Section 18):

- Extract API domain modules: `api_ops/`, `output/`, `ssh/`
- Add unit tests for validators (hostname, port, command sanitation)
- Migrate SSH command CSV to structured JSON + schema validation
- Introduce optional structured JSON logging mode (feature flag)
- Implement `--list-operations` CLI flag (enumerate menu descriptors machine-readably)

## Decomposition Wave 2 Completion (Phases 1-9)

Completed extracted ownership modules now include:

- `src/site/site_analytics_configurator.py`
- `src/site/site_inventory_health_analyzer.py`
- `src/troubleshooting/marvis_troubleshoot_utils.py`
- `src/ssh/ssh_runner_manager.py`
- `src/wan/wan2_migration_manager.py`
- `src/wan/wan_probe_device_override_manager.py`
- `src/site/site_config_manager.py`
- `src/inventory/org_device_inventory_summary.py`
- `src/gateway/gateway_export_utils.py`
- `src/websocket/service_ping_manager.py`
- `src/capture/packet_capture.py`
- `src/capture/packet_capture_download.py`

## Coding Style Essentials

- Explicit naming, early validation + early return
- All network calls wrapped with logging context and coarse-grained exception handling
- Restrict broad except clauses; log with context
- No abbreviations: `for device in devices` NOT `for d in devices`
- Class-based architecture: All features organized under semantic class names

## Key Classes

| Class | Purpose |
| --- | --- |
| `GlobalImportManager` | Adaptive dependency and import system with UV/pip fallback |
| `WebSocketManager` | Real-time device command execution |
| `PacketCaptureManager` | Site/org packet capture orchestration |
| `PacketCaptureDownloadManager` | Poll/download lifecycle for packet capture artifacts |
| `ServicePingManager` | Extracted service ping orchestration and execution flow |
| `FirmwareManager` | AP, switch, and SSR firmware upgrades |
| `EnhancedSSHRunner` | SSH command execution framework |
| `SFPTransceiverDataProcessor` | SFP transceiver data merge operations |
| `DataExporter` | Dual CSV/SQLite output backend |

## Internal Documentation

- **[agents.md](https://github.com/jmorrison-juniper/MistHelper/blob/main/agents.md)**: Internal agent guide with safety patterns, refactor guidance
- **[documentation/](https://github.com/jmorrison-juniper/MistHelper/tree/main/documentation)**: Sample files, API specs, diagrams
- **[documentation/diagrams/](https://github.com/jmorrison-juniper/MistHelper/tree/main/documentation/diagrams)**: 20+ Mermaid diagrams covering architecture, operations, infrastructure
