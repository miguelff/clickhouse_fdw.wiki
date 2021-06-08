1. `docker build . --build-arg PG_VERSION=12 --build-arg CHECK_CODE=false -t postgres_clickhouse:latest`
2. `docker run --name postgres_clickhouse_1 -d -p5432:5432 postgres_clickhouse`
