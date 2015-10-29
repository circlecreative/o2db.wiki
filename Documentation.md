Installation
------------
The best way to install [O2DB](https://packagist.org/packages/o2system/o2db) is to use [Composer](https://getcomposer.org)
```
composer require o2system/o2db:"dev-master"
```

Initialize Database
-------------------
```php
use O2System\DB;

// Without global configuration
$DB = new DB;

// With global configuration
$DB = new DB(array(
    'default' => array(
        'driver'              => 'mysql',
        'dsn'                 => '',
        'hostname'            => 'localhost',
        'port'                => 3306,
        'username'            => 'root',
        'password'            => 'mysql',
        'database'            => 'database_name',
        'charset'             => 'utf8',
        'collate'             => 'utf8_general_ci',
        'prefix'              => '',
        'strict_on'           => FALSE,
        'encrypt'             => FALSE,
        'compress'            => FALSE,
        'buffered'            => FALSE,
        'persistent'          => TRUE,
        'transaction_enabled' => TRUE,
        'debug_enabled'       => TRUE,
        'options'             => array(
            PDO::ATTR_CASE              => PDO::CASE_NATURAL,
            PDO::ATTR_ERRMODE           => PDO::ERRMODE_EXCEPTION,
            PDO::ATTR_ORACLE_NULLS      => PDO::NULL_NATURAL,
            PDO::ATTR_STRINGIFY_FETCHES => FALSE,
            PDO::ATTR_EMULATE_PREPARES  => FALSE
        )
    )
));
```
> $DB will be used as an example variable at this documentation page.

Connecting to Database
----------------------
```php
// Using global configuration
$db =& $DB->connect('default');

// Using dsn
$db =& $DB->connect('mysql://username:password@127.0.0.1/database_name');
```
> $db will be used as an example variable at this documentation page.

Disconnect Connection to Database
---------------------------------
```php
$db->disconnect();
```

Running Query
-------------
The query() function returns a database result object when “read” type queries are run, which you can use to show your results. When “write” type queries are run it simply returns TRUE or FALSE depending on success or failure. When retrieving data you will typically assign the query to your own variable, like this:

```php
$query = $db->query('SELECT * FROM t_members');
```

## Query Result

O2DB by default supports data in json format or serialize format, so if you have data stored in json format or serialize format, the query results are generated automatically transform data into \O2System\DB\Metadata\Result object.

#### Result Objects
This method returns the query result as an array of \O2System\DB\Metadata\Result objects, or an empty array on failure.

```php
// Method 1:
$query->result();

// Method 2:
$query->result_object();

// Example:
foreach($query->result() as $row)
{
    echo $row->name;
}
```

#### Result Arrays
This method returns the query result as an array of array, or an empty array on failure.
```php
// Method 1:
$query->result('array');

// Method 2:
$query->result_array();

// Example
foreach($query->result_array() as $row)
{
   echo $row['name'];
}
```

#### Result Into Object
This method returns the query result as an array of your custom class objects, or an empty array on failure.
```php
class My_Result()
{
   // Magic Setter
   public function ___set($key, $value)
   {
       // You can re-manipulate the value
   }

   // Manual Setter
   public function __set_row( array $row)
   {
       foreach($row as $key => $value)
       {
            // Do the manipulation here
       }
   }
}

$rows = $query->result( new My_Result );
```

## Result Helper Methods
#### num_rows()
The number of rows returned by the query. 

```php
$query->num_rows();
```

#### num_fields()
The number of fields (columns) returned by the query.

```php
$query->num_fields();
```

#### free_result()
It frees the memory associated with the result and deletes the result resource ID. Normally PHP frees its memory automatically at the end of script execution. However, if you are running a lot of queries in a particular script you might want to free the result after each query result has been generated in order to cut down on memory consumption.

```php
$query->free_result();  // The $query result object will no longer be available
```
