

* [Registry](#registry)
* [Loader](#loader)
* [Action](#action)

## Registry

A basic container class with only set and get methods to store library objects.

* `get(string $key) (object)` - Gets the cache data by key
* `set(string $key, object $value)` - Caches data using a key
* `has(string $key)` - Deletes the cache by key

There is no need to use the registry class directly with controllers as is available via the controller and models.

###### Example

`$this->registry->get('cache')->get('products');`

is the same as 

`$this->cache->get('products');`

`$this->registry->get('cache')->get('products');`

`$this->cache->get('products');`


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
