# Line Graphs

> Original Documentation: http://www.goat1000.com/svggraph-line.php

## New Features

### break_on_null
`default: false`

#### Description
Allows the line to break (gaps/holes emerge) when there are null values in the dataset.

#### Usage
```php
$settings = array(
  'break_on_null' => true
);

// NULL values in the dataset will break the line.
$values = array(
  array('Dough' => 30, 'Ray' => 50, 'Me' => NULL, 'So' => 25, 'Far' => 45, 'Lard' => 35)
);
```
