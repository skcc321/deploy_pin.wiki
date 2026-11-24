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
