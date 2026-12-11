# OMAI Borrow or Draw — Phase 2 Project Analysis
## Functional overview, API responsibilities, lifecycle rules, and implementation requirements

This document describes the OMAI Borrow or Draw pre-approval process end to end. It covers the business workflow, responsibilities of Lending Hub, Workstation, CID, Helios Approvals, pre-approvers, LoanIQ and the existing OMAI Checker, together with the story breakdown, integration behavior, lifecycle rules, existing capabilities and items that need agreement before implementation.

The document separates confirmed workflow behavior from technical details that still need agreement. API paths, HTTP methods, payload property names and implementation mechanisms are not specified unless they are explicitly defined in the project requirements.

---

# 1. Executive understanding

The requirement introduces a new OMAI case category, **Borrow or Draw**, for draw activities that need pre-approval through **Can I Draw (CID)**.

The project overview says that the category sends **Initial Drawdown** and **Principal Increase** draws to CID for pre-approval. The maker selects pre-approvers. The OMAI case remains locked while it is waiting for those pre-approvers. Once every required pre-approval decision is received, Workstation can continue the process and Lending Hub creates the LoanIQ transaction after all approvals are approved.

The integration has three principal application responsibilities:

1. **Lending Hub / OMAI screens**
   - The maker creates the Borrow or Draw case, enters a draw transaction, reviews required approvals, selects pre-approvers, and submits them.
   - Lending Hub controls the case's read-only state, cancellation, LoanIQ transaction creation, and the Submit to Checker restriction.

2. **Workstation**
   - Receives the draw from Lending Hub on every relevant **Next** action.
   - Compares CID-related fields with the last values sent to CID and chooses whether to create a CID case, update the existing CID case, or make no CID call.
   - Exposes the APIs used by Lending Hub, including WS-11 for all existing Approvals API interactions, and the callback API called by CID.

3. **CID**
   - Owns the CID APIs, including APIs that Workstation calls.
   - Creates and updates the CID case and draw, runs pre-approval calculations, uses the existing Helios approval capability, records pre-approver decisions, sends the completed decision set back to Workstation, cancels CID work when required, and records the completed OMAI/LoanIQ details.

**Most important CID distinction:**
- **Before pre-approvers are submitted, and after pre-approver rework:** update the **same CID case** using **CID-07 Update Draw**.
- **After all pre-approvals have been received, if CID-related draw fields change (including the checker-rework/edit path):** cancel the old CID case and create a **new CID case** using **CID-05 followed by CID-01**.
- **When the OMAI case is cancelled:** call **CID-05 Cancel Case**.
- **When the OMAI case reaches Completed:** call **CID-06 Update Case Status**.

These paths must not be mixed up. Pre-approver rework is not the same as checker rework.

---

# 2. Scope and story inventory

The Borrow or Draw initiative is titled **“OMAI Borrow or Draw – Pre-Approval via Can I Draw.”** The work breakdown contains:
- 12 Lending Hub stories
- 11 Workstation stories
- 7 CID stories
- 0 Approval API changes

The Jira stories shown in the page are:

## 2.1 Lending Hub / OMAI screens — 12 stories

| Story | Title shown |
|---|---|
| LH-01 | Show Initial Drawdown / Principal Increase activities for draw transactions |
| LH-02 | Call the CID service API on every “Next” from the Transaction Input screen |
| LH-03 | Show “Pre-approval in progress” state and result on Transaction Input screen |
| LH-04 | Add “Pre-Approvals” menu item to OMAI workflow |
| LH-05 | Pre-Approvals screen: show required approvals and rationale |
| LH-06 | Pre-Approvals screen: select pre-approvers and submit |
| LH-07 | Read-only case while “Pre-Approval Pending” (Lending Hub) |
| LH-08 | Show Pre-Approver rework and let the maker rework the case |
| LH-09 | Cancel an OMAI Borrow or Draw case at any time |
| LH-10 | Edit after all pre-approvals are received (including after LoanIQ creation and checker rework) |
| LH-11 | Create the transaction in LoanIQ after pre-approval (Lending Hub) |
| LH-12 | Block Submit to Checker until pre-approvals are complete (Lending Hub) |

## 2.2 Workstation — 11 stories

| Story | Title shown |
|---|---|
| WS-01 | Add “Borrow or Draw” case category on the Workstation landing page |
| WS-02 | New API: CID service API — submit draw for pre-approval (called by OMAI on every Next) |
| WS-03 | Return pre-approval details with the OMAI case |
| WS-04 | New API: Submit Selected Pre-Approvers (called by OMAI) |
| WS-05 | Support the “Pre-Approval Pending” status in the existing case update API |
| WS-06 | New API: pre-approval decisions (called by CID when all decisions are made) |
| WS-07 | Pre-approval decisions API — handle “sent for rework” |
| WS-08 | Cancel the CID case when the OMAI case is cancelled |
| WS-09 | Send LoanIQ transaction details and status to CID when the case is completed |
| WS-10 | Checker rework or edit after all pre-approvals: cancel the CID case and create a new one |
| WS-11 | Pre-Approvals screen APIs: Workstation calls the existing Approvals APIs |

## 2.3 CID — 7 stories

| Story | Title shown |
|---|---|
| CID-01 | New API: Create Case and Draw (called by Workstation) |
| CID-02 | New API: Submit Pre-Approvers and send approval emails (called by Workstation) |
| CID-03 | Call Workstation once all pre-approval decisions are made |
| CID-04 | Pre-Approver rework: capture rationale and continue on the same CID case |
| CID-05 | New API: Cancel Case (called by Workstation) |
| CID-06 | New API: Update Case Status (OMAI case completed) |
| CID-07 | New API: Update Draw (called by Workstation before Pre-Approvers are submitted or after Pre-Approver rework) |

## 2.4 QA — 1 story

| Story | Title shown |
|---|---|
| QA-01 | End-to-end testing of the Borrow or Draw pre-approval flow |

The workflow and development responsibilities of all participating systems are described below. The seven CID stories are also explained in detail because they define the new CID-facing integration operations.

---

# 3. Main workflow — all 34 steps

The workflow has six lanes: Maker / OMAI screens (Lending Hub), Workstation, CID, the existing Helios Approvals API, Pre-Approvers and the existing LoanIQ Gateway. Read the sequence from top to bottom. Each step identifies the system performing the action and the related story.

## 3.1 Create the case and calculate the required approvals

