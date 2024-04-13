## Intro

pgsync is a utility to automatically sync data from Postgres to ElasticSearch/Opensearch.

[https://github.com/toluaina/pgsync/tree/main](https://github.com/toluaina/pgsync/tree/main)

## Getting Started

This `docker-compose.yml` file is a good starting point.

- [https://github.com/toluaina/pgsync/blob/main/docker-compose.yml](https://github.com/toluaina/pgsync/blob/main/docker-compose.yml)

It requires:

- Postgres
- ElasticSearch
- Redis

It also requires a "schema configuration". I'm calling it a "schema config", it's really a combination of two files: `schema.json` and `schema.py`.

- `schema.json` -> Define the relationship(s) between tables, as a document structure (i.e. denormalized).
- `schema.py` -> Define the data schema

> NOTE: The `schema.py` contains Python code defining SQLAlchemy schema. It might be only for example purposes. So, watch out.