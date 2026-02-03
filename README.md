# PHP MVC CRUD Application

A complete PHP MVC application with CRUD operations for managing users or products as an example entity.

## Project Structure
```
mvc-advance/
├── index.php (entry point)
├── config/
│   └── database.php
├── app/
│   ├── Controllers/
│   │   └── UserController.php
│   ├── Models/
│   │   └── User.php
│   └── Views/
│       ├── users/
│       │   ├── index.php (list)
│       │   ├── create.php (form)
│       │   ├── edit.php (form)
│       │   └── show.php (details)
│       ├── layouts/
│       │   ├── header.php
│       │   └── footer.php
│       └── home.php
├── core/
│   ├── Controller.php (base controller)
│   ├── Model.php (base model)
│   ├── Database.php (database connection)
│   └── Router.php (URL routing)
├── public/
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── app.js
└── .htaccess (URL rewriting)
```

## Implementation Steps

### 1. Core MVC Framework
- Create base Controller class with common methods
- Create base Model class with database connectivity
- Implement Router class for URL routing
- Set up Database connection class
- Configure .htaccess for clean URLs

### 2. Database Setup
- Create database configuration
- Design users table structure
- Implement database connection and query methods

### 3. Model Layer
- Create User model extending base Model
- Implement CRUD methods: create(), read(), update(), delete()
- Add validation and data sanitization

### 4. Controller Layer
- Create UserController with actions for all CRUD operations
- Implement request handling and response management
- Add form validation and error handling

### 5. View Layer
- Create reusable layout templates (header/footer)
- Build views for each CRUD operation
- Implement responsive design with Bootstrap/Tailwind
- Add user-friendly forms and data tables

### 6. Features to Include
- Form validation (client and server-side)
- Success/error message flashing
- Data pagination for listing
- Search and filter functionality
- CSRF protection
- Input sanitization and XSS prevention
- Responsive design

### 7. Entry Point & Routing
- Set up index.php as front controller
- Implement URL routing logic
- Handle 404 errors gracefully

## Technical Specifications
- PHP 8.0+ compatible
- MySQL/MariaDB database
- Object-oriented PHP
- PSR-4 autoloading
- Clean URLs (example.com/users/edit/1)
- Responsive web design
- Security best practices

## CRUD Operations
1. **Create**: Form to add new users
2. **Read**: List all users with pagination, view individual user
3. **Update**: Form to edit existing user
4. **Delete**: Delete user with confirmation

## Installation

1. Clone the repository
2. Configure database settings in `config/database.php`
3. Create the database and run the SQL setup script
4. Set up web server to point to the project root
5. Ensure `.htaccess` is properly configured for clean URLs

## Usage

Access the application through your web browser:
- Home page: `http://localhost/mvc-advance/`
- Users list: `http://localhost/mvc-advance/users`
- Create user: `http://localhost/mvc-advance/users/create`
- Edit user: `http://localhost/mvc-advance/users/edit/{id}`

This will create a fully functional MVC application that demonstrates proper separation of concerns and follows modern PHP development practices.
