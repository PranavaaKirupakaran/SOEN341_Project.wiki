![](https://github.com/PranavaaKirupakaran/SOEN341_Project/blob/main/Wiki/Wiki%20Logo.png)

1. What Is Tag?
2. What Is Tag For? 
3. What Problem Does Tag Solve? 
4. What Design Principles Underlie Tag?
5. How Does Tag Accomplish Its Goals?

# Overview
Tag is an e-commerce application built on Livewire, a full-stack framework for Laravel that enables a developer to build a dynamic interface that is less complex within the Laravel environment.

# Web App Stack
## Back-End

## Front-End 
What is Laravel and why it is used?
Laravel is an open-source PHP framework designed to make developing web apps easier and faster through built-in features. These features are part of what makes Laravel so widely used by web developers:

A modular packaging system with dependency management. This means you can easily add functionalities to your Laravel app without writing them from scratch. You can either create your own packages for code you routinely use or install ready-to-use packages through Composer.

A complete authentication system

Object-relational mapping. Eloquent ORM included with Laravel presents database tables as classes for easier data access and manipulation.

A command-line interface (CLI) that comes with dozens of pre-built commands (Artisan).

Automatic testing. Automated tests are provided as an integral part of Laravel.

A portable, virtual development environment. Homestead provides developers with all the tools necessary to develop Laravel straight out of the box.

Is Laravel frontend or backend?
The short answer is “backend”. The long one: Laravel is a server-side PHP framework; with it you can build full-stack apps, meaning apps with features typically requiring a backend, such as user accounts, exports, order management, etc.

# What Problem Does Livewire Solve?
Tools like Vue and React are extremely powerful, but the complexity they add to a full-stack developer's workflow is high. Livewire significantly reduced this complexity by allowing Tag to render and update HTML from the server side. As developers, it meant that we were able to code the front-end in Laravel and it prevented the team from duplicating the application's logic in the front-end.

# What Design Principles Underlie Tag?
The Model View Controller (MVC) design pattern was implemented to create and maintain data models, presentation information, and control data within Tag. In addition, Lavarel allows the use of the Factory pattern which is a creational pattern that uses factory methods to deal with the problem of creating objects by specifying their concrete classes. This proved useful for generating random test data for the database.  