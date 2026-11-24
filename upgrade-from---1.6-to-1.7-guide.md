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
