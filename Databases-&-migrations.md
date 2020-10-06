## Multiple databases

By default the framework uses a MySQL database for its 2 tables that are used for authentication. The database connection can be found in the `Databases` folder. The Database connection class needs to implement the Database interface in order for it to work. If you want to create a new database connection you can use the command: `php Framework/Commands/Run.php` then choose `Create` and then `database`. This will generate the following file inside your `Databases` folder:

```php
namespace Databases;

use Framework\Database\DatabaseInterface;

class AnotherMySQL implements DatabaseInterface
{
    public function makeDatabaseConnection() : object
    {
        // some code
    }

    public function getConnectionName() : string
    {
        // some code
    }

    public function connectionError(string $causeOfException) : void
    {
        // some code
    }
}
```

Take a look at the `Databases/MySQL.php` for an example.

To make a connection to the database you will need to make the connection inside the `Web/DBConnections.php` file. Add the following 2 lines here:

```php
$newDatabase = new MySQL();
Database::connect($newDatabase);
```
Now the connection to the database will be made.

## Creating migrations

The frameworks stores migrations inside the `Migrations` folder, take a look. There are already 2 migration files there that include the `users` and `user_sessions` table. These are used for Authentication functionality of the framework but can be changed if needed. If you want to get rid of them, dont forget to set the `authorization` to `false` inside `App/Config.php`. 

Now let's create a new migration. Use the command: `php Framework/Commands/Run.php`, choose `Create`, choose `migration` and fill in your name. After the file is generated find it inside your `Migrations` folder. The up method needs to contain the creation of the table or column. The down method the drop command for this table or column. Here is an example:

```php
public function up(): void
{
    $this->addSql("
                CREATE TABLE `notes` (
                    `id` int(11) NOT NULL AUTO_INCREMENT,
                    `note` varchar(255) NOT NULL,
                    `done` BOOLEAN NOT NULL DEFAULT NULL
                ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
            ");
}

public function down(): void
{
    $this->addSql("DROP TABLE notes");
}
```

## Running migrations

Migrations are always run in order of creation and deleted in descending order of creation this is done with help from the datetime extension behind the name. Columns that are later added need there own migration to overcome needing to reset a table with data. To run a migration run the command: `php Framework/Commands/Run.php`, choose RunMigrations and choose either up or down.










