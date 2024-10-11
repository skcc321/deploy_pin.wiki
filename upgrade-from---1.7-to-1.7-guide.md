### Upgrading from `deploy_pin` < 1.7

If you're using a version of `deploy_pin` older than 1.7, follow these steps to upgrade:

1. **Generate the Upgrade Migration:**

   To ensure compatibility with version 1.7 or higher, you need to generate a migration file that updates your database. Run the following command:

   ```bash
   rails g deploy_pin:upgrade
   ```

   This command creates a migration file that modifies the `deploy_pins` table to be compatible with the new version.

2. **Apply the Migration:**

   Before running any deployment tasks, it is essential to apply the migration. Failing to do so may result in historical tasks being executed again, which could cause unintended consequences.

   Run the migration with the following command:

   ```bash
   rails db:migrate
   ```

---

Following these steps will ensure a smooth transition to `deploy_pin` version 1.7 and higher, while maintaining the integrity of your historical deployment tasks.

---