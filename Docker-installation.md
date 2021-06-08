Provided another container running clickhouse, called clickhouse-experiments with a 

1. `docker build . --build-arg PG_VERSION=12 -t postgres_clickhouse:latest -f Dockerfile.devel`
2. `docker run --name postgres_clickhouse_1 -d -p5432:5432 -e POSTGRES_AUTH_METHOD=trust -e POSTGRES_PASSWORD=pass postgres_clickhouse`

3. `docker network create my-network`
4. `docker network connect my-network clickhouse-experiments`
5. `docker network connect my-network postgres_clickhouse_1`

6. Configure postgres

```
CREATE EXTENSION clickhouse_fdw;
DROP SERVER IF EXISTS clickhouse_svr CASCADE;
CREATE SERVER clickhouse_svr FOREIGN DATA WRAPPER clickhouse_fdw OPTIONS(dbname 'default', driver 'binary', host 'clickhouse-experiments');
CREATE USER MAPPING FOR CURRENT_USER SERVER clickhouse_svr OPTIONS (user 'default', password '');
IMPORT FOREIGN SCHEMA "benchmark" FROM SERVER clickhouse_svr INTO public;
```