
***

  # **REFERENCE**

## Connecting

```php
// Class
new Mysql\mop();

```

> **Argument:** support 3 or 4 arguments.(counting from 0 position)

> **Argument type:** All string.

> **Argument order:** Database address, Database username, Database password, Database name, driver(optional) pdo or mysqli.

> **Documentation:** [Connection](https://github.com/Bringittocode/mop/wiki/usage#connecting).

> **Usage:**

```php
//connect using default setting in mopconfig.php
$firstconnection = new Mysql\mop($DB_ADDRESS,$DB_USER,$DB_PASS,$DB_NAME);
    
// OR connect to pdo
$firstconnection = new Mysql\mop($DB_ADDRESS,$DB_USER,$DB_PASS,$DB_NAME,'pdo');
    
//OR connect to mysqli
$firstconnection = new Mysql\mop($DB_ADDRESS,$DB_USER,$DB_PASS,$DB_NAME,'mysqli');
```

## Query

```php
//method
->query();
```

> **Argument:** support 1 argument.

> **Argument type:** string.

> **Argument order:** QUERY.

> **Support:** MYSQLI and PDO connection.

> **Documentation:** [Query](https://github.com/Bringittocode/mop/wiki/usage#query).

> **Usage:**

```php
//query
$query = "SELECT ....";
$firstconnection->query($query);
    
// query with parameter
$query = "SELECT .... WHERE name = ? OR ?";
$firstconnection->query($query);
```

## Bind parameter
```php
// Method
->param()
```
> **Argument:** mysqli or pdo bind param argument.

> **Argument type:** mysqli or pdo bind param type.

> **Argument order:** mysqli or pdo bind param order.

> **Support:** MYSQLI and PDO connection.

> **Documentation:** [Bind parameter](https://github.com/Bringittocode/mop/wiki/usage#bind-parameter).

> **Usage:**

```php
//if connection is by mysqli
$name = 'my name';
$name2 = 'second';
$firstconnection->param('ss',$name,$name2)
    
//if connection is by pdo (named parameter)
$name = 'my name';
$id = 5;
$firstconnection->param(:id,$id);
$firstconnection->param(:name,$name);
    
//if connection is by pdo (unnamed parameter)
$name = 'my name';
$id = 5;
$firstconnection->param(1,$id);
$firstconnection->param(2,$name);
```

## Run query

```php
// Method
->run()
```
> **Argument:** none.

> **Argument type:** none.

> **Argument order:** none.

> **Support:** MYSQLI and PDO connection.

> **Documentation:** [RUN](https://github.com/Bringittocode/mop/wiki/usage#run-a-query).

> **Usage:**

```php
//use it after you've use query() or param() method
$firstconnection->run();
```

## Advance Bind parameter

```php
// Method
->run_all()
```
> **Argument:** support 1 argument.

> **Argument type:** array or object.

> **Argument order:** parameter order.

> **Support:** PDO connection only.

> **Documentation:** [Array binding](https://github.com/Bringittocode/mop/wiki/usage#array-binding), [Object binding](https://github.com/Bringittocode/mop/wiki/usage#object-binding)

> **Usage:**

```php
//Bind param and run directly without passing through param() method, also support associative array
// Check documentation for more
$arrayname = array('my name','second');
$firstconnection->run_all($arrayname);
    
// Also support object, check documentation for more.
$objectname = names() //object is reture
$firstconnection->run_all($objectname);
    
```


## Add new query

```php
// Method
->add_query()
```
> **Argument:** support 1 argument.

> **Argument type:** string.

> **Argument order:** QUERY.

> **Support:** MYSQLI and PDO connection.

> **Documentation:** [Add query](https://github.com/Bringittocode/mop/wiki/usage#add-query).

> **Usage:**

```php
//Add query to your previous query and get result immediately
$query = "SELECT....";
$firstconnection->add_query($query);
       
```


## Get column

```php
// Method
->get_column()
```
> **Argument:** support 1 argument.

> **Argument type:** string or integer.

> **Argument order:** COLUMN NAME OR COLUMN INDEX.

> **Support:** MYSQLI and PDO connection.

> **Documentation:** [Get column](https://github.com/Bringittocode/mop/wiki/usage#get-column).

> **Usage:**

```php
//Get any column either by it's name or index
$name = 'name';
$index = 3;
$firstconnection->get_column($name); //array is return
$firstconnection->get_column($index); //array is return
       
```

## Reconnect

```php
// Method
->reconnect()
```
> **Argument:** no argument.

> **Support:** MYSQLI and PDO connection.

> **Documentation:** [Reconnect](https://github.com/Bringittocode/mop/wiki/usage#reconnect).

> **Usage:**
```php
$firstconnection->reconnect();
       
```
Connection will be close and reconnect.


## Change database

```php
// Method
->change_db()
```
> **Argument:** support 1 argument.

> **Argument type:** string.

> **Argument order:** DATABASE NAME.

> **Support:** MYSQLI and PDO connection.

> **Documentation:** [change database](https://github.com/Bringittocode/mop/wiki/usage#change-database).

> **Usage:**

```php
//When changing database information, connection automatically close.
$firstconnection->change_db('new database name');
$firstconnection->reconnect();
//You can change multiple information before reconnecting
```

## Change host

```php
// Method
->change_host()
```
> **Argument:** support 1 argument.

> **Argument type:** string.

> **Argument order:** HOST NAME.

> **Support:** MYSQLI and PDO connection.

> **Documentation:** [change host](https://github.com/Bringittocode/mop/wiki/usage#change-host).

> **Usage:**

```php
//When changing database information, connection automatically close.
$firstconnection->change_host('new host name');
$firstconnection->reconnect();
//You can change multiple information before reconnecting
```

## Change password

```php
// Method
->change_password()
```
> **Argument:** support 1 argument.

> **Argument type:** string.

> **Argument order:** PASSWORD.

> **Support:** MYSQLI and PDO connection.

> **Documentation:** [change password](https://github.com/Bringittocode/mop/wiki/usage#change-password).

> **Usage:**

```php
//When changing database information, connection automatically close.
$firstconnection->change_password('new password');
$firstconnection->reconnect();
//You can change multiple information before reconnecting 
```

## Change username

```php
// Method
->change_username()
```
> **Argument:** support 1 argument.

> **Argument type:** string.

> **Argument order:** USERNAME.

> **Support:** MYSQLI and PDO connection.

> **Documentation:** [change username](https://github.com/Bringittocode/mop/wiki/usage#change-username).

> **Usage:**

```php
//When changing database information, connection automatically close.
$firstconnection->change_db('new username');
$firstconnection->reconnect();
//You can change multiple information before reconnecting
```

## Change all information

```php
// Method
->change_all()
```
> **Argument:** support 4 argument.

> **Argument type:** string.

> **Argument order:** HOST NAME, USERNAME, PASSWORD, DATABASE NAME.

> **Support:** MYSQLI and PDO connection.

> **Documentation:** [change all information](https://github.com/Bringittocode/mop/wiki/usage#change-all).

> **Usage:**

```php
//When changing database information, connection automatically close.
$firstconnection->change_all('new host name', 'new username', 'new password', 'database name');
$firstconnection->reconnect();
//You can change multiple information before reconnecting 
```

## Multiple query

```php
// Method
->multi_query()
```
> **Argument:** support 1 argument.

> **Argument type:** string.

> **Argument order:** ALL QUERY.

> **Support:** MYSQLI and PDO connection.

> **Documentation:** [Multi query](https://github.com/Bringittocode/mop/wiki/usage#multi-query).

> **Usage:**

```php
//Run multiple query at once
$query = "SELECT...;SELECT...;INSERT...;UPDATE...";
$firstconnection->multi_query($query);
       
```

## Multiple query - get column

```php
// Method
->multi_get_column()
```
> **Argument:** support 2 argument.

> **Argument type:** integer, string or integer.

> **Argument order:** QUERY INDEX, COLUMN INDEX.

> **Support:** MYSQLI and PDO connection.

> **Documentation:** [Multiple query Get column](https://github.com/Bringittocode/mop/wiki/usage#multi-get-column).

> **Usage:**

```php
//Get any column either by it's name or index in multi query
$name = 'name';
$index = 3;
$queryIndex = 1; // Query index in multi_query() method
$firstconnection->multi_get_column($queryIndex,$name);
$firstconnection->multi_get_column($queryIndex,$index);
       
```

## Multiple query - get result as csv

```php
// Method
->multi_csv()
```
> **Argument:** support 1 argument.

> **Argument type:** integer.

> **Argument order:** QUERY INDEX.

> **Support:** MYSQLI and PDO connection.

> **Documentation:** [multi csv](https://github.com/Bringittocode/mop/wiki/usage#multi-csv).

> **Usage:**

```php
//Get any result as csv
$queryIndex = 0;
$firstconnection->multi_csv($queryIndex);
       
```

## Multiple query - get result as csv with header row

```php
// Method
->multi_csv_header()
```
> **Argument:** support 1 argument.

> **Argument type:** integer.

> **Argument order:** QUERY INDEX.

> **Support:** MYSQLI and PDO connection.

> **Documentation:** [multi csv with header](https://github.com/Bringittocode/mop/wiki/usage#multi-csv-header).

> **Usage:**

```php
//Get any result as csv with header row
$queryIndex = 0;
$firstconnection->multi_csv_header($queryIndex);
       
```

## Multiple query - get result header row

```php
// Method
->multi_header_row()
```
> **Argument:** support 1 argument.

> **Argument type:** integer.

> **Argument order:** QUERY INDEX.

> **Support:** MYSQLI and PDO connection only.

> **Documentation:** [multi header row](https://github.com/Bringittocode/mop/wiki/usage#multi-header-row).

> **Usage:**

```php
//Get any result as csv with header row
$query = "SELECT...;INSERT...;UPDATE...";
$firstconnection->multi_query($query);
$queryIndex = 0;
$firstconnection->multi_header_row($queryIndex);
       
```

## Multiple query - get last insert Id

```php
// method
->multi_insert_id()
```
> **Argument:** support 1 argument.

> **Argument type:** integer.

> **Argument order:** QUERY INDEX.

> **Support:** MYSQLI and PDO connection.

> **Documentation:** [Multi insert id](https://github.com/Bringittocode/mop/wiki/usage#multi-insert-id).

> **Usage:**

```php
//get last insert id of any insert statement in multi query
$query = "SELECT...;INSERT...;UPDATE...";
$firstconnection->multi_query($query);
$firstconnection->multi_insert_id(1);
       
```

## Multiple query - get number of affected or selected

```php
// method
->multi_num_of_rows()
```
> **Argument:** support 1 argument.

> **Argument type:** integer.

> **Argument order:** QUERY INDEX.

> **Support:** MYSQLI and PDO connection.

> **Documentation:** [Multi num of rows](https://github.com/Bringittocode/mop/wiki/usage#multi-num-of-rows).

> **Usage:**

```php
//get number of affected or selected rows
$query = "SELECT...;INSERT...;UPDATE...";
$firstconnection->multi_query($query);
$firstconnection->multi_num_of_rows(0);
       
```

## Display error

```php
// Method
->display_error()
```
> **Argument:** 1 argument.

> **Argument type:** boolean.

> **Support:** MYSQLI and PDO connection.

> **Documentation:** [display error](https://github.com/Bringittocode/mop/wiki/usage#display-error).

> **Usage:**

```php
//offing displaying of error
$firstconnection->display_error(false);
       
```

## Driver

```php
// Method
->driver()
```
> **Argument:** 1 argument.

> **Argument type:** string.

> **Argument option:** MYSQLI or PDO.

> **Support:** MYSQLI and PDO connection.

> **Documentation:** [display](https://github.com/Bringittocode/mop/wiki/usage#driver).

> **Usage:**

```php
//offing displaying of error
$firstconnection->driver('PDO');
       
```

## Free results

```php
// Method
->free_results()
```
> **Argument:** no argument.

> **Support:** MYSQLI and PDO connection.

> **Documentation:** [free results](https://github.com/Bringittocode/mop/wiki/usage#free-results).

> **Usage:**

```php

$firstconnection->free_results();
       
```


## Log warning

```php
// Method
->log_warning()
```
> **Argument:** support 1 argument.

> **Argument type:** boolean.

> **Argument order:** none.

> **Support:** MYSQLI connection only.

> **Documentation:** [log warning](https://github.com/Bringittocode/mop/wiki/usage#log-warning).

> **Usage:**

```php
//Change the state of log warning on the run
$firstconnection->log_warning(true);
       
```

## Close connection

```php
// Method
->close()
```
> **Argument:** none.

> **Argument type:** none.

> **Argument order:** none.

> **Support:** MYSQLI  and PDO connection.

> **Documentation:** [close connection](https://github.com/Bringittocode/mop/wiki/usage#close).

> **Usage:**

```php
//Close the connection for either mysqli or pdo connection
$firstconnection->close();
       
```

***

***

## Get column as csv

```php
// property
->csv
```
> **Type:** string.

> **Support:** MYSQLI and PDO connection.

> **Documentation:** [csv](https://github.com/Bringittocode/mop/wiki/usage#csv).

> **Usage:**

```php
//Get any result as csv, null if no result
$firstconnection->csv;
       
```

## import csv

```php
// method
->import_csv();
```
> **Argument:** 5.

> **Support:** MYSQLI and PDO connection.

> **Argument order:** IS_STRING, CSV FILE OR STING, TABLE NAME, COLUMN ORDER (optional), HAS HEADER (optional).

> **Documentation:** [import csv](https://github.com/Bringittocode/mop/wiki/usage#import-csv).

> **Usage:**

```php
//import data using csv
$column_order = array('id', 'name')
$firstconnection->import_csv(false, 'path/to/csv/file', 'table_name', $column_order, false);
       
```

## import csv settings

```php

->import_csv_settings();
```
> **Argument:** 3.

> **Support:** MYSQLI and PDO connection.

> **Argument order:** INSERT TYPE, SEPERATOR, ENCLOSURE.

> **Documentation:** [import csv settings](https://github.com/Bringittocode/mop/wiki/usage#import-csv-settings).

> **Usage:**
```php
// set import csv settings
$firstconnection->import_csv_settings('update', ',', '"');
       
```

## import csv num of rows

```php
//property
->import_csv_num_of_rows;
```
> **Support:** MYSQLI and PDO connection.

> **Documentation:** [import csv number of rows](https://github.com/Bringittocode/mop/wiki/usage#import-csv-num-of-rows).

> **Usage:**
```php
// get number of affected row
$firstconnection->import_csv_num_of_rows;
       
```

## Multiple query - get all result as csv

```php
// property
->multi_csv
```
> **Type:** array.

> **Support:** MYSQLI  and PDO connection.

> **Documentation:** [Multi csv](https://github.com/Bringittocode/mop/wiki/usage#multi-csv).

> **Usage:**

```php
//Get the header row of query index
$query = "SELECT...;INSERT...;UPDATE...";
$firstconnection->multi_query($query);
$firstconnection->multi_csv;
     
```

## Get column as csv with header

```php
// property
->csv_header
```
> **Type:** string.

> **Support:** MYSQLI and PDO connection.

> **Documentation:** [csv header](https://github.com/Bringittocode/mop/wiki/usage#csv-header).

> **Usage:**

```php
//Get any result as csv with header, null if no result
$firstconnection->csv_header;
       
```

## Multiple query - get all result as csv with header

```php
// property
->multi_csv_header
```
> **Type:** array.

> **Support:** MYSQLI  and PDO connection.

> **Documentation:** [Multi csv header](https://github.com/Bringittocode/mop/wiki/usage#multi-csv-header).

> **Usage:**

```php
//Get the header row of query index
$query = "SELECT...;INSERT...;UPDATE...";
$firstconnection->multi_query($query);
$firstconnection->multi_csv_header;
     
```

## Get all header row

```php
// property
->header_row
```
> **Type:** array.

> **Support:** MYSQL and PDO connection.

> **Documentation:** [header row](https://github.com/Bringittocode/mop/wiki/usage#header-row).

> **Usage:**

```php
//Get any header row result, null if no result
$firstconnection->header_row;
       
```

## Multiple query - get all result header row

```php
// property
->multi_header_row
```
> **Type:** array.

> **Support:** MYSQLI  and PDO connection.

> **Documentation:** [Multi header row](https://github.com/Bringittocode/mop/wiki/usage#multi-header-row-all).

> **Usage:**

```php
//Get the header row of query index
$query = "SELECT...;INSERT...;UPDATE...";
$firstconnection->multi_query($query);
$firstconnection->multi_header_row;
     
```

## Get error

```php
// property
->error
```
> **Type:** boolean.

> **Support:** MYSQLI and PDO connection.

> **Documentation:** [error](https://github.com/Bringittocode/mop/wiki/usage#error).

> **Usage:**

```php
//check if there is any error 
$firstconnection->error;
       
```

## Get error message

```php
// property
->error_message
```
> **Type:** string.

> **Support:** MYSQLI and PDO connection.

> **Documentation:** [error message](https://github.com/Bringittocode/mop/wiki/usage#error-message).

> **Usage:**

```php
//It return an error message if there is any 
$firstconnection->error_message;
       
```

## Get warning

```php
// property
->warning
```
> **Type:** boolean.

> **Support:** MYSQLI connection only and is NOT supported by multi query.

> **Documentation:** [warning](https://github.com/Bringittocode/mop/wiki/usage#warning).

> **Usage:**

```php
//check if there is any warning
$firstconnection->warning;
       
```

## Get warning number

```php
// property
->num_of_warnings
```
> **Type:** Integer.

> **Support:** MYSQLI connection only and NOT supported by multi query.

> **Documentation:** [warning error number](https://github.com/Bringittocode/mop/wiki/usage#warning).

> **Usage:**

```php
//Get number of warnings that occur
$firstconnection->num_of_warnings;
       
```

## Get warning error number

```php
// property
->warning_errno
```
> **Type:** array.

> **Support:** MYSQLI connection only and NOT supported by multi query.

> **Documentation:** [warning error number](https://github.com/Bringittocode/mop/wiki/usage#warning).

> **Usage:**

```php
//Get warning error number if there is any
//loop through to get all number
$firstconnection->warning_errno;
       
```

## Get warning message

```php
// property
->warning_message
```
> **Type:** array.

> **Support:** MYSQLI connection only and NOT supported by multi query.

> **Documentation:** [warning message](https://github.com/Bringittocode/mop/wiki/usage#warning).

> **Usage:**

```php
//Get warning message of any query that has warning
//loop through to get all message
$firstconnection->warning_message;
       
```

## Get warning sql state

```php
// property
->warning_sqlstate
```
> **Type:** array.

> **Support:** MYSQLI connection only and NOT supported by multi query.

> **Documentation:** [warning sqlstate](https://github.com/Bringittocode/mop/wiki/usage#warning).

> **Usage:**

```php
//Get warning sql state of any query that has warning
//loop through to get all state
$firstconnection->warning_sqlstate;
       
```

## Get number of rows

```php
// property
->num_of_rows
```
> **Type:** Integer.

> **Support:** MYSQLI and PDO connection.

> **Documentation:** [Number of rows](https://github.com/Bringittocode/mop/wiki/usage#number-of-rows).

> **Usage:**

```php
//Get number of affected of selected rows
$firstconnection->num_of_rows;
       
```

## Get last insert Id

```php
// property
->insert_id
```
> **Type:** Integer.

> **Support:** MYSQLI and PDO connection.

> **Documentation:** [Last Insert id](https://github.com/Bringittocode/mop/wiki/usage#last-insert-id).

> **Usage:**

```php
//check if there is any warning 
$firstconnection->insert_id;
       
```

## Perform your query

```php
// property
->connect
```
> **Type:** object.

> **Support:** MYSQLI and PDO connection.

> **Documentation:** [connect](https://github.com/Bringittocode/mop/wiki/usage#connect).

> **Usage:**

```php
//Run your query your way using the connect property 
$newconnect->connect;
       
```

## Procedure inside multiple query


> **Documentation:** [procedure in multi query](https://github.com/Bringittocode/mop/wiki/usage#procedure-in-multiple-query).

***
