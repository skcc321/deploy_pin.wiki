# DeployPin Wiki

DeployPin runs one-off and recurring tasks around your deployments (data backfills, cache warm-ups, cleanups) in a defined order, once per task, with database timeouts and resumable progress. Tasks are plain Ruby files in your repository, and DeployPin remembers which ones have already run.

The [README](https://github.com/skcc321/deploy_pin#readme) is the main documentation and is kept up to date with each release. This wiki holds upgrade guides.

## Documentation

- [Requirements](https://github.com/skcc321/deploy_pin#requirements): Ruby ≥ 3.1; Rails ≥ 7.2 (optional), or ActiveSupport ≥ 7.2 without Rails
- [Installation](https://github.com/skcc321/deploy_pin#installation), with Rails or [without Rails](https://github.com/skcc321/deploy_pin#without-rails)
- [Quick start](https://github.com/skcc321/deploy_pin#quick-start)
- [How it works](https://github.com/skcc321/deploy_pin#how-it-works): task files, groups and ordering, selecting tasks
- [Commands](https://github.com/skcc321/deploy_pin#commands)
- [Hooking into your deploy](https://github.com/skcc321/deploy_pin#hooking-into-your-deploy): Heroku, Capistrano, Kamal
- [Features in depth](https://github.com/skcc321/deploy_pin#features-in-depth): statement timeouts, parallel, resumable and recurring tasks, deployment state, storage, testing tasks
- [Configuration reference](https://github.com/skcc321/deploy_pin#configuration-reference)
- [API docs](https://rubydoc.info/gems/deploy_pin) and [CHANGELOG](https://github.com/skcc321/deploy_pin/blob/master/CHANGELOG.md)

## Upgrade guides

- [Upgrading to 2.0](https://github.com/skcc321/deploy_pin/wiki/Upgrading-to-2.0): from 1.x. Requires Rails or ActiveSupport 7.2+.
- [Upgrading from versions before 1.7](https://github.com/skcc321/deploy_pin/wiki/upgrade-from---1.6-to-1.7-guide): adds the columns for resumable tasks to the `deploy_pins` table.

If you are on a version before 1.7, follow the 1.7 guide first, then the 2.0 guide.

Page: Upgrading to 2.0 (new page; GitHub turns this title into the address Upgrading-to-2.0, which the Home links expect)

### Upgrading from `deploy_pin` 1.x to 2.0

If you are on a version before 1.7, follow the [1.7 upgrade guide](https://github.com/skcc321/deploy_pin/wiki/upgrade-from---1.6-to-1.7-guide) first. No database migration is needed to go from 1.7+ to 2.0.

## 1. Check the requirements

| | 2.x |
|---|---|
| Ruby | ≥ 3.1 |
| Rails | ≥ 7.2, < 9, or no Rails (ActiveSupport ≥ 7.2) |

Rails 7.0 and 7.1 are end-of-life. Apps on them should stay on deploy_pin 1.10:

```ruby
gem 'deploy_pin', '~> 1.10'
```

## 2. Update the gem

```bash
bundle update deploy_pin
```

deploy_pin no longer depends on `rails`, but on `activesupport`, `thor` and `rake`. Rails apps already have them. If your app relied on deploy_pin to pull in `rails`, add `rails` to your Gemfile.

Rails apps need no other changes: the engine still loads the rake tasks, and `rails g deploy_pin:install`, `task` and `upgrade` work as before.

## 3. Review behaviour changes

These are bug fixes, but they can change what your deploy does:

- **MariaDB statement timeouts are now correct.** `max_statement_time` was set 1000 times too long. Tasks on MariaDB that took longer than `statement_timeout` without failing before will now time out. Check your `statement_timeout`, or use `DeployPin::Database.execute_with_timeout` for long tasks.
- **All rake arguments are read.** Arguments after the first comma used to be ignored, so `rake 'deploy_pin:run[I, !20190401135040]'` ran all of group I. Now each selector applies. Review the arguments in your deploy scripts.
- **One-off tasks with the same identifier stop the run** (2.0.1). `run`, `list`, `short_list` and `mark_done` raise an error naming both files. Before, the second task was silently skipped once the first was done. Give the task that hasn't run yet a new identifier.
- **Task code is kept as written** (2.0.1). Comments and blank lines, e.g. inside heredocs, are no longer removed, and header lines are read only from the header at the top of the file.
- **`parallel_*` passes Parallel options through** (2.0.1). `in_threads:`, `in_processes:` and other options given next to `timeout:` were dropped before.
- **Recurring tasks need an integer `--identifier`** (2.0.1). The generator writes nothing without one; tasks it created without one were skipped.

## 4. Optional: use DeployPin without Rails

2.0 adds support for plain Ruby apps (Sinatra, Hanami, Roda, scripts): the `deploy_pin` command for the generators, and `DeployPin.load_tasks` for the rake tasks. See [Without Rails](https://github.com/skcc321/deploy_pin#without-rails) in the README.

`storage` also accepts a record class of your own, e.g. a Sequel or ROM model. See [Storage](https://github.com/skcc321/deploy_pin#storage).

See the [CHANGELOG](https://github.com/skcc321/deploy_pin/blob/master/CHANGELOG.md) for the full list of changes.

Page: upgrade from 1.6 to 1.7 guide (edit the existing page and keep its title, so its address and links to it stay the same)

### Upgrading from `deploy_pin` < 1.7

Version 1.7 added resumable tasks, which store progress in new columns of the `deploy_pins` table. If your `deploy_pins` table was created by a version older than 1.7, add those columns before running any tasks:

1. **Generate the upgrade migration:**

   ```bash
   rails g deploy_pin:upgrade
   ```

   Without Rails (deploy_pin 2.0+), use `bundle exec deploy_pin upgrade` instead.

   The migration adds the columns for resumable tasks and marks the existing records done, so tasks that already ran are not run again.

2. **Apply the migration** before running any deployment tasks:

   ```bash
   rails db:migrate
   ```

   If you skip this step, tasks that already ran may run again.

### Notes

- The migration cannot be rolled back. It raises `ActiveRecord::IrreversibleMigration`, because a rollback would remove the columns and the task state stored in them.
- Since 2.0.1, the migration changes nothing on a table created by 1.7 or later: it only marks records done when it adds `completed_at` to a pre-1.7 table. On earlier versions, run it only on pre-1.7 tables.
- Mongoid storage (1.9+) has no `deploy_pins` table and doesn't need this migration.

After this, see [Upgrading to 2.0](https://github.com/skcc321/deploy_pin/wiki/Upgrading-to-2.0) if you are moving to 2.x.