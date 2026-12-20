# MySQL Notes

Practice SQL scripts for creating and working with a small MySQL database named `startersql`.

## Files

| File | Description |
| --- | --- |
| `01_createusertable.sql` | Creates the `startersql` database and `users` table. |
| `02_insertdata.sql` | Inserts sample records into the `users` table. |
| `03_foreignkey.sql` | Creates the `addresses` table and links it to `users` with a foreign key. |
| `04_addadmin.sql` | Creates the `admin_users` table and inserts sample admins. |
| `05_log_table.sql` | Creates the `user_log` table for log entries. |

## Setup

Run the scripts in numerical order with the MySQL client:

```sql
SOURCE 01_createusertable.sql;
SOURCE 02_insertdata.sql;
SOURCE 03_foreignkey.sql;
SOURCE 04_addadmin.sql;
SOURCE 05_log_table.sql;
```

From a system terminal, the scripts can also be run from this directory:

```bash
mysql -u <username> -p < 01_createusertable.sql
mysql -u <username> -p startersql < 02_insertdata.sql
mysql -u <username> -p startersql < 03_foreignkey.sql
mysql -u <username> -p startersql < 04_addadmin.sql
mysql -u <username> -p startersql < 05_log_table.sql
```

## Database overview

- `users`: application users with personal and salary details.
- `addresses`: postal addresses associated with users. Deleting a user also deletes that user's addresses through `ON DELETE CASCADE`.
- `admin_users`: separate sample records for administrative users.
- `user_log`: log records with a generated timestamp for each entry.

## Prerequisites

- MySQL server
- A MySQL client or SQL-capable editor
- A user account with permission to create databases and tables
