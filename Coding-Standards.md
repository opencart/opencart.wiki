* [File types & encoding](#file-types)
* [PHP tags](#php-tags)
* [Indentation](#indentation)
* [Spacing](#spacing)
* [Whitespace](#whitespace)
* [New lines](#new-lines)
* [File naming](#file-naming)
* [Class & method naming](#class-method-naming)
* [Helper naming](#helper-naming)
* [PHP variable naming](#php-variable-naming)
* [User defined constants](#user-constants)
* [PHP constants](#php-constants)
* [HTML / CSS rules](#html-css)
* [PHP CS Fixer](#cs-fixer)
* [PHPStan](#phpstan)

<a name="file-types" />

## File types & encoding

All PHP files with the exception of view/template files have the extension .php

All view/template files have the extension .twig

Line feeds are handled automatically by Git, the repo is managed using LF. When cloning all line feeds will be converted automatically to your native environment (CRLF for Windows, LF for Mac/Linux).

<a name="php-tags"/>

## PHP Tags

Short PHP opening tags and ASP tags are not supported. The characters should be lowercase.

`<?php`

All PHP files must include a closing tag for versions before 2.0. PHP files in and after 2.0 will no longer have a closing tag.

```
?>
```

<a name="indentation" />

## Indentation

PHP files must be indented using the TAB character. 4 space tabs are not supported.

HTML in template files (.twig) must be indented using 2 spaces, not 4 spaces or TABS. JavaScript must be indented using the TAB character.

<a name="spacing" />

## Spacing

IF, WHILE, FOR etc should have a space before and after the brackets.

###### Correct

```
if () {
```

###### Incorrect

```
if(){
```

ELSE etc should have a space after and before the curly braces

###### Correct

```
} else {
```

###### Incorrect

```
}else{
```

Type casting does NOT have a space before the variable

###### Correct

```
(int)$var
```

###### Incorrect

```
(int) $var
```

Setting a variable should always have a space before and after the equals sign

###### Correct

```
$var = 1;
```
###### Incorrect

```
$var=1;
```

<a name="whitespace" />

## Whitespace

After any code, but before a new line - there should be no white space. The same is true for an empty line.

After the closing PHP tag it is extremely important to remove any white space.

<a name="new-lines" />

## New Lines

Opening curly braces do not go onto a new line, they will always have a space before and be on the same line.

1 True Brace Style (1TBS) ([WIKI](http://en.wikipedia.org/wiki/Indent_style#Variant:_1TBS))

###### Correct

```
if ($my_example == 1) {

class ModelExampleExample extends Model {

public function addExample() {

} else {
```

###### Incorrect

```
if ($my_example == 1)
{

class ModelExampleExample extends Model
{

public function addExample()
{

}
else
{
```

<a name="file-naming"/>

## File naming

All files should be in lower case and words separated by an underscore.

<a name="class-method-naming"/>

## Class & method naming

Class names and method names should be camel case.

###### Correct

```
class ModelExampleExample extends Model

public function addExample()
```

###### Incorrect

```
class model_exampleexample extends Model

public function add_example()
```

A method scope should always be cast.

###### Correct

```
public function addExample()
```

###### Incorrect

```
function addExample()
```

<a name="helper-naming"/>

## PHP Function (helpers) naming

Helper function names should be lower case and an underscore used to separate words.

<a name="php-variable-naming"/>

## PHP variable naming

PHP variables should be lower case and an underscore used to separate words.

###### Correct

```
$var = 123;
$new_var = 12345;
```

###### Incorrect

```
$Var = 123;
$newVar = 12345;
```

<a name="user-constants"/>

## User defined constants

User defined constants are set as upper case.

###### Correct

```
define('MY_VAR', 'My constant string value');
```

###### Incorrect

```
define('my_var', 'My constant string value');
```

<a name="php-constants"/>

## PHP constants

These types of constant (true,false,null) are set as lower case

###### Correct

```
$my_var = true;
```

###### Incorrect

```
$my_var = TRUE;
```

<a name="html-css"/>

## HTML / CSS rules

Class names and id's should be hyphenated and not use an underscore

###### Correct

```
class="my-class"
```
###### Incorrect

```
class="my_class"
```

<a name="cs-fixer"/>

## PHP Coding Standards Fixer

Ensure your code adheres to the project's standards effortlessly by utilizing [PHP Coding Standards Fixer](https://github.com/PHP-CS-Fixer/PHP-CS-Fixer). The provided configuration allows for automatic code formatting.

If your IDE doesn't already integrate with php-cs-fixer, follow these steps to install it as a standalone tool:

```
mkdir -p tools/php-cs-fixer
composer require --working-dir=tools/php-cs-fixer --dev friendsofphp/php-cs-fixer v3.41.1
```

Once installed, use the following command to apply code adjustments and align it with the project's Code Standard:
```
tools/php-cs-fixer/vendor/bin/php-cs-fixer fix -v
```

Integrating php-cs-fixer into your workflow ensures consistent code formatting, streamlining collaboration and maintaining a clean, standardized codebase.

<a name="phpstan"/>

## Static Code Analysis

To preempt common coding mistakes, the code undergoes thorough analysis with the [PHPStan](https://github.com/phpstan/phpstan-src/) code analyzer. If your IDE does not have native integration with PHPStan, you can install it as a standalone tool by following these steps:

```
mkdir -p tools/phpstan
composer require --working-dir=tools/phpstan --dev phpstan/phpstan 1.10.41
```

Once PHPStan is installed, initiate the following command to analyze your code changes and identify any potential issues:
```
tools/phpstan/vendor/bin/phpstan
```
Leveraging PHPStan enhances code quality by detecting errors and inconsistencies early in the development process. This proactive approach aids in maintaining a robust and error-free codebase.