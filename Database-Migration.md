When a new database migration is needed, you can use the `aerich` tool to manage your migrations. First, you need to initialize the migration environment by running the following command:

```bash
aerich init -t eggsplode.strings.tortoise_orm_config
aerich init-db
```

To create a new migration, run the following command in your terminal:

```bash
aerich migrate --name added_x_field
```

After that, you can push the changes to the production server. Eggsplode will automatically detect the changes and apply them to the database.
