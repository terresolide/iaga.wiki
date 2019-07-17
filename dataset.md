# Class \Iaga\Dataset

## Usage example
### Export json
```php
   $dataset = new \Iaga\Dataset('data/iaga_file.dat');
   header('Content-Type: application/json');
   echo $dataset->toJson();
```
### Export xml
```php
   $dataset = new \Iaga\Dataset('data/iaga_file.dat');
   header('Content-Type: application/xml');
   echo $dataset->toXml();
```

### getCode
```php
   $dataset = new \Iaga\Dataset('data/iaga_file.dat');
   $code = $dataset->getCode();
   echo $code;
```
## Creation
### from file path
```php
    $dataset = new \Iaga\Dataset('data/Dst_2019-07-06_2019-07-13_Q.dat');
```
### from url 
You need to active the directvie `allow_url_fopen` in PHP configuration.
For example, you need in `php.ini` file:
```txt
 allow_url_fopen = on
```
and then you can create `\Iaga\Dataset` from url:
```php
    //from http url
    $dataset = new \Iaga\Dataset('https://xxx.com/Dst_2019-07-06_2019-07-13_Q.dat');

    // from ftp url
    $dataset = new \Iaga\Dataset('ftp:://username:password@xxx.com/Dst_2019-07-06_2019-07-13_Q.dat');
```

## Methods
| method | return | description |
| ------ | ------ | ----------- |
| `combine(<Iaga\Dataset> $dataset)` | | @todo combine the data from another dataset (of different code) with this data |
| `concat(<Iaga\Dataset> $dataset, <Boolean> $force)` | | @todo concat the data from another dataset (of same code) with `$this` |
| `getCode()` | `<string> Iaga Code` | return the iaga code of the data |
| `getMetadata()` | `<Array> metadata` | return an associative array of metadata extracted from the file |
| `setMetadata(<string> $key, <mixed> $value)` | | Add a metadata named `$key` and with value `$value` |
| `getData()` | `<Array> data` | return the data extracted form the file |
| `addTemporalExtent(<string> $datemin, <string> $datemax)` |    | limits (or extends for char) the data returned to the values between `$datemin` and `$datemax` (`$datemin` and `$datemin` can be `NULL`, else in format iso8601 `YYYY-MM-DD` ...)|
| `removeTemporalExtent()` | | remove the time bounds |
| `toDOMDocument()` | <DOMDocument>| @todo |
| `toJson()` |` <string>` | return string json of data and metadata ready to display |
| `toXml()` | `<string>` | @todo |




 