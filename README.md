# Ognat Employee Management Orchestrator Agent

An employee-management solution built with **Microsoft Copilot Studio**, **Microsoft Dataverse**, **Power Automate**, and an **Azure Function API**.

## Project Overview

The Employee Management Agent provides a conversational interface for employee operations. It acts as a central orchestrator, interpreting user requests and routing them to the appropriate configured tool or workflow.

> **Terminology:** In Copilot Studio, *generative orchestration* is the capability that selects tools, topics, and connected agents based on user intent. This project uses the main employee agent as an orchestrator; it does not imply that separate child agents have been configured for every employee operation.

## Key Capabilities

| Capability | Implementation | Project status |
| --- | --- | --- |
| Employee registration | Copilot Studio agent and Power Automate workflow with Dataverse | Built |
| Employee search | Agent-driven employee lookup against Dataverse | Working |
| Employee update | Generic workflow designed to accept employee ID, field name, and new value | In progress |
| Employee information API | Azure Function exposed as an HTTP endpoint and connected as an agent tool | Deployed and connected; end-to-end data path should be verified |

## Solution Architecture

```text
Employee / User
      |
      v
Copilot Studio: Employee Management Orchestrator
      |
      +--> Employee Registration Workflow --> Dataverse
      |
      +--> Employee Search Workflow -------> Dataverse
      |
      +--> Generic Employee Update Workflow -> Dataverse (in progress)
      |
      +--> Get Employee Information Tool --> Azure Function HTTP API
```

## Technology Stack

- **Microsoft Copilot Studio:** Conversational agent, intent interpretation, and tool orchestration.
- **Microsoft Dataverse:** Structured employee data storage (project table: `Ognat Employee`).
- **Power Automate:** Employee operation workflows.
- **Azure Functions:** HTTP API integration for employee information.
- **OpenAPI:** API description used to configure the agent tool.

## How It Works

1. A user asks the orchestrator to register, find, update, or retrieve employee information.
2. Copilot Studio interprets the request and selects an available tool or workflow.
3. The selected workflow or API handles the operation, subject to its configured permissions.
4. The agent presents the result to the user.

### Example User Requests

- "Register a new employee."
- "Find an employee by employee ID."
- "Update the specified field for this employee." *(Update workflow under development.)*
- "Get employee information." *(Uses the configured API tool when selected.)*

## Employee Update Design

The intended **single generic update workflow** takes:

- `employeeId`: Identifier of the employee record.
- `fieldName`: Dataverse column to update.
- `newValue`: Replacement value.

Before production use, the workflow should validate the employee identifier, allowlist editable columns, check data types, and enforce Dataverse access permissions. The generic update workflow is **not documented as complete**.

## Azure Function Integration

The project includes an Azure Functions Python project (`OgnatEmployeeAPI`) with a `get_employee_info` HTTP GET endpoint. The function was deployed and an existing API tool was connected in Copilot Studio using an OpenAPI definition. Confirm the endpoint's current authentication configuration and actual Dataverse retrieval behavior before describing it as a production data source.

## Setup Outline

1. Create or select a Power Platform environment with Dataverse.
2. Create or verify the `Ognat Employee` table and required employee columns.
3. Configure Power Automate flows for registration and search.
4. Create the main employee agent in Copilot Studio and add the workflows as tools.
5. Enable and configure generative orchestration as appropriate for the agent.
6. Add the Azure Function API tool using its OpenAPI definition and configured authentication.
7. Set agent instructions describing when each tool should be invoked.
8. Validate permissions, input handling, and outputs before publishing.

> This is a project-level outline, not an exportable deployment recipe. Environment-specific table schema, flow IDs, API hostnames, connection references, and authentication settings are intentionally omitted.

## Security and Operational Considerations

- Apply least-privilege Dataverse security roles.
- Avoid exposing employee personal information in prompts, logs, or API responses unnecessarily.
- Validate employee IDs and field names before write operations.
- Store API credentials in supported secure configuration, not in source control.
- Test with non-sensitive sample records and review flow run history for failures.

## Current Development Status

**Implemented:** employee registration, employee search, Azure Function deployment, and API tool connection.

**In progress / to verify:** generic employee updates and confirmation of the Azure Function's live employee-data retrieval path.

## Portfolio Summary

Developed an employee-management orchestrator in Microsoft Copilot Studio integrating Power Automate workflows, Microsoft Dataverse, and an Azure Function API. The solution provides conversational employee registration and search, with a generic employee-update workflow under development. It demonstrates intent-based tool routing, business process automation, and API integration.

## Author / Project

**Ognat Software Solutions** | Employee Management Orchestrator Agent
