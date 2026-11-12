Welcome to the mame-zefu wiki!

Mame Zefu is a Rails 7 recipe manager for organizing, importing, searching, and archiving recipes.

## Features

- Create, edit, and organize recipes
- Favorite recipes and manage categories
- Import recipes from web URLs using host-specific and schema-based importers
- Python-backed fallback scraping via `recipe-scrapers`
- Export and import recipe archives (JSON + images)
- Authentication with user and admin surfaces

## Tech Stack

- Ruby `3.3.7`
- Rails `7.2`
- PostgreSQL `15+`
- Tailwind CSS (`tailwindcss-rails`)
- RSpec + Capybara for tests
- RuboCop for linting
- Python 3 + `recipe-scrapers` for import fallback

## Prerequisites

Install the following before running locally:

- Ruby `3.3.7`
- Bundler
- PostgreSQL (running on `localhost:5432`)
- Python 3 + `pip`
- Node is **not** required for this app’s default setup

## Quick Start (Local)

1. Install gems:

	```bash
	bundle install
	```

2. Install Python dependencies used by the scraper:

	```bash
	pip install -r requirements.txt
	```

3. Create the expected local Postgres role (if needed):

	```bash
	createuser mame_zefu --pwprompt
	```

	Use `password` to match `config/database.yml`, or update your local config.

4. Set up the app:

	```bash
	bin/setup
	```

5. Start the development processes (Rails + Tailwind watcher):

	```bash
	bin/dev
	```

6. Open the app:

	- http://localhost:3000

## Quick Start (Docker)

Run the app and database with Docker Compose:

```bash
docker compose up --build
```

Then open http://localhost:3000.

The compose stack includes:

- `web`: Rails app via `Dockerfile.dev`
- `postgres`: PostgreSQL `15-alpine`

## Default Development Login

Seed data creates a development account:

- Email: `admin@example.com`
- Password: `password`

If needed, reseed with:

```bash
bin/rails db:seed
```

## Common Commands

- Start dev stack: `bin/dev`
- Prepare database: `bin/rails db:prepare`
- Run tests: `bundle exec rspec`
- Run lint: `bin/rubocop`
- Rails console: `bin/rails console`

## Recipe Import Pipeline

The web import flow uses this sequence:

1. `RecipesController#web_result`
2. `Recipes::Import`
3. Host-specific importer (if available)
4. Python `recipe-scrapers` fallback (`bin/scrape`)
5. JSON schema fallback

Host mappings are configured in `Recipes::Import::RECIPE_CLASSES`.

## Archive Import/Export

Recipe archives are zip files that include:

- `recipes.json`
- Attached image files

Archive handling lives in `lib/recipes/archive.rb` and is exposed through recipe archive routes.

## Application Areas

- Main UI: recipe CRUD, search/import, favorites, image management
- Admin UI: available under `/admin` (Administrate)
- Authorization: Pundit policies in `app/policies`

## Testing

Run the full test suite:

```bash
bundle exec rspec
```

Coverage output is generated in `coverage/`.

For Docker setup and headless browser tests, see [Docker Development](Docker-Development).

## Linting

Run RuboCop:

```bash
bin/rubocop
```

ERB Lint:

```bash
bundle exec erb_lint --lint-all
```

## Project Structure (High-level)

- `app/` – Rails MVC code, policies, views, assets
- `lib/recipes/import/` – Importers and importer base logic
- `lib/recipes/archive.rb` – Archive import/export logic
- `bin/scrape` – Python scraper CLI wrapper
- `db/seeds/` – Development seed data

## Troubleshooting

- **Database auth errors**: verify local Postgres user/password match `config/database.yml`.
- **Import scraping issues**: ensure Python deps are installed (`pip install -r requirements.txt`).
- **Port conflicts**: set `PORT` before running `bin/dev`, e.g. `PORT=3001 bin/dev`.

## Contributing

1. Create a branch from `main`
2. Make focused changes
3. Run tests and lint locally
4. Open a pull request

## License

This project is licensed under the terms in [LICENSE](LICENSE).
