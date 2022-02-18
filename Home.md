![](https://github.com/PranavaaKirupakaran/SOEN341_Project/blob/main/Wiki/Wiki%20Logo.png)

1. Overview
2. Web App Stack
3. Local Development Environment
4. Design Principles

# Overview
Tag is an e-commerce application built on Livewire, a full-stack framework for Laravel that enables a developer to build a dynamic interface that is less complex within the Laravel environment.

# Web App Stack
The tech stack choice was based on the team members' knowledge of previous languages, namely PHP. As a result, various PHP frameworks were compared including Laravel, Symfony, and CakePHP, to name a few. Lastly, Laravel was chosen due to its popularity, and ability to implement the Model View Controller (MVC) design pattern for web app creation. What is more, Laravel releases are very well documented which facilitate the overall development process.

## Back-End: Laravel 
Laravel is an open-source PHP framework. It offers a modular packaging system with dependency management. It allowed us to include ready-to-use packages through Composer, a dependency management tool for PHP. Laravel also includes Eloquent, an object relational mapper (ORM) which presents database tables as classes for easier data access and manipulation. Lastly, Laravel includes a command-line interface (CLI) called Artisan which includes a great number of commands that facilitate the development process.

## Front-End: Livewire 
Tools like Vue and React are extremely powerful, but the complexity they add to a full-stack developer's workflow is high. The Livewire library significantly reduced this complexity by allowing Tag to render and update HTML from the server side. As developers, it meant that we were able to code the front-end in Laravel and it prevented us from duplicating the app's logic in the front-end.

# Local Development Environment: XAMPP
XAMPP is a software distribution which include MySQL (a relational datavase), Apache (a web server), MySQL database (actually MariaDB), PHP and Perl all in one package. XAMPP allows us to run Laravel locally.

# Supporting Tools
## Visual Studio Code (VSC)
VSC is a streamlined code editor with extensive support for development operations such as debugging, task running, and version control. 

### Laravel Extensions
