* [Registry](#registry)
* [Loader](#loader)
* [Action](#action)

## Registry

A basic container class with only set and get methods to store library objects.

### Properties

* `$data` - Storage

### Methods

* `get(string $key)`
Gets the cache data by key

##### Returns

(object) - returns the stored library objects

* `set(string $key, object $value)` - Caches data using a key
* `has(string $key)` - Deletes the cache by key

Gets the cache data by key

##### Parameters

* `string $key` - Required


##### Returns

(object) - returns the stored library objects








There is no need to use the registry class directly with controllers as is available via the controller and models.

###### Example

`$this->registry->get('cache')->get('products');`

is the same as 

`$this->cache->get('products');`

`$this->registry->get('cache')->get('products');`

`$this->cache->get('products');`


## Loader

* `__construct(string $registry)` - Gets the cache data by key
* `controller(string $key, object $value)` - Caches data using a key
* `model(string $key)` - Deletes the cache by key
* `view(string $key)` - Deletes the cache by key
* `library(string $key)` - Deletes the cache by key
* `helper(string $key)` - Deletes the cache by key
* `config(string $key)` - Deletes the cache by key
* `language(string $key)` - Deletes the cache by key

The loader class is for loading the different components of the OpenCart framework.




## Action

Action classes are used to load controllers.

`return new Action('common/home');`