| Step | What happens | System / story reference |
|---|---|---|
| 1 | Create an OMAI case on the Workstation landing page and choose the **Borrow or Draw** category. | Workstation — WS-01 |
| 2 | In Lending Hub, select the draw activity: **Initial Drawdown** or **Principal Increase**. The design allows one draw activity per case. | Lending Hub — LH-01 |
| 3 | Click **Next**. When the case contains a draw activity, Lending Hub sends the draw to Workstation on every Next. A rotating indicator and “Pre-approval calculations are in progress” message are shown while the calculation is running. | Lending Hub — LH-02 / LH-03; Workstation — WS-02 |
| 4 | On the first Next, Workstation calls CID **Create Case and Draw**, sending the OMAI case ID and draw details. | Workstation — WS-02; CID — CID-01 |
| 5 | CID runs the pre-approval calculations and creates the approval workflow through the existing Helios Approvals capability. | CID — CID-01; Helios Approvals API — existing |
| 6 | CID returns the CID case ID, draw ID, approval workflow ID and **additional approvals required (Yes/No)** to Workstation. | CID — CID-01 |
| 7 | Workstation saves the returned details with the OMAI case and returns the result to Lending Hub. If approvals are required, Lending Hub shows the result and makes the **Pre-Approvals** menu available. If not, follow Alternate A. | Workstation — WS-03; Lending Hub — LH-03 / LH-04 |
| 8 | Before pre-approvers are submitted to CID, the maker may edit the Transaction Input and click Next again. Workstation compares the CID-related fields; see Alternate C. | Lending Hub — LH-02; Workstation — WS-02 |

## 3.2 Load approval information and select pre-approvers

| Step | What happens | System / story reference |
|---|---|---|
| 9 | When the maker opens the Pre-Approvals screen, Lending Hub requests the required approval categories and rationale through Workstation. | Lending Hub — LH-05; Workstation — WS-11 |
| 10 | Workstation calls the existing Helios Approvals API to retrieve the required approvals and rationale for the approval workflow ID. | Workstation — WS-11; Helios Approvals API — existing |
| 11 | As the same screen loads, Lending Hub requests suggested pre-approvers for every approval category so the dropdowns can be pre-populated. | Lending Hub — LH-05; Workstation — WS-11 |
| 12 | Workstation calls the existing Approvals API to retrieve suggested pre-approvers for each category. | Workstation — WS-11; Approvals API — existing |
| 13 | The Pre-Approvals screen also requests the latest status of every approval. | Lending Hub — LH-05; Workstation — WS-11 |
| 14 | Workstation calls the existing Approvals API to retrieve the latest status of each approval. | Workstation — WS-11; Approvals API — existing |
| 15 | When the maker selects or changes a pre-approver for a category, Lending Hub calls the Workstation **Save Selected Pre-Approver** API for each change. | Lending Hub — LH-06; Workstation — WS-11 |
| 16 | Workstation saves the selected pre-approver through the existing Approvals API. | Workstation — WS-11; Approvals API — existing |

**Important routing rule:** Lending Hub does not call the existing Helios / Approvals APIs directly. Every call to those APIs goes through Workstation. WS-11 groups the Workstation work needed to retrieve required approvals, retrieve suggested approvers, save the selected approver and retrieve the latest approval status.

## 3.3 Submit the selected pre-approvers

| Step | What happens | System / story reference |
|---|---|---|
| 17 | The maker clicks **Submit**. Lending Hub calls Workstation **Submit Selected Pre-Approvers**. | Lending Hub — LH-06; Workstation — WS-04 |
| 18 | Workstation validates the selection and calls CID **Submit Pre-Approvers** with the CID case ID and selected pre-approver for each category. | Workstation — WS-04; CID — CID-02 |
| 19 | CID saves the selections and sends an approval-request email to every selected pre-approver. | CID — CID-02; Pre-Approvers receive the email |
| 20 | After successful submission, the existing Workstation case-update API is used to set the OMAI case status to **Pre-Approval Pending**. | Lending Hub — LH-06; Workstation — WS-05 |
| 21 | Lending Hub makes the case read-only while it is waiting for pre-approver decisions. Transaction Input, Document Upload and XMC are read-only, and the Edit toggle cannot be ON. Cancel remains available. | Lending Hub — LH-07 / LH-09 |

## 3.4 Track status and handle changes to selected pre-approvers

| Step | What happens | System / story reference |
|---|---|---|
| 22 | When the Pre-Approvals screen is loaded or refreshed, Lending Hub requests the latest status of every approval through Workstation. | Lending Hub — LH-05; Workstation — WS-11 |
| 23 | Workstation calls the existing Approvals API to retrieve the latest status of every approval. | Workstation — WS-11; Approvals API — existing |
| 24 | While waiting, the maker may change the selected pre-approvers and click **Submit** again. | Lending Hub — LH-06; Workstation — WS-04 |
| 25 | Workstation calls CID **Submit Pre-Approvers** to update the selected pre-approvers on the existing CID case. | Workstation — WS-04; CID — CID-02 |
| 26 | CID sends an approval-request email to each newly selected pre-approver. Removed pre-approvers do not receive a withdrawal email. | CID — CID-02; Pre-Approvers |

## 3.5 Collect decisions and continue the OMAI process

| Step | What happens | System / story reference |
|---|---|---|
| 27 | Each pre-approver either approves or sends the draw back for rework with a rationale. There is no reject outcome. | Pre-Approvers; existing Helios Approvals API |
| 28 | Once every required category has a decision, CID calls the new Workstation callback with all category decisions, whether approved or sent for rework. | CID — CID-03; Workstation — WS-06 |
| 29 | Workstation saves the decisions and changes the OMAI case status back to **Maker**. The case becomes editable. | Workstation — WS-06 / WS-07; Lending Hub — LH-07 / LH-08 |
| 30 | If all pre-approvals are approved, Lending Hub starts the existing LoanIQ transaction-creation flow. If any category was sent for rework, the maker follows Alternate B instead. | Lending Hub — LH-11; LoanIQ Gateway — existing |
| 31 | LoanIQ returns the transaction ID and loan alias to Lending Hub. The OMAI case does not receive a final pre-approval status; it remains **Maker** until it is submitted to the Checker. | LoanIQ Gateway — existing |
| 32 | The maker may edit after all pre-approvals are received, before or after LoanIQ transaction creation. **Submit to Checker** remains blocked until pre-approvals are complete. If CID-related fields change at this stage, follow Alternate D. | Lending Hub — LH-10 / LH-12; Workstation — WS-10 |
| 33 | The maker submits the whole OMAI case to the existing Checker. The Checker reviews the complete case, including draw and non-draw activities. If the Checker sends it back, follow Alternate D. | Existing OMAI Checker |
| 34 | Only when the OMAI case reaches **Completed**, Workstation calls CID **Update Case Status** with the OMAI status, LoanIQ transaction ID and loan alias. | Workstation — WS-09; CID — CID-06 |

### How to interpret the Next action

Every Next from Transaction Input for a case containing a draw activity goes to Workstation. Workstation compares the CID-related fields with the last values sent to CID and chooses one of three outcomes: create a CID case, update the existing CID case, or make no CID call. Therefore, every Next reaches Workstation, but CID is not necessarily called on every Next.

### How to interpret the Pre-Approvals screen

The screen is supported by Workstation WS-11, which acts as the gateway to the existing Helios / Approvals APIs. It loads required approval categories and rationale, preloads suggested approvers for all categories, saves the maker's selected approver whenever a selection changes, and retrieves the latest approval status. Submission of the selected list to CID is a separate operation handled by WS-04 and CID-02.

