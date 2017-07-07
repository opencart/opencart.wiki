The engine is under the system folder and stores all the critical components of the OpenCart framework that allow OpenCart to run. 

* [Registry](#registry)
* [Loader](#loader)
* [Action](#action)

## Registry

A basic container class with only set and get methods to store library objects.

#### `get($key)`

Description of method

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
