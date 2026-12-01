# Directus 12

    docker compose up -d

- App / API: http://localhost:8084
- Login: `admin@example.com` / `Admin1234!`

Directus bootstraps its own schema on first boot; there is no installer.

## Notes
- PostGIS v18 is used instead of plain Postgres so geometry fields work out of the box.
- Redis v8 is wired up for caching and for multi-container websocket/pubsub support.
- Host-mounted folders: `./uploads` (files), `./extensions`, `./templates`.
- Change `SECRET` before using this anywhere but locally.
- Reset everything: `docker compose down -v && rm -rf uploads/* `
