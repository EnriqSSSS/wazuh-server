Centralized, reusable Wazuh configurations: agent profiles, custom detection
rules, decoders, and service-specific integrations.

## Contents

### `agents/`

| Name | Description |
|---|---|
| Docker | Agent config for Docker log collection. |
| Nextcloud | Agent config for Nextcloud monitoring. |
| Linux Desktop | Monitoring config for Linux workstations. |
| Linux Server | Monitoring config for Linux servers. |
| Windows Desktop | Monitoring config for Windows workstations. |
| Windows Server | Monitoring config for Windows servers. |

### `services/`
Per-application/service configs, rules, and decoders.

| Name | Description |
|---|---|
| pfSense | Agent config, decoders, and rules for pfSense integration. See `services/pfsense/README.md`. |
