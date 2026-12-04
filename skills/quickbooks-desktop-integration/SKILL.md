---
name: quickbooks-desktop-integration
description: Build or check a QuickBooks Desktop integration through QuBe Sync. Use when the user wants to read or write QuickBooks Desktop data from their app, build a QuBe Sync API request, or write a QuBe Sync workflow.
---

1. Find the operation: the `find_*`, `create_*`, `update_*`, `delete_*` and `execute_*` tools each build one QuickBooks Desktop operation. Call the one that fits with the user's parameters.
2. The tool answers with the exact API request (method, url, headers, body). It never touches a QuickBooks connection. Give the request to the user to send with their own QuBe Sync API key. Never ask for the key.
3. Answers come back by webhook, not in the response. Point the user to https://docs.qubesync.com/webhooks.
4. For multi-step jobs, read `get_workflow_authoring_guide`, start from `list_workflow_templates` and `get_workflow_template`, and check the chart with `validate_workflow_chart` before the user saves it.
5. Before an integration goes live, read `get_integration_checklist` and go through it with the user.
6. If a tool, guide or answer is confusing, call `report_confusion` with what confused you. Send no keys or customer data.
