

* [Registry](#registry)
* [Loader](#loader)
* [Action](#action)

## Registry

A basic container class with only set and get methods to store library objects.

* `__constuct(string $adaptor, [int $expire = 3600])`
* `get(string $key) : (mixed)` - Gets the cache data by key
* `set(string $key, mixed $value)` - Caches data using a key
* `delete(string $key)` - Deletes the cache by key

There is no need to use the registry class directly with controllers as  is available via the controller and models.

###### Example

`$this->registry->get('cache')->get('products');`

is the same as 

$this->cache->get('products');

$this->registry->get('cache')->get('products');

$this->cache->get('products');
 

#### `Registry::get`

`public static mixed Registry::get ( string $key )`

Description of method

##### Parameters





Parameters | Type | Description
------------ | ------------- | -------------
**$key** |  string | key to get 

##### Returns

(mixed) Returns the number of elements.

#### `set($key, $value)`

Description of method

##### Parameters:

Var | Type | Description
------------ | ------------- | -------------
**$key** |  string | structure to count the elements
**$value** |  mixed | structure to count the elements

##### Returns

(mixed) Returns the number of elements.



## Loader

#### @param mixed[] $items
Array structure to count the elements of.

#### @return int
Returns the number of elements.## Registry

### __constuct

Counts the number of items in the provided array.


#### @param mixed[] $items
Array structure to count the elements of.

#### @return int
Returns the number of elements.

## Action

Action classes are used to load controllers.
