# Install: 


#### composer require bitshost/upmvc

#### or

#### composer create-project --prefer-dist --stability=dev bitshost/upmvc yourfolder
#

## Settings:

		
etc/Config.php 

etc/Database.php
#
#		
## Add routes:


1 - General Routes - > etc/Routes.php

2 - Specific Routes(specific routing) - > modules/yourmodule/routes/Routes.php

3 - Adding module routes in Modules Initialiser - > etc/InitMods.php 

#
#

# Steps
#
 - Make your module in the MVC style (model, view, controller).
 - You may or may not wish to utilize BASE MODEL, BASE VIEW and BASE CONTROLLER from the common/bmvc subdirectory.
 - BaseModel contains all of the data required for CRUD OPERATIONS; simply expand it in your module model and you have a CRUD ready-made module; see example module modules/user.
 - Make a distinctive namespace for each module
 - Your module routes should be kept under modules/YourModule/routes - file ModuleNameRoutes.php
 - Because these routes should be presented to Router, you must provide their namespace to InitMods.php and initialize your module routes. 
 - Don't forget to update composer.json with your new namespaces for your module and routes, as well as refresh composer from the terminal:
 - composer  dump-autoload
 - php composer.phar dump-autolad

### You have more than one method of accomplishing things in example modules, upMVC - don't enforce RULES like others do, but respect architecture models MVC, MMVC, and pure PHP and OOP programming rules.

#
#

# The Names Convention
#
## Considering recommendations:
 - Model, View, Controller - will be called by using module name in their name. For example, module name = books:
 - BooksModel.php - class BooksModel; BooksView.php - class BooksView; BooksController.php - class BooksController;
 - and make a distinctive namespace for each module - namespace ModuleName - e.g. Books;
 - Your module routes should be kept under  modules/yourModule/routes - file ModuleRoutes.php - we call it just for convenience - by module name - for example, module name = books: 
   - BooksRoutes.php class BooksRoutes in folder /modules/books/routes
   - namespace ModuleName\Routes, e.g. Books\Routes
#
#
BitsHost Team