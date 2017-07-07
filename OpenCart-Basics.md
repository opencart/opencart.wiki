OpenCart structure is split into 2 separate applications. One is the catalog (store front) and admin (administration). Each application structure is based on the Model View Controller [(MVC) paradigm](https://en.wikipedia.org/wiki/Model-view-controller) and includes a shared library.

* [MVC Structure](#mvc-structure)
* [File Structure](#file-structure)
* [Code Structure](#code-structure)
* [Loading](#Loading)

<a name="mvc-Structure" />

## MVC Structure

MVC is basically the splitting of the data, logic and UI into separate parts to make building applications more structured and easier to manage.

### Model

The functions for data storing, editing and retrieval. This can be done via a database, file, remote storing etc..

### View

In web based MVC the view is normally where the templates are stored.

### Controller

The bit in the middle where logic is used to choose which models to load and push the data into the view / template.

<a name="File-Structure" />

## File Structure

The front and the admin are spit into two separate folders and the shared library folder. 

* admin - Administration Area
* catalog - Store Front
* system - Shared System Files

In the two application directories you will find the controller, model, view and a language folder. This so each of component that makes up the OpenCart application can be easily managed.

### Controllers

* admin/controller/**
* admin/language/
* admin/model/
* admin/view/

* catalog/
* **catalog/controller/**
* catalog/language/
* catalog/model/
* catalog/view/




### Languages

Language directories must be named ISO code in lowercase.

Language|Code|Language|Code|Language|Code|Language|Code

af	Afrikaans		hr	Croatian		el	Greek		pl	Polish		sx	Sutu
sq	Albanian		cs	Czech		gu	Gujurati		pt	Portuguese		sw	Swahili
ar	Arabic (Standard)		da	Danish		ht	Haitian		pt-br	Portuguese (Brazil)		sv	Swedish
ar-dz	Arabic (Algeria)		nl	Dutch (Standard)		he	Hebrew		pa	Punjabi		sv-fi	Swedish (Finland)
ar-bh	Arabic (Bahrain)		nl-be	Dutch (Belgian)		hi	Hindi		pa-in	Punjabi (India)		sv-sv	Swedish (Sweden)
ar-eg	Arabic (Egypt)		en	English		hu	Hungarian		pa-pk	Punjabi (Pakistan)		ta	Tamil
ar-iq	Arabic (Iraq)		en-au	English (Australia)		is	Icelandic		qu	Quechua		tt	Tatar
ar-jo	Arabic (Jordan)		en-bz	English (Belize)		id	Indonesian		rm	Rhaeto-Romanic		te	Teluga
ar-kw	Arabic (Kuwait)		en-ca	English (Canada)		iu	Inuktitut		ro	Romanian		th	Thai
ar-lb	Arabic (Lebanon)		en-ie	English (Ireland)		ga	Irish		ro-mo	Romanian (Moldavia)		tig	Tigre
ar-ly	Arabic (Libya)		en-jm	English (Jamaica)		it	Italian (Standard)		ru	Russian		ts	Tsonga
ar-ma	Arabic (Morocco)		en-nz	English (New Zealand)		it-ch	Italian (Switzerland)		ru-mo	Russian (Moldavia)		tn	Tswana
ar-om	Arabic (Oman)		en-ph	English (Philippines)		ja	Japanese		sz	Sami (Lappish)		tr	Turkish
ar-qa	Arabic (Qatar)		en-za	English (South Africa)		kn	Kannada		sg	Sango		tk	Turkmen
ar-sa	Arabic (Saudi Arabia)		en-tt	English (Trinidad & Tobago)		ks	Kashmiri		sa	Sanskrit		uk	Ukrainian
ar-sy	Arabic (Syria)		en-gb	English (United Kingdom)		kk	Kazakh		sc	Sardinian		hsb	Upper Sorbian
ar-tn	Arabic (Tunisia)		en-us	English (United States)		km	Khmer		gd	Scots Gaelic		ur	Urdu
ar-ae	Arabic (U.A.E.)		en-zw	English (Zimbabwe)		ky	Kirghiz		sd	Sindhi		ve	Venda
ar-ye	Arabic (Yemen)		eo	Esperanto		tlh	Klingon		si	Singhalese		vi	Vietnamese
ar	Aragonese		et	Estonian		ko	Korean		sr	Serbian		vo	Volapuk
hy	Armenian		fo	Faeroese		ko-kp	Korean (North Korea)		sk	Slovak		wa	Walloon
as	Assamese		fa	Farsi		ko-kr	Korean (South Korea)		sl	Slovenian		cy	Welsh
ast	Asturian		fj	Fijian		la	Latin		so	Somani		xh	Xhosa
az	Azerbaijani		fi	Finnish		lv	Latvian		sb	Sorbian		ji	Yiddish
eu	Basque		fr	French (Standard)		lt	Lithuanian		es	Spanish		zu	Zulu
bg	Bulgarian		fr-be	French (Belgium)		lb	Luxembourgish		es-ar	Spanish (Argentina)			
be	Belarusian		fr-ca	French (Canada)		mk	FYRO Macedonian		es-bo	Spanish (Bolivia)			
bn	Bengali		fr-fr	French (France)		ms	Malay		es-cl	Spanish (Chile)			
bs	Bosnian		fr-lu	French (Luxembourg)		ml	Malayalam		es-co	Spanish (Colombia)			
br	Breton		fr-mc	French (Monaco)		mt	Maltese		es-cr	Spanish (Costa Rica)			
bg	Bulgarian		fr-ch	French (Switzerland)		mi	Maori		es-do	Spanish (Dominican Republic)			
my	Burmese		fy	Frisian		mr	Marathi		es-ec	Spanish (Ecuador)			
ca	Catalan		fur	Friulian		mo	Moldavian		es-sv	Spanish (El Salvador)			
ch	Chamorro		gd	Gaelic (Scots)		nv	Navajo		es-gt	Spanish (Guatemala)			
ce	Chechen		gd-ie	Gaelic (Irish)		ng	Ndonga		es-hn	Spanish (Honduras)			
zh	Chinese		gl	Galacian		ne	Nepali		es-mx	Spanish (Mexico)			
zh-hk	Chinese (Hong Kong)		ka	Georgian		no	Norwegian		es-ni	Spanish (Nicaragua)			
zh-cn	Chinese (PRC)		de	German (Standard)		nb	Norwegian (Bokmal)		es-pa	Spanish (Panama)			
zh-sg	Chinese (Singapore)		de-at	German (Austria)		nn	Norwegian (Nynorsk)		es-py	Spanish (Paraguay)			
zh-tw	Chinese (Taiwan)		de-de	German (Germany)		oc	Occitan		es-pe	Spanish (Peru)			
cv	Chuvash		de-li	German (Liechtenstein)		or	Oriya		es-pr	Spanish (Puerto Rico)			
co	Corsican		de-lu	German (Luxembourg)		om	Oromo		es-es	Spanish (Spain)			
cr	Cree		de-ch	German (Switzerland)		fa	Persian		es-uy	Spanish (Uruguay)			
fa-ir	Persian/Iran		es-ve	Spanish (Venezuela)			

### Models

### Views




for the admin 




* language/
* model/
* view/
* view/image/
* view/stylesheets/
* view/sass/
* view/template/

### Store Font

* catalog/
* catalog/controller/
* catalog/language/
* catalog/model/
* catalog/view/



Under the system folder 

* config/
* engine/
* helper/
* library/
* storage/





**Catalog**

**System**



### config

### engine

The engine is under the system folder and stores all the critical components of the OpenCart framework that allow OpenCart to run. 

### helper

### library

### storage

<a name="Code-Structure" />

## Code Structure
Depending on the type of file being 

### Controllers



ControllerDirectoryFilename
 
So for example a blog extension structure maybe

### Models

(Add Content)

### Language

Language files are basically just arrays and are broken into a few different parts.

###### Example:

``<?php
// Heading``
$_['heading_title']      = 'My Heading';

// Text
``$_['text_account']       = 'General ';

// Entry``
$_['entry_firstname']    = 'First Name';
$_['entry_lastname']     = 'Last Name';
$_['entry_email']        = 'E-Mail';
$_['entry_telephone']    = 'Telephone';

// Error
$_['error_exists']       = 'Warning: E-Mail address is already registered!';
$_['error_firstname']    = 'First Name must be between 1 and 32 characters!';
$_['error_lastname']     = 'Last Name must be between 1 and 32 characters!';
$_['error_email']        = 'E-Mail Address does not appear to be valid!';
$_['error_telephone']    = 'Telephone must be between 3 and 32 characters!';
$_['error_custom_field'] = '%s required!';

 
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

<a name="Loading" />

## Loading

Its important to understand about how parts of the OpenCart system are loaded before describing the file structure and coding structure.

### Page Loading

Controllers can be directly called by users visiting the web site and also be accessed via the code using the [loader class](https://github.com/opencart/opencart/wiki/Engine#loader).

The route URL variable in the address bar will need to match up with the path of the controller being called.

###### Example

URL

https://www.yourstore.com/index.php?route=account/login

Path to file

/catalog/controller/account/login.php

***

Path to controller method

###### Example

the last part of the route will either be the file name or the 

So 


### Code Loading

The [loader class](https://github.com/opencart/opencart/wiki/Engine#loader) is used to load the different components of OpenCart. Only the library classes can be auto loaded upon [Object Initialization](http://php.net/manual/en/language.types.object.php).

###### Example Controller load:

`$this->load->controller('directory/filename');`

###### Example Model load:

`$this->load->model('directory/filename');`

Models can be access directory in the code using:

`$this->load->model('directory/filename');`

`$this->load->view('directory/filename');`

`$this->load->helper('directory/filename');`

`$this->load->language('directory/filename');`

`$this->load->config('filename');`

Please refer to the [loader class](https://github.com/opencart/opencart/wiki/Engine#loader) for the class API.
