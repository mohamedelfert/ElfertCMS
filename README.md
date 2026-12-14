# ElfertCMS 1.0

A lightweight **content management system** written in plain PHP with MySQL — no framework. It provides a public blog-style front end (posts, categories, comments, user profiles) and an admin control panel for managing content and users.

## Features

### Front end

- Browse posts on the home page (`index.php`) and read a single post (`post.php`).
- Browse posts by category (`category.php`).
- Register and log in (`register.php`, `include/login_process.php`), view and edit your profile (`profile.php`, `edite_profile.php`), and log out.
- Comment on posts (`include/comment.php`).

### Admin control panel (`admin_cp/`)

- Dashboard with site settings (`index.php`, `setting.php`).
- Manage posts: list, create, and edit (`posts.php`, `new_post.php`, `edite_post.php`).
- Manage categories: list and edit (`category.php`, `edite_category.php`).
- Manage users and comments (`users.php`, `edite_user.php`, `comments.php`).
- Session-protected admin area (`session.php`).

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Plain PHP (procedural, page-based) |
| Database | MySQL — schema in `database/elfert_cms.sql` |
| Frontend | HTML, CSS/SCSS/Less, JavaScript |

## Project structure

```
admin_cp/     Admin control panel pages
include/      Shared includes: DB connection, header/footer, sidebar,
              helper functions, login/register processing, comments
database/     elfert_cms.sql — database schema/dump
css/ scss/ less/ js/ fonts/ images/   Front-end assets
index.php     Home page (post listing)
post.php      Single post page
category.php  Category page
profile.php   User profile
register.php  Registration page
```

## Getting started

### Requirements

- PHP with a web server (Apache/XAMPP/WAMP) or PHP's built-in server
- MySQL

### Installation

```bash
git clone https://github.com/mohamedelfert/ElfertCMS.git
cd ElfertCMS
```

1. Create a MySQL database and import `database/elfert_cms.sql`.
2. Update the database credentials in `include/connect.php`.
3. Serve the project folder with your web server, or run:

```bash
php -S localhost:8000
```

Then open `http://localhost:8000` for the site and `http://localhost:8000/admin_cp` for the admin panel.
