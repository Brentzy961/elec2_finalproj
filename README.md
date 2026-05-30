# Task Management System

## Installation Guide

1. Install the required PHP packages:

```bash
composer install
```

2. Install the frontend dependencies:

```bash
npm install
```

3. Create a copy of the environment file and generate an application key:

```bash
copy .env.example .env
php artisan key:generate
```

4. Configure your database connection by updating the `DB_DATABASE`, `DB_USERNAME`, and `DB_PASSWORD` values in the `.env` file.

5. Run the database migrations and seed the default data:

```bash
php artisan migrate --force
php artisan db:seed
```

6. Start the development server and frontend build process:

```bash
php artisan serve
npm run dev
```

## Database Overview

The system uses two main tables: `tasks` and `categories`. Each task is assigned to a category through the `category_id` field, creating a one-to-many relationship where one category can contain multiple tasks. Default categories such as Work, Personal, and Study are automatically created to help users organize their tasks efficiently.
