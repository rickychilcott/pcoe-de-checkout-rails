# PCOE-DE Checkout

Rails app for tracking equipment checkouts: items, customers, locations, and
checkout/return history. Includes a homegrown admin (Bravo) at `/bravo`.

## Stack

* Ruby (see `.ruby-version`) / Rails 8.1
* SQLite (via `solid_queue` for jobs, `solid_errors` for error tracking)
* Tailwind CSS via `tailwindcss-rails` (no Node/npm required)
* Devise + Pundit for auth/authorization
* Hotwire (Turbo + Stimulus), Phlex for some views

## Setup

```
bin/setup
```

Installs gems, prepares the database, clears logs/tmp, restarts the server.

## Running it

```
bin/dev
```

Runs the Rails server and the Tailwind watcher (see `Procfile.dev`).

## Tests

This project uses **RSpec**.

```
bundle exec rspec                          # full suite
bundle exec rspec spec/models/item_spec.rb # single file
bundle exec rake                           # default task, also runs specs
```

## Other useful bin scripts

* `bin/jobs` – solid_queue worker CLI
* `bin/backup-database` – back up the SQLite database
* `bin/standardrb`, `bin/brakeman`, `bin/i18n-tasks` – linting/security/i18n checks
