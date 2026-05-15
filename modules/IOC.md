<!-- meta:title IOC -->
<!-- meta:description Search, create, and remove custom indicators of compromise. -->
<!-- meta:section modules -->
<!-- frontmatter:sidebar order:10 -->

Search, create, and remove custom indicators of compromise.

## API Scopes

- `IOC Management: READ`
- `IOC Management: WRITE`

## Tools

### `falcon_add_ioc`

> [!NOTE]
> This tool modifies data.

**Required scopes:** `IOC Management: WRITE`

Create one or more custom IOCs.

**Example prompts:**

- "Block the domain evil.example.com"
- "Add a SHA256 hash IOC with prevent action"

### `falcon_remove_iocs`

> [!CAUTION]
> This tool performs destructive operations.

**Required scopes:** `IOC Management: WRITE`

Remove custom IOCs by IDs or FQL filter.

**Example prompts:**

- "Delete IOC with ID abc123"
- "Remove all expired IOCs"

### `falcon_search_iocs`

**Required scopes:** `IOC Management: READ`

Search custom IOCs and return full IOC details.

**Example prompts:**

- "Find all active domain IOCs"
- "Show me SHA256 hash IOCs with prevent action"

## Resources

- **`falcon://ioc/search/fql-guide`**: Contains the guide for the `filter` param of the `falcon_search_iocs` tool.
