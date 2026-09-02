# questions.md

Out-loud recall log. Every Monday: pick 10 at random, answer them **out loud, from memory, no notes**.

Format: question → my answer in my own words → gaps I missed the first time.

---

## Week 1 — JobTrail

### Q1. Why `ddl-auto: validate` and Flyway, instead of `ddl-auto: update`?

**My answer (2 Sep 2026):**

We use `ddl-auto: validate` instead of `ddl-auto: update` because database schema changes should be
controlled by Flyway migrations, not Hibernate.

From a **production-safety** perspective, `update` can automatically modify the database schema based on
entity changes. That's dangerous because an application startup could unexpectedly alter a production
database. With Flyway, schema changes are explicit, versioned migrations that we review and apply
deliberately.

From a **code-review** perspective, a Flyway migration is a file in Git, so another developer can see
exactly what SQL will change in the database, review it, and understand the history of the schema.
With `update`, the schema change is inferred from the Java entities and happens automatically, so
there's no explicit migration script to review.

And one thing `update` **physically cannot do**: it can't reliably express arbitrary data
transformations or complex database operations. For example, if I rename a column and need to transform
the existing data into a new format, that's something I should explicitly write in a migration.
Hibernate's schema update mechanism isn't a replacement for a proper migration system.

So in our project, Flyway owns the schema, and Hibernate validates that the entities match the schema.

**Gaps to close — say these next time:**

- `update` is **additive only**. It adds tables and columns. It never drops a column, never drops a
  table, never narrows a type, never renames. A rename becomes "add the new column, leave the old one
  orphaned forever" — and your data is still in the old column.
- **No data migration at all.** Schema and data are separate problems. Flyway does both; `update` does
  neither on the data side.
- **Repeatability across environments.** Dev, CI, staging and prod all run the same ordered set of
  scripts, so they converge on an identical schema. `update` derives the schema from whatever entity
  code happens to be deployed, so two environments can silently diverge.
- **Audit trail.** Flyway writes `flyway_schema_history` — version, description, checksum, who applied
  it, when, how long it took, success flag. The checksum means an already-applied migration that gets
  edited afterwards will fail the next startup instead of silently drifting.
- **No rollback and no ordering guarantees.** `update` produces whatever DDL Hibernate infers at that
  moment; the exact behaviour varies by dialect and Hibernate version. It is not deterministic.
- **What `validate` buys me.** It turns entity/schema drift into a **startup failure** instead of a
  `column does not exist` error at 2am on the one endpoint nobody tested.

---

## Asked but not yet answered

Write the answer here before looking anything up.

### Q2. Inheritance vs composition — why composition for `StatusHistory` on `Application`?

*(unanswered)*

### Q3. How should the `status` enum be stored in Postgres — text, a native DB enum type, or an integer? And on the Java side, `@Enumerated(EnumType.ORDINAL)` vs `EnumType.STRING` — which is the landmine and why?

Reason it through concretely: what happens to every existing row if I insert a new status **in the
middle** of the Java enum next month?

*(unanswered)*

### Q4. What is inside `flyway_schema_history`, and what is the `checksum` column for?

*(unanswered)*
