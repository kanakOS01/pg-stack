# PG Stack
- A complete setup where I use postgres for everything I can. The output is a content processor where user submits content (text, url etc) and asks us to summarize, embed or perform other ops.
- pg-engine — A Postgres-only backend system that implements asynchronous job processing, semantic + full-text search, caching, and flexible data modeling using native database primitives.

---

pg-engine is a backend systems project that investigates how a relational database can act as a unified application substrate. The system is built on a single Postgres instance and deliberately avoids external services such as Redis, Kafka, or dedicated vector databases.

It provides an API for submitting and processing tasks asynchronously. Tasks are persisted in Postgres and executed by a worker system that uses transactional row locking (FOR UPDATE SKIP LOCKED) to safely coordinate concurrent processing without a traditional message broker.

The platform supports dual retrieval modes:

Full-text search using tsvector and GIN indexes for fast keyword queries
Semantic search using pgvector for embedding-based similarity

Flexible data modeling is achieved through JSONB, allowing heterogeneous task inputs and outputs without rigid schemas. A lightweight caching layer is also implemented within Postgres to store derived results and reduce repeated computation.

The project emphasizes:

transactional integrity over eventual consistency
reduced infrastructure complexity
explicit handling of tradeoffs such as queue scalability, cache invalidation, and indexing overhead

pg-engine is not intended to replace specialized systems at scale, but to demonstrate how far Postgres can be extended as a general-purpose backend platform.

---

## PG as a Database

## PG as a Message Queue

## PG as a Cache

## PG as a Vector Database

## PG as a Search Engine

## PG as a Cron

## PG as a NoSQL Database

## PG as a Rate Limiter

## Dummy PR Feature
This is a placeholder line added for testing pull request workflow.
