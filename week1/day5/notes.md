# Visualforce, Aura, Lightning Web Components and Agent Customization

---

## 🔷 1. Visualforce Basics

### 🔹 BRIEF NOTES
- Visualforce = server-rendered markup for custom Salesforce pages.
- Standard controllers work with standard record operations.
- Custom controllers/extensions add Apex behavior.
- Visualforce pages can be used in Lightning Experience with suitable compatibility.

Example:
```xml
<apex:page standardController="Contact">
    <apex:pageBlock title="Contact Details">
        <apex:outputField value="{!Contact.Name}"/>
    </apex:pageBlock>
</apex:page>
```

A controller retrieves data and exposes actions to the page. Enforce record and field access appropriately in custom Apex. Do not treat HTML rendering as input validation.

A custom controller can expose a `getNewCases()` method whose list contains case IDs and case numbers filtered by `Status = 'New'`. An `apex:repeat` bound to `{!newCases}` displays links to the matching case records. Use `$User.FirstName` for the logged-in user's first name, `standardController` for record-specific pages, and `$Resource` with `URLFOR()` to reference bundled static files.

---

## 🔷 2. Lightning Web Components (LWC)

### 🔹 BRIEF NOTES
- LWC = reusable components based on modern browser standards.
- HTML = template; JavaScript = behavior; XML = metadata.
- `@api` exposes public properties or methods.
- Events communicate upward; properties communicate downward.

### 🔹 DETAILED NOTES

Example component files:
```html
<template>
    <lightning-card title="Welcome">
        <p class="slds-p-around_medium">{message}</p>
    </lightning-card>
</template>
```

```javascript
import { LightningElement, api } from 'lwc';

export default class WelcomeCard extends LightningElement {
    @api message = 'Hello, Salesforce!';
}
```

The component's configuration defines where it is exposed. Prefer Lightning base components and Lightning Data Service for standard record operations where appropriate.

#### Communication
| Direction | Method |
|---|---|
| Parent → child | Public property or public method |
| Child → parent | Custom event |
| Across independent components | Lightning Message Service when appropriate |

Use concise event payloads and avoid exposing confidential data. Handle errors and loading states. Use stable keys when rendering lists, and avoid excessive Apex calls or redundant network requests.

---

## 🔷 3. Aura and LWC

Aura is an older Salesforce component framework; LWC uses standard JavaScript and HTML conventions. Existing Aura components can remain useful during gradual migration. Prefer LWC for new components when platform support allows. Aura can host LWC, but not every Aura feature maps directly to LWC. Evaluate interoperability and test behavior in the intended app.

Visualforce vs Aura vs LWC:
- Visualforce: server-rendered pages and legacy use cases.
- Aura: existing component-based apps.
- LWC: modern reusable UI and new development.

---

## 🔷 4. Agent Customization with Apex

Agents can invoke custom actions backed by Apex to perform controlled business operations. Define a clear action description, input and output contract. Use invocable Apex for supported action integrations, apply maximum input constraints, check permissions, and validate inputs on the server.

Example concept: an agent receives a request to find a student's course schedule. An Apex action uses a validated student ID, queries only allowed fields, and returns a structured result. Requests outside its scope should be routed for human assistance.

Test normal requests, invalid input, missing records and unauthorized-access cases. Never embed tokens or private data in source code.

---

## 🔷 FINAL UNDERSTANDING
LWC handles modern user interfaces; Apex handles controlled server-side logic. Agent actions use the same validation, security and testing principles as ordinary platform development.

### References
- [Visualforce Basics](https://trailhead.salesforce.com/content/learn/modules/visualforce_fundamentals)
- [Visualforce & Lightning Experience](https://trailhead.salesforce.com/content/learn/modules/lex_dev_visualforce)
- [Lightning Web Components Basics](https://trailhead.salesforce.com/content/learn/modules/lightning-web-components-basics)
- [LWC Best Practices](https://trailhead.salesforce.com/content/learn/modules/best-practices-in-lightning-web-components)
- [LWC for Aura Developers](https://trailhead.salesforce.com/content/learn/modules/lightning-web-components-for-aura-developers)
- [Agent Customization with Apex](https://trailhead.salesforce.com/content/learn/modules/agent-customization-with-apex)
- [Platform Developer Exam Study Guide](https://trailhead.salesforce.com/content/learn/trails/platform-developer-i-certification-study-guide)
