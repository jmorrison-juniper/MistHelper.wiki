# Development Notes

Recommended incremental refactor targets (mirrors Agents Guide Section 18):

- Extract API domain modules: `api_ops/`, `output/`, `ssh/`
- Add unit tests for validators (hostname, port, command sanitation)
- Migrate SSH command CSV to structured JSON + schema validation
- Introduce optional structured JSON logging mode (feature flag)
- Implement `--list-operations` CLI flag (enumerate menu descriptors machine-readably)

## Decomposition Wave 2 Completion (Phases 1-9)

All 9 phases complete. Feature-domain packages extracted from `MistHelper.py` into `src/`:

| Package | Key Classes | Menu Ops |
|---------|-------------|----------|
| `src/analytics/` | `ZoneConfigurationAnalyzer`, `SiteInventoryHealthAnalyzer`, `SiteAnalyticsConfigurator` | 7, 77-79, 169 |
| `src/capture/` | `PacketCaptureManager`, `PacketCaptureDownloadManager` | 134-135 |
| `src/export/` | `SiteExportUtils`, `SiteInsightsExporter` | 60-96 |
| `src/gateway/` | `GatewayExportUtils`, `GatewayStatsExporter`, `WAN2MigrationManager` | 31-50, 104-111, 149, 167 |
| `src/inventory/` | `OrgDeviceInventorySummaryCore`, `OrgDeviceInventoryMSPOrchestrator` | 8-9, 13-14 |
| `src/site/` | `SiteConfigManager` | 171-174 |
| `src/ssh/` | `EnhancedSSHRunner`, `SSHRunnerManager` | 175-176 |
| `src/troubleshooting/` | `MarvisTroubleshootUtils` | 124-127, 139 |
| `src/websocket/` | `WebSocketManager`, `ServicePingManager` | 102-123 |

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