# 4. Case-status diagram

The status diagram shows the main path as:

1. **Maker (existing)**
   - Case with the maker after creation.
   - Also applies after the CID result when no pre-approvals are required.

2. **Pre-Approval Pending (new)**
   - Only while waiting for pre-approvers.
   - Set by Lending Hub through the existing case update API.
   - Case is read-only; Edit toggle cannot be ON.

3. **Maker (existing)**
   - All pre-approval decisions have been made (approved or sent for rework).
   - Lending Hub creates the LoanIQ transaction when approved.

4. **With Checker (existing)**
   - Submitted to checker once pre-approvals are complete.

5. **Completed (existing)**
   - The OMAI case has reached its completed state. Workstation then sends the completion details to CID through CID-06.

The diagram also shows two side statuses:

- **Checker Rework (existing):** Checker sends the whole OMAI case back. If CID-related fields changed, the CID case is cancelled, a new one is created, and pre-approvers are selected again.
- **Cancelled (existing):** Maker cancels at any stage; Workstation cancels the CID case.

**Status rule from the business decisions:** OMAI case status is **Pre-Approval Pending only while waiting for pre-approvers**. At every other point it is **Maker**, until the existing OMAI checker lifecycle advances it.

---

# 5. Alternate scenarios A–E

These alternate flows are essential to understanding when CID-01, CID-02, CID-05, CID-06, and CID-07 are called.

## Alternate A — No additional approvals required

**Condition:** CID returns `additional approvals required = No`.

Flow:
1. Workstation saves the result and returns **no pre-approvals required**. Status remains **Maker**.
2. Lending Hub shows **“No pre-approvals required”**.
3. The Pre-Approvals screen is not shown.
4. Lending Hub creates the LoanIQ transaction straight away using the existing flow.
5. LoanIQ returns the transaction ID and loan alias.
6. The flow continues from the main path after the no-approval branch.

**CID impact:** CID-01 still creates the CID case/draw and runs the calculation. The result is simply that no additional pre-approver selection/submission is needed. The OMAI case remains Maker.

## Alternate B — Pre-Approver sends back for rework (no reject); existing CID case is updated

**Condition:** One pre-approver sends the draw back for rework with a rationale. Other pre-approvers may approve or also send it back.

Flow:
1. A pre-approver sends the draw back for rework and supplies rationale. The diagram explicitly says there is **no reject**.
2. CID tracks the decisions. When all decisions are made, CID calls Workstation with every decision and rationale.
3. Workstation sets the status back to **Maker** and makes the case editable.
4. The rationale is shown on the Transaction Input and Pre-Approvals screens.
5. If the maker changes the Transaction Input draw fields and clicks Next, the Workstation comparison / Update Draw path in Alternate C applies.
6. If the maker only wants to change pre-approver selections, the maker changes the selection on the Pre-Approvals screen and clicks Submit; this follows the main pre-approver submission flow (main steps 11–14).

**CID impact:**
- CID-04 records the rework rationale, pre-approver, and time against the category.
- CID-03 sends the rework decision with all other category decisions in the one callback after every required category has decided.
- If the maker changes the draw after rework, CID-07 updates the existing CID case.
- If the maker re-submits pre-approvers, CID-02 continues on the same CID case.
- The CID case is not cancelled just because a pre-approver requested rework.

## Alternate C — Maker edits before selected pre-approvers are sent to CID

**Condition:** CID has returned the initial result, but the maker edits the Transaction Input before submitting the selected pre-approvers.

Flow:
1. Maker edits Transaction Input and clicks Next; the draw is sent to Workstation.
2. Workstation checks whether any CID-related field changed since the last call to CID.
3. **No change:** no CID call is made; current status is kept and the case continues.
4. **Changed:** Workstation calls CID **Update Draw** on the existing CID case.
5. CID re-runs pre-approval calculations and updates the Helios approval workflow.
6. CID returns the additional-approvals-required flag (Yes/No) and the identifiers shown in the CID-07 story.
7. Pre-approver selections are cleared. The flow continues from the approval-review point in the main path or follows Alternate A if no additional approvals are required.

**CID impact:** Use CID-07. Do not cancel and recreate the CID case in this scenario.

## Alternate D — Checker rework, or maker edits after all pre-approvals are received

The title says the CID case is cancelled and a new one created. The detailed flow adds an important condition: Workstation checks whether CID-related fields changed.

**Condition:** Maker edits after all pre-approvals are received (before or after LoanIQ creation), or Checker sends the whole OMAI case back.

Flow:
1. Maker edits Transaction Input and clicks Next; the draw is sent to Workstation.
2. Workstation checks whether any CID-related field changed since the last CID call.
3. **No change:** no CID call is made; the case continues (for example, it can be submitted to Checker).
4. **Changed:** Workstation calls CID **Cancel Case** for the existing CID case.
5. Workstation then calls CID **Create Case and Draw** to create a new CID case.
6. CID returns new CID case ID, draw ID, approval workflow ID, and additional-approvals-required flag.
7. The old pre-approver selections are cleared; new pre-approvers are selected again.
8. Submit to Checker remains blocked until the new pre-approvals are complete.

**CID impact:** When the CID-related draw fields changed in this after-approval / checker-rework path, the sequence is **CID-05 → CID-01**. This differs from pre-approver rework, which uses CID-07 on the same CID case.

**LoanIQ caution:** The LoanIQ update behavior when a changed draw is re-approved after transaction creation or checker rework remains an offline-coordination item. The update mechanics must be agreed before implementation.

## Alternate E — Maker cancels the OMAI case at any stage

**Condition:** Maker cancels the OMAI Borrow or Draw case, including while it is Pre-Approval Pending.

Flow:
1. Maker selects Cancel Case and confirms.
2. Workstation calls CID **Cancel Case** with the CID case ID.
3. CID stops the Helios approval workflow; no emails are sent to pre-approvers about the cancellation.
4. Workstation's WS-08 story says to retry the CID Cancel Case call on failure.

**CID impact:** CID-05 cancels the CID case, draw, and Helios approval workflow. Repeated cancellation calls must not error. Pre-approvers are not notified.

---

# 6. Team responsibilities and story-level implementation view

This section explains what each delivery team is responsible for. The story inventory gives the official story titles; the descriptions below summarize the workflow and development breakdown.

## 6.1 Lending Hub / OMAI screens — LH-01 to LH-12

