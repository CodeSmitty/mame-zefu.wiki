## Start/Stop

```bash
bin/docker/dev
```

Starts `web` + `postgres` in the foreground (builds as needed).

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
bin/docker/run <rubocop|rspec|erb_lint|prettier|all> [args...]
```

Examples:

```bash
bin/docker/run rubocop
bin/docker/run rspec
bin/docker/run rspec spec/models/recipes_spec.rb
bin/docker/run erb_lint
bin/docker/run prettier
bin/docker/run all
```

## Target Reference

- `rubocop` → `bundle exec rubocop --parallel` in `web`
- `rspec` → `RAILS_ENV=test bundle exec rspec` in `web` (passes extra args)
- `erb_lint` → `bundle exec erb_lint --lint-all` in `web`
- `prettier` → runs via temporary Node container (`npx prettier`)
- `all` → `rubocop`, `erb_lint`, `prettier`, `rspec`

## Notes

- `bin/docker/shell` requires `web` to already be running.
- `bin/docker/run` uses `docker compose exec` when `web` is running, and falls back to one-off containers when it is not.
- `bin/docker/run rspec` starts `postgres` if needed and stops it afterward only when this script started it.
- Docker test isolation depends on avoiding a globally forced development `DATABASE_URL` for `web`.