<!-- meta:title API Credentials -->
<!-- meta:description Create and configure CrowdStrike API credentials for the Falcon MCP Server. -->
<!-- meta:section getting-started -->

Before using the Falcon MCP Server, you need to create API credentials in your CrowdStrike console.

## Creating API Credentials

1. **Log into your CrowdStrike console**
2. **Navigate to Support > API Clients and Keys**
3. **Click "Add new API client"**
4. **Configure your API client**:
   - **Client Name**: Choose a descriptive name (e.g., "Falcon MCP Server")
   - **Description**: Optional description for your records
   - **API Scopes**: Select the scopes based on which modules you plan to use

> [!CAUTION]
> Ensure your API client has the necessary scopes for the modules you plan to use. You can always update scopes later in the CrowdStrike console.

## Required API Scopes by Module

| Module | Required API Scopes | Purpose |
|--------|-------------------|---------|
| **Cloud Security** | `Falcon Container Image: READ`, `Cloud Security API Assets: READ` | Kubernetes containers, image vulnerabilities, and CSPM asset inventory |
| **Core** | _No additional scopes_ | Basic connectivity and system information |
| **Custom IOA** | `Custom IOA Rules: READ`, `Custom IOA Rules: WRITE` | Create and manage Custom IOA behavioral detection rules |
| **Detections** | `Alerts: READ` | Find and analyze detections |
| **Discover** | `Assets: READ` | Search application inventory |
| **Hosts** | `Hosts: READ` | Manage and query host/device information |
| **Identity Protection** | `Identity Protection Entities: READ`, `Identity Protection Timeline: READ`, `Identity Protection Detections: READ`, `Identity Protection Assessment: READ`, `Identity Protection GraphQL: WRITE` | Entity investigation and identity protection |
| **Incidents** | `Incidents: READ` | Analyze security incidents |
| **NGSIEM** | `NGSIEM: READ`, `NGSIEM: WRITE` | Execute CQL queries against Next-Gen SIEM |
| **Intel** | `Actors (Falcon Intelligence): READ`, `Indicators (Falcon Intelligence): READ`, `Reports (Falcon Intelligence): READ` | Threat actors, IOCs, and intelligence reports |
| **IOC** | `IOC Management: READ`, `IOC Management: WRITE` | Search, create, and remove custom IOCs |
| **Firewall Management** | `Firewall Management: READ`, `Firewall Management: WRITE` | Search and manage firewall rules |
| **Scheduled Reports** | `Scheduled Reports: READ` | Manage and download scheduled reports |
| **Sensor Usage** | `Sensor Usage: READ` | Sensor usage data |
| **Serverless** | `Falcon Container Image: READ` | Serverless function vulnerabilities |
| **Spotlight** | `Vulnerabilities: READ` | Vulnerability data and assessments |

## API Region URLs

Select the correct base URL for your CrowdStrike region:

| Region | URL |
|--------|-----|
| US-1 (Default) | `https://api.crowdstrike.com` |
| US-2 | `https://api.us-2.crowdstrike.com` |
| EU-1 | `https://api.eu-1.crowdstrike.com` |
| US-GOV | `https://api.laggar.gcw.crowdstrike.com` |
