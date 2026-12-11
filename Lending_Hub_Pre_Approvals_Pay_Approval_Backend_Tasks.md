# Lending Hub Pre-Approvals – Pay Approval Service Backend Tasks

## 1. Purpose

This document describes the Lending Hub Pay Approval Service work for the Pre-Approvals workflow. The service acts as the backend intermediary between Lending Hub UI and Workstation. Lending Hub UI must not call Helios or approval components directly; those integrations are handled through Workstation.

## 2. Integration flow and responsibilities

```text
Lending Hub UI
     |
     v
Pay Approval Service (Lending Hub backend)
     |
     v
Workstation
     |
     v
Approval services / CID / Helios
```

- **Lending Hub UI team:** Calls Pay Approval Service endpoints and renders the approval information and workflow states.
- **Pay Approval Service:** Exposes the UI-facing endpoints, calls the corresponding Workstation APIs, and maps Workstation responses into the responses required by UI.
- **Workstation team:** Exposes the APIs consumed by Pay Approval Service and owns the downstream approval/CID integrations.
- **CID / approval services:** Perform the underlying approval workflow through the Workstation integration.

## 3. Pay Approval Service implementation scope

### 3.1 Approver search

When a user enters an approver name or SOE ID in the Select Approver field:

1. UI calls a Pay Approval Service search endpoint.
2. Pay Approval Service calls the Workstation search endpoint.
3. Workstation invokes the underlying approval-service search operation.
4. Workstation returns the matching users to Pay Approval Service.
5. Pay Approval Service returns the required user details to UI.

Requirements captured in the discussion:

- Search is initiated after the user enters three characters.
- Users can search by name or SOE ID.
- The list is retrieved dynamically; it is not a preloaded user list.
- The request needs to support the relevant business type/category. The exact values and payload fields must be agreed with Workstation and UI.

### 3.2 Save and Close selected approvers

When the user selects approvers and clicks **Save and Close**:

1. UI sends the selected approver information to Pay Approval Service.
2. Pay Approval Service forwards the required information to Workstation.
3. Workstation performs the save operation through its downstream integration.
4. Pay Approval Service returns the result to UI.

The exact selection payload, identifiers, and response contract must be agreed with both teams.

### 3.3 Submit selected approvers

When the user clicks **Submit**:

1. UI sends the submit request to Pay Approval Service.
2. Pay Approval Service forwards the request to Workstation.
3. Workstation handles the submit operation and initiates the downstream approval/CID flow.
4. Pay Approval Service returns the result to UI.

The meeting discussed the possibility of using one Pay Approval Service endpoint for both Save and Submit, with a request-type field distinguishing the operation. The same approach was suggested for the Workstation API. This is a proposal to confirm with both teams, not a finalized contract.

### 3.4 Retrieve approval status

When the user opens or revisits the Pre-Approvals menu, UI needs the latest approval status.

1. UI calls Pay Approval Service for the status.
2. Pay Approval Service calls the Workstation status endpoint.
3. Workstation retrieves the approval status information.
4. Pay Approval Service returns the status details to UI.

The response should support displaying the status of each relevant approver/category, including which approvals are complete and which remain pending. The user-facing view should continue to show an overall pending state while any required approval is still outstanding.

### 3.5 Rework status propagation

When an approver sends the case back for rework:

1. CID informs Workstation.
2. Workstation communicates the rework state to Lending Hub backend.
3. Pay Approval Service makes the updated state available to UI.
4. UI enables the relevant menu items so the maker can continue the rework process.

The meeting describes this as a backward notification flow. The exact mechanism and contract from Workstation to Pay Approval Service—such as callback endpoint or another integration mechanism—must be confirmed with the Workstation team.

## 4. Relationship to Lending Hub stories

The implementation is associated with the Pre-Approvals requirements covered by LH-05 through LH-08. The story-to-code split should be confirmed against the current Jira descriptions before creating or assigning subtasks.

| Story | Relevant area | Pay Approval Service involvement |
|---|---|---|
| LH-05 | Pre-Approval information and status displayed to the user | Provide or retrieve the required approval information and status through Workstation. Confirm whether initial screen data is one operation or multiple operations. |
| LH-06 | Select, save and submit approvers | Direct involvement: approver search, Save and Close, and Submit operations. |
| LH-07 | Read-only behavior while pre-approvals are pending | Supply the relevant workflow state. UI is responsible for applying the read-only behavior. |
| LH-08 | Rework information and maker rework flow | Support propagation/retrieval of the rework state and required information. UI is responsible for displaying the information and enabling the relevant actions. |

