## Start/Stop

```bash
bin/docker/setup
bin/docker/dev
```

Starts `web` + `postgres` in the foreground.

```bash
bin/docker/dev -d
bin/docker/dev -d --build
```

Passes options directly to `docker compose up` for the `web` and `postgres` services.

`bin/docker/setup` handles one-time setup tasks:
- prepare + seed development database
- prepare test database
- clear logs and tempfiles

```bash
docker compose down
```

Stops containers.

## Shell Access

```bash
bin/docker/shell
```

Opens `bash` in the running `web` container.

If `web` is not running, it exits and tells you to start with `bin/docker/dev`.

## Run Checks

```bash
bin/docker/rubocop [paths...]
bin/docker/rspec [path_or_filter]
bin/docker/erb_lint [args...]
bin/docker/prettier [args...]
bin/docker/lint
```

Examples:

```bash
bin/docker/rubocop
bin/docker/rspec
bin/docker/rspec spec/models/recipes_spec.rb
bin/docker/rspec spec/features/recipes/user_filters_favorites_spec.rb
bin/docker/erb_lint
bin/docker/prettier
bin/docker/lint
```

### JavaScript feature tests

The development image includes Chromium and ChromeDriver. Capybara feature
specs marked `js: true` run in headless Chromium; other feature specs use the
default RackTest driver.

On a fresh setup, prepare the databases and compile assets before running the
tests:

```bash
docker compose build web
bin/docker/setup
bin/docker/rails assets:precompile
bin/docker/rspec
```

Rebuild the `web` image after updates to `Dockerfile.dev`. If `web` is already
running, recreate it with `bin/docker/dev -d --build` so the scripts use the
updated image. The browser loads JavaScript dependencies from CDNs, so these
tests require network access to those hosts. GitHub Actions also compiles assets
and runs the JavaScript feature specs as part of the full test suite.

Rails and database shells:

```bash
bin/docker/rails console
bin/docker/psql
```

## Script Reference

- `bin/docker/rubocop` → `bundle exec rubocop --parallel` in `web`
- `bin/docker/rspec` → `RAILS_ENV=test bundle exec rspec` in `web` (passes extra args)
- `bin/docker/erb_lint` → `bundle exec erb_lint --lint-all` in `web`
- `bin/docker/prettier` → runs via temporary Node container (`npx prettier`)
- `bin/docker/lint` → runs RuboCop, ERB lint, and Prettier
- `bin/docker/rails` → runs `./bin/rails` in `web`
- `bin/docker/psql` → runs `psql` in `postgres` against the development DB

## Notes

- `bin/docker/shell` requires `web` to already be running.
- `bin/docker/rubocop`, `bin/docker/rspec`, `bin/docker/erb_lint`, and `bin/docker/rails` use `docker compose exec` when `web` is running, and fall back to one-off containers when it is not.
- `bin/docker/rspec` starts `postgres` if needed and stops it afterward only when this script started it.