| Story | Responsibility |
|---|---|
| LH-01 | Show **Initial Drawdown** and **Principal Increase** as the supported draw activities, and prevent a second draw transaction from being added to the same case. |
| LH-02 | Send the draw to Workstation whenever the maker clicks **Next** from Transaction Input for a case containing a draw activity. |
| LH-03 | Show the rotating progress indicator and “Pre-approval calculations are in progress” message, then display the result returned through Workstation. |
| LH-04 | Add the **Pre-Approvals** menu item when the result indicates that additional approvals are required. |
| LH-05 | Display required approval categories, rationale, suggested pre-approvers and the latest status for each approval. |
| LH-06 | Allow the maker to select pre-approvers and submit or re-submit the selections. |
| LH-07 | Make the case read-only while its status is **Pre-Approval Pending**; make it editable again when Workstation returns it to **Maker**. |
| LH-08 | Display pre-approver rework rationale and allow the maker to correct the draw and continue the process. |
| LH-09 | Keep **Cancel Case** available at every stage, including while Pre-Approval Pending. |
| LH-10 | Support maker edits after all pre-approvals have been received, including after LoanIQ transaction creation and after Checker rework. |
| LH-11 | Start the existing LoanIQ transaction-creation flow after all required pre-approvals are approved, or immediately when no additional approvals are required. |
| LH-12 | Block **Submit to Checker** until the required pre-approval decisions are complete. |

## 6.2 Workstation — WS-01 to WS-11

| Story | Responsibility |
|---|---|
| WS-01 | Add the **Borrow or Draw** case category to the Workstation landing page. |
| WS-02 | Receive the draw from Lending Hub on every relevant Next, compare CID-related fields with the last values sent, and decide whether to create, update or make no CID call. It initiates CID Create Case and Draw on the first call. |
| WS-03 | Save and return the CID case/draw/workflow identifiers and pre-approval result with the OMAI case. |
| WS-04 | Expose the Submit Selected Pre-Approvers API, validate the selected list and call CID Submit Pre-Approvers. |
| WS-05 | Support **Pre-Approval Pending** through the existing Workstation case-update API. |
| WS-06 | Receive CID's callback after all approval decisions are made, save the decisions and return the OMAI case to **Maker**. |
| WS-07 | Handle **Sent for Rework**, including saving the rationale and returning the case to **Maker** so it can be edited. |
| WS-08 | Call CID Cancel Case when the OMAI case is cancelled, and retry if the cancellation call fails. |
| WS-09 | When the OMAI case reaches **Completed**, send the status, LoanIQ transaction ID and loan alias to CID. |
| WS-10 | After all pre-approvals or during Checker rework, compare CID-related fields. If changed, cancel the old CID case and create a new one; if unchanged, do not call CID. |
| WS-11 | Provide the Workstation APIs used by the Pre-Approvals screen to call existing Approvals APIs for required approvals, suggested pre-approvers, saving selected pre-approvers and latest approval statuses. |

## 6.3 CID — CID-01 to CID-07

CID owns the new CID APIs and the approval lifecycle for the draw. Its seven stories are detailed in the following section. Workstation is the caller for the CID request APIs; CID calls back to Workstation when all pre-approval decisions have been made.

## 6.4 Existing systems and participants

| System / participant | Role in the process |
|---|---|
| Helios Approvals API / existing Approvals API | Supplies required approvals and rationale, suggested pre-approvers, saves the selected approver and provides the latest approval status. Workstation is the integration point for these calls. |
| Pre-Approvers | Review the draw approval requests and either approve or send the draw back for rework with rationale. |
| LoanIQ Gateway | Creates the LoanIQ transaction through the existing transaction-creation flow and returns the transaction ID and loan alias. |
| Existing OMAI Checker | Reviews the complete OMAI case, including draw and non-draw activities, after pre-approval is complete. |
| QA | Tests the complete main flow and the alternate, edit, cancellation and failure paths in SIT/UAT. |

---

# 7. CID story-by-story analysis

The following sections define each CID story, including its user story, development requirements, acceptance criteria, dependencies, and implementation implications.

## CID-01 — New API: Create Case and Draw (called by Workstation)

**User story**

> As Can I Draw, I need to create a case and draw from Workstation’s request so that pre-approval starts without manual entry.

### Development requirements
1. Create a new API that receives draw details and the OMAI case ID from Workstation.
2. Create a CID case and draw in the Can I Draw application.
3. Run the pre-approval calculations.
4. Create the approval workflow in Helios using the existing approval capability.
5. Return:
   - CID case ID
   - Draw ID
   - Approval workflow ID
   - Additional approvals required (Yes/No)
6. The API is called only for a new CID case:
   - On the first Next; or
   - When CID-related fields changed after all pre-approvals were received. In that scenario, Workstation cancels the old CID case first.
   - Changes before pre-approvers are submitted come through **Update Draw (CID-07)**.

### Acceptance criteria
- Case, draw, and approval workflow are created and returned in one call.
- Repeated calls for the same OMAI case while a CID case is active do not create duplicates.

**Dependency shown:** None.

### CID-01 implementation meaning
- This is the creation operation, not the general update operation.
- It must create the CID case, draw, and Helios approval workflow together.
- It is used for first creation and for the after-all-approvals changed-draw path after the old CID case is cancelled.
- Do not use CID-01 for ordinary pre-approver rework or for a pre-submission edit that should update the active case; those paths use CID-07.

## CID-02 — New API: Submit Pre-Approvers and send approval emails (called by Workstation)

**User story**

> As Can I Draw, I need to receive the selected pre-approvers and email them so that approvals are requested.

### Development requirements
1. Create a new API that receives the CID case ID and selected pre-approver per category.
2. Save the selected pre-approvers against the case / approval workflow.
3. Send an approval request email to every selected pre-approver.
4. On re-submission:
   - Replace the previous list.
   - Email the newly selected pre-approvers.
5. Do not email pre-approvers who were removed. There is no “request withdrawn” email.
6. Agree the email content, including:
   - Case
   - Draw
   - Amount
   - Category
   - Rationale
   - Link to approve

### Acceptance criteria
- Every selected pre-approver receives an email.
- Re-submission updates the list and emails the new pre-approvers.

**Dependency shown:** CID-01.

### CID-02 implementation meaning
- Input selection is category-based: the API receives the selected pre-approver for each category.
- The selected pre-approvers are saved against the CID case / approval workflow.
- A re-submission replaces the prior selection list; it is not described as an additive append.
- Only newly selected approvers receive emails on re-submission. Removed approvers do not get a withdrawal email.
- The exact email content and copied recipients still require agreement; the story lists the core email content but does not specify a final template.

## CID-03 — Call Workstation once all pre-approval decisions are made

**User story**

> As Can I Draw, I need to tell Workstation when every pre-approver has decided so that the case can move on.

### Development requirements
1. Track pre-approver responses for the case’s approval workflow.
2. When every required category has a decision (approved or rework), call the new Workstation API once with all decisions (**WS-06**).
3. Send:
   - CID case ID
   - Draw ID
   - Approval workflow ID
   - For each category:
     - Decision
     - Pre-approver
     - Rationale
     - Time
4. Retry the call if Workstation is unavailable; alert support after the final retry fails.

### Acceptance criteria
- Workstation is called once, only after all pre-approval decisions are made.
- Each call contains every category’s decision.

