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

### break_minimum
`default: 1`

#### Description
Allows the line to break only after a number of consecutive nulls are present in the dataset.  
`break_on_null` must be `true` for this to work. 

#### Usage
```php
$settings = array(
  'break_on_null' => true,
  'break_minimum' => 2
);

// No line will be drawn between 'Dough' and 'So'.
// A line WILL be drawn between 'So' and 'Lard'.
$values = array(
  array(
    'Dough' => 30,
    'Ray'   => NULL,
    'Me'    => NULL,
    'So'    => 25,
    'Far'   => NULL,
    'Lard'  => 35
  )
);
```
