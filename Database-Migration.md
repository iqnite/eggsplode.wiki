When a new database migration is needed, you can use the `tortoise` tool to manage your migrations. First, you need to initialize the migration environment by running the following command:

```bash
tortoise init
tortoise migrate
```

To create a new migration, run the following command in your terminal:

```bash
tortoise makemigrations
```

After that, you can push the changes to the production server. Eggsplode will automatically detect the changes and apply them to the database.
