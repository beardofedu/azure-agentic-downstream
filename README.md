# Azure Agentic Downstream

An agentic workflow that analyzes work items closed or cancelled in Azure Boards and identifies all downstream work items that depend on them. When impacted items are found, the workflow marks them as blocked and provides actionable recommendations.

## Features

- **Dependency Graph Analysis**: Builds a reverse dependency graph to find all transitively impacted work items
- **Impact Classification**: Marks items as directly blocked or transitively blocked
- **Idempotent Actions**: Posts comments only once per source work item to avoid duplicate notifications
- **Actionable Recommendations**: Provides suggestions for remediation based on the impact scenario
- **Azure Boards Native**: Works directly with Azure DevOps work item links and state transitions

## Prerequisites

- GitHub repository with access to this workflow
- Azure DevOps organization and project
- Azure DevOps Personal Access Token (PAT) with appropriate permissions

## Setup Instructions

### 1. Create an Azure DevOps Personal Access Token (PAT)

1. Go to your Azure DevOps organization: `https://dev.azure.com/{organization}`
2. Click your **user profile icon** (top-right corner)
3. Select **Personal access tokens**
4. Click **+ New Token**
5. Fill in the token details:
   - **Name**: `GitHub Azure Boards Agentic Workflow` (or similar)
   - **Organization**: Select your organization
   - **Expiration**: Set an appropriate expiration (e.g., 1 year)
   - **Scopes**: Select the following minimum scopes:
     - ✅ **Work Items** - Read & Write (to read work items, links, and post comments)
     - ✅ **Read** (under Work Items > Modify) for reading state and fields
     - ✅ **Code** - Read (optional, if querying related code information)
6. Click **Create**
7. **Copy the token immediately** — you won't be able to see it again!

### 2. Add the PAT to GitHub Secrets

1. Go to your GitHub repository: `https://github.com/beardofedu/azure-agentic-downstream`
2. Click **Settings** → **Secrets and variables** → **Actions**
3. Click **New repository secret**
4. Create a new secret:
   - **Name**: `AZURE_BOARDS_PAT`
   - **Secret**: Paste the PAT you created in step 1
5. Click **Add secret**

### 3. Verify Setup

To verify your setup is correct:

1. Go to the **Actions** tab in your repository
2. Click **Azure Boards Impact Analysis** workflow
3. Click **Run workflow**
4. Fill in the inputs:
   - **Organization**: Your Azure DevOps organization name
   - **Project**: Your Azure DevOps project name
   - **Work Item ID**: A test work item ID
   - **Scenario**: Select `closed` or `cancelled`
5. Click **Run workflow**

If the workflow runs successfully without authentication errors, your PAT is configured correctly.

## Usage

### Trigger the Workflow

1. Navigate to **Actions** tab in the repository
2. Select **Azure Boards Impact Analysis** workflow
3. Click **Run workflow**
4. Provide the following inputs:
   - **organization** (required): Your Azure DevOps organization name (e.g., `contoso`)
   - **project** (required): Your Azure DevOps project name (e.g., `MyProduct`)
   - **work_item_id** (required): The work item ID to analyze (e.g., `12345`)
   - **scenario** (required): The type of impact:
     - `closed`: Work item was closed (permanently finished)
     - `cancelled`: Work item was cancelled (not proceeding)
     - `delayed`: Work item was moved to a later iteration

### What the Workflow Does

For the source work item and all impacted downstream work items:

1. **Identifies Dependencies**: Queries all work items that depend (directly or indirectly) on the source work item
2. **Adds Links**: Creates "Blocked By" links from impacted items back to the source
3. **Adds Tags**: Tags impacted work items with `blocked-by-impact-analysis`
4. **Posts Comments**: Adds professional comments explaining the impact and providing recommendations
5. **Closes Items (optional)**: For `closed` scenarios with directly blocked items, optionally transitions them to closed state

### Example Workflow Run

**Scenario**: You close work item #5000 (a critical infrastructure task) as "not planned"

**Result**: The workflow identifies that work items #5001, #5002, and #5003 all depend on #5000:
- Direct dependencies: #5001, #5002 → marked as "directly blocked"
- Transitive dependency: #5003 (depends on #5001) → marked as "transitively blocked"

The workflow then:
- Adds comments to each explaining the impact chain
- Suggests actions: "Consider closing as blocked" or "Revisit scope and update dependencies"
- Tags them appropriately for triage

## Configuration

### Azure Boards Project Considerations

The workflow respects your Azure Boards configuration:

- **Work Item Types**: Analyzes any work item type with link relationships (Epic, Feature, User Story, Task, Bug, etc.)
- **Link Types**: Recognizes "Depends On" and "Blocked By" link relationships
- **States**: Transitions respect your project's state definitions
- **Permissions**: Only operates on work items the PAT has access to

### Customization

To customize the workflow behavior:

1. Edit `.github/workflows/azure-boards-impact-analysis.md`
2. Modify the analysis logic, comment formatting, or action conditions
3. Commit and push changes
4. Test with a `workflow_dispatch` trigger

## Security

- **PAT Storage**: The Azure Boards PAT is stored securely as a GitHub repository secret
- **Permissions**: The PAT should follow the principle of least privilege (only grant necessary scopes)
- **Token Rotation**: Rotate your PAT regularly (consider Azure DevOps token expiration policies)
- **Access Control**: Only repository maintainers can configure and view secrets

### Best Practices

- ✅ Use a dedicated PAT for this workflow (don't reuse your personal PAT)
- ✅ Set an expiration date on the PAT (e.g., 1 year)
- ✅ Regularly review and rotate your PAT
- ✅ Grant only the minimum required scopes
- ✅ Use organization-wide PATs only if necessary

## Troubleshooting

### Authentication Error
If you see `401 Unauthorized` or authentication failures:
1. Verify the PAT secret exists in Settings → Secrets
2. Check the PAT hasn't expired (regenerate if needed)
3. Confirm the PAT has "Work Items" scopes enabled
4. Verify the organization name is correct

### Work Items Not Found
If the workflow doesn't find impacted items:
1. Verify the work item ID is correct
2. Check that the work item exists in the specified project
3. Confirm impacted items exist and are in open/active state
4. Verify link relationships are set correctly in Azure Boards

### No Comments Posted
If comments aren't being posted:
1. Verify the PAT has "Write" permissions for Work Items
2. Check that work items are accessible to the PAT
3. Review the workflow run logs for errors
4. Ensure the source work item matches the scenario type

## Related Documentation

- [Azure DevOps Personal Access Tokens](https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate)
- [GitHub Agentic Workflows](https://github.github.com/gh-aw/setup/creating-workflows/)
- [Azure Boards Work Item Linking](https://learn.microsoft.com/en-us/azure/devops/boards/queries/link-type-reference)

## License

This workflow is provided as-is for use with GitHub Actions and Azure DevOps.

