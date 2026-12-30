# Platform Events, Data Quality and Search

---

## 🔷 1. Platform Events

### 🔹 BRIEF NOTES
- Platform events = asynchronous messages exchanged by Salesforce and external apps.
- Publisher sends a message; subscribers react independently.
- Custom event API names end in `__e`.
- Event messages are not normal records: no edits, deletes, SOQL queries or list views.

### 🔹 DETAILED NOTES

#### Event-driven architecture
Publisher → Event Bus → Subscriber(s)

The publisher does not need to know which consumers are listening. A single message can be processed by multiple subscribers.

Example: when a shipment is dispatched, a warehouse app publishes an event. A CRM subscriber can update an order and a separate system can notify the delivery team.

#### Defining and publishing an event
Create a Platform Event definition in Setup. Add text, number or checkbox fields as needed. Use `EventBus.publish()` in Apex or Create Records in Flow Builder to publish it. External producers can use Salesforce APIs. A successful SaveResult means the publish request was queued; final delivery is asynchronous.

| Publish behavior | Meaning |
|---|---|
| Publish Immediately | Sends independently of whether the transaction commits |
| Publish After Commit | Sends only after successful commit, useful when consumers need committed records |

#### Subscription and reliability
An Apex trigger on a platform event runs after insert. External subscribers can use Pub/Sub API. A replay ID identifies a position in the stream; store it for recovery and never assume the IDs are consecutive. High-volume events are normally retained for 72 hours. Consumers should tolerate duplicates and avoid repeating side effects.

---

## 🔷 2. Data Quality

### 🔹 BRIEF NOTES
- Good data is accurate, complete, consistent and current.
- Validation rules prevent invalid values.
- Matching rules identify likely duplicates; duplicate rules control what happens.

### 🔹 DETAILED NOTES
Start by measuring missing field values, duplicate records and outdated information. Standardize input using restricted picklists, required fields and validation rules. A matching rule can compare email or name; a duplicate rule can alert or block a duplicate. Use reports to monitor quality over time rather than cleaning only once.

Example: A college CRM should require a valid student email, use fixed enrollment statuses and review duplicate contact accounts. Back up data before bulk merges or deletion.

---

## 🔷 3. Search Solution Basics

### 🔹 BRIEF NOTES
- SOQL retrieves records that meet known conditions.
- SOSL searches text across multiple objects.
- Global Search lets people find relevant records permitted by their access.

Example:
```apex
List<Contact> contacts = [SELECT Id, Name FROM Contact
                           WHERE LastName = 'Sharma'];
List<List<SObject>> matches = [FIND 'Sharma' IN NAME FIELDS
                                RETURNING Contact(Id, Name), Account(Id, Name)];
```

Use SOQL when the object and fields are known; use SOSL for keyword discovery across objects. Search is affected by indexing and permissions. Narrow results with meaningful filters.

---

## 🔷 FINAL UNDERSTANDING
Platform events decouple systems, data quality makes automation trustworthy, and search helps people discover records.

### Practice
Design an event for a course enrollment, choose its publish behavior, and explain how a consumer handles retries.

### References
- [Platform Events Basics](https://trailhead.salesforce.com/content/learn/modules/platform_events_basics)
- [Data Quality](https://trailhead.salesforce.com/content/learn/modules/data_quality)
- [Search Solution Basics](https://trailhead.salesforce.com/content/learn/modules/search_solution_basics)
