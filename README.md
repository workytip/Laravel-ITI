# Laravel ITI: Blog App

Training project from the ITI Open Source Applications Development program (2022), built lab by lab while learning Laravel 9.

## What it does

- Posts CRUD with Form Request validation (`StorePostRequest`), protected by authentication
- Comments on posts: add, edit, delete
- Soft deletes with restore one / restore all
- User profile editing
- Social login with GitHub and Google (Laravel Socialite)
- REST API for posts secured with Laravel Sanctum tokens
- A queued job (`PruneOldPostsJob`) that cleans up old posts

## Stack

Laravel 9 · PHP 8 · MySQL · Blade · Bootstrap · Sanctum · Socialite

## Run locally

```bash
cd iti-app
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

> Early learning project, kept as a record of where I started. For my current work see [my profile](https://github.com/workytip).