**Dependencies shown:** CID-02, WS-06.

### CID-03 implementation meaning
- CID tracks decisions against the approval workflow.
- The trigger is **all required categories decided**, not the first approver response.
- The allowed decisions shown are **approved** or **rework**.
- CID sends the complete decision set in one Workstation callback, including the category-level decision, pre-approver, rationale, and time.
- The callback is to Workstation’s WS-06 API. CID-03 is the CID-side behavior/story; WS-06 is the Workstation API being called.
- Retry is required if Workstation is unavailable. The retry count, interval, backoff, and queue mechanism are not specified and must be agreed during technical design.
- Support must be alerted after the final retry fails.

## CID-04 — Pre-Approver rework: capture rationale and continue on the same CID case

**User story**

> As Can I Draw, I need to record when a pre-approver sends the draw back so that the maker can rework it on the same CID case.

### Development requirements
1. There is no reject: a pre-approver can approve or send back for rework with a rationale.
2. Record the rework rationale, pre-approver, and time against the category.
3. Include rework decisions in the call to Workstation (CID-03) once all decisions are made.
4. When Workstation sends a changed draw after rework, it arrives through **Update Draw (CID-07)** on the same CID case.
5. When the maker re-submits pre-approvers, continue on the same CID case (CID-02).

### Acceptance criteria
- Rework rationale reaches Workstation with the other decisions.
- Resubmission after rework continues on the same CID case.

**Dependencies shown:** CID-02, CID-03.

### CID-04 implementation meaning
- There is no reject outcome in this design.
- The pre-approver either approves or sends back for rework with rationale.
- Rework metadata is associated with the category: rationale, pre-approver, and time.
- CID does not cancel the case for pre-approver rework.
- After the maker changes the draw, CID-07 updates the existing CID case.
- When the maker submits pre-approvers again, CID-02 operates on the same CID case.

## CID-05 — New API: Cancel Case (called by Workstation)

**User story**

> As Can I Draw, I need to cancel the CID case when the OMAI case is cancelled.

### Development requirements
1. Create a new Cancel Case API that takes:
   - CID case ID
   - Cancel reason
2. Cancel the CID case and draw and stop the Helios approval workflow.
3. Return success if the case is already cancelled (safe to call twice).
4. Do not notify pre-approvers about the cancellation.

### Acceptance criteria
- CID case, draw, and approval workflow are cancelled.
- Repeat calls do not error.

**Dependency shown:** None.

### CID-05 implementation meaning
CID-05 is used in two visible business paths:
- Maker cancels the OMAI case at any stage (Alternate E).
- Workstation cancels the old CID case before creating a replacement in Alternate D, when CID-related fields changed after all pre-approvals were received.

The story requires a cancel reason as input. The exact Cancel Case request and response contract must be agreed by CID and Workstation.

## CID-06 — New API: Update Case Status (OMAI case completed)

**User story**

> As Can I Draw, I need to receive the final status, LoanIQ transaction ID and loan alias when the OMAI case is completed.

### Development requirements
1. Create a new Update Case Status API that takes:
   - CID case ID
   - OMAI case status
   - LoanIQ transaction ID
   - Loan alias
2. Workstation calls it only when the OMAI case is completed.
3. Save the values on the CID case, show them in Can I Draw, and close the CID case.
4. Return success if the same values are sent again (safe to call twice).

### Acceptance criteria
- Status, transaction ID, and loan alias are saved on the CID case.

**Dependency shown:** CID-01.

### CID-06 implementation meaning
- This is not called when pre-approvals finish. It is called only after the OMAI case reaches **Completed**.
- The caller is Workstation.
- CID receives the OMAI status, LoanIQ transaction ID, and loan alias, associated with the CID case ID.
- CID saves and displays those values in Can I Draw and closes the CID case.
- Repeated delivery of the same values must succeed; this is an explicit safe-to-call-twice requirement.

## CID-07 — New API: Update Draw (called by Workstation before Pre-Approvers are submitted or after Pre-Approver rework)

**User story**

> As Can I Draw, I need to update an existing draw when the maker changes it so that pre-approvals are re-calculated.

### Development requirements
1. Create a new Update Draw API that takes the CID case ID and the full set of draw fields.
2. Workstation calls it when CID-related fields change:
   - Before the selected pre-approvers are sent to CID; or
   - After pre-approver rework.
3. Update the draw on the existing CID case and re-run the pre-approval calculations.
4. Update the Helios approval workflow with the recalculated approvals.
5. Return:
   - CID case ID
   - Draw ID
   - Approval workflow ID
   - Additional approvals required (Yes/No)

### Acceptance criteria
- Changed draw is updated on the same CID case and re-calculated.
- Approvals are required again after an update.

**Dependency shown:** CID-01.

### CID-07 implementation meaning
- CID-07 updates the draw in the existing CID case; it is not a create-new-case operation.
- It receives the full set of draw fields, not only the changed fields, according to the story.
- It recalculates pre-approvals and updates the existing Helios approval workflow.
- It returns the CID identifiers and additional-approvals-required flag.
- The acceptance criteria say approvals are required again after an update.
- The workflow requires Workstation to clear pre-approver selections after a changed Update Draw. This behavior should be included in the Workstation contract and implementation.

---

# 8. CID story dependency map

The dependency lines visible in the expanded CID stories are:

| CID story | Dependency shown |
|---|---|
| CID-01 | None |
| CID-02 | CID-01 |
| CID-03 | CID-02, WS-06 |
| CID-04 | CID-02, CID-03 |
| CID-05 | None |
| CID-06 | CID-01 |
| CID-07 | CID-01 |

**How to read this:** The dependency list is reproduced from the story cards. It is not a substitute for a complete technical deployment or sequencing plan. For example, CID-03 explicitly depends on the Workstation WS-06 callback API being available.

---

# 9. CID API responsibility and call direction

| CID story / API | Direction shown | Trigger / purpose | Main data explicitly named |
|---|---|---|---|
| CID-01 — Create Case and Draw | Workstation → CID | First Next / new CID case; also after old case cancellation when a changed draw after all approvals needs a new CID case | Draw details, OMAI case ID; response: CID case ID, draw ID, approval workflow ID, additional approvals required |
| CID-02 — Submit Pre-Approvers | Workstation → CID | Maker submits or re-submits selected pre-approvers | CID case ID, selected pre-approver per category |
| CID-03 — decision callback behavior | CID → Workstation WS-06 | Once every required category has approved or sent for rework | CID case ID, draw ID, approval workflow ID; per category decision, pre-approver, rationale, time |
| CID-05 — Cancel Case | Workstation → CID | OMAI case cancellation; also cancellation of old CID case before replacement in Alternate D | CID case ID, cancel reason |
| CID-06 — Update Case Status | Workstation → CID | OMAI case reaches Completed | CID case ID, OMAI case status, LoanIQ transaction ID, loan alias |
| CID-07 — Update Draw | Workstation → CID | CID-related draw fields changed before pre-approver submission or after pre-approver rework | CID case ID, full set of draw fields; response: CID case ID, draw ID, approval workflow ID, additional approvals required |

