# Analytics

Showcases structured data published to `schema-backed` topics, instantly accessible as **Apache Iceberg** tables

![Alt text](./docs/images/analytics.excalidraw.svg)

## Setup

Copy `.env.example` into `.env` so that you have a local working copy:

```shell
cp .env.example .env
uv sync --all-packages
```

setup `rpk` profile

```shell
rpk profile create local \
-s brokers=localhost:9092 
```

## Run

### Start

```shell
docker compose up
docker compose ps
docker compose down
# remove data
docker compose down -v
```

Create a bucket `tansu` and `warehouse` with `public` policy at: http://localhost:9001/buckets

### Verify

```shell
docker compose exec 'tansu' '/tansu' --help
docker compose exec 'tansu' '/tansu' topic delete 'employee'
# create employee topic with schema/employee.proto
docker compose exec 'tansu' '/tansu' topic create 'employee'
# produce data/persons.json with schema/person.json
docker compose exec 'tansu' '/tansu' cat produce 'employee' 'data/employees.json'
# consume employee topic
docker compose exec 'tansu' '/tansu' cat consume 'employee' --max-wait-time-ms=5000
```

```shell
# list topics
rpk topic list
```

### with python

```shell
#uv run --with jupyter jupyter lab
uv run iceberg_table_scan.py tansu.employee

#uv run example.py
```

## References
- [tansu spark](https://github.com/tansu-io/example-spark)
- [tansu python](https://github.com/tansu-io/example-pyiceberg)