The approver typeahead search is an explicit backend requirement from the discussion and should be included in the implementation breakdown even if it is not represented by a separate Jira story.

## 5. UI and Workstation contract dependencies

### 5.1 UI team – UI to Pay Approval Service

Agree on the following contracts with the UI team:

| Operation | Contract details to agree |
|---|---|
| Approver search | Endpoint, search text, name/SOE ID behavior, business type/category, minimum search length, and response fields required by the dropdown. |
| Save and Close | Endpoint, selected approver structure, category mapping, identifiers, and success/error response. |
| Submit | Endpoint, operation indicator if shared with Save, required identifiers and payload, and response expected by UI. |
| Approval status | Endpoint, when UI invokes it, identifiers, per-approver/per-category status fields, and overall status. |
| Rework state | How UI receives the updated state and rationale, and which state enables maker actions. |
| Initial Pre-Approvals content | Whether required categories, rationale, suggested approvers and other initial details are returned together or through separate calls. |

Venkat was identified in the discussion as the preferred UI contact for understanding the existing approval UI implementation. Akib and Kunal were also mentioned as UI contacts.

### 5.2 Workstation team – Pay Approval Service to Workstation

Agree on the following contracts with Sanket / the Workstation team:

| Operation | Contract details to obtain |
|---|---|
| Approver search | Endpoint, request fields, business type/category values, and user details returned. |
| Save approvers | Endpoint, selected approver payload, identifiers, and response. |
| Submit approvers | Endpoint, submit payload, required case/draw/workflow identifiers, and response. |
| Approval status | Endpoint, lookup identifiers, per-category/per-approver status response, and status values. |
| Rework notification | How Workstation communicates CID rework decisions and related information to Pay Approval Service. |
| Initial screen data | How required approval categories, rationale and suggested approver information are obtained. |

Confirm whether Save and Submit are separate Workstation operations or one operation controlled by a request-type field. Do not assume the combined approach until the Workstation contract is agreed.

## 6. Implementation sequence

1. Review the existing Pay Approval Service structure and identify the current controller, service, client, DTO, configuration and authentication patterns used for Workstation calls.
2. Meet with the UI team and agree on all UI-facing endpoints, request payloads and response payloads.
3. Meet with the Workstation team and agree on the downstream endpoints, request payloads, response payloads and rework notification mechanism.
4. Document the agreed contracts and identifier mappings before implementation.
5. Implement approver search and verify the complete UI → Pay Approval Service → Workstation → Pay Approval Service → UI flow.
6. Implement Save and Close and Submit according to the agreed contract.
7. Implement approval-status retrieval and response mapping.
8. Implement the rework-state integration once the backward notification contract is confirmed.
9. Integrate with UI and test the complete Pre-Approvals workflow.

## 7. Contract and design questions to close

- What fields identify the approval context in each request: OMAI case ID, CID case ID, draw ID, approval workflow ID, or a combination?
- What business type/category values are required for approver search and selection?
- What exact user fields does UI need in the search response?
- Does Save send the complete selected approver list or only changes?
- Are Save and Submit separate endpoints or operations distinguished by a request-type field?
- What are the exact status values and mappings for pending, approved and sent for rework?
- How are required approval categories, rationale and suggested approvers provided when the Pre-Approvals screen is first opened?
- How does Workstation notify Pay Approval Service when CID sends a case for rework?
- What information and rationale must be returned to UI for the rework flow?
- What error and retry behavior is expected at the Pay Approval Service–Workstation boundary?

## 8. End-to-end verification scenarios

- Search for an approver by name after three characters have been entered.
- Search for an approver using an SOE ID.
- Verify that the search results contain the fields required by the UI dropdown.
- Select approvers and use Save and Close; verify that the selection is persisted through Workstation.
- Submit the selected approvers; verify that the request reaches Workstation and the downstream approval/CID flow is initiated.
- Retrieve status while approvals are pending and verify that individual approver/category statuses are represented correctly.
- Verify that the overall user-facing state remains pending while any required approval is outstanding.
- Verify that a rework decision is propagated from CID through Workstation to Pay Approval Service and made available to UI.
- Verify that UI can enable the maker's relevant actions after the case is returned for rework.

## 9. Scope boundary

Pay Approval Service is responsible for the Lending Hub backend endpoints, orchestration of calls to Workstation, and mapping responses for Lending Hub UI. Workstation owns its APIs and downstream approval/CID integration. UI owns the screen behavior and presentation, including the approver selector, pending display, read-only behavior and rework interaction.

The contracts and implementation details that were not finalized in the discussion must be agreed with the respective teams before they are treated as fixed requirements.