**Ownership rule shown in the business decisions:** A CID API is owned by CID even when Workstation calls it.

**Important separation of responsibilities:**
- Workstation is the caller of CID-01, CID-02, CID-05, CID-06, and CID-07.
- CID calls Workstation’s WS-06 API after all pre-approval decisions are made.
- WS-02, WS-04, WS-06, WS-08, WS-09 and WS-11 are Workstation stories, not CID API story IDs.
- WS-11 is the Workstation gateway for the existing Approvals APIs used by the Pre-Approvals screen; it is not a new Helios / Approvals API.
- CID-03 describes CID’s callback behavior; it does not mean Workstation calls a CID-03 endpoint.

---

# 10. Existing capabilities — explicitly no development

The following capabilities are existing and do not require new development for this initiative:

1. **Helios Approvals API**
   - Get required approvals, with rationale, for an approval workflow ID.
2. **Approval API**
   - List eligible approvers for each approval category.
3. **Approval API**
   - Save / update the assigned approver for a category whenever the maker changes a selection.
4. **Approval API**
   - Retrieve the latest status of every approval.
5. **LoanIQ Gateway**
   - Create the transaction in LoanIQ.
6. **Checker approval (OMAI)**
   - Existing checker step for the whole OMAI case, including draw and non-draw activities.

The overview counter also shows **0 Approval API changes**.

These are existing capabilities. Their endpoint paths, request/response schemas, authentication details, and implementation internals are outside the defined scope of this document.

---

# 11. Business decisions captured

The following business rules and decisions govern the integration:

1. **Two approver types**
   - Pre-Approvers: through CID, only for draw activities.
   - Checker: the existing OMAI checker approval for the whole case, draw and non-draw activities.

2. **Pre-Approver rework**
   - Update the existing CID case using Update Draw.

3. **Checker rework**
   - Cancel the CID case and create a new one when CID-related fields changed.

4. **OMAI case status**
   - Status is **Pre-Approval Pending** only while waiting for pre-approvers. Lending Hub sets it through the existing case update API.
   - At every other point it is **Maker**.

5. **No pre-approvals required**
   - Lending Hub shows **“No pre-approvals required”**.
   - Lending Hub creates the transaction in LoanIQ straight away.
   - Status remains **Maker**.

6. **Lending Hub-owned changes**
   - Creating the LoanIQ transaction.
   - The read-only case / Edit toggle.
   - Cancel.
   - The Submit to Checker block.

7. **No final pre-approval status**
   - The case stays with the maker until submitted to Checker.

8. **Single Workstation callback**
   - CID calls one Workstation API once when all pre-approval decisions are made (approved or sent for rework).

9. **No reject**
   - Pre-Approvers approve or provide rationale and send the case to maker rework.

10. **Removed pre-approvers**
    - Removed pre-approvers do not receive a “request withdrawn” email.

11. **No time limit on CID response**
    - The spinner keeps rotating; no time limit is stated.

12. **Maker cancellation**
    - Maker can cancel the OMAI case at any time.
    - Workstation calls the CID Cancel API.

13. **CID Cancel Case API**
    - The Cancel Case API is new: CID-05.

14. **No cancellation email**
    - Pre-Approvers are not notified when a case is cancelled.

15. **Offline coordination**
    - Draw fields and new statuses need offline coordination before build.

16. **Expected approval time**
    - Expected approval time is not part of the CID response.

17. **Next / field comparison**
    - Every Next on Transaction Input (when the case has a draw activity) goes to Workstation.
    - Workstation calls the CID API only if CID-related fields changed.

18. **Changes before pre-approvers are submitted**
    - If CID-related fields change before pre-approvers are submitted to CID, update the existing CID case using Update Draw.

19. **Update Case Status timing**
    - Workstation calls CID Update Case Status (status, loan alias, LoanIQ transaction ID) only when the OMAI case is completed.

20. **CID API ownership**
    - A CID API is owned by CID even when Workstation calls it.

21. **Existing Approvals API routing**
    - Lending Hub calls Workstation for required approvals, suggested pre-approvers, saving the selected pre-approver and latest approval status.
    - Workstation calls the matching existing Helios / Approvals API. No Approval API development is included in this initiative.

The rules above are grouped and numbered for ease of reference.

---

# 12. Offline coordination — 15 items to agree before build

The page explicitly labels these as **“Offline coordination — draw fields and new statuses”** and **“Items to agree offline before build.”** These are not confirmed decisions.

| # | Item | Teams shown | What needs agreement |
|---|---|---|---|
| 1 | Draw fields for Create Case and Draw | CID, Workstation, Lending Hub | Full list of draw fields CID needs, which are mandatory, and where each comes from on the OMAI Transaction Input screen. |
| 2 | Update Draw API (new) and fields compared | CID, Workstation | Which draw fields Workstation compares on Next (the same fields sent to CID); whether CID re-runs all approvals or only affected ones. |
| 3 | Create Case and Draw response fields | CID, Workstation, Lending Hub | CID case ID, draw ID, approval workflow ID, approvals-required flag. |
| 4 | OMAI case status and pre-approval result | Workstation, Lending Hub, business | New status **Pre-Approval Pending** (only while waiting for pre-approvers; otherwise **Maker**). Values of the pre-approval result kept on the case: **Approvals Required, Not Required, Approved, Sent for Rework, Failed**. |
| 5 | CID case / draw statuses | CID, Workstation | CID’s own status list and how it lines up with OMAI status and pre-approval result. |
| 6 | Pre-approval decision values | CID, Workstation | Fields CID sends in the single call after all decisions: per-category decision (approved / rework), pre-approver, rationale, time. |
| 7 | Rework rationale display | CID, Lending Hub, business | What the maker sees: pre-approver name, category, rationale text, date. |
| 8 | Pre-Approver selection list | CID, Workstation | Format for category + selected pre-approver sent on Submit and re-submit. |
| 9 | Approval request email | CID, business | Email content, link to approve, and who is copied. |
| 10 | Cancel Case API (new) | CID, Workstation | Fields for the new CID Cancel Case API (CID case ID, cancel reason) and its response. |
| 11 | System-to-system access | CID, Workstation | Access set-up for Workstation → CID calls and CID → Workstation callbacks in each environment. |
| 12 | Error messages | CID, Workstation, Lending Hub | Error cases CID can return and the message the maker sees for each. |
| 13 | Update Case Status API (new) | CID, Workstation | Fields: CID case ID, OMAI “Completed” status value, LoanIQ transaction ID, loan alias. |
| 14 | LoanIQ transaction after re-approval | Lending Hub, Workstation, business | How the existing LoanIQ transaction is updated when a changed draw is re-approved after transaction creation or after checker rework. |
| 15 | One draw per auto case (GenAI) | GenAI team, Workstation, business | GenAI change so auto-created OMAI cases contain only one draw transaction (Initial Drawdown or Principal Increase). |

