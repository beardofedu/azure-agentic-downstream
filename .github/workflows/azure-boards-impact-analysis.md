---
name: Azure Boards Impact Analysis
description: Identify work items that are impacted by or impact closed Azure Boards work items, then take remedial action on blocked items.
on:
  workflow_dispatch:
    inputs:
      organization:
        description: Azure DevOps organization name
        required: true
        type: string
      project:
        description: Azure DevOps project name
        required: true
        type: string
      work_item_id:
        description: Work item ID to analyze (e.g., 12345)
        required: true
        type: number
      scenario:
        description: Scenario type
        required: true
        default: closed
        type: choice
        options:
          - closed
          - cancelled
          - delayed

permissions:
  contents: read

env:
  AZURE_BOARDS_PAT: ${{ secrets.AZURE_BOARDS_PAT }}
  AZURE_BOARDS_ORG: ${{ inputs.organization }}
  AZURE_BOARDS_PROJECT: ${{ inputs.project }}

tools:
  azure-boards:
    toolsets: [default]
    auth:
      pat: ${{ secrets.AZURE_BOARDS_PAT }}

network: defaults

safe-outputs:
  comment:
    max: 100
  update-fields:
    max: 100

---

# Azure Boards Impact Analysis

When a work item is closed or moved out of an active iteration, identify all downstream work items that depend on it and take action on work items that are now stuck.

## Inputs and trigger handling

1. Get inputs from `workflow_dispatch`:
   - `organization`: Azure DevOps organization
   - `project`: Azure DevOps project
   - `work_item_id`: The source work item to analyze
   - `scenario`: Type of impact (closed, cancelled, delayed)

2. Fetch the source work item and validate it exists and matches the scenario.
3. Use the `AZURE_BOARDS_PAT` secret for authentication with Azure Boards API.

## Dependency analysis

1. Query all **active/open work items** in the Azure Boards project (only include work item types that can have dependencies, e.g., Epic, Feature, User Story, Task, Bug).
2. Parse each work item's **Links** to identify dependency relationships:
   - Look for links with relationship type "Depends On" or "Blocked By" (reverse direction)
   - Extract the linked work item ID from each relationship
3. Build a reverse dependency graph to find all transitively impacted work items downstream from the source work item.
4. Classify each impacted work item as:
   - **Directly blocked** (depends directly on the source work item), or
   - **Transitively blocked** (depends indirectly through a chain of dependencies).

## Required actions for impacted work items

For every impacted work item:

1. Add a **Blocked By** link back to the source work item (if not already present).
2. Add a **tag** "blocked-by-impact-analysis" to categorize the impact.
3. Add a comment with a marker `<!-- azure-impact-bot:source-<source_work_item_id> -->` for idempotence.
4. In the comment, include:
   - Whether the source work item was closed, cancelled, or delayed
   - Whether the impacted work item is directly or transitively blocked
   - The dependency chain that caused the impact
   - A short actionable recommendation (e.g., "Consider removing the dependency if no longer needed" or "Consider revisiting scope")
5. If the scenario is **closed** (not_planned) and the work item is **directly blocked**, optionally transition the work item to "Closed" state with a note.
6. Do not duplicate comments if the marker for the same source work item already exists.

## Comment tone and format

- Keep comments concise, actionable, and professional.
- Use markdown formatting.
- Include a link back to the workflow run if available: `${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}`.
- Include direct links to the work items in Azure Boards for easy navigation.

## No-op behavior

- If no impacted work items are found, perform no write actions.
- If the source work item does not exist or doesn't match the scenario, exit gracefully.

## Required secrets

- `AZURE_BOARDS_PAT`: Personal Access Token for Azure DevOps (see README for setup instructions)

## Additional notes

- Respect Azure Boards project permissions; only operate on accessible work items.
- Consider performance: if querying large projects, batch the work item queries appropriately.
- Handle rate limiting gracefully from the Azure Boards API.

