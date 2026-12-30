# Apex Testing, Triggers and Asynchronous Apex

---

## 🔷 1. Apex Testing

### 🔹 BRIEF NOTES
- Tests verify expected behavior, not just code coverage.
- `@isTest` marks a test class or method.
- `@testSetup` creates shared test data.
- `Test.startTest()` and `Test.stopTest()` isolate the tested execution.
- Assert success, failure and boundary conditions.

### 🔹 DETAILED NOTES
Create your own test data rather than depending on real records. Test single-record and bulk operations. Use descriptive assertions to prove that outcomes are correct. A deployment generally needs at least 75% overall Apex coverage with coverage for every trigger, but coverage alone does not guarantee quality.

Example:
```apex
public class DiscountService {
    public static Decimal calculate(Decimal amount) {
        return amount >= 1000 ? amount * 0.10 : 0;
    }
}
```

```apex
@isTest
private class DiscountServiceTest {
    @isTest static void testBoundary() {
        Test.startTest();
        Decimal below = DiscountService.calculate(999);
        Decimal atLimit = DiscountService.calculate(1000);
        Test.stopTest();
        System.assertEquals(0, below);
        System.assertEquals(100, atLimit);
    }
}
```

---

## 🔷 2. Apex Triggers and Governor Limits

Triggers execute on database events. Before triggers can set values on incoming records. After triggers operate after saving those records, and are useful for related records or other actions. Use `Trigger.new`, `Trigger.oldMap` and context variables only where available.

Bulkification:
- Gather record IDs in a Set.
- Query related records once using IN.
- Process with Maps.
- Perform DML on lists outside loops.

This prevents one query or DML statement per record and reduces the chance of exceeding governor limits. Separate logic into handler classes and consider recursion when updates trigger additional automation.

---

## 🔷 3. Asynchronous Apex

### 🔹 BRIEF NOTES
- Future methods: simple background operations, restricted parameters.
- Queueable: background jobs with structured state and chaining.
- Batch: large sets processed in chunks.
- Scheduled: run Apex according to schedule.

### 🔹 DETAILED NOTES

| Technique | Good use case |
|---|---|
| Queueable | Process a group of independent notifications |
| Batch | Recalculate a large set of records |
| Scheduled | Start a nightly cleanup or aggregation job |
| Future | Simple legacy background task |

A queued operation is not necessarily complete when it is enqueued. Inspect Apex Jobs and debug logs, handle failures, and design repeatable jobs to avoid duplicate updates.

```apex
public class ReviewQueue implements Queueable {
    public void execute(QueueableContext context) {
        System.debug('Review job executing');
    }
}
```

Enqueue in suitable code using `System.enqueueJob(new ReviewQueue());`. Test the queued work with `Test.startTest()`, enqueue the job, and `Test.stopTest()` before asserting results.

### Choosing an asynchronous pattern
- For contact counts, pass a set of Account IDs to a future method and use an aggregate query; explicitly account for accounts with zero contacts.
- Batch Apex implements `Database.Batchable<SObject>` with `start`, `execute`, and `finish`. Each execute scope has its own governor limits; use partial-success DML where appropriate and inspect failures.
- Queueable Apex implements `Queueable` and can carry structured inputs. Clone a contact template for each matching account, collect the records, then perform one insert outside the loop.
- Scheduled Apex implements `Schedulable`; `System.schedule` uses a CRON expression, then `execute` runs at the specified time. A test schedules work between `Test.startTest()` and `Test.stopTest()` and asserts persisted effects.
- Apex Jobs shows async job status; the Apex Flex Queue holds up to 100 batch jobs in Holding status and normally processes them in submission order.

---

## 🔷 FINAL UNDERSTANDING
Test the behavior, bulkify record operations, select the right async technique, and check whether the job actually succeeded.

### References
- [Apex Testing](https://trailhead.salesforce.com/content/learn/modules/apex_testing)
- [Apex Triggers](https://trailhead.salesforce.com/content/learn/modules/apex_triggers)
- [Asynchronous Apex](https://trailhead.salesforce.com/content/learn/modules/asynchronous_apex)
- [Apex Developer Guide](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/)