## 11.1 Implementation implications of these open items

Before finalizing CID API contracts, the teams still need to agree:
- The full draw-field list and mandatory fields.
- The exact field comparison used by Workstation on Next.
- Whether CID recalculates all approvals or only affected approvals after Update Draw.
- The exact response fields for Create Case and Draw.
- The OMAI pre-approval result values and mapping to CID case/draw statuses.
- The category-level decision payload fields for the callback.
- How rework rationale is displayed to the maker.
- The format of category / selected pre-approver data on submit and re-submit.
- Approval email content, approval link, and copied recipients.
- Cancel Case request/response fields.
- System-to-system access for both call directions in every environment.
- CID error cases and maker-facing messages.
- Update Case Status fields and the exact OMAI Completed value.
- LoanIQ transaction update behavior after re-approval.
- The GenAI one-draw-per-auto-case requirement.

These points must not be treated as already finalized API contracts.

---

# 13. Key CID lifecycle rules — concise reference

| Situation | Required CID path | Same CID case or new case? |
|---|---|---|
| First Next for a Borrow or Draw case | CID-01 Create Case and Draw | Create new CID case |
| Repeated call while active CID case exists | CID-01 acceptance criterion prevents duplicate active CID cases | Do not create duplicate |
| Maker changes CID-related fields before pre-approvers are submitted | CID-07 Update Draw | Same CID case |
| No CID-related field changed on Next | No CID API call | Existing CID case remains |
| Pre-approver sends back for rework | CID-03 callback after all decisions; CID-04 records rationale | Same CID case |
| Maker changes draw after pre-approver rework | CID-07 Update Draw | Same CID case |
| Maker re-submits pre-approvers after rework | CID-02 Submit Pre-Approvers | Same CID case |
| Maker changes pre-approver selection only | CID-02 Submit Pre-Approvers after the Workstation flow | Same CID case |
| All required pre-approval decisions made | CID-03 calls Workstation WS-06 once with all decisions | Same CID case |
| All approvals approved | Lending Hub creates LoanIQ transaction; no CID completion call yet | Same CID case remains open |
| Maker / checker path changes CID-related fields after all pre-approvals | CID-05 Cancel Case, then CID-01 Create Case and Draw | Old case cancelled; new CID case |
| Maker / checker path has no CID-related field change | No CID call | Existing CID case continues |
| OMAI case cancelled | CID-05 Cancel Case | Cancel current CID case |
| OMAI case completed | CID-06 Update Case Status | Save completion details and close CID case |

---

# 14. Important distinctions and potential implementation traps

## 13.1 Every Next vs every CID API call
Every Next for a draw activity goes to Workstation. Workstation performs the field comparison. CID is called only when the scenario and field comparison require it. Do not interpret the wording as requiring a CID API call on every Next.

## 13.2 Update Draw vs Cancel + Create
- CID-07 is the same-case update route for pre-submission edits and post-pre-approver-rework edits.
- CID-05 followed by CID-01 is the replacement-case route for changed CID-related fields after all pre-approvals / checker rework.
- These are different lifecycle cases.

## 13.3 Pre-Approver rework vs Checker rework
- Pre-Approver rework: no reject; record rationale; return to Maker; edit the same CID case through CID-07; re-submit approvers through CID-02.
- Checker rework: the entire OMAI case is returned by the existing checker. If CID-related fields changed, cancel the old CID case and create a new one; pre-approvers are selected again.

## 13.4 Pre-Approval Pending vs Maker
- Pre-Approval Pending applies only while waiting for pre-approvers.
- After all decisions have been made (whether approved or rework), Workstation sets the case back to Maker.
- “Approved” is a pre-approval result/decision, not a new final OMAI case status in the stated design.

## 13.5 Pre-Approver submission vs decision callback
- CID-02 is a Workstation-to-CID request to save selected pre-approvers and email them.
- CID-03 is CID’s later callback behavior after all pre-approver decisions are in.
- The callback goes to Workstation WS-06 and contains the complete set of decisions.

## 13.6 OMAI completion vs pre-approval completion
CID-06 is not triggered when the pre-approvers finish. It is triggered only when the OMAI case is Completed, after the wider OMAI checker flow. It carries LoanIQ transaction details.

## 13.7 LoanIQ update after changed draw
The update behavior for an already-created LoanIQ transaction after re-approval remains unresolved. Do not assume whether LoanIQ is updated in place, amended, cancelled/recreated, or handled another way.

## 13.8 Retry and idempotency are not the same requirement
- CID-01: repeated calls for the same OMAI case while a CID case is active must not create duplicates.
- CID-05: repeated cancellation calls must not error; safe to call twice.
- CID-06: repeated submission of the same completion values must return success; safe to call twice.
- CID-03: retry callback if Workstation is unavailable and alert support after the final retry fails. The retry count/interval is not specified.

---

# 15. Development breakdown and story mapping

The workflow activity breakdown assigns the following responsibilities:

| Workflow activity | Main implementation responsibility | Story mapping |
|---|---|---|
| Create OMAI case with Borrow or Draw category | Add category to Workstation landing page; no API change | WS-01 |
| Select draw transaction/activity | Show Initial Drawdown / Principal Increase; block a second draw in the same case | LH-01 |
| Click Next | Lending Hub calls Workstation on every Next; show rotating icon / in-progress state; Workstation compares last CID fields and decides create/update/no change | LH-02, LH-03, WS-02 |
| First CID case creation | Workstation calls CID Create Case and Draw | WS-02, CID-01 |
| Create CID case, draw, approval workflow | CID runs calculations and creates Helios approval workflow; returns identifiers and approvals-required flag | CID-01 |
| Show result to maker | Workstation saves/returns pre-approval details; Lending Hub shows additional approvals message and Pre-Approvals menu | WS-03, LH-03, LH-04 |
| Maker reviews approvals | Lending Hub calls Workstation; Workstation calls the existing APIs to retrieve required approvals and rationale, suggested pre-approvers for all categories, and latest approval statuses | LH-05, WS-11; existing APIs |
| Maker selects pre-approvers and submits | Lending Hub calls Workstation on each selection change; Workstation saves the selected approver through the existing Approvals API. On Submit, Workstation validates and calls CID Submit Pre-Approvers | LH-06, WS-11, WS-04, CID-02 |
| Set Pre-Approval Pending | Workstation existing case-update API accepts and saves the status; Lending Hub makes case read-only | WS-05, LH-07 |
| Read-only while pending | Transaction Input, Document Upload, XMC read-only; Edit toggle cannot be ON; Cancel remains available; re-submit allowed | LH-07, LH-09, LH-06, CID-02 |
| All decisions made | CID tracks decisions and calls Workstation once with every decision; Workstation saves decisions and sets Maker status | CID-03, WS-06, WS-07 |
| Rework | CID records rationale; Workstation sets Maker; Lending Hub shows rationale and permits maker rework | CID-04, WS-07, LH-07, LH-08 |
| All approvals approved | Lending Hub starts existing LoanIQ transaction creation; no final pre-approval status | LH-11 |
| Submit to Checker | Block until pre-approvals complete; existing Checker remains whole-case approval | LH-12; existing checker |
| OMAI case Completed | Workstation calls CID Update Case Status | WS-09, CID-06 |
| No approvals required | Workstation returns “not required”; Lending Hub displays message and creates LoanIQ transaction directly | WS-02, LH-03, LH-11 |
| Maker changes draw before approver submission | Workstation compares fields; changed fields call CID Update Draw; clear pre-approver selections | LH-02, WS-02, CID-07 |
| Checker rework / after-approval changed draw | Workstation compares fields; changed fields call CID Cancel Case then Create Case and Draw; clear old approvers | LH-10, WS-10, CID-05, CID-01 |
| Maker cancellation | Lending Hub Cancel remains available; Workstation calls CID Cancel Case and retries on failure | LH-09, WS-08, CID-05 |
| End-to-end testing | Main, alternate, edit, cancel, and failure paths in SIT/UAT | QA-01 |

