---
last_reviewed: 2026-12-16
---

# Why PostgreSQL (including for document-style data)

PostgreSQL is the default database for DC projects.
This applies to relational data and, in most cases, to document-style (JSON) data as well.

## TL;DR

1. **Relational data**: use PostgreSQL.
2. **Document-style data**: use PostgreSQL, storing documents in `JSONB` columns. Consider a dedicated document database only if:
   - your data has no relationships to other entities, and you are confident it never will, **or**
   - you need write throughput or horizontal scaling beyond what a single PostgreSQL primary can handle.
3. **Anything else**: work out your data model and access patterns first, then consult the [comparison table](./README.md).

## Why PostgreSQL by default

- **Reliability**: fully ACID-compliant, so data stays consistent across transactions.
- **Ecosystem**: a mature, active open-source project with extensive documentation and extensions such as [PostGIS](https://postgis.net/) (spatial data) and [pg_partman](https://github.com/pgpartman/pg_partman) (table partitioning).
- **Performance**: [advanced indexing](https://www.postgresql.org/docs/current/indexes.html) and [parallel query](https://www.postgresql.org/docs/current/parallel-query.html) execution handle complex workloads well.
- **Scale**: scales vertically and with read replicas to very large systems, such as [GitLab](https://docs.gitlab.com/development/architecture/). Horizontal write scaling (sharding) is not built in and requires an extension such as [Citus](https://github.com/citusdata/citus).
- **Open source**: uses a [permissive OSI-approved licence](https://www.postgresql.org/about/licence/), unlike [MongoDB](https://www.mongodb.com/legal/licensing/community-edition), whose [SSPL](https://opensource.org/blog/the-sspl-is-not-an-open-source-license) is not OSI-approved.
- **Django**: PostgreSQL has an official Django backend, and Django provides PostgreSQL-specific fields and lookups, including `JSONField` queries.

## Storing documents in PostgreSQL

A [document-oriented database](https://en.wikipedia.org/wiki/Document-oriented_database) stores self-contained, often JSON-like, records whose shape can vary from one record to the next.
Typical examples are webhook payloads, user preferences, catalogue attributes and content metadata.

Such data rarely exists in isolation: a webhook payload belongs to a user, and a catalogue entry belongs to an order.
PostgreSQL lets you keep the flexible part as a document and the relationships as ordinary tables and foreign keys, in the same database.

### JSON vs JSONB

| Type    | Storage                                                     | Use when                                                                      |
| ------- | ----------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `JSONB` | Decomposed binary; key order and whitespace are not kept    | You query, filter, index or aggregate inside the document (the default).      |
| `JSON`  | Exact text of the input, including key order and whitespace | You only store and return the original payload, and must preserve it exactly. |

Binary files such as PDFs or images are not documents in this sense.
Store them in object storage, or in a `bytea` column if they are small, and keep only references and metadata in your tables.

### Indexing and querying

- **Indexing**: `JSONB` supports [GIN indexes](https://www.postgresql.org/docs/current/datatype-json.html#JSON-INDEXING) for key and containment queries. You can also put a B-tree index on a single extracted field, for example `((data->>'email'))`.
- **Querying**: [operators](https://www.postgresql.org/docs/current/functions-json.html) such as `->`, `->>`, `@>` and `?`, together with SQL/JSON path functions such as `jsonb_path_query`, let you filter and aggregate inside documents and join the results to relational tables.
- **Design matters**: performance depends on document shape and on having the right indexes. Fields you filter on often are usually better as regular columns.

### Why one database is better than two

Keeping relational and document data in the same PostgreSQL instance:

- means one system to provision, monitor, back up and secure,
- gives ACID transactions that span both tables and documents,
- avoids duplicating data and keeping two stores in sync,
- allows standard SQL across both structured columns and JSON fields.

Examples:

- Third-party webhook payloads in a `JSONB` column, with foreign keys to the related users or entities.
- User preferences or feature flags as JSON, while the core entities stay normalised.
- Audit trails or enrichment metadata as JSON, joined to relational entities for reporting.

## When a document database is the better fit

A dedicated document database such as MongoDB can be the better choice when:

- write volume is very high and needs to be spread across many nodes (for example real-time event or log ingestion),
- the data is a large number of independent documents that are always read and written whole, with no cross-entity queries.

These situations are uncommon in DC workloads.
The flexibility of a schema-less design also tends to cost more once relationships and cross-entity queries appear, which they usually do.

Benchmarks depend heavily on data shape, configuration and hardware, so treat them as indicative only.
For comparisons, see [Postgres vs Mongo: performance comparison for semi-structured data](https://astordev.github.io/articles/postgres-mongo-performance/), [EnterpriseDB's comparison](https://www.enterprisedb.com/blog/comparison-mongodb-vs-postgresql) and [MinervaDB's joins comparison](https://minervadb.com/mongodb-vs-postgresql-postgres-joins/).

| Feature                | PostgreSQL                                       | MongoDB                                     |
| ---------------------- | ------------------------------------------------ | ------------------------------------------- |
| **Data model**         | Relational and document (`JSONB`)                | Document                                    |
| **Query language**     | SQL with JSON operators and SQL/JSON path        | MongoDB Query Language                      |
| **Schema enforcement** | Strong (types, constraints); flexible in `JSONB` | Flexible (optional schema validation)       |
| **Main index types**   | B-tree, GIN, GiST, BRIN                          | Single, compound, multikey, wildcard        |
| **Horizontal scaling** | Read replicas; sharding through extensions       | Built-in sharding                           |

## Recommendation

Use PostgreSQL for new DC projects, including those with document-style data, which goes in `JSONB` columns.
Choose a different database only for a specific, identified need that PostgreSQL cannot meet, and record that decision in an [architecture decision record](../../adrs/README.md).
