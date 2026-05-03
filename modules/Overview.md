<!-- meta:title Module Overview -->
<!-- meta:description Overview of all available Falcon MCP modules with API scopes. -->
<!-- meta:section modules -->
<!-- meta:link-base / -->
<!-- frontmatter:sidebar order:0 -->

The Falcon MCP Server provides the following modules. Each module requires specific CrowdStrike API scopes.

| Module | API Scopes | Description |
|--------|-------------------|-------------|
| [Cloud Security](Cloud) | `Cloud Security API Assets:read`, `Falcon Container Image:read` | Find and analyze Kubernetes containers, container image vulnerabilities, and CSPM cloud asset inventory. |
| [Custom IOA](Custom-IOA) | `Custom IOA Rules:read`, `Custom IOA Rules:write` | Create and manage Custom IOA behavioral detection rules and rule groups. |
| [Detections](Detections) | `Alerts:read` | Find and analyze detections to understand malicious activity in your environment. |
| [Discover](Discover) | `Assets:read` | Search and analyze application inventory and unmanaged assets across your environment. |
| [Firewall Management](Firewall) | `Firewall Management:read`, `Firewall Management:write` | Search and manage Falcon firewall rules and rule groups. |
| [Hosts](Hosts) | `Hosts:read` | Manage and query host/device information across your CrowdStrike environment. |
| [Identity Protection](Identity-Protection) | `Identity Protection Assessment:read`, `Identity Protection Detections:read`, `Identity Protection Entities:read`, `Identity Protection Timeline:read`, `Identity Protection GraphQL:write` | Comprehensive entity investigation and identity protection analysis. |
| [Incidents](Incidents) | `Incidents:read` | Analyze security incidents, behaviors, and coordinated activities. |
| [Intel](Intel) | `Actors (Falcon Intelligence):read`, `Indicators (Falcon Intelligence):read`, `Reports (Falcon Intelligence):read` | Research threat actors, IOCs, and intelligence reports. |
| [IOC](IOC) | `IOC Management:read`, `IOC Management:write` | Search, create, and remove custom indicators of compromise. |
| [NGSIEM](NGSIEM) | `NGSIEM:read`, `NGSIEM:write` | Execute CQL queries against CrowdStrike Next-Gen SIEM. |
| [Scheduled Reports](Scheduled-Reports) | `Scheduled Reports:read` | Manage scheduled reports and searches, run on demand, and download results. |
| [Sensor Usage](Sensor-Usage) | `Sensor Usage:read` | Access and analyze sensor usage data. |
| [Serverless](Serverless) | `Falcon Container Image:read` | Search for vulnerabilities in serverless functions across cloud providers. |
| [Spotlight](Spotlight) | `Vulnerabilities:read` | Manage and analyze vulnerability data and security assessments. |