---

# 16. Technical details requiring confirmation

The following technical details are not yet defined as finalized requirements. They need the relevant API contract, design, or team agreement.

1. API endpoint paths, HTTP methods, headers, authentication, and authorization.
2. Exact request and response JSON schemas for CID-01, CID-02, CID-05, CID-06, and CID-07.
3. Exact callback contract for Workstation WS-06, including payload property names and validation rules.
4. Complete draw-field list, mandatory/optional flags, and mapping from OMAI Transaction Input to CID.
5. Exact CID-related field comparison rules used by Workstation.
6. Whether CID recalculates every approval or only affected approvals after Update Draw.
7. Exact CID case status and draw status lists, and their mapping to OMAI status/result values.
8. Exact behavior when CID returns an error, times out, or is unavailable; maker-facing error messages are an offline-coordination item.
9. CID-03 retry count, retry intervals, backoff, and alert mechanism.
10. Final approval email template, approval link format, and copied recipients.
11. Exact cancellation reason values and CID-05 response format.
12. Exact OMAI Completed status value sent to CID-06.
13. LoanIQ transaction update behavior after re-approval when a transaction already exists.
14. Environment-by-environment Workstation-to-CID and CID-to-Workstation access setup.
15. Detailed QA-01 scenarios and acceptance criteria.
16. Expanded implementation details for Lending Hub and Workstation stories; the CID story details are expanded where they define new CID-facing integration behavior.

Do not fill these gaps with assumptions when preparing API contracts or coding.

---

# 17. CID implementation checklist

Use this as a review checklist when comparing implementation with the stated requirements. It is not a replacement for the final API contracts.

## CID-01 — Create Case and Draw
- [ ] Receives OMAI case ID and draw details from Workstation.
- [ ] Creates CID case and draw.
- [ ] Runs pre-approval calculations.
- [ ] Creates Helios approval workflow using existing capability.
- [ ] Returns CID case ID, draw ID, approval workflow ID, and approvals-required flag.
- [ ] Does not create duplicate active CID cases for repeated calls for the same OMAI case.
- [ ] Is used for first creation and replacement-case creation after the old CID case is cancelled.

## CID-02 — Submit Pre-Approvers
- [ ] Receives CID case ID and selected pre-approver per category.
- [ ] Saves selected approvers against case / approval workflow.
- [ ] Emails each selected pre-approver.
- [ ] Re-submission replaces the previous list.
- [ ] Re-submission emails newly selected approvers.
- [ ] Removed approvers are not sent a withdrawal email.
- [ ] Email content is agreed.

## CID-03 — Notify Workstation after all decisions
- [ ] Tracks decisions for every required category.
- [ ] Waits until every required category has a decision.
- [ ] Treats the stated outcomes as approved or rework.
- [ ] Sends one callback to Workstation WS-06 with all categories.
- [ ] Includes CID case ID, draw ID, approval workflow ID.
- [ ] Includes each category’s decision, pre-approver, rationale, and time.
- [ ] Retries when Workstation is unavailable.
- [ ] Alerts support after final retry failure.

## CID-04 — Pre-Approver rework
- [ ] No reject outcome is introduced.
- [ ] Captures rationale, pre-approver, and time against category.
- [ ] Sends rework decision through CID-03 with all decisions.
- [ ] Continues on the same CID case.
- [ ] Accepts the changed draw through CID-07.
- [ ] Supports re-submission through CID-02 on the same CID case.

## CID-05 — Cancel Case
- [ ] Receives CID case ID and cancel reason.
- [ ] Cancels CID case and draw.
- [ ] Stops Helios approval workflow.
- [ ] Does not notify pre-approvers.
- [ ] Repeated cancellation returns success / does not error.
- [ ] Supports both maker cancellation and old-case cancellation before replacement creation.

## CID-06 — Update Case Status
- [ ] Receives CID case ID, OMAI status, LoanIQ transaction ID, and loan alias.
- [ ] Is called only when OMAI case is Completed.
- [ ] Saves the values on CID case.
- [ ] Shows the values in Can I Draw.
- [ ] Closes the CID case.
- [ ] Repeated submission of the same values returns success.

## CID-07 — Update Draw
- [ ] Receives CID case ID and full set of draw fields.
- [ ] Is called when CID-related fields change before selected pre-approvers are submitted.
- [ ] Is called after pre-approver rework when maker changes draw.
- [ ] Updates the draw on the existing CID case.
- [ ] Re-runs pre-approval calculations.
- [ ] Updates Helios approval workflow with recalculated approvals.
- [ ] Returns CID case ID, draw ID, approval workflow ID, and approvals-required flag.
- [ ] Keeps the same CID case.
- [ ] Approval requirements are recalculated after the update.

---

# 18. CID lifecycle summary

The most important design rule is that CID case lifecycle is driven by **where the maker is in the pre-approval lifecycle and whether CID-related draw fields changed**:

- **New draw / first Next:** create the CID case using CID-01.
- **Before pre-approver submission, changed draw:** update the active CID case using CID-07.
- **Pre-approver rework:** capture rationale and decision details; callback Workstation once all decisions are complete; update the same CID case with CID-07 if the maker changes the draw; re-submit selected pre-approvers through CID-02.
- **After all pre-approvals, changed draw / checker rework:** cancel the old CID case with CID-05 and create a new one with CID-01; pre-approvers are selected again.
- **OMAI case cancellation:** CID-05 cancels the CID case, draw, and Helios workflow without notifying pre-approvers.
- **OMAI case Completed:** CID-06 receives and saves final OMAI and LoanIQ details and closes the CID case.

Before implementation is considered contract-complete, the offline-coordination items — especially draw-field mapping, status mapping, callback payload, error handling, access, and LoanIQ behavior after re-approval — still need agreement.

**End of analysis.**
