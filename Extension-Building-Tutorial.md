Creating a blog CMS within OpenCart.

## 1. DB

Whenever I start building a new application i always start with the DB structure then work around that to create the controllers, models and views. 

###### Blog Table

```
CREATE TABLE `oc_blog` (
  `blog_id` int(11) NOT NULL AUTO_INCREMENT,
  `image` varchar(255) DEFAULT NULL,
  `sort_order` int(3) NOT NULL,
  `status` tinyint(1) NOT NULL,
  PRIMARY KEY (`blog_id`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;
```

###### Blog Description Table

```
CREATE TABLE `oc_blog_description` (
  `blog_id` int(11) NOT NULL AUTO_INCREMENT,
  `language_id` int(11) NOT NULL,
  `title` varchar(64) NOT NULL,
  `description` mediumtext NOT NULL,
  `meta_title` varchar(255) NOT NULL,
  `meta_description` varchar(255) NOT NULL,
  `meta_keyword` varchar(255) NOT NULL,
  PRIMARY KEY (`blog_id`,`language_id`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8 COLLATE=utf8_general_ci;
```
 
Admin
 
Creating the Controller
 
Creating the Model
 
Creating the View
 
Catalog
 
Creating the Controller
 
Creating the Model
 
Creating the View
 
Creating the installer
