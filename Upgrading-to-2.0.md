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
