# Data Modeling, Approval Processes and Advanced Flows

---

## 🔷 1. Data Modeling and Object Customization

### 🔹 BRIEF NOTES
- Object = table, field = column, record = row.
- Lookup = flexible relationship; master-detail = dependent relationship.
- Junction object connects two objects in a many-to-many design.
- Formula fields calculate values; validation rules block invalid data.

### 🔹 DETAILED NOTES
A recruiting app can have Position, Candidate and Job Application objects. Job Application connects a candidate to a position, allowing a candidate to apply for multiple positions. Choose required fields, picklists and relationships based on the intended process.

Page layouts control presentation; field-level security controls field access. Hiding a field on a layout alone does not secure it. Sharing controls visibility to records. Test as the correct user rather than assuming an administrator's access represents everyone.

---

## 🔷 2. Approval Processes

### 🔹 BRIEF NOTES
- Approval workflow routes eligible records to designated approvers.
- Entry criteria determine whether submission is allowed.
- Approval/rejection actions change status or notify the appropriate person.

Example: A purchase request above an internal threshold requires manager approval. When approved, update its status to Approved; when rejected, return it to the requester with a reason. Keep approval separate from ordinary record-triggered updates, and test both outcomes.

---

## 🔷 3. Data and Actions in Flows

### 🔹 BRIEF NOTES
- Get Records → retrieve records.
- Create, Update, Delete Records → change records.
- Assignment → update variables; Decision → route paths.
- Collections support multiple records; subflows reuse logic.

### 🔹 DETAILED NOTES
Create a screen flow that asks for a contact email, fetches possible matches, then branches depending on whether a duplicate exists. If no match is found, collect the remaining information and create a contact. Otherwise, provide a useful message or offer an authorized update.

Use record variables for entire records, text/number variables for individual values, and formulas for calculated expressions. Add fault paths to data and action elements when they can fail. Keep Get Records and record updates outside loops whenever possible.

### Flow overview
Screen → Get records → Decision → Create or Update → Confirmation

---

## 🔷 4. Record-Triggered Flows and Flow Builder Logic

| Type | Use |
|---|---|
| Before-save | Fast changes to the triggering record |
| After-save | Related records, actions, notifications |
| Screen | Step-by-step user input |
| Scheduled | Run eligible work on a schedule |
| Autolaunched | Logic called without a screen |

A record-triggered flow starts when a record meets chosen conditions. Use prior/current values or changed-field criteria to avoid repeat execution. Configure paths for missing records and error states. Test create, update and irrelevant-update cases.

Example: When an Enrollment changes from Pending to Confirmed, update the related Student status in an after-save flow. Do not repeatedly update Enrollment itself.

### Practical Flow Builder patterns
- **Record lookup and update:** pass a record ID into an autolaunched flow, use Get Records or a filtered Update Records element, and create a related task with a due-date formula such as `TODAY() + 7`.
- **Decision:** evaluate outcomes in order. An opportunity name containing `1500` or `2000` can choose a different product lookup; a default outcome handles other names.
- **Assignment:** prepend a label such as `VIP. ` to a text variable and append the existing description using the Add operator.
- **Subflow:** factor the repeated product lookup and creation logic into a child autolaunched flow with input variables for product capacity, price book ID and opportunity ID. Keep the original version active until the new version is saved and validated.
- **Scheduled path:** after an Opportunity reaches a chosen stage and amount threshold, run a follow-up action several days after its Last Modified Date. Use a condition transition rather than every update to avoid duplicate tasks.
- **Monitoring:** Flow Trigger Explorer shows record-triggered flows and execution order; Time-Based Automations shows individual scheduled work. Before activation, verify errors/warnings and debug with test data.

---

## 🔷 FINAL UNDERSTANDING
Model the business correctly first, then use Flow and approvals for predictable automation. Prefer declarative tools when they satisfy the requirement, and code only when complexity warrants it.

### References
- [Data Modeling](https://trailhead.salesforce.com/content/learn/modules/data_modeling)
- [Customize a Salesforce Object](https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object)
- [Approval Processes](https://trailhead.salesforce.com/content/learn/modules/business_process_automation)
- [Data and Actions in Flows](https://trailhead.salesforce.com/content/learn/modules/data-and-actions-in-flows)
- [Flow Builder Logic](https://trailhead.salesforce.com/content/learn/modules/flow-build-logic)
- [Record-Triggered Flows](https://trailhead.salesforce.com/content/learn/modules/record-triggered-flows)
