## MVC Structure

OpenCart structure is split into 2 separate applications. One is the catalog (store front) and the other is the admin. Each application structure is based on the Model View Controller (MVC) paradigm.

### So what does MVC mean?

A bit of simplistic explanation

* Model - Generally where the functions for data storing, edited and retrieved. This can be done via a database lay
* View - In web based MVC the view is normally where the templates are stored.
* Controller - Generally where the data is stored, edited and retrieved.

### File structure

**Admin**

* admin/controller/
* admin/language/
* admin/model/
* admin/view/
 
**Catalog**

* catalog/controller/
* catalog/language/
* catalog/model/
* catalog/view/

### Controllers
(Add Content)
 
### Models
(Add Content)

### Language
(Add Content)
 
### View
(Add Content) 
 
### Loading
(Add Content)

## Extension System

Types of extension

analytics
captcha
dashboard
feed
fraud
module
payment
report
shipping
theme
total

Allowed paths for extension files
 
**Admin**

* admin/controller/extension/
* admin/language/
* admin/model/extension/
* admin/view/image/
* admin/view/javascript/
* admin/view/stylesheet/
* admin/view/template/extension/


**Catalog**

* catalog/controller/extension/
* catalog/language/
* catalog/model/extension/
* catalog/view/javascript/
* catalog/view/theme/


**System**

* system/config/
* system/library/


**Image**

* image/catalog/
 
$this->load->model('extension/event');
$this->load->model('extension/event');
