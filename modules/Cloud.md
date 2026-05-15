<!-- meta:title Cloud Security -->
<!-- meta:description Find and analyze Kubernetes containers, container image vulnerabilities, and CSPM cloud asset inventory. -->
<!-- meta:section modules -->
<!-- frontmatter:sidebar order:10 -->

Find and analyze Kubernetes containers, container image vulnerabilities, and CSPM cloud asset inventory.

## API Scopes

- `Cloud Security API Assets: READ`
- `Falcon Container Image: READ`

## Tools

### `falcon_count_kubernetes_containers`

**Required scopes:** `Falcon Container Image: READ`

Count kubernetes containers in your CrowdStrike Kubernetes & Containers Inventory

**Example prompts:**

- "How many containers are running in Azure?"

### `falcon_search_cspm_assets`

**Required scopes:** `Cloud Security API Assets: READ`

Search for cloud assets in your CrowdStrike CSPM Asset Inventory.

This tool queries cloud resources (EC2 instances, VPCs, subnets, load balancers, etc.)
managed by CrowdStrike CSPM. Supports comprehensive FQL filtering including:

- Cloud provider and resource type filtering
- Tag-based filtering (AWS/Azure/GCP tags)
- Security posture (publicly exposed, severity, IOM/IOA counts)
- Compliance status and benchmarks
- Temporal filtering (creation time, last updated)

**Example prompts:**

- "Find all AWS EC2 instances in my cloud inventory"

### `falcon_search_images_vulnerabilities`

**Required scopes:** `Falcon Container Image: READ`

Search for images vulnerabilities in your CrowdStrike Image Assessments

**Example prompts:**

- "Find image vulnerabilities with CVSS score above 7"

### `falcon_search_kubernetes_containers`

**Required scopes:** `Falcon Container Image: READ`

Search for kubernetes containers in your CrowdStrike Kubernetes & Containers Inventory

**Example prompts:**

- "Find all containers running in AWS clusters"
- "Show me containers in the prod cluster"

## Resources

- **`falcon://cloud/kubernetes-containers/fql-guide`**: Contains the guide for the `filter` param of the `falcon_search_kubernetes_containers` and `falcon_count_kubernetes_containers` tools.
- **`falcon://cloud/images-vulnerabilities/fql-guide`**: Contains the guide for the `filter` param of the `falcon_search_images_vulnerabilities` tool.
- **`falcon://cloud/cspm-assets/fql-guide`**: Contains the guide for the `filter` param of the `falcon_search_cspm_assets` tool.
