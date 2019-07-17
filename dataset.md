# Class \Iaga\Dataset

## Usage example

## Creation

## Methods
| method | return | description |
| ------ | ------ | ----------- |
| `concat(<Iaga\Dataset> $dataset, <Boolean> $force)` | | @todo concat the data from another dataset with `$this` |
| `getCode()` | `<string> Iaga Code` | return the iaga code of the data |
| `getMetadata()` | `<Array> metadata` | return an associative array of metadata extracted from the file |
| `setMetadata(<string> $key, <mixed> $value)` | | Add a metadata named `$key` and with value `$value` |
| `getData()` | `<Array> data` | return the data extracted form the file |
| `addTemporalExtent(<string> $datemin, <string> $datemax)` |    | limits (or extends for char) the data returned to the values between `$datemin` and `$datemax` (`$datemin` and `$datemin` can be `NULL`, else in format iso8601 `YYYY-MM-DD` ...)|
| `removeTemporalExtent()` | | remove the time bounds |
| `toJson()` |` <string>` | return string json of data and metadata ready to display |
| `toXml()` | `<DOMDocument>` | @todo |




 