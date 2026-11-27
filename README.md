# go-migration

A small Go API example using Gin, GORM and PostgreSQL, with Docker Compose for the database. The app lives in `vox-api1/`.

## Structure

```
vox-api1/
├── main.go             # Gin server on :8080
├── app.env             # database settings (local placeholders)
├── docker-compose.yml  # PostgreSQL for local development
├── initializers/       # config loading and database connection
├── migrate/            # schema migration
└── models/             # GORM models
```

## Endpoints

| Method | Path | Description |
| --- | --- | --- |
| GET | `/api/healthchecker` | health check message |
| GET | `/api/sql` | returns one row from the `users` table |

## Run

```bash
cd vox-api1
docker compose up -d   # start PostgreSQL
go run migrate/migrate.go
go run main.go
```

Edit `app.env` for your own database settings and never commit real credentials.

## Related

[go-preload-api](https://github.com/EmreCogac/go-preload-api) is a sibling example from the same project.

## Status

A learning/prototype project.
