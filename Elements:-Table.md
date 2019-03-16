# Tables

A PHP class has been created to easily create tables and fetch data from a database using only 4 lines of code!
Here is an example that uses this PHP class:
```php
$table = new \SRTS\Admin\Generator\table();
$table->setDatabase($database);
$table->query("SELECT * FROM Scans");
$table->generate();
```

### First Line
```php
$table = new \SRTS\Admin\Generator\table();
```
This line creates a PHP object variable that will contain a new instance of the table class from the server.
It assigns it to the variable `$table`. You would need to call this line every time you want to clear out a pre exisitng table on your page.
### Second Line
```php
$table->setDatabase($database);
```
This line tells the new instance to connect to the database object variable `$database` and use it throughout the table creation.
### Third Line
```php
$table->query("SELECT * FROM Scans");
```
This line accepts the SQL query `SELECT * FROM Scans` and extracts the data based from the results of the query.
### Forth Line
```php
$table->generate();
```
This is the final line that complies all the data that we gave from lines 1 through 3 generates the table and outputs it in the place where you inserted this line.