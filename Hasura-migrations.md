# Purpose of this page

We should establish and document a proper workflow to work with migrations in dev, ci/cd, prod environments. This page is intended to discuss questions regarding those questions.

## Initialize migrations

At the root of the repo
```
hasura init --directory database-service --endpoint http://localhost:8080
```
That creates a `database-service` folder containing a `config.yaml` and a `migrations` folder.

## Apply migrations

In the `database-service` folder
```
hasura migrate apply --endpoint http://localhost:8080
```

## Squashing all migrations files into a single one

Following [this blog post](https://blog.hasura.io/resetting-hasura-migrations/),

1. Remove all migrations
```
rm migrations/*
```
2. Reset migration history on the server

2.1 Attach to the postgres server
```
docker exec -it backend-services_postgres_1 psql -U postgres
```

2.2. Truncate migration history
```
TRUNCATE hdb_catalog.schema_migrations;
```

3. Pull schema and metadata from server
```
hasura migrate create "init" --from-server
```
That generates an `sql` and a `yaml` files with the database's structure, **not the data**. 