![](https://github.com/PranavaaKirupakaran/SOEN341_Project/blob/main/Wiki/Wiki%20Logo.png)

1. Overview
2. Web App Stack
3. Local Development Environment
4. Design Principles

# Overview
Tag is an e-commerce application built on Livewire, a full-stack framework for Laravel that enables a developer to build a dynamic interface that is less complex within the Laravel environment.

# Web App Stack


## Back-End: Laravel 
Laravel is an open-source PHP framework. It offers a modular packaging system with dependency management. It allowed us to include existing ready-to-use packages through Composer, a dependency management tool for PHP. Laravel also includes Eloquent, an object relational mapper (ORM) which presents database tables as classes for easier data access and manipulation. Lastly, Laravel includes a command-line interface (CLI) called Artisan which includes a great number of commands that facilitate the development process.

## Front-End: Livewire 
Tools like Vue and React are extremely powerful, but the complexity they add to a full-stack developer's workflow is high. The Livewire library significantly reduced this complexity by allowing Tag to render and update HTML from the server side. As developers, it meant that we were able to code the front-end in Laravel and it prevented us from duplicating the app's logic in the front-end.

# Local Development Environment: XAMPP
XAMPP is a software distribution which provides Apache web server, MySQL database (actually MariaDB), Php and Perl (as command-line executables and Apache modules) all in one package

# Supporting Tools
## Visual Studio Code

# Design Principles
The Model View Controller (MVC) design pattern was implemented to create and maintain data models, presentation information, and control data within Tag. In addition, Lavarel allows the use of the Factory pattern which is a creational pattern that uses factory methods to deal with the problem of creating objects by specifying their concrete classes. This proved useful for generating random test data for the database.  