OpenCart structure is split into 2 separate applications. One is the catalog (store front) and admin (administration). Each application structure is based on the Model View Controller (MVC) paradigm and includes a shared library.

## MVC Structure

### Model

The functions for data storing, edited and retrieved. This can be done via a database, file, remote storing etc..

### View

In web based MVC the view is normally where the templates are stored.

### Controller

The bit in the middle where logic is used to choose which models to load and push the data into the view / template.

## File Structure

Each part of MVC is a different type of component so they need to be stored in separate directories.

**Admin**

* **controller/** - admin controller files
* language/
* model/
* view/
* view/image/
* view/stylesheets/
* view/sass/
* view/template/

**Catalog**

* controller/
* language/
* model/
* view/

**System**

* config/
* engine/
* helper/
* library/
* storage/

## Code Structure
Depending on the type of file being 

### Controllers



ControllerDirectoryFilename
 
So for example a blog extension structure maybe

### Models

(Add Content)

### Language

Language files are basically just arrays and are broken into a few different parts.
 
### View

* catalog/controller/
* catalog/language/
* catalog/model/
* admin/view/template

* catalog/controller/
* catalog/language/
* catalog/model/
* catalog/view/theme/template


### Config
(Add Content) 
 
### Library
(Add Content) 

### Helpers
(Add Content) 

## Loading
(Add Content)